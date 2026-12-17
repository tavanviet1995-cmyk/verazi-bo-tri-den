---
name: "verazi-bo-tri-den"
description: "Dùng khi làm bản bố trí đèn (mặt bằng chiếu sáng, DXF/PDF, bóc tách số lượng cho CRM) cho khách VERAZI theo quy chuẩn chiếu sáng đã duyệt."
---

# Bố trí đèn cho khách VERAZI

Mọi bản bố trí đèn mới làm theo quy chuẩn anh Việt chốt ngày 20/11/2026. Mục tiêu: mỗi khách 3–4 tiếng, đầu ra gồm DXF, PDF và bảng số lượng dán thẳng vào CRM.

## Nguồn

- Tiêu chuẩn: Claude Doc https://claude.ai/artifact/RrSmVChSbX6BWL9uRtgoY5. Bản sao nằm trong repo tavanviet1995-cmyk/verazi-chat, thư mục chieu-sang/tai-lieu/.
- Quy trình: https://claude.ai/artifact/7j4zSdGPTDFQRoAPCs1HwV
- Công cụ: /mnt/project-files/CONG_CU_BO_TRI_DEN/ (hoặc chieu-sang/cong-cu/ trong repo). Đọc 00_DOC_TRUOC_KHI_LAM_BAN_VE.md và HUONG_DAN.md trước khi làm.

## Các bước

1. Đọc mặt bằng khách gửi (DXF, PDF hoặc ảnh) và ghi lại:
   - kích thước phòng
   - chiều cao trần, trần giật cấp
   - nội thất: giường, sofa, TV, mặt bếp, bàn ăn, bàn làm việc, tranh, bàn thờ, gương WC
   - dầm, miệng gió
   - vật liệu trần từng phòng (thạch cao / bê tông / ốp gỗ), hiên, ngoài trời
   - cao độ đỉnh TV, vị trí người soi gương (lavabo, bàn trang điểm, gương toàn thân)
   Thiếu thông tin thì hỏi anh.
2. Viết file YAML theo MAU_DAU_VAO.yaml:
   - mỗi phòng là một hình chữ nhật, đơn vị mm
   - ghi `xung_ho` và `ten_khach`
   - khai `vat_lieu_tran` (thach_cao / be_tong / go) ở phòng, tầng hoặc đầu file; hiên dùng `loai: hien`
   - có DXF của khách thì khai `nen_dxf`
   - đặt các tham số theo mặt bằng thực tế trong khối `quy_uoc` (vùng gối, tâm tranh, tâm bàn thờ, khoảng đèn mép bếp, khoảng bỏ đèn). Các số này không phải quy chuẩn.
3. Chạy `python bo_tri_den.py <file>.yaml <thư mục xuất>`. Kiểm tra dòng "KHỚP" giữa số đèn trên bản vẽ và trong bảng CRM.
4. Xem PDF và sheet Tự kiểm. Gặp lỗi thì báo anh duyệt trước khi sửa, không tự sửa.
5. Gửi anh 3 file:
   - PDF
   - DXF từng tầng
   - Excel. Sheet CRM dán vào Báo giá; sheet Khách chọn mẫu không nhập CRM.

## Quy tắc bắt buộc

- **Tên file:** `Bố trí chiếu sáng_<anh/chị>_<Tên khách>_<dd.mm.yyyy>`.
- **Độ rọi (lux):**
  - phòng khách 100–300
  - bếp 200–300; mặt bếp 300–500
  - bàn ăn 300–500
  - phòng ngủ 100–200
  - phòng làm việc 300–500
  - WC 150–200
  - hành lang 75–150
  - cầu thang 100–150
  - ngoài trời 30–100
  - phòng thờ 150–200
  - kho, phòng giặt 100–150
- **Khoảng cách đèn chung:** d ≤ 1,5h, cách tường d/2 [ERCO]. Chưa đủ độ rọi thì thêm hàng đèn.
- **Ước tính độ rọi:** 100 lm/W cho toàn bộ danh mục, MF 0,7, UF tra bảng CU của Philips Calculite. Đây chỉ là số ước tính, không ghi cho khách như độ rọi thật.
- **Nhiệt độ màu:** đèn chung 4000K, điểm nhấn 3000K, không trộn hai màu trong đèn chung của một phòng.
- **Chống nước:** WC và ban công dùng IP44, ngoài trời IP65.
- **Công tắc:** mỗi lớp đèn một nhóm công tắc. Cầu thang và phòng ngủ dùng công tắc 2 chiều.
- **Loại đèn theo vật liệu trần (anh duyệt 11/12/2026):** trần thạch cao → spotlight/downlight; trần bê tông hoặc ốp gỗ → ống bơ; ngoài trời, hiên → ống bơ hoặc downlight (trần thạch cao → downlight chống ẩm IP44 D75, còn lại ống bơ). Phòng trần bê tông/gỗ cần đèn âm (cụm 3, đầu giường, rọi) thì báo anh chỉ định.
- **Cụm 3 phòng ngủ (anh duyệt 11/12/2026):** luôn đặt phía chân giường, hàng 3 đèn ngang bề rộng giường, cách mép chân giường 20–25 cm.
- **Spot chiếu gương (anh duyệt 11/12/2026):** phải chiếu sáng mặt người soi: đèn nằm giữa gương và người soi; kiểm s < p ≤ s + (H − m)·tan(góc/2).
- **Spot trên TV (anh duyệt 11/12/2026):** không gây lóa màn hình, chỉ tạo vệt sáng trên tường phía trên đỉnh TV; không đặt đèn trong vùng trước màn hình.
- Chi tiết các mục trên: mục "Cập nhật 11/12/2026" trong 00_DOC_TRUOC_KHI_LAM_BAN_VE.md.
- **Thông số trên bản vẽ:** mỗi đèn ghi một giá trị cụ thể, không ghi khoảng.
- **Bóc tách:** chọn mã gần nhất theo thứ tự dòng → lỗ khoét → công suất → góc chiếu, rồi ghi đúng mã con.
- **Mã con CRM (anh yêu cầu 11/12/2026):** tra file `crm_san_pham_verazi.csv` trong thư mục công cụ (5.963 mã con, tên, giá bán lấy từ CRM 11/12/2026, khớp 100%). Công cụ tự ghi mã con vào sheet CRM. Không vào CRM mỗi lượt; chỉ vào CRM khi công cụ báo "KHÔNG CÓ MÃ CON", anh báo CRM đổi mã/giá, hoặc danh mục cũ hơn 1 tháng (cập nhật theo CAP_NHAT_DANH_MUC_CRM.md).
- **Mã ngoài catalogue:** spot, downlight không có trong catalogue thì giữ nguyên mã.
- **Đèn khách chọn mẫu:** cầu thang, ngoài trời, LED dây, gương, chùm, thả. Chỉ đánh điểm chờ "KHÁCH CHỌN MẪU" trên layer VZ-KHACHCHON, không nhập CRM.
- **DXF của khách:** vẽ đè lên và xoá đèn cũ cùng kích thước của đèn cũ. Kiểm tra sheet "Đã xoá đèn cũ".
- **Logo chìm giữa mặt bằng (anh yêu cầu 16/12/2026):** mọi mặt bằng có logo + chữ VERAZI chìm ở giữa, xoay chéo 40°, độ mờ 8%, rộng ≈45% bề ngang mặt bằng, layer DXF riêng VZ-LOGO-CHIM; thêm vào, không thay logo + dòng ký tên ở chân trang và trong mặt bằng. Công cụ tự làm (`LOGO_CHIM` trong bo_tri_den.py); script riêng thì tự thêm. Chi tiết: mục "Cập nhật 16/12/2026: logo chìm giữa mặt bằng" trong 00_DOC_TRUOC_KHI_LAM_BAN_VE.md.
- **Bản vẽ cũ:** không sửa lại.
- **Nguồn số liệu:** không tự suy diễn. Con số nào không có tài liệu thì ghi là giả định và hỏi anh.