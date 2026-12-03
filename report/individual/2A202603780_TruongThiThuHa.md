# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Trương Thị Thu Hà
- MSSV: 2A202603780
- Lớp: L3B
- Repo bài nộp: https://github.com/TruongThuHa/K5-L3L4-Track2-DAY19-TruongThiThuHa-2A202603780-Lakehouse-AI-Data
- Commit được nộp: `96e87e3` (code `lab/src/template.py`), `628520d` (log và `run_manifest.json`), cùng commit báo cáo này
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.13.17, macOS 26.2, pytest 8.4.2, numpy 2.5.5

## 2. Tóm tắt cách làm

 bài mô phỏng một bảng lakehouse kiểu Iceberg chứa tài liệu chính sách; mỗi lần ghi tạo snapshot, nhờ đó truy lại được AI đã đọc bản nào, xoá dữ liệu cho sạch, tiết kiệm tiền tính vector và tìm nhanh. Thêm câu giới hạn: engine dùng file JSON mô phỏng, embedder là bản giả bằng hash, không phải Qwen.

Checkpoint đã hoàn thành: CP0–CP5 và Stretch S1.

## 3. Kết quả và bằng chứng

Code: `../../lab/src/template.py`. Log: `../../lab/results/pytest-core.txt` (8 passed, 2 deselected), `../../lab/results/pytest-edge.txt` (20 passed), `../../lab/results/pytest-stretch.txt` (2 passed, 8 deselected). Lệnh lưu log và in số liệu được chạy trên máy em ngày 03/12/2026.

### M1 — Time Travel và Run Manifest

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` → 2 passed
- Kết quả quan sát: `snap_v1 = 1001`, `snap_v2 = 1002`, current snapshot sau khi đọc vẫn là `1002`, `read_did_not_rollback = True`, 8 chunk hash
- Bản cũ (snapshot 1001): "Phi dich vu COD ap dung la 1.5% gia tri don hang"
- Bản mới (snapshot 1002): "Phi dich vu COD cap nhat thanh 2.0% gia tri don hang"
- Bằng chứng biên lai: `../../lab/results/run_manifest.json` (ghim `snapshot_id: 1001`, model, dimension 64, prompt_version, index_version)

time travel là chỉ đọc bản cũ, khác rollback là đặt bản cũ thành bản hiện hành. Nếu rollback thì mọi người hỏi bot sau đó sẽ nhận lại phí 1.5% sai. Run manifest ghim snapshot cùng model, dimension, prompt, index nên tái hiện được đúng đầu vào hôm qua

### M2 — Direct Path và Catalog

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q` → 1 passed
- Kết quả quan sát: `direct_read_count = 8`, `direct_write_blocked = True`, `catalog_count_after_write = 9`, `catalog_snapshot_advanced = True`

catalog giống quầy thủ thư, giữ con trỏ tới metadata hiện hành và làm compare-and-swap (so phiên bản rồi mới đổi) một cách nguyên tử. Direct path chỉ đọc nên ném PermissionError khi ghi; ghi qua catalog được dòng thứ 9 và snapshot tăng.

### M3 — Delete-But-Still-There

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q` → 2 passed
- Kết quả quan sát:

| Pha | Bản mới có chunk | Bản cũ đọc được | File còn trên đĩa |
|---|---|---|---|
| 1. `logical_delete` | false | true | true |
| 2. `expire_snapshots(keep_last=1)` | — | false | true |
| 3. `remove_orphan_files` | — | — | false (đã xoá `data/part-a2f0dca6de.jsonl`) |

 file dữ liệu không bao giờ bị sửa. Xoá có 3 tầng: ẩn ở bản mới, cho snapshot cũ hết hạn (vẫn còn file), dọn file mồ côi (lúc này mới mất). Với dữ liệu cá nhân bị yêu cầu xoá thì phải làm đủ 3 bước.

### M4 — Hash-Keyed Incremental Re-Embed

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q` → 2 passed
- Kết quả quan sát: `initial_embed_calls = 8`, `incremental_embed_calls = 2`, `cutover_dim128_calls = 8`, `total_embedding_rows = 18`, `has_both_dim64_and_dim128 = True`

khoá theo dấu vân tay nội dung chứ không theo tên chunk, vì COD-01A giữ tên mà đổi nội dung. Lên 128 chiều thì khoá khác nên tính lại cả 8. Giữ nguyên vector cũ để 64d và 128d sống song song khi chuyển đổi, còn đường lui nếu bản mới lỗi. Tổng 8 + 2 + 8 = 18 dòng.

### M5 — Partition Pruning

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q` → 1 passed
- Kết quả quan sát: `total_files = 4`, `files_scanned = 1`, `files_pruned = 3`, `matched_chunk_ids = ['CHUNK-COD-01A', 'CHUNK-COD-01B']`
- Bucket theo bưu cục: HN-CG → 1, HN-DD → 0, SG-Q1 → 0, DN-HC → 3

partition pruning làm ở tầng manifest nên rẻ. HN-CG ở bucket 1 một mình nên chỉ mở 1 file. Đề chỉ đòi bỏ ≥ 2 vì hai bưu cục có thể chung ngăn (HN-DD và SG-Q1 cùng bucket 0).

### Stretch S1: v2→v3 (tùy chọn, +5)

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` → 2 passed (`../../lab/results/pytest-stretch.txt`)
- Kết quả quan sát: `format_version_after_upgrade = 3`, snapshot v2 có 8 dòng, snapshot v3 có 7 dòng, có file `puffin/dv-*.json`, các dòng v3 có `_row_id`

sau khi nâng v3 và xoá CHUNK-SLA-04B, engine ghi file puffin/dv-*.json (mô phỏng, không phải Puffin nhị phân thật); snapshot cũ vẫn 8 dòng, snapshot mới 7 dòng có _row_id.

## 4. Quyết định kỹ thuật

chọn khoá (chunk_hash, model_id, dimension) và giữ dòng cũ. Đầu vào là chunk + vector đã có; đầu ra là danh sách vector cũ + mới. Đánh đổi là tốn chỗ lưu. Thêm 1 câu: Iceberg thật dùng Parquet, Puffin nhị phân, Murmur3; lab chỉ mô phỏng bằng JSON và MD5.

## 5. Khó khăn và cách xử lý

Claude để giải thích khái niệm và gợi ý code 7 hàm; tự kiểm chứng bằng autograder 8/8 + 2/2, test biên 20/20 và lệnh in số liệu. Khó khăn: numpy 2.0.2 không cài trên Python 3.13, đã cài numpy mới hơn, không sửa repo, FROZEN vẫn OK

## 6. Tự đánh giá và sử dụng AI

| Tiêu chí | Điểm tối đa | Tự đánh giá | Bằng chứng |
|---|---:|---:|---|
| M1 Time Travel và Run Manifest | 25 | 25 | 2 passed, `run_manifest.json` |
| M2 Direct Path và Catalog | 10 | 10 | 1 passed |
| M3 Delete-But-Still-There | 25 | 25 | 2 passed, bảng 3 pha |
| M4 Hash-Keyed Incremental Re-Embed | 25 | 25 | 2 passed |
| M5 Partition Pruning | 15 | 15 | 1 passed |
| **Tổng điểm chính** | **100** | **100** | `pytest-core.txt`: 8 passed |
| S1 v2→v3 (bonus) | +5 | +5 | `pytest-stretch.txt`: 2 passed |

[ĐỌC: 1–2 câu về AI: em dùng Claude để làm gì, và em tự kiểm chứng bằng cách nào]

## 7. Tài liệu tham khảo

- Đề bài và tài liệu trong repo: `docs/student_guide.md`, `docs/RUBRIC.md`, `docs/references/README.md`
- Iceberg specification: https://iceberg.apache.org/spec/
- Puffin specification: https://iceberg.apache.org/puffin-spec/
