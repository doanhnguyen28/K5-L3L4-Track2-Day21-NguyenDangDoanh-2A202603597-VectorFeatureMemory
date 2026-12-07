# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Đăng Doanh · MSSV: 2A202603597 · Mã học viên (`--team`): 2A202603597

Máy đo: CPU AMD Ryzen 5 7535HS, số lõi 6 lõi vật lý / 12 luồng, RAM 6,5 GiB khả dụng cho hệ điều hành (+4 GiB swap), hệ điều hành Ubuntu 26.04.1 LTS (kernel 7.0.0-44), Docker 29.10.1, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml` (Postgres ghim lõi 0–3, Qdrant ghim lõi 4–7, mỗi container 3 GB).

Ghi chú điều kiện đo: trong lúc đo vẫn còn 4 container của một dự án khác chạy nền (`sentineltriage-*`, gần như rảnh, < 0,3 lõi trừ web ~0,25 lõi). Lúc 22:08 máy tự suspend giữa hai lượt `churn` (qd-int8 `ef=32`, `ef=48`): hai tệp `results/churn-qd-int8-20261207-183527.json` (QPS 175, ghi 120/3000) và `…-220831.json` (ghi 2525/3000) bị hỏng và không được dùng; các lượt sau chạy với `systemd-inhibit` để chặn sleep.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ |
| Tra vector | ≤ 25 (p99) | _(điền)_ |

Vì sao SLO đặt trên p99 chứ không phải trung bình: _(điền)_

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 = 9,185 ms, p99 = 9,722 ms (70 119 dòng bộ nhớ × 10 chiều, 9 526 truy vấn, 1 client, `uses_index=False`). Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: _(điền)_

**A3.** Số đo `ramp` (`results/ramp.csv`, `pg-hnsw`, `ef_search=40`, `results/ramp.png`):

| conc | QPS | mean (ms) | p99 (ms) | L=X·R | CPU server (lõi) |
|---:|---:|---:|---:|---:|---:|
| 1 | 707,1 | 1,41 | 2,54 | 1,00 | 0,79 |
| 2 | 1 394,8 | 1,43 | 2,68 | 1,99 | 1,61 |
| 4 | 2 227,8 | 1,79 | 3,11 | 3,99 | 3,22 |
| 8 | 2 469,6 | 3,24 | 7,88 | 8,00 | 3,85 |
| 16 | 2 467,2 | 6,49 | 16,48 | 16,01 | 3,94 |
| 32 | 2 374,4 | 13,50 | 55,00 | 32,05 | 3,86 |
| 64 | 2 314,7 | 28,07 | 199,07 | 64,97 | 3,52 |

Đầu gối trong `results/ramp.csv` và `results/ramp.png`: _(điền)_. Kiểm `L=X*R` so với `conc`: _(điền)_. Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: _(điền)_

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`. Nguồn: `results/sweep.csv` (QPS closed loop c=8, 8 s) và `results/state.json` / output `build`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | `""` (m=16, ef_construction=64) | 56,9 | 371,1 (index; bảng 380,8) | 1 056,8 | `ef_search=20` | 0,9049 | 3 678,0 |
| `pg-halfvec` | `""` (m=16, ef_construction=64) | 52,2 | 185,6 (index; bảng 380,8) | 882,5 | `ef_search=20` | 0,9021 | 4 034,8 |
| `pg-vchordrq` | `""` (lists=300, build_threads=4) | 9,8 | 394,4 (index; bảng 380,8) | 884,7 | `probes=10` | 0,9032 | 2 096,2 |
| `qd-int8` | `""` (m=16, ef_construct=64, int8) | 8,0 (+ nạp 4,7) | 1 049,0 (disk collection) | 349,4 | `ef=32` | 0,9041 | 4 687,2 |
| `faiss-ivfpq` (B1b, không tính vào 3 cấu hình) | `nlist=300,m=96,nbits=8` | 7,2 | 10,3 mã PQ + 278,3 vector gốc | – | `nprobe=64,refine=4` | 0,9084 | 1 472,6 |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

B1b (IVF-PQ, `results/sweep.csv`, `results/state.json`): với `m=96, refine=1` recall dừng ở 0,6083 (`nprobe=32`) → 0,6107 (`nprobe=64`); `m=48, refine=1` dừng ở 0,4650 → 0,4654. Với `refine=4`: `m=96` đạt 0,9084 (`nprobe=64`), `m=48` chỉ 0,7641. `index_mb` = 10,3 (m=96) / 6,0 (m=48), `refine_mb` = 278,3. Nhận xét: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40` và `ef_search=20`, cùng một index, `results/sweep.csv`):

| điểm | QPS lần 1 / 2 / 3 (+ lần trong sweep đầu) | recall |
|---|---|---:|
| `ef_search=40` | 2 442,6 / 2 429,5 / 2 434,8 (+ 2 411,1) | 0,9534 cả 4 lần |
| `ef_search=20` | 3 613,1 / 3 603,8 / 3 619,6 (+ 3 678,0) | 0,9049 cả 4 lần |

QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`; k=10, 9 526 truy vấn gồm 4 526 gian lận; HNSW mỗi cấu hình build 3 lần, ghi khoảng min–max qua 3 lần build):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| exact (none) | – | 1,0000 | 1,00 | 0,8915 | 0,9796 | 9,722 |
| hnsw m=16, efc=64 | `ef_search=5` | 0,4701–0,4878 | 0,50 | 0,8537–0,8787 | 0,9624–0,9677 | 0,316–0,359 |
| hnsw m=16, efc=64 | `ef_search=10` | 0,9327–0,9670 | 1,00 | 0,8621–0,8842 | 0,9750–0,9786 | 0,338–0,354 |
| hnsw m=16, efc=64 | `ef_search=40` | 0,9456–0,9732 | 1,00 | 0,8681–0,8902 | 0,9762–0,9793 | 0,401–0,430 |
| hnsw m=16, efc=64 | `ef_search=100` | 0,9601–0,9773 | 1,00 | 0,8789–0,8917 | 0,9783–0,9796 | 0,546–0,565 |
| hnsw m=4, efc=16 | `ef_search=5` | 0,4064–0,4359 | 0,50 | 0,8372–0,8665 | 0,9505–0,9654 | 0,317–0,364 |
| hnsw m=4, efc=16 | `ef_search=10` | 0,7461–0,7807 | 1,00 | 0,8405–0,8780 | 0,9718–0,9771 | 0,323–0,380 |
| hnsw m=4, efc=16 | `ef_search=40` | 0,7709–0,8052 | 1,00 | 0,8449–0,8920 | 0,9740–0,9788 | 0,337–0,378 |
| ivfflat lists=265 | `probes=1` | 0,8758 | 1,00 | 0,8917 | 0,9771 | 0,365 |
| ivfflat lists=265 | `probes=2` | 0,9789 | 1,00 | 0,8902 | 0,9789 | 0,541 |
| ivfflat lists=265 | `probes=32` | 1,0000 | 1,00 | 0,8915 | 0,9796 | 4,383 |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, lượt 1; 180 000 dòng, 300 truy vấn, k=10, `ef_search=40`; đã chạy lại lượt 2, fill/recall/`foreign_rows` trùng hệt, p99 lệch < 2×):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,39 | 0,3673 | 0,748 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,00 | 0,9267 | 1,030 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,00 | 0,9333 | 0,880 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,00 | 1,0000 | 10,244 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,39 | 0,3673 | 1,215 | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,00 | 0,9267 | 1,477 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,00 | 0,9933 | 1,580 | 0 | filtered HNSW (17 605 điểm khớp, ngưỡng ~2 560) |
| 18 (1,04%) | post-filter | 0,045 | 0,0443 | 1,158 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,00 | 0,9177 | 12,030 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,00 | 0,9630 | 4,706 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,00 | 1,0000 | 1,778 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | 0,045 | 0,0443 | 1,195 | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,00 | 0,9177 | 11,765 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,00 | 1,0000 | 1,411 | 0 | payload-index scan, exact (1 864 điểm) |
| 95 (0,20%) | post-filter | 1,00 | 1,0000 | 0,464 | 0 | btree bitmap + sort |
| 95 (0,20%) | iterative-strict | 1,00 | 1,0000 | 0,474 | 0 | btree bitmap + sort |
| 95 (0,20%) | iterative-relaxed | 1,00 | 1,0000 | 0,556 | 0 | btree bitmap + sort |
| 95 (0,20%) | exact-btree | 1,00 | 1,0000 | 0,474 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls | 1,00 | 1,0000 | 1,591 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls-iterative | 1,00 | 1,0000 | 1,080 | 0 | btree bitmap + sort |
| 95 (0,20%) | qdrant | 1,00 | 1,0000 | 1,199 | 0 | payload-index scan, exact (358 điểm) |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-20261207-182027.json`; chi nhánh của người gọi = 18, chi nhánh "khác" dùng cho phép thử pool = 1):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | _(điền)_ |
| analyst, quên đặt branch | 0 | 0 | _(điền)_ |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | _(điền)_ |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | _(điền)_ |
| view `security_invoker=true` | 1 864 | 0 | _(điền)_ |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | _(điền)_ |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | _(điền)_ |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-2A202603597-qd-int8-20261207-221703.json` tương ứng (lượt race 1/3, `results/race-attempts.csv`):

| team | engine | build | params | QPS | p99 (ms) | recall | ghosts | write_ratio | slo_met | score |
|---|---|---|---|---:|---:|---:|---:|---:|---|---:|
| 2A202603597 | qd-int8 | `""` | `ef=64` | 3 315,2 | 9,95 | 0,9545 | 0 | 0,996 | True | 3 315,2 |

`insert_lag_p99_s`: 0,091 · `erasure_lag_p99_s`: 0,07 · `write_ratio`: 0,996 (2 995/3 000 insert, 239/240 khách xoá, 656 dòng xoá)

Các lượt dượt `churn` (16 client, 60 s, +50 insert/s, 4 khách/s) dùng làm căn cứ chọn cấu hình:

| tệp | engine, `--set` | QPS | p99 (ms) | recall sau churn | insert lag p99 (s) | ghi kịp | CPU server |
|---|---|---:|---:|---:|---:|---|---:|
| `churn-qd-int8-20261207-182217.json` | qd-int8 `ef=64` | 3 449,2 | 9,36 | 0,9529 | 0,092 | 2 995/3 000, 239/240 | 3,79 |
| `churn-qd-int8-20261207-221130.json` | qd-int8 `ef=48` | 3 346,3 | 9,85 | 0,9395 | 0,092 | 2 995/3 000, 239/240 | 3,68 |
| `churn-qd-int8-20261207-221013.json` | qd-int8 `ef=32` | 3 380,3 | 12,01 | 0,8988 | 0,092 | 2 995/3 000, 239/240 | 3,68 |
| `churn-pg-hnsw-20261207-221533.json` | pg-hnsw `ef_search=40` | 2 317,3 | 17,18 | 0,9539 | 11,438 | 2 850/3 000, 228/240 | 3,97 |

Hai tệp bị hỏng do máy suspend, không dùng: `churn-qd-int8-20261207-183527.json` (`ef=32`, QPS 175,1, ghi 120/3 000, CPU server 0,13) và `churn-qd-int8-20261207-220831.json` (`ef=48`, ghi 2 525/3 000).

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ: Claude Code (model Claude Opus 5.5, Anthropic), chạy trong VS Code. AI được dùng vào các việc sau:

- **Vận hành và gỡ lỗi môi trường:** tạo venv Python 3.13 bằng `uv` (máy có sẵn Python 3.14, ngoài khoảng 3.11–3.13 mà lab hỗ trợ); tải Cohere 100K bằng `download_data.py`; tải `paysim.csv` từ mirror Hugging Face `kohdified/synthetic-financial-data` (không có zip LMS trên máy) để `bank-prepare` sinh lại tập con, sau đó kiểm `sha256sum -c data/SHA256SUMS` khớp cả 5 tệp; phát hiện lượt churn bị hỏng do máy suspend (log `systemd-logind` 22:08) và chạy lại với `systemd-inhibit`.
- **Chạy lệnh đo:** AI gõ các lệnh `lab.py` của Phần A–D (`fraud`, `build`, `ramp`, `sweep`, `branch`, `leak`, `churn`, 1 lượt `race`, `plot`, `leaderboard`) trên máy của tôi. Mọi số trong `results/` do `lab.py` sinh, không sửa tay; không đụng tệp frozen (`python3 -m labkit`: 14 tệp frozen còn nguyên).
- **Chép số vào bảng:** AI chép số từ `results/*.csv`, `results/*.json` vào các bảng của báo cáo này. Tôi đối chiếu lại từng bảng với tệp gốc.
- **Cấu hình race:** AI đề xuất `qd-int8`, `ef=64` dựa trên các lượt `churn`. _(điền: bạn tự xác nhận đã xem các số churn và đồng ý với lựa chọn này, hoặc ghi lựa chọn của mình)_
- **Phần lập luận (A1–A3, B1–B3, C1–C5, 5 câu Phần D, memo Phần E):** _(điền: mô tả đúng việc bạn có/không dùng AI ở phần viết, và cách bạn kiểm lại)_
