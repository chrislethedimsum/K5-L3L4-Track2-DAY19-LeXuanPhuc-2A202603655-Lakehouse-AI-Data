# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- **Họ và tên:** Lê Xuân Phúc
- **MSSV:** `2A202603655`
- **Lớp:** K5 · L3/L4 · Track2 · Day19
- **Repo bài nộp:** `https://github.com/chrislethedimsum/K5-L3L4-Track2-DAY19-LeXuanPhuc-2A202603655-Lakehouse-AI-Data`
- **Commit được nộp:** Base `928a42e` (cập nhật theo commit mới nhất trên nhánh `main` sau khi push bài)
- **Python, hệ điều hành và phiên bản dependency thực tế:**
  - Hệ điều hành: `macOS 15.7.8 (Build 24G824, arm64)`
  - Python: `Python 3.12.16` (trong `.venv`)
  - Dependencies (`lab/config/requirements.txt`): `pytest==8.4.2`, `numpy==2.0.2`

## 2. Tóm tắt cách làm

Toàn bộ phần cài đặt bài làm được thực hiện trong [`lab/src/template.py`](../../lab/src/template.py) gồm 7 hàm TODO cho 5 milestone core (M1–M5) và phần mở rộng Stretch S1:

1. **M1 (Time Travel & Run Manifest):** Triển khai `build_run_manifest` và `run_time_travel_proof` để nạp `logix_corpus_v1.json` (tính `chunk_hash` SHA-256), ghi `run_manifest.json` ghim `snapshot_id=1001` cùng `model_id`, `dimension`, `prompt_version`, `index_version`, cập nhật sang `logix_corpus_v2_update.json` bằng `replace_rows_by_key`, sau đó đọc lại manifest từ đĩa để Time Travel về bản v1 mà không rollback con trỏ `current-snapshot-id`.
2. **M2 (Direct Path vs. Catalog):** Triển khai `run_direct_vs_catalog_drill` dùng `DirectPathTableReader` để đọc trực tiếp `metadata.json` và xác nhận lệnh ghi bị chặn (`PermissionError`), đối chiếu với ghi atomic qua `LocalIcebergCatalog`.
3. **M3 (Delete-But-Still-There):** Triển khai `run_delete_but_still_there_drill` tách riêng `logix_recalled_chunk.json` vào commit riêng để quan sát đầy đủ 3 bước: `logical_delete`, `expire_snapshots(keep_last=1)` và `remove_orphan_files()`.
4. **M4 (Hash-Keyed Incremental Re-Embed):** Triển khai `reembed_incremental` kiểm tra khóa tổng hợp `(chunk_hash, model_id, dimension)`, bảo toàn các hàng vector cũ khi nâng cấp chiều MRL từ `64` lên `128`.
5. **M5 (Partition Pruning):** Triển khai `run_partition_pruning_drill` cấu hình bảng phân vùng `bucket(4, depot_id)` và `truncate(2, region)`, ghi riêng 4 tệp theo `depot_id`, rồi kiểm tra kế hoạch lọc `explain_pruning(region_prefix="HN", depot_id="HN-CG")`.
6. **S1 (Stretch v2 → v3):** Triển khai `run_v2_to_v3_upgrade_drill` tạo bảng ở `format_version=2`, nâng cấp bằng `upgrade_to_v3()`, thực hiện `logical_delete(["CHUNK-SLA-04B"])` sinh sidecar JSON mô phỏng Deletion Vector và đối chiếu Time Travel trên cả hai snapshot.

**Giới hạn mô phỏng của bài:** Engine `lakehouse_engine.py` lưu bảng ở định dạng JSON/JSONL cục bộ (không tạo bảng Iceberg Parquet/Avro hay file nhị phân Puffin chuẩn để DuckDB/Spark mở trực tiếp), dùng khóa writer cục bộ + `os.replace` để mô phỏng CAS, dùng MD5 cho `bucket_transform`, và `DeterministicMrlEmbedder` chỉ tạo vector hash xác định theo token chứ không tải mô hình Qwen thực tế.

## 3. Kết quả và bằng chứng

- **Code bài làm:** [`lab/src/template.py`](../../lab/src/template.py)
- **Run manifest M1:** [`lab/results/run_manifest.json`](../../lab/results/run_manifest.json)
- **Log kiểm thử Core (M1–M5):** [`lab/results/pytest-core.txt`](../../lab/results/pytest-core.txt) (`8 passed, 2 deselected in 0.09s`)
- **Log kiểm thử Stretch (S1):** [`lab/results/pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected in 0.03s`)
- **Log kiểm thử Edge & FROZEN:** [`lab/results/pytest-edge.txt`](../../lab/results/pytest-edge.txt) (`20 passed in 0.27s`)
- **Kiểm tra file khóa:** `.venv/bin/python lab/tools/check_frozen.py` → `FROZEN OK: 17/17 protected files match.`

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2 test M1 đạt trong [`pytest-core.txt`](../../lab/results/pytest-core.txt)), manifest lưu tại [`run_manifest.json`](../../lab/results/run_manifest.json).
- **Hành vi & kết quả quan sát được:**
  - `snap_v1 = 1001`, `snap_v2 = 1002`, `current_snapshot_after_time_travel = 1002`, `read_did_not_rollback = True`.
  - Khi đọc qua `snapshot_id` từ `run_manifest.json`, `CHUNK-COD-01A` trả về đúng nội dung v1 (`1.5% gia tri don hang tai 12 buu cuc Ha Noi`) và đủ `8` `historical_chunk_hashes`.
  - Khi đọc `table.read_rows()` ở latest, `CHUNK-COD-01A` trả về nội dung v2 (`2.0% gia tri don hang ap dung tu thang 12/2026`), xác nhận Time Travel không rollback bảng.

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (test `test_m2_direct_path_blocks_writes_and_catalog_commits_atomically` đạt trong [`pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Hành vi & kết quả quan sát được:**
  - `DirectPathTableReader(table.metadata_path).read_rows()` đọc được `direct_read_count = 8` dòng.
  - Gọi `direct_reader.write_rows(...)` ném ra `PermissionError` → `direct_write_blocked = True`.
  - Mở bảng qua `catalog.load_table("logix.policy_chunks")` và append chunk thứ 9 tạo snapshot mới → `catalog_count_after_write = 9`, `catalog_snapshot_advanced = True`.

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2 test M3 đạt trong [`pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Hành vi & kết quả quan sát được:**
  - Sau `logical_delete(["CHUNK-RECALL-01"])`: `present_in_latest = False` (latest không còn chunk thu hồi), nhưng `present_in_prior_snapshot = True` (vẫn đọc được ở `snap_before_delete`) và `physical_file_exists_after_delete = True`.
  - Sau `expire_snapshots(keep_last=1)`: đọc `snap_before_delete` qua catalog ném `KeyError` (`prior_snapshot_readable_after_expire = False`), nhưng `physical_file_exists_after_expire_before_orphan = True` (file dữ liệu vẫn nằm trên đĩa).
  - Sau `remove_orphan_files()`: file không còn được snapshot sống tham chiếu bị xóa (`removed_orphan_files` chứa `data/part-*.jsonl` của commit thu hồi) và `physical_file_exists_after_orphan_cleanup = False`.

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (2 test M4 đạt trong [`pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Hành vi & kết quả quan sát được:**
  - Lượt 1 (v1, 8 chunks, `dim=64`): `initial_embed_calls = 8`.
  - Lượt 2 (v2, chỉ 2 chunks `CHUNK-COD-01A` và `CHUNK-COD-01B` đổi `chunk_hash`, `dim=64`): `incremental_embed_calls = 2`.
  - Lượt 3 (v2, cutover `dim=128`): `cutover_dim128_calls = 8`.
  - Tổng số hàng vector thu được: `total_embedding_rows = 18` (`8 + 2 + 8`) và `has_both_dim64_and_dim128 = True`, chứng minh dữ liệu vector cũ và mới tồn tại song song.

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` (test `test_m5_partition_pruning_skips_non_matching_depot_and_region_files` đạt trong [`pytest-core.txt`](../../lab/results/pytest-core.txt)).
- **Hành vi & kết quả quan sát được:**
  - Sau khi append 4 nhóm theo `depot_id` (`HN-CG`, `HN-DD`, `SG-Q1`, `DN-HC`), kế hoạch `explain_pruning(region_prefix="HN", depot_id="HN-CG")` cho thấy: `total_files = 4`, `files_scanned = 1`, `files_pruned = 3` (bỏ qua 3 file khác phân vùng ngay từ tầng manifest).
  - `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`.

### Stretch S1: v2→v3 (+5)

- **Lệnh kiểm tra:** `.venv/bin/python lab/tools/test_lab.py lab/tests/autograder -q -m stretch` (2 test S1 đạt trong [`pytest-stretch.txt`](../../lab/results/pytest-stretch.txt)).
- **Hành vi & kết quả quan sát được:**
  - Sau `upgrade_to_v3()`: `format_version_after_upgrade = 3`.
  - Thực hiện `logical_delete(["CHUNK-SLA-04B"])` tạo `snap_v3`: engine tạo file sidecar JSON trong `puffin/dv-*.json` (`puffin_dv_created = True`) và toàn bộ các dòng có trường `_row_id` (`row_ids_present = True`).
  - Time Travel đọc song song cho `v2_snapshot_count = 8` dòng và `v3_snapshot_count = 7` dòng (chênh lệch đúng 1 chunk đã xóa).

## 4. Quyết định kỹ thuật

- **Quyết định trọng tâm:** Sử dụng **khóa tổng hợp `(chunk_hash, model_id, dimension)`** theo mô hình append-only (giữ nguyên toàn bộ `existing_embeddings`) trong `reembed_incremental` kết hợp với **`run_manifest.json`** ghim `snapshot_id` ở tầng dữ liệu.
- **Đầu vào / Đầu ra:** Đầu vào gồm danh sách `chunks` (có `chunk_hash` SHA-256), `existing_embeddings`, `model_id`, `dimension`; đầu ra là danh sách các bản ghi embedding hợp nhất cho cả cấu hình cũ và mới mà chỉ gọi `embedder.embed` cho những bộ khóa chưa từng xuất hiện.
- **Đánh đổi (Trade-off):** Việc giữ đồng thời hai tập vector (`64d` và `128d`) làm tăng dung lượng lưu trữ vector index trong giai đoạn chuyển tiếp (18 hàng thay vì 8 hàng), nhưng đổi lại tránh được downtime khi cutover model/dimension, tiết kiệm chi phí re-embed các chunk không đổi (chỉ 2/8 lần gọi ở v2), và cho phép truy vấn/rollback tức thì về index cũ khi kết hợp với `run_manifest.json`.
- **Phân biệt Production vs. Engine mô phỏng:**
  - Trong **production** (Apache Iceberg / DuckDB 1.5.3 như trong [`iceberg_duckdb_reference.sql`](../../docs/references/duckdb/iceberg_duckdb_reference.sql)): dùng REST Catalog OpenAPI (`loadTable`/`updateTable`), file dữ liệu Parquet, manifest Avro, `bucket(N, col)` dùng hash Murmur3 32-bit, Deletion Vector dùng file nhị phân Puffin chuẩn, và truy vấn bằng SQL (`AT (VERSION => ...)`, `MERGE INTO`, `EXPLAIN`).
  - Trong **engine mô phỏng của Lab 19**: toàn bộ metadata/manifest/data/DV là JSON/JSONL cục bộ, `catalog.json` dùng file lock + `os.replace`, `bucket_transform` dùng 4 byte đầu MD5, và embedder dùng vector giả lập xác định từ hash token.

## 5. Khó khăn và cách xử lý

1. **Xung đột phiên bản Python mặc định khi cài dependencies:**
   - *Lỗi thực tế:* `python3` mặc định trong PATH là `Python 3.15.2`, không có sẵn wheel tương thích cho `numpy==2.0.2` trong `lab/config/requirements.txt` (khi kiểm tra `import numpy, pytest` báo `ModuleNotFoundError`).
   - *Cách xử lý:* Tạo môi trường ảo `.venv` bằng `/opt/homebrew/bin/python3.12` (`Python 3.12.16`), cài đặt lại `lab/config/requirements.txt` thành công và chạy `.venv/bin/python lab/tools/check_frozen.py` xác nhận 17/17 file khóa khớp hoàn toàn.
2. **Tách commit và bảo toàn bản ghi trong M3 & M4:**
   - Trong M3, cần nạp `logix_recalled_chunk.json` bằng một lần `table.append_rows(...)` riêng sau `logix_corpus_v1.json` để file dữ liệu vật lý chỉ chứa chunk thu hồi, từ đó quan sát được việc xóa file sau `remove_orphan_files()`.
   - Trong M4, cần khởi tạo `output = list(existing_embeddings)` thay vì danh sách rỗng để đảm bảo không làm mất các vector `64d` khi cutover sang `128d`. Sau khi chỉnh sửa, đã chạy lại toàn bộ `pytest-core.txt`, `pytest-stretch.txt` và `pytest-edge.txt` để kiểm chứng.

## 6. Tự đánh giá và sử dụng AI

### Tự đánh giá theo `docs/RUBRIC.md`

| Tiêu chí | Điểm tối đa | Tự đánh giá | Trạng thái & Bằng chứng |
|---|---:|---:|---|
| CP1 / M1 — Time Travel và Run Manifest *(bắt buộc)* | 25 | 25 | Đạt (`2 passed` trong `pytest-core.txt`, `run_manifest.json`) |
| CP2 / M2 — Direct Path và Catalog | 10 | 10 | Đạt (`1 passed` trong `pytest-core.txt`) |
| CP3 / M3 — Delete-But-Still-There *(bắt buộc)* | 25 | 25 | Đạt (`2 passed` trong `pytest-core.txt`) |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed *(bắt buộc)* | 25 | 25 | Đạt (`2 passed` trong `pytest-core.txt`) |
| CP5 / M5 — Partition Pruning | 15 | 15 | Đạt (`1 passed` trong `pytest-core.txt`) |
| **Tổng điểm chính** | **100** | **100** | Đạt đủ điều kiện pass (≥ 75 và đạt M1, M3, M4) |
| Stretch S1 — v2→v3 Upgrade *(tùy chọn)* | +5 | +5 | Đạt (`2 passed` trong `pytest-stretch.txt`) |

### Sử dụng AI và tự kiểm chứng

- **Công cụ AI sử dụng:** Trợ lý AI hỗ trợ giải thích cấu trúc `lakehouse_engine.py`, hoàn thiện các hàm TODO 1–7 trong `lab/src/template.py` và tổng hợp cấu trúc báo cáo theo kết quả chạy thực tế.
- **Cách tự kiểm chứng:** Tự chạy kiểm tra tính toàn vẹn file khóa (`check_frozen.py` → `FROZEN OK: 17/17`), chạy smoke script `lab/src/template.py`, chạy và lưu output thực tế qua `tee` cho cả 3 bộ kiểm thử (`pytest-core.txt`: 8/8 passed, `pytest-stretch.txt`: 2/2 passed, `pytest-edge.txt`: 20/20 passed).

## 7. Tài liệu tham khảo

- Hướng dẫn thực hành Lab 19: [`docs/student_guide.md`](../../docs/student_guide.md)
- Checkpoints & Rubric chấm điểm: [`docs/CHECKPOINTS.md`](../../docs/CHECKPOINTS.md), [`docs/RUBRIC.md`](../../docs/RUBRIC.md)
- Tài liệu đối chiếu cú pháp DuckDB Iceberg 1.5.3: [`docs/references/duckdb/iceberg_duckdb_reference.sql`](../../docs/references/duckdb/iceberg_duckdb_reference.sql)
