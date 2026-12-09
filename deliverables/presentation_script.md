# Kịch bản thuyết trình · Chủ đề 14: Disease Outbreak (16 Slides)

Tài liệu nói trực tiếp cho buổi bảo vệ nhóm (3 thành viên), đồng bộ 100% với bộ slide [slides.pdf](slides.pdf) · [slides_en.pdf](slides_en.pdf), báo cáo giải thích [report.pdf](report.pdf) và notebook `code/full_analysis.ipynb`.

## Phân công theo 3 phần (Slide nào đến Slide nào)

| Thành viên | Phần đảm nhiệm | Phạm vi slide | Số lượng | Nội dung cốt lõi & Trang báo cáo | Thời lượng |
|---|---|---|---|---|---|
| **Người 1** | Phần 1 · Dữ liệu, Nền tảng & Câu 1–4 | **Slide 1 → Slide 7** | 7 slides | Mở bài, Bernoulli/MLE, Schema `0` thiếu & EDA, Câu 1 (Wald OR), Câu 2 (LOWESS), Câu 3 (SES), Câu 4 (Biểu đồ M4 & VIF) · *Báo cáo tr. 1–6* | ~4 phút 30 giây |
| **Người 2** | Phần 2 · Chốt M1, Điều chuẩn & Câu 5–6 | **Slide 8 → Slide 11** | 4 slides | Chốt M1 (AIC/BIC/CV), Bước 7–8 (Khắc phục & Ridge L2 / LASSO L1), Câu 5 (Hosmer–Lemeshow), Câu 6 (7 ca Pearson, 5 ca Cook, Leverage & LOO) · *Báo cáo tr. 7–10* | ~3 phút 40 giây |
| **Người 3** | Phần 3 · Kiểm định ngoài mẫu, Câu 7–9 & Chốt | **Slide 12 → Slide 16** | 5 slides | Câu 7 (ROC/Youden vs `0,50`), Câu 8 (Bảng 5 quy tắc sai số), Câu 9 (Cận logit trung gian & KTC 95%), Bảng 9 câu hỏi, Kết luận 11 bước & Q&A · *Báo cáo tr. 11–15* | ~3 phút 40 giây |

**Nguyên tắc trình bày (~11 phút 50 giây):**
- Tốc độ nói vừa phải (~130–145 từ/phút); dừng 1 nhịp ngắn ở câu chuyển người cuối Slide 7 và cuối Slide 11.
- Mọi số thập phân đọc theo dấu phẩy tiếng Việt; mục **[Chỉ trên slide]** cho biết đúng vùng bảng hoặc đồ thị cần chỉ tay khi nói.

---

## Phần 1 · Người 1 (Từ Slide 1 đến Slide 7)

### Slide 1 — Trang bìa & Vì sao dùng hồi quy logistic? *(~35 giây · Báo cáo tr. 1, 3)*
- **[Chỉ trên slide]:** Tên đề tài `Disease Outbreak`, rồi chỉ sang thẻ trắng bên phải chỗ hai công thức `ln[p/(1 − p)] = xᵀβ` và `p = 1/(1 + exp(−η))`.
- **[Lời thuyết trình]:**
  > Chào thầy cô và các bạn, hôm nay nhóm chúng em trình bày đồ án Phân tích Hồi quy Chủ đề 14: *Disease Outbreak* — phân tích các yếu tố liên quan đến tình trạng mắc bệnh trên bộ dữ liệu 196 quan sát của Kutner và cộng sự (2004).
  > Vì biến kết quả *Y* chỉ nhận giá trị nhị phân 0 hoặc 1 tuân theo phân phối Bernoulli, việc dùng hồi quy tuyến tính OLS thông thường có thể cho xác suất vượt ra ngoài đoạn [0, 1]. Do đó, nhóm sử dụng hồi quy logistic với hàm liên kết *logit* để đưa vế trái ra toàn trục thực, ước lượng tham số bằng cực đại hợp lý MLE rồi ánh xạ qua hàm logistic về đúng khoảng xác suất (0, 1).

### Slide 2 — Dữ liệu gốc & Nguyên tắc tách tập *(~40 giây · Báo cáo tr. 2)*
- **[Chỉ trên slide]:** Bảng 6 trường bên trái, hai thẻ chia tập bên phải (`Ca 1 – 98` vs `Ca 99 – 196`) và thẻ ghi chú toàn vẹn ở đáy.
- **[Lời thuyết trình]:**
  > Bộ dữ liệu gồm đúng 196 cá nhân với 6 trường gốc. Bước nạp dữ liệu kiểm tra đủ **196/196 dòng hợp lệ**, không trùng mã ca và **0 giá trị thiếu**. Biến `Savings` được giữ lại để bảo toàn cấu trúc gốc chứ không đưa vào mô hình, còn hai biến phân loại SES và khu vực được mã hóa đầy đủ thành biến giả 0/1 thay vì nhập mã thô 1, 2, 3.
  > Để tránh rò rỉ dữ liệu, 98 ca đầu tiên (có 31 ca mắc = 31,6%) dùng toàn bộ cho xây dựng mô hình và chốt ngưỡng; 98 ca sau (26 ca mắc = 26,5%) giữ kín đến tận bước đánh giá ngoài mẫu. Căn giữa tuổi tại 25,2 tuổi hay mốc 30 tuổi chỉ dịch hằng số chặn, không làm đổi độ dốc hay Odds Ratio.

### Slide 3 — Khám phá dữ liệu trên tập xây mô hình (Ca 1–98) *(~35 giây · Báo cáo tr. 2)*
- **[Chỉ trên slide]:** Đồ thị cột theo Khu vực bên phải ảnh (`53,8%` vs `16,9%`) và theo SES ở giữa (`36,8%`, `41,7%`, `19,4%`).
- **[Lời thuyết trình]:**
  > Ở phần khám phá thô trên 98 ca xây dựng, chênh lệch rõ nhất nằm ở Khu vực: Khu vực 2 có tỷ lệ mắc thô **53,8% (21/39 ca)**, cao gấp hơn 3 lần Khu vực 1 chỉ có **16,9% (10/59 ca)**.
  > Theo SES thô, nhóm thấp lại có tỷ lệ thấp nhất (19,4%) so với trung bình (41,7%) và cao (36,8%), còn tuổi trung vị nhóm mắc cao hơn. Vì đây mới là tỷ lệ thô chưa hiệu chỉnh nhiễu lẫn nhau, chúng ta cần mô hình đa biến ở Câu 1.

### Slide 4 — Câu 1: Các yếu tố liên quan & Wald Odds Ratios (Mô hình M2) *(~50 giây · Báo cáo tr. 4)*
- **[Chỉ trên slide]:** Hai hàng tô xanh trong bảng (`Tuổi` và `Khu vực 2`) rồi nhìn hội đồng khi đọc ví dụ đổi từ odds sang xác suất.
- **[Lời thuyết trình]:**
  > Trên mô hình đầy đủ M2 gồm Tuổi, Khu vực và 2 biến giả SES, kiểm định Wald hai phía ở mức 5% xác nhận hai yếu tố có ý nghĩa thống kê:
  > Thứ nhất, **Khu vực 2** có β = 1,575 (`p = 0,0017`), ứng với **OR = 4,83** (KTC 95%: 1,81–12,91) — giữ nguyên tuổi và SES, odds mắc ở Khu vực 2 cao gấp 4,83 lần Khu vực 1.
  > Thứ hai, **Tuổi** mỗi tăng 10 năm cho β = 0,298 (`p = 0,0276`), **OR = exp(0,298) ≈ 1,35** (1,03–1,75). Ví dụ một người có xác suất ban đầu 20% (odds = 0,25), thêm 10 tuổi sẽ nhân odds lên 0,3375 và đổi ngược thành xác suất khoảng **25,2%** — tức odds tăng 35% nhưng xác suất tăng 5,2 điểm phần trăm. Hai mức SES không có ý nghĩa (`p ≥ 0,495`). Kết quả phản ánh liên hệ quan sát, không khẳng định nhân quả.

### Slide 5 — Câu 2: Kiểm tra tuyến tính của Tuổi trên thang logit *(~35 giây · Báo cáo tr. 5)*
- **[Chỉ trên slide]:** Đường LOWESS màu đỏ trên đồ thị bên trái và thẻ `p = 0,631` bên phải.
- **[Lời thuyết trình]:**
  > Câu 2 kiểm tra độ cong của biến Tuổi trên thang logit. Đường LOWESS vẽ trên phần dư Pearson của M2 khá phẳng quanh 0, chỉ hơi nhô nhẹ ở đuôi tuổi cao thưa quan sát.
  > Kiểm định tỷ số hợp lý LRT khi thêm *Tuổi²* (M3) cho `G² = 0,231` với `df = 1` và **p = 0,631 > 0,05**, nên chúng em giữ Tuổi tuyến tính trên thang logit.

### Slide 6 — Câu 3: Đóng góp đồng thời của khối biến SES *(~35 giây · Báo cáo tr. 6)*
- **[Chỉ trên slide]:** Bảng deviance `M1` vs `M2` và 3 thẻ số `1,205` · `2` · `0,547`.
- **[Lời thuyết trình]:**
  > Câu 3 kiểm định đồng thời cả cặp biến giả SES (`H₀: β(SES trung bình) = β(SES thấp) = 0`) thay vì nhìn từng p Wald riêng lẻ. Bỏ khối SES từ M2 xuống M1 chỉ làm deviance tăng 1,205 đơn vị với `df = 2`, cho **p = 0,547 > 0,05** (trong khi M1 so với M0 đạt `G² = 20,06, p < 0,0001`). Do đó chưa đủ bằng chứng giữ khối SES khi đã có Tuổi và Khu vực.

### Slide 7 — Câu 4: Biểu đồ tương tác Tuổi × Khu vực (M4) & Bảng VIF *(~45 giây + Bàn giao · Báo cáo tr. 6–7)*
- **[Chỉ trên slide]:** Chỉ biểu đồ 2 đường dốc của `M4` và hộp `LRT G² = 1,220 · p = 0,269` bên trái, sau đó quét sang bảng VIF bên phải (`tối đa 2,12`).
- **[Lời thuyết trình]:**
  > Câu 4 kiểm tra xem độ dốc tuổi có khác giữa hai khu vực không. Biểu đồ M4 bên trái cho thấy trên mẫu, đường dốc Khu vực 1 (`+0,475/10 năm`) dốc hơn Khu vực 2 (`+0,178`), nhưng phép kiểm LRT cho **G² = 1,220, p = 0,269 > 0,05** — chênh lệch nằm trong biến động lấy mẫu nên không giữ số hạng tương tác.
  > Bảng VIF bên phải kiểm chứng toàn bộ biến trong M2–M4 đều có VIF rất thấp, cao nhất chỉ đạt **2,12** nhờ đã căn giữa biến tuổi trước khi bình phương và nhân tương tác.
  > Tiếp theo, xin mời bạn *[Tên Người 2]* trình bày Phần 2 từ Slide 8 đến Slide 11.

---

## Phần 2 · Người 2 (Từ Slide 8 đến Slide 11)

### Slide 8 — Mốc 2: Chốt mô hình M1 qua AIC, BIC và Cross-Validation *(~45 giây · Báo cáo tr. 7)*
- **[Chỉ trên slide]:** Hàng tô xanh `M1 (Chốt)` trong bảng 5 mô hình và khung phương trình M1 ở đáy.
- **[Lời thuyết trình]:**
  > Cảm ơn bạn *[Tên Người 1]*. Đặt cả 5 ứng viên M0–M4 lên bàn cân trên 98 ca xây dựng, mô hình tinh gọn **M1 (Tuổi + Khu vực, 3 tham số)** đứng đầu đồng thời trên mọi tiêu chí: AIC thấp nhất (**108,26**), BIC thấp nhất (**116,01**), và kiểm định chéo lặp `10×5-fold CV` tốt nhất (`Log-Loss = 0,5462`, `Brier = 0,1843`). Với 31 ca mắc, M1 đạt khoảng 10,3 biến cố trên mỗi tham số (so với 6,2 ở M2), tránh được quá khớp và được khóa cho các bước tiếp theo.

### Slide 9 — Bước 7 & 8: Biện pháp khắc phục & Điều chuẩn Ridge (L2) / LASSO (L1) *(~50 giây · Báo cáo tr. 8)*
- **[Chỉ trên slide]:** Thẻ `Bước 7` bên trái, bảng đối chiếu `Bước 8` bên phải và thẻ kết luận xanh lá góc dưới phải.
- **[Lời thuyết trình]:**
  > Để đáp ứng đủ Bước 7 và Bước 8 trong Mục III của đề, khung bên trái tổng kết các biện pháp khắc phục (căn giữa tuổi hạ `VIF ≤ 2,12`, thử bậc hai/tương tác, bỏ SES tăng `EPV = 10,3`, kiểm tra `g = 8` và `LOO`).
  > Bảng bên phải thử áp dụng hồi quy có phạt **Ridge (L2)** và **LASSO (L1)** trên toàn bộ biến của M2 trên đúng 50 lượt `10×5-fold CV` (không chạm ca 99–196). Điều chuẩn giúp cải thiện rõ so với M2 không phạt (`0,5693`): Ridge `C = 0,2` đạt **0,5551**, LASSO `C = 0,5` đạt **0,5600**, nhưng cả hai vẫn thua **M1 (0,5462)**. Thậm chí khi tăng lực phạt L1 (`C = 0,1`), LASSO đưa cả hai biến SES về đúng **0**, khẳng định độc lập quyết định chốt M1.

### Slide 10 — Câu 5: Kiểm định độ khớp toàn cục Hosmer–Lemeshow *(~40 giây · Báo cáo tr. 9)*
- **[Chỉ trên slide]:** Hai dòng `M1 (10 nhóm)` và `M1 (8 nhóm)` trong bảng, rồi 2 thẻ lưu ý phía dưới.
- **[Lời thuyết trình]:**
  > Ở Câu 5, phép kiểm Hosmer–Lemeshow trên M1 cho `χ² = 6,175, p = 0,628` khi chia 10 nhóm. Vì `n = 98` có tới `10/20` ô kỳ vọng dưới 5, nhóm kiểm tra thêm `g = 8` để giảm ô thưa còn `6/16`, kết quả vẫn giữ ổn định `p = 0,647` (cả M2 đều `p > 0,43`). Chưa có dấu hiệu thiếu khớp ở mức 5%, tuy nhiên lực kiểm định còn hạn chế nên cần đi sâu vào từng cá thể ở Câu 6.

### Slide 11 — Câu 6: Chẩn đoán cá thể lệch dự báo, ảnh hưởng & Leave-One-Out *(~55 giây + Bàn giao · Báo cáo tr. 10)*
- **[Chỉ trên slide]:** Chỉ `ID 14` ở khung Pearson/Deviance bên trái–giữa, các đỉnh `ID 48, 60, 83` ở khung Cook bên phải và hai thẻ đáy.
- **[Lời thuyết trình]:**
  > Biểu đồ 3 khung trên M1 phân biệt rõ giữa **sai lệch dự báo** và **ảnh hưởng tham số**:
  > Về độ lệch, có **7 ca** vượt `|Pearson| ≥ 2` (ID 5, 8, 9, 14, 72, 78, 95), dẫn đầu là **ID 14** (9 tuổi, Khu vực 1, mắc dù `p̂ = 11,2%`) với `Pearson = 2,82`, đồng thời là ca **duy nhất** có `|Deviance| ≥ 2` (`2,09`) và `Δχ² = 8,09` lớn nhất mẫu. Nhưng vì đòn bẩy thấp (`h = 0,019`), Cook của ID 14 chỉ xếp hạng 4 (`0,051`).
  > Ngược lại, **5 ca** vượt `Cook > 4/98 = 0,041` (14, 48, 60, 65, 83), đứng đầu là **ID 48** (65 tuổi, Khu vực 2, không mắc dù `p̂ = 77,6%`) với **Cook = 0,084** nhờ kết hợp độ lệch và đòn bẩy vượt `2k/n = 0,0612` (`h = 0,064`, còn đòn bẩy cao nhất mẫu thuộc về ID 83 với `h = 0,087`).
  > Thử bỏ lần lượt ID 48, 60, 83 (Leave-One-Out), OR Khu vực 2 vẫn ổn định quanh `5,78–5,94` và xác suất tuổi 30 quanh `55,1%–58,3%` (gốc `55,4%`). Nhóm giữ nguyên đủ 98 ca và xin nhường Phần 3 (Slide 12–16) cho bạn *[Tên Người 3]*.

---

## Phần 3 · Người 3 (Từ Slide 12 đến Slide 16)

### Slide 12 — Câu 7: Chọn ngưỡng Youden & Đường cong ROC ngoài mẫu *(~45 giây · Báo cáo tr. 11)*
- **[Chỉ trên slide]:** Bảng Top 3 ngưỡng Youden (`0,3074`), thẻ cam `AUC = 0,673`, và chấm cam trên đồ thị ROC bên trái.
- **[Lời thuyết trình]:**
  > Cảm ơn bạn *[Tên Người 2]*. Sang tập kiểm định giữ kín (`ca 99–196`), trước tiên ở Câu 7 ngưỡng phân loại phải được khóa hoàn toàn trên tập xây dựng (`ca 1–98`). Với tỷ lệ mắc 31,6%, ngưỡng mặc định `0,50` trên train chỉ đạt độ nhạy `32,3%` (`J = 0,203`). Tối ưu hóa chỉ số Youden cho ngưỡng **0,3074** (`nhạy 77,4%, đặc hiệu 70,1%, J = 0,4757`), rất gần mốc đối chiếu OOF `0,2831`. Đưa mô hình và ngưỡng này dự báo một lần lên tập kiểm định, **AUC đạt 0,673** (giảm từ `0,781` lúc xây dựng).

### Slide 13 — Câu 8: So sánh 5 quy tắc & Sai số phân loại ngoài mẫu *(~50 giây · Báo cáo tr. 12)*
- **[Chỉ trên slide]:** 3 thẻ KPI phía trên và bảng **5 dòng** đối chiếu trực tiếp từ `0,3074` sang `0,50` và `Luôn dự báo không mắc`.
- **[Lời thuyết trình]:**
  > Tại cùng ngưỡng đã khóa **0,3074**, sai số phân loại chung tăng từ **27,6% (27/98)** lúc xây dựng lên **43,9% (43/98)** khi kiểm định (+16,3 điểm %): phát hiện `14/26` ca mắc (`nhạy 53,8%`) và báo nhầm `31/72` ca lành (ngưỡng OOF `0,2831` cũng cho `44/98 = 44,9%`).
  > Bảng 5 dòng cho thấy rõ sự đánh đổi: nếu dùng mốc `0,50` chỉ sai thô `27,6%` hoặc đoán "luôn không mắc" chỉ sai `26,5%`, thì thực chất phải trả giá bằng việc **bỏ sót 16/26 (hoặc cả 26/26) bệnh nhân**. Ngược lại, Youden chấp nhận tăng `+20` báo nhầm (`31` so với `11`) để phát hiện thêm `+4` ca mắc thực sự (`14` so với `10`).

### Slide 14 — Câu 9: Dự báo hồ sơ 30 tuổi, SES thấp, Khu vực 2 & KTC 95% *(~45 giây · Báo cáo tr. 13)*
- **[Chỉ trên slide]:** 3 thẻ đặc điểm hồ sơ, bảng kết quả M1/M2 và dòng cận logit trung gian ở đáy.
- **[Lời thuyết trình]:**
  > Ở Câu 9 cho hồ sơ **30 tuổi, SES thấp (mức 3), Khu vực 2**, nhóm tính sai số chuẩn cả hồ sơ theo ma trận hiệp phương sai, lập khoảng tin cậy Wald 95% trên thang logit rồi đổi hai đầu mút qua hàm logistic:
  > - Theo mô hình chính **M1**: logit `0,2170 ± 1,96 × 0,3373` cho cận `[−0,444 ; +0,878]`, tương ứng xác suất **55,4% (KTC 95%: 39,1%–70,6%)**.
  > - Khi điều chỉnh đúng cho nhóm **SES thấp trong M2**: logit `−0,1509 ± 1,96 × 0,5577` cho cận `[−1,244 ; +0,942]`, ứng với **46,2% (KTC 95%: 22,4%–72,0%)** — khoảng rộng hơn vì ước lượng thêm 2 tham số SES trên chỉ 31 ca mắc.

### Slide 15 — Bảng tổng hợp 9 câu hỏi nghiên cứu *(~20 giây · Báo cáo tr. 1, 14)*
- **[Chỉ trên slide]:** Quét tay nhanh dọc bảng 9 dòng (`Q1–Q9`) và cột `Slide` ngoài cùng bên phải.
- **[Lời thuyết trình]:**
  > Slide 15 tổng hợp gọn cả **9 câu hỏi nghiên cứu từ Câu 1 đến Câu 9** kèm kết quả định lượng và số slide minh chứng để thầy cô tiện tra cứu nhanh khi phản biện; phần chốt mô hình M1 và đối chiếu điều chuẩn Ridge/LASSO nằm tại Slide 8 và Slide 9.

### Slide 16 — Kết luận 11 bước & 8 Tài liệu tham khảo *(~40 giây · Báo cáo tr. 14–15)*
- **[Chỉ trên slide]:** 3 cột tổng kết phía trên và khối 8 tài liệu tham khảo bên dưới, rồi hướng về giảng viên mời câu hỏi.
- **[Lời thuyết trình]:**
  > Khép lại bài trình bày, nhóm đã hoàn tất đủ 9 câu hỏi Chủ đề 14 và 11 bước chung Mục III qua ba điểm chốt: (1) Khu vực 2 (`OR = 4,83`) và Tuổi (`OR = 1,35` mỗi 10 năm) liên hệ có ý nghĩa với odds mắc bệnh; (2) M1 vượt cả M2, Ridge và LASSO về tổng quát hóa CV, đạt độ khớp HL ổn định và vững trước LOO; (3) Hiệu năng ngoài mẫu (`AUC = 0,673`, sai số `43,9%`) cho thấy giới hạn phân loại khi chỉ dựa trên 2 biến cơ bản.
  > Nhóm em xin cảm ơn thầy cô và các bạn đã lắng nghe, rất mong nhận được góp ý và câu hỏi phản biện ạ.

---

## Phụ lục · 6 câu hỏi dễ gặp khi bảo vệ & Đáp án nhanh

1. **Vì sao Câu 1 (Slide 4) dùng M2 để đọc OR nhưng từ Câu 5 trở đi (Slide 10–14) lại dùng M1?** *(Slide 4, 8–9 · Báo cáo tr. 7–8, 14)*
   > *Trả lời (~20s):* Dạ Câu 1 đánh giá tác động trong mô hình đầy đủ gồm cả SES nên nhóm đọc OR trên M2. Sau khi LRT khối SES (`p = 0,547`), AIC/BIC, CV và cả Ridge/LASSO đều khẳng định M1 tối ưu nhất, nhóm khóa M1 cho toàn bộ bước chẩn đoán và kiểm định ngoài mẫu.

2. **Đồ thị M4 (Slide 7) thấy hai đường dốc khác nhau (`+0,475` vs `+0,178`), sao vẫn kết luận không có tương tác?** *(Slide 7 · Báo cáo tr. 6, 14)*
   > *Trả lời (~20s):* Dạ hai độ dốc đó chỉ là ước lượng điểm trên mẫu 98 ca. Khi tính sai số chuẩn và kiểm định LRT 1 bậc tự do, `p = 0,269 > 0,05` cho thấy chênh lệch này dễ phát sinh do biến động ngẫu nhiên.

3. **Ngưỡng Youden `0,3074` sai `43,9%` ngoài mẫu, sao không chọn mốc `0,50` (sai `27,6%`)?** *(Slide 12–13 · Báo cáo tr. 11–12, 14)*
   > *Trả lời (~25s):* Dạ vì 73,5% mẫu kiểm định không mắc bệnh; mốc `0,50` sai thô ít nhưng **bỏ sót 16/26 người bệnh** (nhạy chỉ `38,5%`). Youden chấp nhận tăng báo nhầm để nâng độ nhạy lên `53,8%` (bắt được `14/26` ca mắc).

4. **Vì sao không dùng hồi quy tuyến tính OLS mà phải dùng Logistic và MLE?** *(Slide 1 · Báo cáo tr. 3)*
   > *Trả lời (~20s):* Dạ biến 0/1 khiến OLS dễ dự báo xác suất `< 0` hoặc `> 1` và vi phạm đồng phương sai; chuyển sang *logit* đưa vế trái ra `(−∞, +∞)` và dùng MLE tối đa hóa hàm hợp lý nhị thức.

5. **Ca ID 14 và ID 48 vượt ngưỡng chẩn đoán, tại sao không xóa đi?** *(Slide 11 · Báo cáo tr. 10)*
   > *Trả lời (~20s):* Dạ chỉ loại quan sát khi có lỗi nhập liệu. ID 14 lệch cao nhưng đòn bẩy rất nhỏ; còn thử Leave-One-Out bỏ từng ca 48, 60, 83 cho thấy OR và dự báo gần như không đổi nên giữ đủ 98 ca là trung thực nhất.

6. **Trong code căn giữa tuổi tại `25,2` năm còn trên slide ghi mốc `30` tuổi, kết quả có khác nhau không?** *(Slide 2, 4, 8 · Báo cáo tr. 4, 13)*
   > *Trả lời (~20s):* Dạ tương đương 100% ạ — đổi mốc căn giữa chỉ tịnh tiến hệ số chặn (ví dụ M1 từ `−1,597` sang `−1,456`), còn mọi hệ số góc, Odds Ratio, xác suất dự báo và khoảng tin cậy giữ nguyên hoàn toàn.
