# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Vũ Ngọc Tùng · MSSV: 2A202604106 · Mã học viên (`--team`): `2A202604106`

Máy đo: CPU Intel Core i5-11400H @ 2.70GHz, 6 lõi vật lý / 12 luồng, RAM 15,8 GB, Windows 11 Home Single Language 10.0.26200, Docker Desktop (backend WSL2, Docker Engine 29.9.3). Compose: `compose.yaml` (không dùng `compose.small.yaml`): Postgres ghim lõi 0–3, Qdrant ghim lõi 4–7, mỗi engine 3 GB.

Môi trường client: Phần A–C đo với client chạy trên Windows (Python 3.12.10, `PGHOSTADDR=127.0.0.1` vì `localhost` phân giải ra `::1` trước, trong khi Docker chỉ mở cổng IPv4, làm mỗi kết nối treo; lượt `ramp` đầu bị QPS 0/`nan` nên đã xoá và chạy lại). Phần D đo với client trong WSL2 (Ubuntu 26.04, Python 3.13.18) vì client Qdrant trên Windows khởi động quá 3 s, nên các lượt `churn` trên Windows có `errors` > 0 (`client ready after the measurement window started`; bằng chứng: `results/churn-qd-int8-20261207-16*.json`, `...-210950.json`, `...-211113.json`). Hai container giống nhau ở cả hai trường hợp; khác biệt chỉ ở phía client (ngăn xếp mạng, chi phí Python), nên khi so latency giữa A–C và D chỉ nên so xu hướng, không so tuyệt đối từng ms.

Quy ước: mọi con số lấy từ `results/`; số tính ra (tỉ lệ, %) đều ghi phép tính. Ngoại lệ được ghi rõ nguồn khác.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms (ước lượng thiết kế, không phải số đo):

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng vào: mạng thẻ → gateway của ngân hàng | 15 | Đi qua switch/mạng thẻ, có thể khác trung tâm dữ liệu |
| Giải mã bản tin, kiểm tra thẻ/PIN (HSM) | 8 | Thao tác mật mã trên HSM, có hàng đợi |
| Rule engine (hạn mức, danh sách đen, velocity) | 10 | Nhiều luật, cần đọc trạng thái tài khoản |
| Tra feature (lịch sử khách, thiết bị) | 10 | Đọc từ feature store/cache |
| Tra vector (giao dịch tương tự) | ≤ 25 (p99) | Bước lab này đo; là truy vấn k-NN có lọc |
| Model chấm điểm | 10 | Suy luận model dạng cây/nhỏ |
| Ghi log/audit đồng bộ phần bắt buộc | 5 | Phần còn lại ghi bất đồng bộ |
| Mạng ra: phản hồi về mạng thẻ | 10 | Đường về |
| Biên dự phòng | 7 | Cho GC, retry, dao động đuôi |
| **Tổng** | **100** | |

Vì sao SLO đặt trên p99 chứ không phải trung bình: một lần phê duyệt đi nối tiếp qua nhiều thành phần, và một khách thường quẹt nhiều lần. Nếu mỗi thành phần có 1% truy vấn rơi vào đuôi, xác suất một request gặp ít nhất một đuôi qua 5 bước là 1 − 0,99⁵ ≈ 4,9%; trung bình che mất đúng phần gây timeout. Đuôi tách xa trung bình khi tải cao: ở conc=32, mean 14,87 ms còn p99 33,70 ms, tức gấp 2,3 lần (`results/ramp.csv`, conc=32). Vì vậy một hệ có mean đẹp vẫn có thể vượt 25 ms ở nhiều request.

**A2.** Exact search trên PaySim: p50 11,014 ms, p99 13,825 ms, recall 1,0, catch@1% 0,8915, AUC 0,9796 (`results/fraud.csv`, `index=none`, `setting=exact`). p99 đã dưới 25 ms, nên ở quy mô này **chưa bắt buộc** ANN về độ trễ. Exact là quét tuyến tính, chi phí ∝ số dòng × số chiều. Memory có 70 119 dòng × 10 chiều (theo output lệnh `fraud`: `memory=70119 rows`). *Giả định tuyến tính* (bỏ qua phần chi phí cố định như mạng/parse): p99 chạm 25 ms khi số dòng tăng 25 / 13,825 ≈ 1,81 lần, tức khoảng 127 nghìn dòng. Từ quy mô đó trở lên ANN là bắt buộc. Thực tế còn sớm hơn vì latency đơn lẻ chưa tính thông lượng: mỗi truy vấn exact chiếm một lõi ~11 ms, nên 2 000 TPS cần khoảng 22 lõi chỉ cho bước này.

**A3.** Theo `results/ramp.csv` (`pg-hnsw`, `ef_search=40`), QPS tăng từ 519,1 (conc=1) lên 2 116,5 (conc=8), sau đó gần như phẳng ở ~2 100–2 150 QPS (2 139,4 ở conc=16; 2 153,1 ở conc=32; 2 101,1 ở conc=64) trong khi p99 tăng từ 8,70 ms (conc=8) lên 79,52 ms (conc=64). `srvCPU` đạt 3,80 ở conc=8 và 3,94–3,97 ở conc=16–32, trên 4 lõi Postgres được ghim: **đầu gối ở ~8 client, do CPU của Postgres bão hoà**.

Kiểm Little: cột `L=X*R` lần lượt bằng 1,00 / 1,99 / 4,00 / 8,00 / 16,00 / 32,02 / 64,38, khớp với conc=1…64. Định luật Little đúng vì bộ đo là closed loop: số request đang bay luôn bằng số client. Sau đầu gối, X gần như không đổi nên tăng conc chỉ làm R tăng: mean từ 3,78 ms (conc=8) lên 7,48 (16), 14,87 (32), 30,64 ms (64), tức tăng gấp đôi mỗi lần conc gấp đôi. Đó là thời gian xếp hàng chờ CPU, không phải thêm công việc hữu ích.

Số replica cho 2 000 TPS: lấy năng lực ở mức conc lớn nhất mà p99 vẫn ≤ 25 ms. Mức đó là conc=16: 2 139,4 QPS, p99 17,81 ms; conc=32 đã vượt với p99 33,70 ms (`results/ramp.csv`). ⌈2 000 / 2 139,4⌉ = 1 replica, nhưng chạy 1 replica ở 93% năng lực là ngồi ngay trên đầu gối và không chịu được sự cố. Tôi chọn **N+1 = 2 replica**: bình thường mỗi replica ~1 000 QPS, tương ứng vùng conc=2 (997,3 QPS, p99 4,28 ms). Khi mất 1 replica, replica còn lại gánh 2 000 QPS ở vùng conc=16 (p99 17,81 ms), vẫn trong SLO. Nếu bảo trì trùng giờ cao điểm thì cần replica thứ 3. Lưu ý: đây là dữ liệu 95K vector nằm gọn trong RAM; dữ liệu thật lớn hơn sẽ làm năng lực mỗi replica thấp hơn.

## Phần B: index và đánh đổi

**B1.** Nguồn: `results/sweep.csv` (c=8, không có tải ghi), `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS (c=8) | p99 c=8 (ms) |
|---|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | `""` (m=16, ef_construction=64) | 56,4 | 371,1 (index) | 882,5 | `ef_search=20` | 0,9055 | 2 821,2 | 6,67 |
| pg-vchordrq | `""` (lists=300) | 10,1 | 394,4 (index) | 877,2 | `probes=10` | 0,9104 | 2 022,6 | 9,39 |
| qd-int8 | `""` (m=16, ef_construct=64) | 8,1 | 755,0 (disk) | 894,7 | `ef=32` | 0,9022 | 2 747,5 | 5,67 |

VectorChord so với HNSW: build 10,1 s so với 56,4 s, nhanh hơn 56,4 / 10,1 ≈ 5,6 lần. Cơ chế: VectorChord (IVF + lượng tử hoá RaBitQ) chỉ cần chạy k-means ra 300 cụm rồi gán mỗi vector vào một cụm. HNSW phải chèn từng vector bằng một lượt tìm kiếm tham lam với danh sách `ef_construction=64` rồi nối cạnh, nên tốn hơn nhiều. Cái giá nằm ở truy vấn: tại recall ≥ 0,90, QPS là 2 022,6 so với 2 821,2 (−28%). Ở recall ~0,95, `probes=20` cho 0,9578 / 1 411,0 QPS, còn HNSW `ef_search=40` cho 0,9531 / 1 995,2 QPS (−29%). IVF phải quét toàn bộ vector trong `probes` cụm (chi phí ∝ probes × kích thước cụm), còn HNSW chỉ duyệt khoảng `ef` nút theo đồ thị. Muốn recall cao, IVF phải mở nhiều cụm hơn. Index VectorChord cũng không nhỏ hơn (394,4 so với 371,1 MB).

`halfvec`: **không đo** (`pg-halfvec` không có trong `results/sweep.csv`). Lập luận cơ chế: float16 dùng 2 byte/chiều thay vì 4, nên phần vector trong bảng và index giảm khoảng một nửa. QPS có thể tăng vì mỗi trang 8 KB chứa gấp đôi số vector: ít trang phải đọc, cache CPU/shared_buffers chứa được nhiều hơn, và băng thông bộ nhớ (thường là nút thắt khi tính khoảng cách) giảm một nửa. Recall có thể giảm nhẹ do sai số làm tròn.

**B2.** Ba lần chạy lại `qd-int8 ef=64` (`results/sweep.csv`, 4 dòng `qd-int8 ef=64`, lúc 16:18:42 / 16:19:34 / 16:19:50 / 16:20:05): QPS 2 373,0 / 2 196,5 / 2 233,0 / 2 185,1; recall cố định 0,9484. Dao động QPS tính cả lượt gốc: (2 373,0 − 2 185,1) / 2 185,1 ≈ 8,6%; chỉ 3 lượt lặp: (2 233,0 − 2 185,1) / 2 185,1 ≈ 2,2%. p99 c=8 khá ổn (6,64–6,98 ms), nhưng p99 1 client dao động mạnh (2,96–4,50 ms, chênh 52%). Recall không đổi vì index không build lại và tập truy vấn tất định. Thứ duy nhất thay đổi giữa các lần là lịch CPU/cache của máy.

**Khác biệt tối thiểu đáng tin: QPS chênh > 10%** (phủ được mức 8,6% đo thấy); không dùng p99 1 client để so cấu hình. Áp vào `pareto.png`:
- Vùng recall ~0,90: HNSW `ef_search=20` (2 821,2) so với qd-int8 `ef=32` (2 747,5) chỉ chênh 2,6%, **chưa phân biệt được**.
- Vùng ~0,95: qd-int8 `ef=64` (2 185,1–2 373,0) so với HNSW `ef_search=40` (1 995,2) chênh +9,5% đến +18,9%, **ở ngưỡng, chưa chắc chắn**.
- Vùng 0,97–0,98: qd `ef=128` (0,9742 / 1 914,5) so với HNSW `ef_search=80` (0,9768 / 1 384,5) chênh +38%, **khác biệt thật**. VectorChord thấp hơn hai engine kia hơn 25% ở mọi mức recall, cũng là khác biệt thật.

**B3.** Nguồn `results/fraud.csv`. Với HNSW có 3 lần build: ghi khoảng min–max.

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | — | 1,0 | 1,0 | 0,8915 | 0,9796 | 13,825 |
| HNSW m=16, efc=64 | ef_search=5 | 0,4820–0,4850 | 0,5004–0,5006 | 0,8822–0,8882 | 0,9677–0,9689 | 1,52–1,86 |
| HNSW m=16, efc=64 | ef_search=10 | 0,9528–0,9599 | 1,0 | 0,8785–0,8869 | 0,9787–0,9792 | 1,53–1,83 |
| HNSW m=16, efc=64 | ef_search=40 | 0,9611–0,9705 | 1,0 | 0,8791–0,8893 | 0,9792–0,9794 | 1,74–2,18 |
| HNSW m=16, efc=64 | ef_search=100 | 0,9659–0,9767 | 1,0 | 0,8807–0,8906 | 0,9792–0,9796 | 1,86–2,31 |
| HNSW m=4, efc=16 | ef_search=5 | 0,4418–0,4573 | 0,5003–0,5006 | 0,8573–0,8712 | 0,9600–0,9637 | 1,14–1,24 |
| HNSW m=4, efc=16 | ef_search=10 | 0,8336–0,8545 | 1,0 | 0,8736–0,8778 | 0,9750–0,9773 | 1,32–1,40 |
| HNSW m=4, efc=16 | ef_search=40 | 0,8612–0,8792 | 1,0 | 0,8840–0,8871 | 0,9772–0,9785 | 1,37–1,58 |
| IVFFlat lists=265 | probes=1 | 0,8807 | 0,9995 | 0,8904 | 0,9772 | 1,23 |
| IVFFlat lists=265 | probes=2 | 0,9789 | 1,0 | 0,8917 | 0,9790 | 1,49 |
| IVFFlat lists=265 | probes=8 | 0,9999 | 1,0 | 0,8915 | 0,9796 | 2,61 |

- **B3a.** `fill` < 1 ở `ef_search=5` của cả hai cấu hình HNSW (fill ~0,50) và ở IVFFlat `probes=1` (0,9995). Với HNSW, `ef_search` là kích thước danh sách ứng viên. Khi `ef_search=5` < k=10, index chỉ trả tối đa 5 dòng, nên fill ≈ 5/10. Với IVFFlat, k-means chia không đều: vài cụm (thường là cụm ngoại lai) có ít hơn 10 điểm, và chỉ mở 1 cụm thì không đủ 10 dòng. **Không có exception nào**: SQL `ORDER BY … LIMIT 10` hợp lệ khi trả ít dòng hơn, nên ứng dụng không biết. Metric production cần có: `rows_returned / k` cho mỗi truy vấn, xuất histogram theo thời gian, cảnh báo khi phân vị thấp < 1. Thêm kiểm tra cấu hình lúc deploy: `ef_search ≥ k`.
- **B3b.** So với exact (recall 1,0 / catch 0,8915): (i) m=16 với `ef_search` nhỏ nhất có fill = 1 (`ef_search=10`) làm recall giảm 4,0–4,7 điểm % nhưng catch chỉ giảm 0,5–1,3 điểm. (ii) m=4 `ef_search=10` làm recall giảm 14,6–16,6 điểm nhưng catch chỉ giảm 1,4–1,8 điểm. Để so, cùng một cấu hình m=16 `ef_search=40` qua 3 lần build đã dao động catch 0,8791–0,8893, tức 1,0 điểm. Vậy (i) nằm trong nhiễu build; (ii) chỉ hơn nhiễu một chút; riêng m=4 `ef_search=5` (giảm 2,0–3,4 điểm) mới rõ ràng xấu đi. **Cơ chế:** điểm = trung bình nhãn trọng số 1/(d+0,001), nên các hàng xóm rất gần có trọng số áp đảo và quyết định điểm. Hàng xóm mà ANN bỏ sót thường là những hàng xóm xa trong top-10, mang trọng số nhỏ, nên thiếu chúng gần như không đổi điểm. Recall thì đếm đều cả 10 vị trí. Ngoài ra catch@1% chỉ phụ thuộc **thứ hạng** điểm giữa các giao dịch, nên sai số nhỏ không đổi thứ hạng cũng không đổi catch. Đó là lý do IVFFlat `probes=1` có recall 0,8807 mà catch 0,8904 ≈ exact: hàng xóm gần nhất thường cùng cụm với truy vấn, phần bị mất nằm ở cụm kề và là phần xa. **Kết luận cho hội đồng: đặt SLO trên cả hai.** Recall và fill đo được liên tục, online (so với exact trên một mẫu truy vấn shadow) mà không cần nhãn, nên là chỉ báo sớm. catch@FPR là mục tiêu nghiệp vụ nhưng cần nhãn gian lận, vốn đến muộn (chargeback, khiếu nại), nên chỉ kiểm định kỳ.
- **B3c.** p99 exact 13,825 ms so với ANN m=16 1,52–2,31 ms (`results/fraud.csv`): ở 70K dòng ANN đổi được đuôi nhỏ hơn 6–9 lần và CPU ít hơn tương ứng cho mỗi truy vấn, tức nhiều QPS hơn trên cùng 4 lõi, trong khi catch gần như không đổi (B3b). Ở 100 triệu giao dịch: 100 000 000 / 70 119 ≈ 1 426 lần số dòng. Theo giả định tuyến tính ở A2, p99 exact ≈ 13,825 × 1 426 ≈ 19,7 s/truy vấn, **không khả thi** ở cả latency lẫn thông lượng. ANN với chi phí tăng gần log theo số dòng là bắt buộc.
- **B3d.** Theo `data/paysim/paysim-stats.json` (nằm ngoài `results/`), tỉ lệ gian lận tuần 0→4 là 0,00225 / 0,00149 / 0,00335 / 0,01881 / 0,02815. Trung bình tuần 0–2 là 0,00236, nên tuần 3 cao gấp ~8,0 lần và tuần 4 gấp ~11,9 lần. Memory chỉ gồm các bước ≤ 327 (giai đoạn đầu, gian lận hiếm), còn truy vấn là các giao dịch sau đó. Một kiểu gian lận mới sẽ có hàng xóm gần nhất là giao dịch hợp lệ cũ hoặc gian lận kiểu cũ, nên điểm thấp và bị bỏ lọt. Luật độ tươi 2 s ở Phần D xử lý được trôi do **dữ liệu chậm vào index**: giao dịch đã có nhãn được tra thấy gần như ngay. Nó không xử lý được (1) **nhãn đến muộn**: giao dịch mới vào index ngay nhưng mang nhãn "chưa gian lận" cho đến khi có chargeback; (2) **trôi khái niệm**: một kiểu gian lận chưa từng xuất hiện thì không có hàng xóm gian lận nào để tìm. Hai loại này cần cập nhật nhãn ngược vào payload và theo dõi catch theo thời gian.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`; 180K giao dịch, 300 truy vấn, k=10, `ef_search=40`). `fill`/`recall` giống hệt nhau ở cả 3 lần chạy; p99 ghi khoảng min–max qua 3 lần (300 truy vấn × 1 client × 3 lần, lúc 16:28–16:29 và 21:35–21:36).

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,386 | 0,3637 | 1,81–36,21 | 0 | HNSW index scan |
| 1 | iterative-strict | 1,0 | 0,8860 | 3,71–4,32 | 0 | HNSW index scan |
| 1 | iterative-relaxed | 1,0 | 0,8927 | 2,70–3,33 | 0 | HNSW index scan |
| 1 | exact-btree | 1,0 | 1,0 | 15,67–17,87 | 0 | btree bitmap + sort |
| 1 | rls | 0,386 | 0,3637 | 5,45–6,93 | 0 | HNSW index scan |
| 1 | rls-iterative | 1,0 | 0,8860 | 7,86–24,62 | 0 | HNSW index scan |
| 1 | qdrant | 1,0 | 0,9963 | 3,63–9,51 | 0 | filtered HNSW (17 605 điểm khớp) |
| 18 (1,04%) | post-filter | 0,044 | 0,0423 | 1,93–2,64 | 0 | HNSW index scan |
| 18 | iterative-strict | 0,995 | 0,8797 | 45,92–50,88 | 0 | HNSW index scan |
| 18 | iterative-relaxed | 1,0 | 0,9270 | 8,13–8,39 | 0 | HNSW index scan |
| 18 | exact-btree | 1,0 | 1,0 | 4,05–4,51 | 0 | btree bitmap + sort |
| 18 | rls | 0,044 | 0,0423 | 5,10–6,47 | 0 | HNSW index scan |
| 18 | rls-iterative | 0,995 | 0,8797 | 47,94–52,70 | 0 | HNSW index scan |
| 18 | qdrant | 1,0 | 1,0 | 3,71–4,89 | 0 | payload-index scan, exact (1 864 điểm) |
| 95 (0,20%) | 6 chế độ Postgres | 1,0 | 1,0 | 1,89–6,66 | 0 | btree bitmap + sort |
| 95 | qdrant | 1,0 | 1,0 | 2,89–4,24 | 0 | payload-index scan, exact (358 điểm) |

Hai giá trị p99 đột biến ở lần 2 (post-filter chi nhánh 1: 36,21 ms; rls-iterative: 24,62 ms) không đi kèm p50 tăng tương ứng (p50 1,81 và 5,61 ms). Với 300 truy vấn, p99 chỉ là khoảng truy vấn chậm thứ 3. Một lần nghẽn ngắn của máy làm chậm vài truy vấn là đủ đẩy p99 lên hàng chục ms. Đây là bằng chứng trực tiếp cho việc p99 1 client với ít mẫu dao động mạnh, nên chỉ kết luận khi khoảng của hai chế độ tách hẳn nhau.

- **C1.** Fill kỳ vọng ≈ `ef_search` × tỉ lệ chi nhánh / k. Chi nhánh 9,78%: 40 × 0,0978 / 10 ≈ 0,391, đo được 0,386. Chi nhánh 1,04%: 40 × 0,0104 / 10 ≈ 0,042, đo được 0,044 (`results/branch.csv`, post-filter). Cơ chế: HNSW lấy 40 ứng viên gần nhất **toàn ngân hàng** rồi mới lọc `branch_id`, nên chỉ phần thuộc chi nhánh còn lại. Giao dịch viên ở chi nhánh 1% thấy trung bình 0,44 dòng trên 10. Cột `foreign_rows` = 0 ở **mọi** dòng, kể cả dòng fill 0,044, vì lọc sau thì không rò nhưng trả gần như rỗng. Kiểm thử chỉ đếm "dòng lạ" sẽ báo đạt cho một hệ gần như vô dụng, và cũng báo đạt cho một hệ fail-closed trả 0 dòng. Cần thêm hai kiểm thử: (1) **fill** ≥ 0,99 cho mỗi chi nhánh, nhất là chi nhánh nhỏ; (2) **recall** so với exact-btree trên mẫu truy vấn mỗi chi nhánh ≥ ngưỡng (ví dụ 0,90).
- **C2.** Ở chi nhánh 0,2% (95), mọi chế độ Postgres đều có `plan` = btree bitmap + sort và recall 1,0. Planner ước lượng bộ lọc rất chọn lọc (358 dòng), thấy rẻ hơn khi dùng btree `branch_id` lấy hết dòng của chi nhánh rồi tính khoảng cách và sắp xếp chính xác, nên đó là exact search và các tham số HNSW không còn tác dụng. Exact-btree ở chi nhánh 9,78% có p99 15,67–17,87 ms, so với 4,05–4,51 ms ở chi nhánh 1% (cùng lần chạy: 3,87× / 3,96× / 3,87×, ổn định). Chi phí tăng theo kích thước chi nhánh vì phải đọc và tính khoảng cách cho **mọi** dòng của chi nhánh (17 605 so với 1 864 điểm, theo cột plan của qdrant) rồi sắp xếp, tức O(n). Tỉ lệ thấp hơn 9,4 lần do có chi phí cố định. **Luật đề xuất:** chi nhánh dưới ~2 000 dòng dùng exact (btree + sort; p99 ≤ 4,51 ms, recall 1,0); trên ngưỡng đó dùng HNSW `iterative-relaxed` + sắp xếp lại (chi nhánh 1: p99 2,70–3,33 ms so với exact 15,67–17,87 ms). Ngưỡng nên kiểm lại theo dữ liệu thật và có thể để planner quyết định nhờ thống kê đúng.
- **C3.** Chi nhánh 1%: `iterative-strict` cho recall 0,8797, fill 0,995, p99 45,92–50,88 ms; `iterative-relaxed` cho recall 0,9270, fill 1,0, p99 8,13–8,39 ms. Hai khoảng không chồng nhau, tỉ lệ ≥ 45,92 / 8,39 ≈ 5,5 lần, lớn hơn hẳn ngưỡng ~2× nên là khác biệt thật. Strict phải trả kết quả đúng thứ tự khoảng cách, nên tiếp tục quét đồ thị cho đến khi đủ k dòng khớp hoặc chạm giới hạn `hnsw.max_scan_tuples`. Với chi nhánh 1%, phải quét rất nhiều tuple, nên một số truy vấn dừng ở giới hạn trước khi đủ 10 dòng (fill 0,995), và đuôi rất dài. Relaxed cho phép kết quả lệch thứ tự nên dừng sớm hơn, nhưng **truy vấn ngoài bắt buộc phải sắp xếp lại** theo khoảng cách rồi mới `LIMIT k`. Nếu quên, kết quả trả về đúng chi nhánh nhưng sai thứ tự: hàng xóm gần nhất có thể không đứng đầu, và nếu `LIMIT` áp trước khi sắp xếp thì có thể cắt mất hàng xóm gần hơn, làm hỏng điểm có trọng số 1/d ở B3b.
- **C4.** Kết quả `leak` (`results/leak-20261207-162921.json`, 8 phép thử, đều `pass: true`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | Đường an toàn |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: policy so với NULL thì không khớp |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | Rò: ngữ cảnh session còn bám connection |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | View chạy quyền owner nên bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | Đã sửa |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | Rò top-k toàn ngân hàng |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | Hết rò, nhưng fill 0,2 |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | Đúng thiết kế ETL, phải audit |

  `SECURITY INVOKER` trả 2 dòng chứ không phải 10. RLS đã chặn rò, nhưng hàm vẫn lấy top-k toàn ngân hàng rồi để RLS lọc, nên gặp đúng lỗi fill thấp của C1. Cần đưa điều kiện `branch_id` vào chính truy vấn trong hàm và bật iterative scan.

  Cách sửa và kiểm thử CI cho bốn đường lách (docs/GUIDE.md mục 2.4). SQL dưới đây chưa chạy thử trên container:
  1. **Pool / `SET` cấp session.** Sửa: chỉ dùng `SET LOCAL` (hoặc `set_config('app.branch_id', $1, true)`) bên trong transaction của request, lấy giá trị từ claim đã xác thực; pool chạy `DISCARD ALL` khi trả connection. Kiểm thử: dùng pool 1 connection, request A đặt branch bằng `SET` session, request B cùng connection không đặt branch; kỳ vọng B thấy 0 dòng. Thêm lint chặn chuỗi `SET app.` không có `LOCAL` trong mã nguồn.
  2. **View thường.** Sửa: tạo mọi view trên bảng có RLS với `WITH (security_invoker = true)`, owner không phải superuser. Kiểm thử: truy vấn catalog phải trả 0 dòng:
     ```sql
     SELECT DISTINCT v.oid::regclass
     FROM pg_depend d JOIN pg_rewrite r ON r.oid = d.objid
     JOIN pg_class v ON v.oid = r.ev_class
     WHERE d.refobjid = 'tx_branch'::regclass AND v.relkind = 'v'
       AND NOT EXISTS (SELECT 1 FROM unnest(coalesce(v.reloptions, '{}')) o
                       WHERE lower(o) ~ '^security_invoker=(true|on|1)$');
     ```
  3. **`SECURITY DEFINER`.** Sửa: đổi sang `SECURITY INVOKER`. Nếu buộc phải definer, owner phải là role không `BYPASSRLS`, không sở hữu bảng, có `SET search_path` cố định; đồng thời `ALTER TABLE tx_branch FORCE ROW LEVEL SECURITY` để cả owner cũng chịu RLS. Kiểm thử: `SELECT oid::regprocedure FROM pg_proc WHERE prosecdef AND pronamespace = 'public'::regnamespace AND oid::regprocedure::text <> ALL(:allowlist);` phải trả 0 dòng.
  4. **`BYPASSRLS`.** Sửa: chỉ role ETL có quyền này, không dùng chung với ứng dụng, có người chịu trách nhiệm, bật log/audit mọi phiên của role. Kiểm thử: `SELECT rolname FROM pg_roles WHERE (rolbypassrls OR rolsuper) AND rolname <> ALL(ARRAY['postgres','etl_job']);` phải trả 0 dòng.
- **C5.** Qdrant chọn đường theo số điểm khớp. Chi nhánh 1 có 17 605 điểm, lớn hơn `full_scan_threshold` ~2 560 (`QD_FULL_SCAN_KB = 100` ≈ 2 500 vector 10 chiều, `vlab/txstore.py:251-253`), nên dùng filtered HNSW với recall 0,9963. Chi nhánh 18 (1 864 điểm) và 95 (358 điểm) dưới ngưỡng nên quét exact qua payload index, recall 1,0. Điều này giống luật ở C2 (exact dưới ~2 000 dòng, index ở trên) và ngưỡng gần như trùng. Khác biệt: Qdrant áp filter **trong lúc** duyệt đồ thị, nên recall ở chi nhánh 1 là 0,9963 so với 0,8927 của pgvector relaxed. Qdrant không có RLS, nên tôi chọn cơ chế: **một service truy xuất duy nhất** giữ API key Qdrant. Service này lấy `branch_id` từ claim JWT đã xác thực và luôn chèn filter `must: branch_id`; nó từ chối request thiếu claim. Qdrant chỉ mở trong mạng nội bộ, network policy chặn mọi dịch vụ khác. Cái giá: service là điểm lỗi đơn (cần ≥ 2 replica, thêm một bước mạng vào ngân sách 100 ms); mọi tính năng mới phải đi qua nó; cần kiểm thử CI (request thiếu claim phải nhận 403; wrapper client từ chối search không có filter `branch_id`; kiểm thử mạng xác nhận pod ứng dụng không gọi thẳng được cổng Qdrant). Phương án collection riêng cho mỗi chi nhánh cách ly mạnh hơn, nhưng phải vận hành hàng trăm collection và khó tra cứu liên chi nhánh cho luồng chống gian lận.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-2A202604106-qd-int8-20261207-212443.json`: engine `qd-int8`, `--opt ""`, `--set ef=128`, conc=16. QPS (score) 1 818,6; p50/p95/p99 8,29 / 14,11 / 17,80 ms; mean 8,79 ms; L=X*R 15,99; recall sau churn 0,9739; ghost hits 0; errors 0; inserted 2 995/3 000; customers erased 239/240 (656 dòng); srvCPU 3,64; `slo_met` True (recall, p99, no_errors, no_ghosts, fresh, writes_kept_up đều True). Lượt race dùng 1/3 lượt (`results/race-attempts.csv`).

`insert_lag_p99_s`: 0,102 · `erasure_lag_p99_s`: 0,085 · `write_ratio`: 0,996

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Vì sao `qd-int8`.** Ở vùng recall 0,97–0,98 (vùng tôi nhắm để có biên recall sau churn), `qd-int8 ef=128` cho 0,9742 / 1 914,5 QPS / p99 c=8 7,86 ms. `pg-hnsw ef_search=80` cho 0,9768 / 1 384,5 / 12,26 ms, còn `pg-vchordrq probes=40` cho 0,9837 / 996,0 / 19,86 ms (`results/sweep.csv`). Qdrant hơn HNSW +38% QPS, lớn hơn nhiều ngưỡng 10% ở B2, và p99 thấp hơn 36%. `srvCPU` của Qdrant chỉ 2,56 so với 3,87 của Postgres ở cùng điểm: Qdrant chưa bão hoà 4 lõi khi chỉ đọc, nên còn dư CPU cho tải ghi (insert/xoá) của cuộc đua. Ở vùng 0,90 hai engine chưa phân biệt được (B2), nên lợi thế chỉ có ở recall cao.
2. **Vì sao `ef=128` chứ không `ef=64`.** Trong WSL, `ef=64` có p99 15,51 / 18,81 / 16,99 ms, còn `ef=128` có 17,98 / 17,80 / 18,57 ms (`results/churn-qd-int8-*-141756`, `-214003`, `-214121`, `-141913`, `-213847`, leaderboard). Hai khoảng chồng nhau, nên biên p99 không phân biệt được hai cấu hình. Recall: `ef=64` 0,9513–0,9529 so với `ef=128` 0,9733–0,9760, cả hai đều xa ngưỡng 0,90. Lúc chọn, tôi dựa vào lượt `ef=64` đầu tiên trong WSL trượt độ tươi (insert lag p99 6,987 s). Hai lượt `ef=64` sau đó chỉ ~0,10 s (0,106 và 0,101 s), nên độ tươi **không** phải lý do đúng để loại `ef=64`. Lý do còn lại là biên recall rộng hơn (~2,2 điểm) với p99 tương đương, đổi lại khoảng 10% QPS. Nhìn lại, `ef=64` nhiều khả năng cho điểm QPS cao hơn mà vẫn đạt SLO; tôi giữ `ef=128` vì ưu tiên biên an toàn cho lượt chạy lại.
3. **16 client so với đầu gối.** Ramp A3 (`pg-hnsw`) cho đầu gối ở ~8 client (QPS phẳng từ 2 116,5, `srvCPU` 3,80/4). Ở 16 client, Postgres đã qua đầu gối: p99 17,81 ms, thêm client chỉ thêm hàng đợi. Race là `qd-int8`, engine khác, nên chỉ dùng được kết luận định tính của A3: closed loop, đầu gối là nơi CPU bão hoà, sau đó R tăng còn X không tăng. Trong race, `L=X*R` = 15,99 ≈ 16 (Little đúng), còn `srvCPU` 3,64 trên 4 lõi cho thấy Qdrant cũng gần bão hoà khi vừa đọc vừa ghi. 16 client nằm quanh hoặc ngay sau đầu gối của Qdrant; tăng thêm client sẽ chủ yếu làm tăng p99.
4. **Độ tươi và xoá.** Insert lag p99 0,102 s (max 0,171), erasure lag p99 0,085 s (max 0,160), 0 ghost. Qdrant ghi upsert vào WAL rồi vào segment appendable. Điểm mới tìm được ngay vì segment chưa có index HNSW vẫn được quét brute-force cùng lúc với các segment đã index, còn việc build HNSW do optimizer chạy bất đồng bộ phía sau. Lệnh xoá đánh dấu điểm đã xoá ngay lập tức, nên truy vấn sau đó lọc bỏ điểm này và không còn ghost hit, dù dữ liệu vật lý chỉ bị dọn khi optimizer gộp segment (xem Phần E).
5. **Biên khi giảng viên chạy lại.** Bằng chứng trực tiếp: lượt "build mới rồi chạy ngay" `ef=128` vẫn đạt cả 6 điều kiện với p99 18,57 ms, recall 0,976, insert lag p99 0,101 s (`results/churn-qd-int8-20261207-213847.json`). Cả 3 lượt WSL của `ef=128` có p99 17,80–18,57 ms và recall 0,9733–0,9760, tức biên p99 ~6,4 ms (25 − 18,57). Biên này không đều theo thời gian: timeline của race cho QPS giảm từ 2 360 (t=5 s) xuống 1 276–1 429 (t=50–55 s), p99 lên 21,6 ms ở t=50 s, và 23,1 ms ở t=0 lúc khởi động. Hiệu năng giảm dần vì điểm mới dồn trong segment appendable chưa index (quét brute-force); điểm đã xoá để lại dấu xoá vẫn bị duyệt rồi lọc; và optimizer chạy nền tranh cùng 4 lõi với truy vấn. Nếu lượt chạy lại dài hơn hoặc máy chấm yếu hơn, đuôi có thể vượt 25 ms (ở t=50 s biên chỉ còn 3,4 ms). Hai lượt có insert lag cao (4,177 s lúc 21:09 và 6,987 s lúc 21:17) đều là lượt đầu sau một thay đổi môi trường (bật lại Docker; lần đầu chạy từ WSL). Lượt ngay sau build mới thì không bị, nên nguyên nhân gợi ý là môi trường còn "lạnh", không phải index mới. Đây chỉ là bằng chứng gợi ý vì mỗi tình huống có 1–2 mẫu.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn: kết hợp.** Postgres + pgvector là nguồn dữ liệu gốc, giữ RLS cho mọi tra cứu theo chi nhánh (giao dịch viên, analyst). Qdrant chỉ phục vụ luồng phê duyệt thẻ: tra cứu toàn ngân hàng, không cần lọc chi nhánh. Qdrant chỉ chứa vector + id giả danh + nhãn, đồng bộ từ Postgres và chỉ được gọi qua một service duy nhất (C5). Cách này giải quyết mâu thuẫn "đua bằng Qdrant, RLS ở Postgres": phần cần cô lập chi nhánh ở lại nơi có RLS.

1. **Số đo.** Dưới tải đua (đọc + ghi): p99 17,80 ms, QPS 1 818,6 (`results/leaderboard.csv`). Không ghi, c=8, rẻ nhất đạt recall ≥ 0,90: qd-int8 `ef=32` 2 747,5 QPS, pg-hnsw `ef_search=20` 2 821,2 QPS (`results/sweep.csv`). catch@1%: exact 0,8915; ở các cấu hình có recall PaySim ≥ 0,95 là 0,8785–0,8917 (`results/fraud.csv`). Số này **đo trên pgvector HNSW/IVFFlat**, không phải `qd-int8`; nó là bằng chứng rằng recall ≥ 0,95 giữ catch trong ~1 điểm so với exact, không phải số của cấu hình chọn. Fill ở chi nhánh 1%: post-filter/rls 0,044; iterative 0,995–1,0; qdrant 1,0 (`results/branch.csv`, branch=18).
2. **Cô lập chi nhánh.** Postgres: RLS + `SET LOCAL` trong transaction (fail-closed, 0 dòng khi quên). Bốn đường rò đã kiểm (pool session, view owner, `SECURITY DEFINER`, `BYPASSRLS`) đều có cách sửa và kiểm thử CI (C4). Rủi ro còn lại: fill thấp không làm rò nhưng làm tra cứu vô dụng, nên cần SLO fill/recall theo chi nhánh. Qdrant không có RLS, nên phụ thuộc vào service duy nhất và network policy.
3. **Dữ liệu nhạy cảm và quyền xoá.** Dữ liệu giao dịch/tài khoản thuộc dữ liệu cá nhân nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k; khoản 2). Quyền xoá theo Luật 91/2025, Điều 4 khoản 1 điểm d và Điều 14 khoản 1, 2, 3, 5; thời hạn phản hồi 02 ngày làm việc, thực hiện 20 ngày (NĐ 356/2025, Điều 5 khoản 4). Cơ chế: lineage `customer_id` → id giao dịch → id điểm Qdrant; một lệnh xoá gửi tới cả hai kho. `erasure_lag_p99_s` 0,085 s, 0 ghost, so với 20 ngày: nút thắt là **quy trình** (xác minh danh tính, xét ngoại lệ, bản sao lưu), không phải kỹ thuật. Sau `DELETE`, dữ liệu vẫn còn trên đĩa cho đến khi VACUUM (Postgres) hoặc optimizer gộp segment (Qdrant), và còn trong backup đến hết vòng lưu giữ. Vì vậy cần lịch VACUUM/optimize sau lô xoá và hạn lưu backup, mới đạt yêu cầu chặn khôi phục. Khi được giữ hồ sơ theo ngoại lệ (Luật 91/2025, Điều 19 khoản 1 điểm b), vector bị **gỡ khỏi index tra cứu** và chỉ giữ bản ghi gốc trong kho cách ly có kiểm soát truy cập. Embedding vẫn có thể "giúp xác định" khách khi ghép với id (Luật 91/2025, Điều 2 khoản 1), nên coi là dữ liệu cá nhân và mã hoá theo Điều 12 khoản 1. Sự cố phải xử lý theo NĐ 356/2025, Điều 8 và Luật 91/2025, Điều 23 khoản 1; dùng AI theo Luật 91/2025, Điều 30 và NĐ 356/2025, Điều 9.
4. **Vận hành theo TT 09/2020.** Tôi đề xuất xếp hệ thống ở cấp độ cao (lập luận cấp độ 4 vì phục vụ phê duyệt giao dịch trực tuyến và xử lý dữ liệu khách hàng; cần xác nhận theo Điều 5). Mã hoá khi lưu và truyền (Điều 8 khoản 3–4). Thêm Qdrant nghĩa là thêm một hệ thống phải có: sao lưu và **thử khôi phục định kỳ** (Điều 20, 22), log tập trung (Điều 26), tài khoản dịch vụ có người chịu trách nhiệm và rà soát định kỳ, gồm cả `BYPASSRLS`/`SECURITY DEFINER` ở C4 (Điều 28, 30), quản lý thay đổi và phương án khôi phục (Điều 37, 41, 42), phương án dự phòng 4 giờ (Điều 49–52), và kiểm tra an toàn trước khi lên production. *Hiệu lực TT 09/2020 và các văn bản sửa đổi cần đối chiếu lại.*
5. **Rollback.** Chạy hai index song song sau cờ chuyển đổi: pgvector HNSW luôn ấm làm đường dự phòng, chuyển cờ trong vài giây. Không build lại khi rollback: build ở 95K vector đã mất 56,4 s (pg-hnsw), 10,1 s (vchordrq), 8,1 s (qd-int8) theo `results/sweep.csv`, và 15,1 s + 6,9 s load cho lần build qd-int8 sau (`results/state.json`). Thời gian build còn dao động gần gấp đôi, và ở quy mô thật sẽ lên hàng giờ. Điều kiện lên production: chạy shadow Qdrant song song, đo catch@1% trên dữ liệu có nhãn. Rollback khi catch thấp hơn tham chiếu quá 1,0 điểm (bằng dao động giữa 3 lần build HNSW m=16 `ef_search=40`: 0,8791–0,8893), hoặc khi recall online < 0,95, fill < 0,99, p99 > 25 ms.
6. **Giới hạn của bằng chứng.** PaySim là dữ liệu mô phỏng; Cohere chỉ là proxy (văn bản, khác phân phối giao dịch); bộ đo closed loop đánh giá thấp đuôi (coordinated omission); 100K vector nằm gọn trong RAM; p99 Phần C chỉ từ 300 truy vấn × 1 client (3 lần, vẫn có đột biến); client Windows (A–C) khác client WSL2 (D); chỉ một lượt race (cộng 2 lượt churn `ef=128` cùng điều kiện); catch@1% chưa đo trên `qd-int8`.

## Ghi chú dùng AI

- **Claude Code (buổi lab):** đọc repo và giải thích yêu cầu từng phần; gỡ lỗi môi trường (phát hiện `localhost` → IPv6 làm treo kết nối, đề xuất `PGHOSTADDR`; thử `netsh` ưu tiên IPv4 và loại trừ `.venv` khỏi Defender, tôi chạy bằng quyền Admin và sau đó đã hoàn tác cả hai; phát hiện client Qdrant khởi động chậm trên Windows và hướng dẫn chuyển sang WSL2). Chạy các lệnh `lab.py` theo yêu cầu của tôi: `ramp`, `sweep`, `build`, `fraud`, `branch` (3 lần), `leak`, `churn` (13 lượt dượt), `plot`, `race` (1 lượt, cấu hình `qd-int8 ef=128` do tôi chọn), `labkit`; điền `race-config.json`. Đề xuất và chạy hai thí nghiệm bổ sung (build mới rồi churn ngay; `ef=64` khi đã ấm). Soạn file hướng dẫn tổng hợp số liệu và câu hỏi gợi mở.
- **Claude (claude.ai):** từ file hướng dẫn đó, soạn bản nháp toàn bộ nội dung REPORT này (A1–E): bảng, phép tính, giải thích cơ chế, câu SQL kiểm thử C4 (chưa chạy trên container), và memo Phần E. Các điều khoản pháp lý lấy từ danh sách trong `docs/LEGAL_NOTES.md`, chưa đối chiếu với văn bản chính thức.
- **Phần tôi tự kiểm:** **[Tùng điền sau khi kiểm: những số nào đã đối chiếu với `results/` và bằng cách nào; những đoạn nào đã tự viết lại hoặc sửa; đã chạy SQL C4 chưa; đã đối chiếu điều khoản pháp lý chưa]**