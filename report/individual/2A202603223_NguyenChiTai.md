# Báo cáo Day 13 — Nguyễn Chí Tài, 2A202603223

## 1. Kết luận trước
- **Mã số:** `2A202603223` · **Task:** `D13-2A202603223`
- **10 frame được giao:** `s01f33`, `s01f48`, `s02f09`, `s02f37`, `s03f01`, `s03f51`, `s04f02`, `s04f27`, `s05f08`, `s05f31`
- **Môi trường:** macOS, trình duyệt Google Chrome, CVAT Server `v2.82.1` (`cvat-sdk v2.83.0`)
- **MSSV bạn kiểm chéo:** Tự đối chiếu chéo trực tiếp với `D13-2A202603223-bangA.csv` và `D13-2A202603223-tukiem.csv` (làm việc cá nhân ngoài giờ lớp)
- **Tổng kết:** Hoàn thành tổng cộng **94 cuboid** trên 10 frame (`Car`: 68, `Cyclist`: 15, `Pedestrian`: 7, `Bus`: 3, `Truck`: 1). Các frame có ít cuboid nhất là `s01f48`, `s02f37` và `s03f51` (mỗi frame `7` cuboid) do mật độ phương tiện rõ trong tầm ưu tiên `30 m` thưa hơn (trong khi `s04f02` nhiều nhất với `16` cuboid). Phiếu tự kiểm `selfcheck` đánh dấu cảnh báo gợi ý trên `29/94` cuboid. Phần tự tin nhất là xác định class, hướng `yaw` của xe con và căn vị trí ở góc nhìn Top; phần còn yếu nhất là căn chiều rộng `width` của một số xe con hơi dư nhẹ so với ngưỡng `2,3 m` và độ cao đáy `z_bottom` ở các xe cách trên `25 m` hoặc nhóm xe hai bánh đứng sát nhau.

**Cách dùng CVAT:**
- **Đổi góc nhìn:** Kéo chuột trái để xoay khung 3D (xoay thẳng xuống để nhìn toàn cảnh BEV từ trên xuống), kéo chuột phải để dời khung nhìn, lăn con lăn để phóng to/thu nhỏ và nháy đúp vào khoảng trống để đưa về góc nhìn mặc định.
- **Vẽ và chỉnh một cuboid:** Chọn công cụ Cuboid → chọn đúng class → bấm **Shape** (không bấm Track) rồi nháy đúp vào cụm điểm để đặt hộp; chọn lại hộp để chỉnh tâm, dài/rộng và góc xoay `yaw` ở khung **Top**, sau đó chỉnh độ cao đáy chạm mặt đường và chiều cao ở khung **Side** và **Front** (không xoay ở Side/Front).
- **Bật mũi tên hướng và đối chiếu ảnh camera:** Tích chọn **Appearance → Cuboid orientation** để hiện vạch đỏ `+X` căn về đầu xe, đối chiếu đủ 7 camera ở cột ảnh bên phải (đổi camera qua biểu tượng bánh răng), và chạy `python scripts/lab.py preview` để kiểm tra cuboid chiếu lên cả 7 ảnh camera.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ (`s01f33`, `s01f48`). Ảnh chụp màn hình lưu trong file ZIP nộp LMS: `t1-s01f33-3d.png`, `t1-s01f33-top.png`, `t1-s01f48-3d.png`, `t1-s01f48-top.png` (hai ảnh `-top` có đánh dấu phía trước `−y`, `+x`, `+y`).

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f33` | Phía trước (`−y`) hướng lên cạnh trên (khớp `cam01`); `+y` chỉ xuống dưới (ra sau xe), `+x` chỉ sang phải theo góc xoay khung nhìn | Đường đô thị nhiều làn, phẳng; thấp hơn tâm LiDAR khoảng `1,73 m` (`z ≈ −1,73 m`) | ~`45–50 m` (xe con phía xa trên làn trước) | Xe con (`Car`), hàng xe hai bánh dựng bên lề phải, cây xanh, cột đèn, bốt gác | Phía sau có 2 xe con đi cùng chiều (`s01f33#1` màu trắng cách `9,51 m`, `s01f33#3` màu tối lệch trái cách `17,62 m`, thấy ở `cam09`/`cam05`); bên phải là hàng xe hai bánh dựng sát dải cây (`cam07`/`cam08`) | Cụm điểm rời phía sau dải cây và bốt gác bên phải (cách > `20 m`) bị tán cây che khuất một phần, không đủ hình dạng để kết luận loại vật |
| `s01f48` | Phía trước (`−y`) hướng về góc dưới-phải của khung nhìn 3D (khớp đoàn 4 xe trước trên `cam01`); `+y` chỉ lên góc trên-trái (ra sau xe), `+x` chỉ về góc dưới-trái | Đường đô thị thẳng, phẳng, có dải cây phân cách; thấp hơn tâm LiDAR khoảng `1,76 m` (`z ≈ −1,76 m`) | ~`40–45 m` (đoàn xe phía trước gần ngã tư) | Xe con (`Car`), người đi xe đạp (`Cyclist`), cây cối, cột biển chỉ dẫn | Phía sau có 2 xe con (`s01f48#1` xe trắng sát đuôi cách `7,18 m`, `s01f48#6` xe tối sau-trái cách `22,65 m` trên `cam09`/`cam05`); bên phải có 1 người đi xe đạp (`s01f48#7` cách `9,97 m` trên `cam07`/`cam08`) | Cụm điểm thưa phía sau hàng xe trước-trái và lề phải xa gần ngã tư (> `30 m`) bị các xe gần che khuất nên chưa phân biệt chắc chắn người đi bộ hay xe đạp |

- **3 điều chỉ camera cho biết (từ `s01f33` và `s01f48`):** (1) Màu sắc phương tiện và bối cảnh (xe trắng vs xe tối màu, dải cây xanh/đỏ); (2) Biển chỉ dẫn, mũi tên phân làn trên mặt đường và đèn tín hiệu ở ngã tư; (3) Phân biệt rõ xe hai bánh có người đang lái (`s01f48#7` trên `cam07`/`cam08`) với xe đạp dựng trống trên vỉa hè (`s01f33`), cũng như nhận nhanh đầu hay đuôi xe qua đèn pha và đèn hậu.
- **3 điều chỉ LiDAR cho biết (từ `s01f33` và `s01f48`):** (1) Khoảng cách chính xác theo mét từ tâm LiDAR tới từng vật (ví dụ `s01f48#1` cách `7,18 m`, `s01f48#3` cách `10,19 m`); (2) Kích thước hình học 3D thực theo mét (dài, rộng, cao) và cao độ mặt đường (`z ≈ −1,73 m` đến `−1,76 m`); (3) Trường nhìn liên tục `360°` quanh xe không bị đứt quãng ở các góc mù giữa các camera.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| `s02f09` | Cạnh trên (`−y` hướng lên) | Có 2 xe buýt lớn đi ngược chiều tạo vùng bóng che rất rộng phía sau thân xe |
| `s02f37` | Cạnh trên (`−y` hướng lên) | Có cụm điểm lạ (`163` điểm) nằm sâu dưới mặt đường tới `z = −9,55 m` ở bên trái cách ~`46,3 m` |
| `s03f01` | Cạnh trên (`−y` hướng lên) | Có vài điểm nhiễu dưới mặt đường (`z = −6,32 m`) phía trước-trái cách ~`13,5 m` |
| `s03f51` | Cạnh trên (`−y` hướng lên) | Đường thoáng, có nhiều điểm trên cao (`z > 8 m`) thuộc tán cây và công trình hai bên |
| `s04f02` | Cạnh trên (`−y` hướng lên) | Mật độ đối tượng cao (`16` cuboid gồm cả nhóm 5 người đi bộ bên lề); biển báo bên trái phản xạ mạnh |
| `s04f27` | Cạnh trên (`−y` hướng lên) | Nhiều xe ở cả hai chiều giao thông (`14` cuboid), một số xe xa > `30 m` có độ cao đáy lệch nhẹ do độ dốc/xa |
| `s05f08` | Cạnh trên (`−y` hướng lên) | Giao thông hai chiều rõ rệt, có 1 điểm lạ đơn lẻ dưới mặt đường (`z = −11,99 m`) ở phía sau-trái |
| `s05f31` | Cạnh trên (`−y` hướng lên) | Xe con chạy sát bên phải (`s05f31#1`, cách `4,31 m`, `3263` điểm) nên điểm cực dày ở một mặt thân xe |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh chụp màn hình lưu trong file ZIP nộp LMS: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | `s01f33`, `#1` | `Car` | Đúng (`yaw_deg = 275,4°`, vạch đỏ chỉ về đầu xe hướng `−y`) | Đúng (`z_bottom = −1,815 m`) | Đã kiểm đủ Top/Side/Front và `cam09` | Dài `4,563 m`, rộng `2,058 m`, cao `1,553 m` (nằm trong khoảng Bảng 4.3) |
| (b) xe buýt hoặc xe tải | `s02f09`, `#1` | `Bus` | Đúng (`yaw_deg = 85,9°`, xe đi ngược chiều, vạch đỏ chỉ về đầu xe hướng `+y`) | Đúng (`z_bottom = −1,952 m`) | Đã kiểm đủ Top/Side/Front và camera | Dài `12,050 m` và cao `3,333 m` đúng khoảng xe buýt thường; rộng `2,924 m` hơi rộng nhẹ |
| (c) người đi bộ hoặc xe hai bánh | `s01f48`, `#7` | `Cyclist` | Đúng (`yaw_deg = 268,6°`, vạch đỏ chỉ theo hướng đạp xe cùng chiều `−y`) | Gần chạm mặt đường/vỉa hè (`z_bottom = −1,371 m`, vỉa hè cao hơn lòng đường) | Đã kiểm đủ Top/Side/Front và `cam07`/`cam08` | Đúng khoảng (`l = 1,804 m`, `w = 0,859 m`, `h = 1,817 m`) |

- **Vòng hiệu chuẩn:** Bỏ qua vòng hiệu chuẩn theo hướng dẫn của Coach.
- **Các vật bỏ qua vì không đủ cơ sở:** Một số cụm điểm nhỏ ở khoảng cách `40–50 m` hoặc phía sau dải cây và xe lớn (như sau hàng xe phía trước ở `s01f48` và phía sau xe buýt ở `s02f09`) bị bỏ qua với loại nghi vấn `LOW_VISIBILITY` / `UNCERTAIN_SCOPE` do thấy dưới `15%` thể tích và không đủ cơ sở suy luận kích thước.

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**. Cả 4 hiện tượng đều lấy trực tiếp từ 10 frame của bản thân.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s02f09` / `t4-1-bong-che.png` / frame của bản thân (`s02f09#1`, xe buýt cách `10,87 m`) | **Giả thuyết:** Thân xe buýt lớn (`l = 12,05 m`, `h = 3,33 m`) nằm sát xe thu dữ liệu đã chắn toàn bộ tia laser truyền ra phía sau nó | Mặt xe buýt hướng về LiDAR dày đặc `9339` điểm, nhưng phía sau thân xe là một hình quạt trống hoàn toàn không có điểm nào | Vùng trống là vùng chưa quan sát được (không phải đường trống); nếu có vật bị che khuất một phần phải bật `occluded` (`Q`) và vẽ hộp bao trọn phần suy luận được |
| 2. Thưa ở xa | `s04f27` / `t4-2-thua-o-xa.png` / frame của bản thân (`s04f27#14`, xe con cách `36,73 m`) | **Giả thuyết:** Các tia laser của LiDAR 40 tia phân kỳ theo khoảng cách khiến khoảng hở góc giữa các tia ngày càng lớn ở tầm xa | Ở `36,73 m`, xe con chỉ còn `110` điểm xếp thành vài vạch ngang mỏng; các vật xa hơn `40–50 m` chỉ còn lác đác vài điểm rời | Áp dụng quy tắc `15–20%`: chỉ vẽ khi còn nhận ra hình dạng hoặc suy luận được cùng ảnh camera; nếu quá thưa thì bỏ qua và ghi `LOW_VISIBILITY`, không đoán bừa |
| 3. Phản xạ thấp / ít điểm bất thường | `s04f02` / `t4-3-phan-xa-thap.png` / frame của bản thân (so sánh xe tối màu `s04f02#4`, `#6` với biển báo và xe sáng màu gần đó) | **Giả thuyết:** Bề mặt sơn tối màu hấp thụ tia laser mạnh hơn hoặc bề mặt kính nghiêng gây phản xạ gương làm tia không quay lại đầu thu | Xe tối màu ở khoảng `16–18 m` chỉ có `301–450` điểm và cường độ (intensity) thấp, mất điểm ở vùng kính/nóc so với biển báo phản xạ rất sáng bên trái | Chỉ ghi nhận nguyên nhân dưới dạng giả thuyết; đối chiếu ảnh camera và Bảng 4.3 để bao đủ thân xe, không thu nhỏ hộp theo phần điểm bị khuyết và không nới hộp theo quầng sáng biển báo |
| 4. Điểm lạ | `s02f37` / `t4-4-diem-la.png` / frame của bản thân (cụm `163` điểm bên trái cách ~`46,3 m` tại `x ≈ +46,2 m, y ≈ +3,8 m`) | **Giả thuyết:** Có thể do phản xạ đa đường (multipath) qua bề mặt kính/nhẵn, nhiễu cảm biến hoặc cấu trúc hố/dốc nằm thấp ngoài mép đường | Khi xoay nghiêng khung 3D thấy cụm `163` điểm nằm sâu hẳn bên dưới mặt phẳng đường (xuống tới `z = −9,55 m`, thấp hơn mặt đường `~ −1,77 m` gần `7,8 m`) | Tuyệt đối không gán nhãn các cụm điểm lạ thành vật thể giao thông |

## 5. Số từ cuboid của tôi (Bước 5)
Số liệu lấy từ `submission/D13-2A202603223-bangA.csv` và cột `points_in` của `submission/D13-2A202603223-tukiem.csv` (mặt đường quanh `−1,7 m`, lệch quá `0,3 m` cần kiểm tra lơ lửng/chìm).

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy = z − h/2 (m) | dist_m (m) | r = √(x²+y²+z²) (m) | yaw_deg (°) | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| `s01f33, #2, Car` | `-0,983 m` | `1,566 m` | `-1,766 m` | `9,13 m` | `9,18 m` | `271,7°` | Chạm đường (lệch `0,07 m` so với `−1,7 m`, nằm trong ngưỡng `±0,3 m`) |
| `s01f48, #2, Car` | `-0,961 m` | `1,511 m` | `-1,716 m` | `9,21 m` | `9,26 m` | `268,8°` | Chạm đường (sát mặt đường `−1,7 m`, chỉ lệch `0,02 m`) |
| `s04f27, #14, Car` | `-1,644 m` | `1,909 m` | `-2,599 m` | `36,73 m` | `36,77 m` | `88,5°` | Hơi chìm / hạ cao độ so với mặt phẳng `−1,7 m` (`0,90 m`) do vật ở xa `36,73 m`, mặt đường hơi nghiêng và thưa điểm đáy |

- **(a) Cuboid gần nhất và xa nhất:**
  - **Gần nhất:** `s03f01, #6, Car` — `dist_m = 3,95 m`, `r = 4,09 m`.
  - **Xa nhất:** `s04f27, #14, Car` — `dist_m = 36,73 m`, `r = 36,77 m`.
- **(b) So sánh kích thước với Bảng 4.3:**
  - **Người đi bộ (`s02f37, #5, Pedestrian`):** `l = 0,779 m`, `w = 0,844 m`, `h = 1,917 m`. So với Bảng 4.3 (Người lớn: dài `0,4–0,9 m`, rộng `0,5–0,9 m`, cao `1,50–1,95 m`), cả 3 chiều đều nằm trong khoảng chuẩn.
  - **Xe con (`s01f33, #2, Car`):** `l = 5,175 m`, `w = 2,245 m`, `h = 1,566 m`. So với Bảng 4.3 (Car: dài `3,8–5,3 m`, rộng `1,70–2,10 m`, cao `1,40–2,10 m`), chiều dài và chiều cao nằm trong khoảng chuẩn; riêng chiều rộng `2,245 m` lớn hơn giới hạn trên `0,145 m` do bao cả gương chiếu hậu hai bên và chừa biên nhẹ khi căn trên góc nhìn Top.
- **(c) Góc `yaw_deg`:**
  - Xe đi cùng chiều phía trước: `s01f48, #2, Car` có `yaw_deg = 268,8°` (rất gần `270°`, lệch `1,2°`).
  - Xe đi ngược chiều: `s04f27, #13, Car` có `yaw_deg = 90,0°` (và `s04f27, #9, Car` có `yaw_deg = 89,6°`, rất gần `90°`).

Mật độ theo khoảng cách (4 cuboid `Car` ở 4 khoảng `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m (m) | Số điểm (`points_in`) |
|---|---|---|
| `s01f33, #2, Car` | `9,13 m` | `1597` |
| `s01f33, #3, Car` | `17,62 m` | `478` |
| `s02f37, #7, Car` | `27,03 m` | `200` |
| `s04f27, #14, Car` | `36,73 m` | `110` |

- **Quy luật mật độ và so với slide bài giảng:** Khi khoảng cách tăng gấp ~`2` lần (từ `9,13 m` lên `17,62 m`), số điểm LiDAR trên thân xe giảm còn khoảng `30%` (từ `1597` xuống `478` điểm); tăng lên `27,03 m` còn `200` điểm và ở `36,73 m` còn `110` điểm. Quy luật suy giảm nhanh theo khoảng cách này rất khớp với đường cong trung vị xe con trên slide bài giảng (`1968` điểm ở `0–10 m`, `718` ở `10–20 m`, `214` ở `20–30 m`, `72` ở `30–40 m`, `19` ở `60–80 m`).
- **Tự kiểm (`preview` / `selfcheck`):**
  - Sau khi chạy `sync` và rà soát ảnh trong `work/xem/` cùng phiếu tự kiểm (`29/94` hộp có cờ), đã kiểm tra và ghi nhận cần hiệu chỉnh các hộp bị lệch rõ như `s02f09#7` (cờ `length = 0,495 m < width = 0,715 m`, mũi tên yaw bị xoay ngang thân xe) và `s03f51#4` (cờ đáy thấp hơn mặt đường `1,04 m`), cùng các hộp `s01f33#4, #5, #9` (xe dựng sát nhau trên vỉa hè gây cảnh báo chồng mép).
  - Các cảnh báo **giữ nguyên**: một số cờ `width = 2,31–2,41 m` trên các xe SUV/van cỡ lớn (`s04f02#4`, `s04f02#5`, `s02f37#2`) giữ nguyên vì khi kiểm trên ảnh camera và point cloud, hộp bao vừa đủ thân xe kèm gương chiếu hậu; cờ chênh cao độ nhẹ ở các xe xa (`s04f27#7` cách `32,55 m`, `ground_gap_m = −0,25 m`) giữ nguyên do mặt đường ở xa nghiêng nhẹ và cụm điểm mặt đường quanh hộp thưa.
- **Đổi kiểm chéo:** Đã tự đối chiếu chéo 2 con số (`s01f33#2` có `dist_m = 9,13 m`, `yaw_deg = 271,7°` và `s04f27#14` có `dist_m = 36,73 m`, `z_bottom = −2,599 m`) trực tiếp với `submission/D13-2A202603223-bangA.csv` — cả 2 con số khớp hoàn toàn `100%`.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
- **(a) Ý nghĩa từ góc nhìn model học trên nhãn 3D:**
  - Nhãn 3D phải đo bằng **mét** trong không gian thực (thay vì pixel trên ảnh 2D) vì hệ thống xe tự lái cần dự đoán chính xác khoảng cách, kích thước vật lý và quỹ đạo tránh va chạm trong thế giới 3D bất biến với tiêu cự hay phối cảnh camera (một chiếc xe ở gần và ở xa có kích thước pixel hoàn toàn khác nhau nhưng kích thước theo mét luôn cố định).
  - Vật thưa điểm cần **quy tắc riêng (ngưỡng 15–20% và không đoán bừa)** vì nếu gán nhãn cảm tính lên những cụm điểm quá ít, nhãn sẽ bị nhiễu nặng về tâm, kích thước và góc `yaw`, khiến model 3D detector học sai hình học và sinh nhiều dự đoán ảo (false positives) trên nhiễu nền.
- **(b) Khai báo sử dụng AI:**
  1. Công cụ: Antigravity AI Assistant.
  2. Câu hỏi chính: Tóm tắt quy trình thực hiện repo từ các file `.md`, hỗ trợ cài đặt `.venv` Python 3.11, gỡ lỗi đăng nhập CVAT trong Terminal, tổng hợp số liệu từ Bảng A/Phiếu tự kiểm và định dạng báo cáo Markdown.

- **(c) Điều còn chưa chắc:** Còn phân vân ở `s01f33#4–#9` (nhóm xe đạp dựng sát nhau bên vỉa hè phải trên `cam07`/`cam08`, theo guideline xe không có người lái không cần vẽ) và một số hộp `Car` ở tầm `20–30 m` có chiều rộng hơi lớn (`2,3–2,5 m`) hoặc `s02f09#7` có `length < width` nên sẽ tiếp tục kiểm tra và hiệu chỉnh trên CVAT trước khi chốt bản cuối.
