<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.1.26.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12612020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12612020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12612020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Điều chỉnh chức năng quét CCCD trên Kios (`FrmVietTinBank`) ghi nhận đúng đối tượng BHYT (`01`/`03`) khi thẻ BHYT còn hạn trong thời gian đăng ký (kể cả luồng WebSocket HN212, Webhook Gtel và thẻ thông tuyến tại BV tuyến 3/4), đồng thời bật hộp thoại xác nhận chuyển sang đối tượng Thu phí (`06`) khi thông tin BHYT không hợp lệ.
- 🐛: Sửa lỗi `ktThongTin()` so sánh `cboDenNgay`/`cboTuNgay` thiếu `.Date`, lỗi ép `doituong = "06"` theo `tuyenbv == "3" || tuyenbv == "4"`, thiếu gọi `ktThongTin()` ở luồng WebSocket/Webhook, và chưa reset đầy đủ biến trạng thái trong `setNull()`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1075
- 📗: [Mo-ta-yeucau-1075-kios-bhyt-doi-tuong.md](../../Mo-ta-he-thong/Ordinal/Mo-ta-yeucau-1075-kios-bhyt-doi-tuong.md)
- 📕: ![Kiểm chứng FrmVietTinBank](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1075/debug-image-ordinal-frmviettinbank-doituong-bhyt.png) ![Kiểm chứng luồng Kios](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1075/debug-image-ordinal-frmchonphongkham-bhyt.png)

## [v.1.26.1130.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611301-NasDHSolutions.json)</sup></sup></sub>
- ✨: Không có
- 🐛: Kiosk lấy số (RegisterOrdinal - FrmMainV2): "Đã cấp đến" / "Số thứ tự" hiển thị theo phân khu của máy KIOS. Trước đây sau khi Cấu hình đổi phân khu (VD 91, 92 -> 93, 94) nhãn "Đã cấp đến / Phục vụ đến" vẫn giữ số của phân khu cũ, và ô "Số thứ tự" lấy số lớn nhất của mọi phân khu trong ngày (KIOS khu 275 hiện 009 của khu 273). Nay Cấu hình xong tính lại nhãn theo phân khu mới; "Số thứ tự" (mở KIOS, sau Cấu hình, timer 30 phút, nút Thêm) chỉ lấy trong phân khu đang hiển thị trên máy (máy chưa cấp số -> 0000). Cấp số không thay đổi.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1070 (hdhiswork/YEUCAU#1070 - kiểm tra lần 1: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1070#issuecomment-55862 (hdhiswork/YEUCAU#1070)) (PR: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/444)
- 📗: Không thay đổi cấu trúc CSDL; "Số thứ tự" = MAX(sott) hôm nay trong current.pstiepnhan với phankhu IN (phân khu hiển thị trên máy). Mô tả chi tiết (mục 8): [Mo-ta-yeucau-1070-kios-phan-khu-hien-thi-theo-may.md](../../Mo-ta-he-thong/Ordinal/Mo-ta-yeucau-1070-kios-phan-khu-hien-thi-theo-may.md)
- 📕: KIOS -> Cấu hình (tài khoản quản trị) -> tick phân khu của máy (VD khu 275: 93, 94) -> Đóng -> các nút hiện "Đã cấp đến" đúng số của chính phân khu đó, "Số thứ tự" không còn lấy số của khu khác.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1070/debug-image-ordinal-frmmainv2-cauhinh-khu275-truocsua.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1070/debug-image-ordinal-frmmainv2-cauhinh-khu275-sausua.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1070/debug-image-ordinal-frmmainv2-mo-khu275-sausua.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1070/debug-image-ordinal-frmmainv2-socap-ketqua-sausua.png)

## [v.1.26.1130.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Kiosk lấy số (RegisterOrdinal - FrmMainV2 / FrmCauHinhV2): chọn phân khu hiển thị theo từng máy KIOS (cấu hình local tại máy, khóa phankhu_hienthi). Cài đặt KIOS liệt kê tất cả phân khu Ordinal trong current.dmphankhu (không còn giới hạn 91-95), tick phân khu cần hiển thị; màn hình chỉ dựng nút cho phân khu được chọn, chia đều vị trí / chiều cao theo số nút (> 5 nút tự tạo thêm, co chiều cao); quét thẻ tự cấp số cũng chỉ chọn trong phân khu của máy. Máy chưa cấu hình: hiện 5 phân khu đầu tiên trong danh mục (ít hơn 5 thì hiện số đang có).
- 🐛: Khắc phục KIOS chỉ load được 5 phân khu (SQL cố định 91-95, 5 nút / 5 ô Designer) và ẩn phân khu thì các nút còn lại không dãn cách (chia vị trí theo số dòng danh mục trước khi ẩn).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1070 (hdhiswork/YEUCAU#1070) (PR: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/438)
- 📗: Không thay đổi cấu trúc CSDL; đọc danh mục current.dmphankhu (LOWER(module) = 'ordinal'). Cấu hình lưu tại máy: <exe>.exe.xml, mục Ordinal, khóa phankhu_hienthi (ghi kèm khóa cũ 91-95 để bản cũ đọc khớp). Mô tả chi tiết: [Mo-ta-yeucau-1070-kios-phan-khu-hien-thi-theo-may.md](../../Mo-ta-he-thong/Ordinal/Mo-ta-yeucau-1070-kios-phan-khu-hien-thi-theo-may.md)
- 📕: KIOS -> Cấu hình (tài khoản quản trị) -> nhóm "Phân khu hiển thị trên máy KIOS này" -> tick phân khu (VD máy khu 273: 91, 92; máy khu 275: 93, 94) -> Đóng -> màn hình chỉ còn nút của các phân khu đã chọn, dãn đều.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1070/debug-image-ordinal-frmcauhinhv2-phankhu-hienthi.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1070/debug-image-ordinal-frmmainv2-khu273.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1070/debug-image-ordinal-frmmainv2-tatca-6-phankhu.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1070/debug-image-ordinal-phankhu-kios-ketqua.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1070/debug-image-ordinal-frmmainv2-chua-cauhinh-5-phankhu-dau.png)

## [v.1.26.1116.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Kiosk lấy số (RegisterOrdinal - FrmMainV2): hỗ trợ nhận diện và áp dụng key bản quyền riêng dhkios / dhkiosqr từ current.coderun, tự động nạp thông tin tên bệnh viện, địa chỉ, số điện thoại, website từ bảng current.system, xóa bỏ cảnh báo '***PHIÊN BẢN KHÔNG HỖ TRỢ***' và không chặn thao tác cấp số.
- 🐛: Khắc phục lỗi khi đăng ký CCCD: câu lệnh UPDATE dmbenhnhan dùng TO_DATE(:ngaycap, 'DD/MM/YYYY') thay vì truyền chuỗi ngày dd/MM/yyyy trực tiếp, xử lý triệt để lỗi NpgsqlException date/time field value out of range trên các máy chủ PostgreSQL cấu hình DateStyle ISO, MDY; xử lý trường hợp ngày cấp rỗng hoặc không hợp lệ thì gán NULL.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1090#issuecomment-53239 (hdhiswork/LOI#1090) (PR: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/344)
- 📗: Không thay đổi cấu trúc bảng CSDL; đọc key riêng dhkios trong current.coderun và thông tin BV trong current.system. Mô tả chi tiết: [Mo-ta-loi-1090-cccd-date-private-key.md](../../Mo-ta-he-thong/Ordinal/Mo-ta-loi-1090-cccd-date-private-key.md)
- 📕: Mở Kiosk -> tiêu đề hiện đúng tên bệnh viện (BVĐK KHU VỰC NGÃ NĂM); quét CCCD có ngày cấp bất kỳ (30/08/2021, 23/04/2021) -> bấm nút phân khu -> cấp số thành công, không còn văng lỗi Datestyle.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1090/debug-image-ordinal-frmmainv2-dangky-cccd-phankhu.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1090/debug-image-ordinal-fullflow-kiosk-cccd-da-sua.png)

## [v.1.26.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12611130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Kiosk lấy số (RegisterOrdinal - FrmMainV2): danh mục phân khu current.dmphankhu chưa có dòng nào thì tự tạo sẵn 5 phân khu 91-95 (Ưu tiên, Khám BHYT, Khám dịch vụ, Phân khu 4, Phân khu 5; uutien / bhyt / lock = 0: bấm nút để lấy số, không tự cấp số khi quét thẻ). Nút phân khu thiếu dòng danh mục thì coi không ưu tiên, vẫn cấp số.
- 🐛: Khắc phục đăng ký bằng CCCD: bệnh nhân mới bấm Khám BHYT báo "Index was outside the bounds of the array" (dmphankhu trống); CCCD đã có thẻ BHYT báo FormatException (ngày thẻ dmthebhyt đổi chuỗi theo culture máy rồi ParseExact dd/MM/yyyy).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1090 (báo cáo: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/335)
- 📗: Không thay đổi cấu trúc CSDL; chỉ thêm dữ liệu danh mục current.dmphankhu khi bảng trống. Mô tả: [Mo-ta-loi-1090-kiosk-dang-ky-cccd-phan-khu.md](../../Mo-ta-he-thong/Ordinal/Mo-ta-loi-1090-kiosk-dang-ky-cccd-phan-khu.md)
- 📕: Mở kiosk -> quét CCCD bệnh nhân mới -> bấm Khám BHYT -> cấp số; quét CCCD đã có thẻ -> hiện Từ / Đến đúng ngày thẻ. BV chỉnh tên nút, cờ ưu tiên / BHYT trong danh mục phân khu.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1090/debug-image-ordinal-frmmainv2-dangky-cccd-phankhu.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1090/debug-image-ordinal-fullflow-kiosk-cccd-da-sua.png)

## [v.1.26.1031.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung cơ chế phân loại đơn giá, giabh, thành tiền, chênh lệch công khám chính xác theo đối tượng người bệnh (BHYT vs Thu phí) và loại hình khám (Khám thường vs Khám dịch vụ) tại Kios RegisterOrdinal.
- 🐛: Sửa lỗi RegisterOrdinal ghi sai đơn giá (70.000 thay vì 39.800) và phát sinh tiền chênh lệch sai quy định (30.200 đ) khi bệnh nhân BHYT đăng ký khám thường tại FrmChonPhongKham (Comment #51212).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1069#issuecomment-51212 (hdhiswork/LOI#1069)
- 📗: Mo-ta-he-thong/Ordinal/Mo-ta-loi-1069-ordinal-cong-kham-bhyt-kham-thuong.md
- 📕: 1. Chạy RegisterOrdinal, quét thẻ BHYT hoặc nạp BN đối tượng BHYT (01); 2. Chọn Khám thường (dichvu = 0), chọn phòng khám nội; 3. Xác nhận đăng ký và kiểm tra bảng current.chidinhcls: dongia = 39.800, giabh = 39.800, thanhtien = 39.800, chenhlech = 0; 4. Bác sĩ mở phòng khám ngoại trú không bị tính tiền chênh lệch 30.200 đ.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1069/debug-image-ordinal-frmchonphongkham-c51212-congkham-bhyt-khamthuong.png)

## [v.1.26.1029.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610290-NasDHSolutions.json)</sup></sup></sub>
- ✨: RegisterOrdinal - Chọn phòng khám: lưu đăng ký đúng trên máy định dạng số Việt Nam (tham số luongtt dạng "2,530,000").
- 🐛: Đăng ký khám thường / khám dịch vụ (thanh toán) báo FormatException "Input string was not in a correct format" (LOI #1069 comment #51057).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1069#issuecomment-51057 (hdhiswork/LOI#1069)
- 📗: FrmChonPhongKham.cs Insert: luongtt, ptramthu parse bằng decimal.Parse(..., NumberStyles.Number, CultureInfo.InvariantCulture) thay vì theo culture máy. Thực hiện theo mô tả [Mô tả lỗi 1069 - Ordinal công khám BHYT khám thường](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Ordinal/Mo-ta-loi-1069-ordinal-cong-kham-bhyt-kham-thuong.md)
- 📕: Không phát sinh cột mới. Giá 60.200 khám dịch vụ BHYT là tiền chênh lệch KH218 (100.000 - 39.800), giữ nguyên.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1069/debug-image-ordinal-frmchonphongkham-c51057-luongtt.png)

## [v.1.26.1028.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610281-NasDHSolutions.json)</sup></sup></sub>
- ✨: RegisterOrdinal - Chọn phòng khám: khám thường tính công khám theo đối tượng của người bệnh (BHYT -> công khám cấu hình cho BHYT).
- 🐛: Khám thường đối tượng BHYT ghi công khám CO17 (100.000) thay vì KH218 (39.800); lưu đăng ký báo invalid input syntax for type numeric "100000,000000" (LOI #1069).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1069 (hdhiswork/LOI#1069)
- 📗: FrmChonPhongKham.cs: getCongKham / Insert dùng GetDoiTuong(doiTuong) thay vì (dichvu == 1) ? doiTuong : "06"; chidinhcls.giabhdm truyền dạng số (bỏ + ""). Thực hiện theo mô tả [Mô tả lỗi 1069 - Ordinal công khám BHYT khám thường](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Ordinal/Mo-ta-loi-1069-ordinal-cong-kham-bhyt-kham-thuong.md)
- 📕: Không phát sinh cột mới. Khám dịch vụ giữ nguyên.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1069/debug-image-ordinal-frmchonphongkham-congkham-bhyt-luu.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1069/debug-image-ordinal-chidinhcls-kham-thuong-bhyt-kh218-thucte.png)

## [v.1.26.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12610280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đơn vị dùng KIOS QR (mã riêng dhkiosqr) vẫn mở được chức năng Bắt số thứ tự nhận thuốc khi máy cấu hình chọn chức năng này.
- 🐛: Cấu hình Bắt số thứ tự nhận thuốc nhưng mở lại phần mềm thì vào KIOS Vietinbank, không vào được chức năng (LOI #1068).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1068 (hdhiswork/LOI#1068)
- 📗: Program.cs Main: nhánh keyKiosQr đọc cấu hình máy Ordinal/loai trước, loai = 1 thì Application.Run(new FrmSTTQuayThuoc()), còn lại giữ KIOS (FrmVietTinBank / FrmMain_DKTPCT). Thực hiện theo mô tả [Mô tả lỗi 1068 - Ordinal bắt STT nhận thuốc khi dùng KIOS QR](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Ordinal/Mo-ta-loi-1068-ordinal-bat-stt-nhan-thuoc-kios-qr.md)
- 📕: Không phát sinh cột mới. Máy không chọn Bắt số thứ tự nhận thuốc vẫn chạy KIOS như cũ.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1068/debug-image-ordinal-loai1-frmsttquaythuoc.png)

## [v.1.26.0910.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12609100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12609100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12609100-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12609100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12609100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12609100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mở rộng option cho tham số bant.nhanbenh Cảnh báo (cho người dùng tùy chọn lưu hoặc hoặc không) #692
![](https://i.vgy.me/I2SRGN.png)
![](https://i.vgy.me/XhhSPs.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/692

## [v.1.26.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12609080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12609080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12609080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: KIOS chưa cảnh báo thẻ hết hạn.
![](https://i.vgy.me/qJHadf.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/547

## [v.1.26.0515.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12605150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12605150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12605150-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chuẩn hóa dữ liệu Unicode (NFC) trước khi lưu: Họ tên, địa chỉ, nơi công tác.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/851#issuecomment-27893

## [v.1.26.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Quét CCCD load mã BN khác so với Register #826
- 🐛: Do hiện tại khi quét CCCD ordinal đang dựa vào mã cccd để kiểm tra `current.dmbenhnhan` và lấy mabn, tuy nhiên có trường hợp `current.dmbenhnhan` có nhìu rows cùng mã cccd nhưng khác mabn nên lấy sai rows. 
- 🐛: Fix - Sau khi kiểm tra thông tuyến, dựa vào mã thẻ kiểm tra bảng `current.dmthebhyt` để lấy mabn
![](https://i.vgy.me/rJg1Pu.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/826

## [v.1.26.0416.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604162-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Trường hợp không kiểm tra được thông tuyến thì không cho nhận bệnh. Cảnh báo `Không kiểm tra được thông tuyến, Vui lòng ra quầy tiếp nhận để đăng ký`
- 🐛: bổ sung thêm điều kiện thẻ 'TE'
![](https://i.vgy.me/jpzbzN.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/547

## [v.1.26.0416.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604161-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Trường hợp không kiểm tra được thông tuyến thì không cho nhận bệnh. Cảnh báo `Không kiểm tra được thông tuyến, Vui lòng ra quầy tiếp nhận để đăng ký`
![](https://i.vgy.me/jpzbzN.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/547

## [v.1.26.0416.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bỏ chức năng kiểm tra mã quyền lợi theo đối tượng.
![](https://i.vgy.me/dJpOVc.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/762

## [v.1.26.0414.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604143-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604143-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604143-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cảnh báo khi quét thẻ đã hết hạn.
![](https://i.vgy.me/4RvL3J.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/547

## [v.1.26.0414.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604142-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cảnh báo khi quét thẻ đã hết hạn.
![](https://i.vgy.me/4RvL3J.gif)
- ☑: http://i.dh-his.com/hdhiswork/LOI/issues/547

## [v.1.26.0414.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - KIOS: Đăng ký nhận bệnh trước giờ kết thúc khám gần nhất #730
- 🐛: Chỉnh lại khi kiểm tra trong bảng `current.bnnoitru` chỉ kiểm tra theo điều kiện `mathe`
![](https://i.vgy.me/cJJ9wZ.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/730

## [v.1.26.0414.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - KIOS: Đăng ký nhận bệnh trước giờ kết thúc khám gần nhất #730
![](https://i.vgy.me/BIRpQ5.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/730

## [v.1.26.0413.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604131-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Chưa cảnh báo khi bệnh nhân nhận bệnh lần 2 theo tham số nhanbenhnlan #811
![](https://i.vgy.me/AcLcO6.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/811

## [v.1.26.0413.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - KIOS: Đăng ký nhận bệnh trước giờ kết thúc khám gần nhất
![](https://i.vgy.me/RxTAzM.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/730

## [v.1.26.0410.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604103-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604103-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604103-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Chưa cảnh báo khi bệnh nhân nhận bệnh lần 2 theo tham số nhanbenhnlan #811
- Trong cùng ngày, trường hợp thẻ BHYT đã có đăng ký bằng HIS Register, Prescription, thì khi đăng ký quét KIOS, KIOS mới bắt theo tham số nhanbenhnlan. Trường hợp thẻ BHYT, chưa có đăng ký bằng HIS (Register, Precription),thì khi đăng ký quét KIOS, KIOS sẽ không bắt theo tham số trên. Ví dụ: BN đăng ký lần 1 quét KIOS ra phiếu số thứ tự (STT), nhưng vô tình làm mất STT thì khi đăng ký quét lần 2 vẫn sẽ in lại STT bình thường!
![](https://i.vgy.me/lxd8AV.gif)
![](https://i.vgy.me/sfRPw9.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/811

## [v.1.26.0410.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604102-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604102-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604102-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Chưa cảnh báo khi bệnh nhân nhận bệnh lần 2 theo tham số nhanbenhnlan #811
![](https://i.vgy.me/QsL3ms.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/811

## [v.1.26.0410.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604101-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Chưa cảnh báo khi bệnh nhân nhận bệnh lần 2 theo tham số nhanbenhnlan #811 (push lại do không tải được)
![](https://i.vgy.me/kx4G7D.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/811

## [v.1.26.0410.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12604100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Chưa cảnh báo khi bệnh nhân nhận bệnh lần 2 theo tham số nhanbenhnlan #811
![](https://i.vgy.me/kx4G7D.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/811

## [v.1.26.0327.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603271-NasDHSolutions.json)</sup></sup></sub>
(Không tải được nên push lại)
- 🐛: Lỗi - KIOS: Thẻ có check hỗ trợ chi phí vân chuyển => trường vanchuyen trong current.psdangky ghi nhận chưa đúng #797
![](https://files.catbox.moe/gy9rg4.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/797

## [v.1.26.0327.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Thẻ có check hỗ trợ chi phí vân chuyển => trường vanchuyen trong current.psdangky ghi nhận chưa đúng #797
![](https://files.catbox.moe/gy9rg4.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/797

## [v.1.26.0302.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603021-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Mã thẻ không tồn tại trong danh mục KIOS vẫn cho đăng ký nhận bệnh #762
![](https://i.vgy.me/C9XB3t.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/762

## [v.1.26.0302.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12603020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Mã thẻ không tồn tại trong danh mục KIOS vẫn cho đăng ký nhận bệnh #762
- ✨: kiểm tra theo mã quyền lợi nếu không tìm thấy mã thẻ theo đối tượng
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/762

## [v.1.26.0226.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12602262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12602262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12602262-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Mã thẻ không tồn tại trong danh mục KIOS vẫn cho đăng ký nhận bệnh #762
![](https://i.vgy.me/Z3Qrvv.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/762

## [v.1.26.0226.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12602261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12602261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12602261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Quét KIOS kiểm tra thêm trường hợp Họ tên bệnh nhân (ko tải được nên push lại)
-  Nếu khác thông tin Họ tên, ngày sinh thì cảnh báo để khách hàng vào nơi tiếp nhận xử lý.
![](https://i.vgy.me/HyxtRr.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/760

## [v.1.26.0226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12602260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12602260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12602260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - KIOS: Quét KIOS kiểm tra thêm trường hợp Họ tên bệnh nhân
-  Nếu khác thông tin Họ tên, ngày sinh thì cảnh báo để khách hàng vào nơi tiếp nhận xử lý.
![](https://i.vgy.me/HyxtRr.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/760

## [v.1.26.0123.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601232-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: Bệnh nhân thu phí đăng ký nhiều lần trong ngày phần mềm không lấy số thứ tự cũ
![](https://i.vgy.me/76w3OJ.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/712

## [v.1.26.0123.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601231-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: BV Trà Cú: Quét CCCD hết hạn thẻ BHYT phần mềm ghi nhận số CCCD vào mã thẻ BHYT #709
- 🐛: Bệnh nhân BHYT ghi nhân sai psdangky.macc
![](https://i.vgy.me/kZMOKN.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/709

## [v.1.26.0123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: BV Trà Cú: Quét CCCD hết hạn thẻ BHYT phần mềm ghi nhận số CCCD vào mã thẻ BHYT #709
- 🐛: Bệnh nhân thu phí phần mềm vẫn ghi nhận psdangky.macc
- 🐛: Bệnh nhân thu phí phần mềm ghi nhận thiếu psdangky.dvtuoi
![](https://i.vgy.me/1afPBw.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/709

## [v.1.26.0122.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601222-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: BV Trà Cú: Quét CCCD hết hạn thẻ BHYT phần mềm ghi nhận số CCCD vào mã thẻ BHYT #709.
- 🐛: Bệnh nhân thu phí đã không ghi nhận thông tin số CCCD vào mã thẻ BHYT nhưng bệnh nhân BHYT ghi nhận sai mã thẻ BHYT.
- 🐛: Bệnh nhân thu phí: chidinhcls công khám còn ghi nhận sai mã thẻ, psdangky còn ghi nhận ngày bắt đầu - kết thút thẻ và mã chữ cái (macc).
![](https://i.vgy.me/YE8etI.png)
![](https://i.vgy.me/v3vknC.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/709

## [v.1.26.0122.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601221-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: BV Trà Cú: Quét CCCD hết hạn thẻ BHYT phần mềm ghi nhận số CCCD vào mã thẻ BHYT #709
![](https://i.vgy.me/6ZOHK8.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/709

## [v.1.26.0122.0]()
- 🐛: Lỗi - Ordinal: BV Trà Cú: Quét CCCD hết hạn thẻ BHYT phần mềm ghi nhận số CCCD vào mã thẻ BHYT #709
![](https://i.vgy.me/6ZOHK8.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/709

## [v.1.26.0121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: BV Trà Cú: Quét CCCD hết hạn thẻ BHYT phần mềm ghi nhận số CCCD vào mã thẻ BHYT #709
![](https://i.vgy.me/PF4jcO.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/709

## [v.1.26.0120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: BV Trà Cú: Quét đăng ký nhiều lần (CCCD, MABN, thẻ BHYT) phần mềm tự đăng ký phòng khám đầu tiên #694
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/694

## [v.1.26.0110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal: BV Trà Cú: Tự động In số thứ tự khám khi chọn phòng bỏ qua thao tác bấm 'Lấy số thứ tự', 'Thanh toán' #639
![](https://i.vgy.me/YzNklL.png)
![](https://i.vgy.me/cJZvDe.gif)
![](https://i.vgy.me/JR7DQs.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/639

## [v.1.26.0109.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601092-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal: BV Trà Cú: Âm thanh mời bệnh nhân vào phòng khám số sau khi đăng ký #631
- ✨: Đề nghị khi có thông báo có câu `Vui lòng ra quầy tiếp nhận đăng ký` thì cho đọc file dangkythatbai.wav để bệnh nhân dễ nhận biết.
![](https://i.vgy.me/DlAKY3.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/631

## [v.1.26.0109.1]()
- ✨: Yêu cầu - Ordinal: BV Trà Cú: Âm thanh mời bệnh nhân vào phòng khám số sau khi đăng ký,... #631
- ✨: Đề nghị khi có thông báo có câu "Vui lòng ra quầy tiếp nhận đăng ký" thì cho đọc file dangkythatbai.wav để bệnh nhân dễ nhận biết.
![](https://i.vgy.me/DlAKY3.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/631

## [v.1.26.0109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal Bổ sung chức năng Login vào module mới cho lấy số thứ tự #621
- 🐛: Chưa ghi nhận đúng tài khoản đăng nhập vào bảng psdangky.
![](https://i.vgy.me/UjEHOS.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/621

## [v.1.26.0108.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601082-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Cùng chuổi CCCD quét tại Register thì ghi nhận được đối tượng BHYT nhưng Quét tại Ordinal thì ghi nhận đối tượng Thu phí
![](https://i.vgy.me/VFip44.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/621

## [v.1.26.0108.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601081-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Quét CCCD báo lỗi khi lấy số thứ tự. ( Quét mã bệnh nhân thì được )
- 🐛: Tăng thời gian nghĩ khi đọc giữa 2 đoạn âm thanh.
![](https://i.vgy.me/a8g0bu.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/625

## [v.1.26.0108.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Quét CCCD báo lỗi khi lấy số thứ tự. ( Quét mã bệnh nhân thì được )
![](https://i.vgy.me/a8g0bu.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/631

## [v.1.26.0106.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601062-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal: BV Trà Cú: Âm thanh mời bệnh nhân vào phòng khám số sau khi đăng ký,... #631
![](https://i.vgy.me/dJWzjB.png)
![](https://i.vgy.me/j8MZPh.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/631

## [v.1.26.0106.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal Bổ sung chức năng Login vào module mới cho lấy số thứ tự #621
[Mô tả bổ sung tham số](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-bo-sung-tham-so-cau-hinh-chuc-nang-dang-nhap-tren-kios.md)
![](https://i.vgy.me/zWJo4m.png)
![](https://images-worker.tlt34.workers.dev/i/019b9225-cb80-765b-8cbc-baa321af5e9c)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/621

## [v.1.26.0106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal Bổ sung chức năng Login vào module mới cho lấy số thứ tự #621
[Mô tả bổ sung tham số](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-bo-sung-tham-so-cau-hinh-chuc-nang-dang-nhap-tren-kios.md)
![](https://i.vgy.me/zWJo4m.png)
![](https://images-worker.tlt33.workers.dev/i/019b920e-df32-7f46-bde8-149f2f1b28ac)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/621

## [v.1.26.0105.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal: BV Trà Cú: Tự động hiển thị danh sách phòng khám cho người đăng ký chọn sau khi kiểm tra thông tuyến thành công nếu không có lỗi #625
![](https://i.vgy.me/FjFbwU.png)
![](https://i.vgy.me/kuD9SV.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/625

## [v.1.26.0105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12601050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: Load hạn thẻ khi quét KIOS
![](https://i.vgy.me/MNHpWY.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/678

## [v.1.25.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chỉnh thông tin độ tuổi tối đa, KIOS không hiển thị thông tin phòng
![](https://i.vgy.me/5jDDaD.png)
- 🐛: `psdangdy.hanbv` ghi nhận NUll.
![](https://i.vgy.me/5jDDaD.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/598

## [v.1.25.1224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512241-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Mất thông tin phòng khám - KIOS không hiển thị Phòng khám 05
- 🐛: Bệnh nhân quét lại lần 2 báo lỗi phần mềm
![](https://i.vgy.me/TseXqG.png)
- 🐛: Phiếu thứ tự chưa load được tên phòng. Bệnh nhân không biết phải chờ ở phòng khám nào
![](https://i.vgy.me/L5VYe1.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/598

## [v.1.25.1224.0]()
- 🐛: Mất thông tin phòng khám - KIOS không hiển thị Phòng khám 05
- 🐛: Bệnh nhân quét lại lần 2 báo lỗi phần mềm
![](https://i.vgy.me/TseXqG.png)
- 🐛: Phiếu thứ tự chưa load được tên phòng. Bệnh nhân không biết phải chờ ở phòng khám nào
![](https://i.vgy.me/L5VYe1.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/598

## [v.1.25.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - KIOS TTYT Khu vực Đức Linh
![](https://i.vgy.me/IwntkX.png)
[Mô tả](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-bo-sung-chuc-nang-cau-hinh-hien-thi-phong-kham.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/598

## [v.1.25.1216.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512161-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi không nhận được text khi quét bằng máy quét
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/660

## [v.1.25.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chuổi quét hiển thị địa chỉ 2 cấp tại Kiosk và thêm vào dữ liệu bị sai
![](https://i.vgy.me/t4UBqb.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/660

## [v.1.25.1215.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512152-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát sinh lỗi khi bệnh nhân quét nhiều lần trong ngày và chọn nhiều phòng khám Ordinal vẫn in stt mới
![](https://i.vgy.me/dGXXzr.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/660

## [v.1.25.1215.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512151-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal ghi nhận sai mã thẻ khi quét bằng thẻ BHYT
- 🐛: Chưa ghi nhận được ngày 5 năm liên tục khi bệnh nhân đăng ký ngoài Kiosk
![](https://i.vgy.me/WMFKKi.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/660

## [v.1.25.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal ghi nhận sai mã thẻ khi quét bằng thẻ BHYT
- 🐛: Bệnh nhân quét nhiều lần trong ngày và chọn nhiều phòng khám Ordinal không chặn được.
- 🐛: Bảng dmthebhyt ghi nhận nhiều dòng cùng một mã thẻ và NHIỀU mã bệnh nhân.
- 🐛: Không lấy được mã bệnh nhân cũ khi quét bằng thẻ BHYT khi cùng mã thẻ BHYT và còn hạn dùng
![](https://i.vgy.me/U9su3b.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/660

## [v.1.25.1211.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512111-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal ghi nhận sai mã thẻ khi quét bằng thẻ BHYT (Push lại)
- ✨: Clear thông tin tại text (Quét thẻ BHYT/CCCD) trước mới nhận giá trị mới.
![](https://i.vgy.me/3uNzyP.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/660

## [v.1.25.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal ghi nhận sai mã thẻ khi quét bằng thẻ BHYT
- ✨: Clear thông tin tại text (Quét thẻ BHYT/CCCD) trước mới nhận giá trị mới.
![](https://i.vgy.me/3uNzyP.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/660

## [v.1.25.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12512100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi Ordinal ghi nhận sai địa chỉ 2 cấp khi quét CCCD #659
- ✨: Không cho tác động vào ô text sau khi đã quét xong
![](https://i.vgy.me/PRpIZF.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/659

## [v.1.25.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511280-NasDHSolutions.json)</sup></sup></sub>
- 📕: Bổ sung kiểm tra trước nếu địa chỉ hiện tại là 2 cấp thì không gọi function getmaxa() nữa.
- 📕: Fix lỗi trường hợp function getmaxa() trả ra địa chỉ 2 cấp thì không lấy được tên xã, tỉnh.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/634

## [v.1.25.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Treatment: Giao diện TK Tổng hợp chưa load được mã nơi đăng ký ban đầu
- 🐛: Bệnh nhân nhận bệnh thông qua quét KIOS. Sau đó xử trí nhập viện. Treatment -> TK Tổng hợp chưa load được mã nơi đăng ký ban đầu.
![](https://i.vgy.me/zqb5fm.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/641

## [v.1.25.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal ghi nhận thiếu tên xã, tên tỉnh chổ địa chỉ khi quét CCCD #634
- ✨: Bổ sung lưu `maloaigiayto` đối với trường hợp quét cccd
![](https://i.vgy.me/qkn0HZ.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/634

## [v.1.25.1117.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511173-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511173-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511173-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: KIOS ĐKTP chưa load hết địa chỉ 2 cấp
- 🐛: Fix lỗi không lấy được maxa đối với một số trường hợp đã map địa chỉ 2 cấp
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/623

## [v.1.25.1117.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511172-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511172-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511172-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: KIOS ĐKTP chưa load hết địa chỉ 2 cấp #623
![](https://i.vgy.me/nAOksv.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/623

## [v.1.25.1117.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511171-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: KIOS ĐKTP chưa load hết địa chỉ 2 cấp #623
![](https://i.vgy.me/nAOksv.png)
- ☑: http://i.dh-his.com/hdhiswork/LOI/issues/623

## [v.1.25.1117.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: KIOS ĐKTP chưa load hết địa chỉ 2 cấp #623
![](https://i.vgy.me/nAOksv.png)
- ☑: http://i.dh-his.com/hdhiswork/LOI/issues/623

## [v.1.25.1112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Ordinal load sai hạn thẻ BHYT
![](https://i.vgy.me/GwdezE.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/548

## [v.1.25.1110.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511101-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal cho phép cấu hình tài khoản thông tuyến tại Kiosk và một số tính năng khác 
- ✨: Thêm chức năng cấu hình độ tuổi khám bệnh, số lượt đăng ký tại Ordinal
- ✨: khi quét thẻ BHYT hoặc CCCD nếu là bệnh nhân có đăng ký thông tin trước đó thì hỗ trợ lấy lại các thông tin cũ như: Nghế nghiệp, dân tộc, Quan hệ, Họ tên người quan hệ.
![](https://i.vgy.me/jhBoC7.png)
![](https://i.vgy.me/sKecwP.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/554

## [v.1.25.1110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: BV Da Liễu bổ sung thêm thông tin khi quét CCCD tại KIOS lấy số thứ tự lại quầy tiếp nhận 
- ✨: Cập nhật lại cccd và ngày cấp trong `current.dmbenhnhan` khi bắt số thứ tự đối với bệnh nhân đã từng khám tại bệnh viện 
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/548

## [v.1.25.1107.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Register: BV Da Liễu bổ sung thêm thông tin khi quét CCCD tại KIOS lấy số thứ tự lại quầy tiếp nhận 
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/548

## [v.1.25.1107.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511070-NasDHSolutions.json)</sup></sup></sub>
- Lỗi không tải được module nên push lại
✨: Yêu cầu - Ordinal cho phép cấu hình tài khoản thông tuyến tại Kiosk và một số tính năng khác
✨: Bổ sung tham số cấu hình tài khoản kiểm tra thông tuyến trên kios
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/554

## [v.1.25.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal cho phép cấu hình tài khoản thông tuyến tại Kiosk và một số tính năng khác
- ✨: Bổ sung tham số cấu hình tài khoản kiểm tra thông tuyến trên kios
![](https://i.vgy.me/7IGbGB.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/554

## [v.1.25.1104.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511041-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix- khi quét thẻ nếu không có địa chỉ, nhưng trong dữ liệu có lưu mã xã 2 cấp thì lấy địa chỉ dựa theo mã xã
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12511040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi chưa lấy được thông tin mã nghề và mã dân tộc
![](https://i.vgy.me/Ucm9Iz.png)
- 🐛: Fix lỗi - Khi không lấy được địa chỉ 2 cấp thì gán địa chỉ hiện tại vào, tránh tình trạng báo không tìm thấy địa chỉ.
![](https://i.vgy.me/14V1B7.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1031.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Fix lỗi thông báo không tìm thấy tỉnh, xã
![](https://i.vgy.me/6mbu3J.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1030.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510302-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Thêm cảnh báo trường hợp trống mã xã
![](https://i.vgy.me/Qjz9AA.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1030.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510301-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Thêm cảnh báo trường hợp trống mã xã
![](https://i.vgy.me/qEeUWw.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1030.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510300-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi mất địa chỉ khi đăng ký
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1029.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510291-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau)
- ✨: Bổ sung ô hiển thị địa chỉ 2 cấp
![](https://i.vgy.me/UhgZQu.png)
- 🐛: Fix lỗi cấu hình số lượt đăng ký tối đa
- 🐛: thay đổi giao diện form check viện phí
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1029.0]()
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau) \
- ✨: Bổ sung ô hiển thị địa chỉ 2 cấp
![](https://i.vgy.me/UhgZQu.png)
- 🐛: Fix lỗi cấu hình số lượt đăng ký tối đa
- 🐛: thay đổi giao diện form check viện phí
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1028.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510286-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510286-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510286-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau) 
- ✨: Khi bấm vào chọn Phòng khám hiển thị số thứ tự hiện tại đã cấp và số thứ tự đã phục vụ (stt đã khám) tại phòng khám đó
![](https://files.catbox.moe/k68zhr.png)
- ✨: Cho phép cấu hình số lượng đăng ký khám theo phòng.
![](https://files.catbox.moe/tqggqm.png)
- ✨: Cấu hình theo độ tuổi đăng ký vào phòng khám.
![](https://files.catbox.moe/x5ucmr.png)
- ✨: Bổ sung nút Tra cứu giá viện phí.
![](https://files.catbox.moe/80fqfg.png)
- ✨: Bổ sung nút Tra cứu thông tin bệnh nhân
![](https://files.catbox.moe/u7e5j0.png)
- ✨: Bổ sung nút khảo sát sự hài lòng của khách hàng (Feedbacks)
![](https://files.catbox.moe/nmtsim.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1028.5]()
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau) 
- ✨: Khi bấm vào chọn Phòng khám hiển thị số thứ tự hiện tại đã cấp và số thứ tự đã phục vụ (stt đã khám) tại phòng khám đó
![](https://files.catbox.moe/k68zhr.png)
- ✨: Cho phép cấu hình số lượng đăng ký khám theo phòng.
![](https://files.catbox.moe/tqggqm.png)
- ✨: Cấu hình theo độ tuổi đăng ký vào phòng khám.
![](https://files.catbox.moe/x5ucmr.png)
- ✨: Bổ sung nút Tra cứu giá viện phí.
![](https://files.catbox.moe/80fqfg.png)
- ✨: Bổ sung nút Tra cứu thông tin bệnh nhân
![](https://files.catbox.moe/u7e5j0.png)
- ✨: Bổ sung nút khảo sát sự hài lòng của khách hàng (Feedbacks)
![](https://files.catbox.moe/nmtsim.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1028.4]()
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau) 
- ✨: Khi bấm vào chọn Phòng khám hiển thị số thứ tự hiện tại đã cấp và số thứ tự đã phục vụ (stt đã khám) tại phòng khám đó
![](https://files.catbox.moe/k68zhr.png)
- ✨: Cho phép cấu hình số lượng đăng ký khám theo phòng.
![](https://files.catbox.moe/tqggqm.png)
- ✨: Cấu hình theo độ tuổi đăng ký vào phòng khám.
![](https://files.catbox.moe/x5ucmr.png)
- ✨: Bổ sung nút Tra cứu giá viện phí.
![](https://files.catbox.moe/80fqfg.png)
- ✨: Bổ sung nút Tra cứu thông tin bệnh nhân
![](https://files.catbox.moe/u7e5j0.png)
- ✨: Bổ sung nút khảo sát sự hài lòng của khách hàng (Feedbacks)
![](https://files.catbox.moe/nmtsim.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1028.3]()
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau) 
- ✨: Khi bấm vào chọn Phòng khám hiển thị số thứ tự hiện tại đã cấp và số thứ tự đã phục vụ (stt đã khám) tại phòng khám đó
![](https://files.catbox.moe/k68zhr.png)
- ✨: Cho phép cấu hình số lượng đăng ký khám theo phòng.
![](https://files.catbox.moe/tqggqm.png)
- ✨: Cấu hình theo độ tuổi đăng ký vào phòng khám.
![](https://files.catbox.moe/x5ucmr.png)
- ✨: Bổ sung nút Tra cứu giá viện phí.
![](https://files.catbox.moe/80fqfg.png)
- ✨: Bổ sung nút Tra cứu thông tin bệnh nhân
![](https://files.catbox.moe/u7e5j0.png)
- ✨: Bổ sung nút khảo sát sự hài lòng của khách hàng (Feedbacks)
![](https://files.catbox.moe/nmtsim.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1028.2]()
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau) 
- ✨: Khi bấm vào chọn Phòng khám hiển thị số thứ tự hiện tại đã cấp và số thứ tự đã phục vụ (stt đã khám) tại phòng khám đó
![](https://files.catbox.moe/k68zhr.png)
- ✨: Cho phép cấu hình số lượng đăng ký khám theo phòng.
![](https://files.catbox.moe/tqggqm.png)
- ✨: Cấu hình theo độ tuổi đăng ký vào phòng khám.
![](https://files.catbox.moe/x5ucmr.png)
- ✨: Bổ sung nút Tra cứu giá viện phí.
![](https://files.catbox.moe/80fqfg.png)
- ✨: Bổ sung nút Tra cứu thông tin bệnh nhân
![](https://files.catbox.moe/u7e5j0.png)
- ✨: Bổ sung nút khảo sát sự hài lòng của khách hàng (Feedbacks)
![](https://files.catbox.moe/nmtsim.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1028.1]()
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau) 
- ✨: Khi bấm vào chọn Phòng khám hiển thị số thứ tự hiện tại đã cấp và số thứ tự đã phục vụ (stt đã khám) tại phòng khám đó
![](https://files.catbox.moe/k68zhr.png)
- ✨: Cho phép cấu hình số lượng đăng ký khám theo phòng.
![](https://files.catbox.moe/tqggqm.png)
- ✨: Cấu hình theo độ tuổi đăng ký vào phòng khám.
![](https://files.catbox.moe/x5ucmr.png)
- ✨: Bổ sung nút Tra cứu giá viện phí.
![](https://files.catbox.moe/80fqfg.png)
- ✨: Bổ sung nút Tra cứu thông tin bệnh nhân
![](https://files.catbox.moe/u7e5j0.png)
- ✨: Bổ sung nút khảo sát sự hài lòng của khách hàng (Feedbacks)
![](https://files.catbox.moe/nmtsim.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1028.0]()
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau) 
- ✨: Khi bấm vào chọn Phòng khám hiển thị số thứ tự hiện tại đã cấp và số thứ tự đã phục vụ (stt đã khám) tại phòng khám đó
![](https://files.catbox.moe/k68zhr.png)
- ✨: Cho phép cấu hình số lượng đăng ký khám theo phòng.
![](https://files.catbox.moe/tqggqm.png)
- ✨: Cấu hình theo độ tuổi đăng ký vào phòng khám.
![](https://files.catbox.moe/x5ucmr.png)
- ✨: Bổ sung nút Tra cứu giá viện phí.
![](https://files.catbox.moe/80fqfg.png)
- ✨: Bổ sung nút Tra cứu thông tin bệnh nhân
![](https://files.catbox.moe/u7e5j0.png)
- ✨: Bổ sung nút khảo sát sự hài lòng của khách hàng (Feedbacks)
![](https://files.catbox.moe/nmtsim.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1027.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal hoàn thiện chức năng Kiosk thông minh theo yêu cầu TTYT Phước Long (Cà Mau)
- 🐛: Fix lỗi khi không kiểm tra thông tuyến thì không lấy được thông tin thẻ từ chuỗi quét
![](https://i.vgy.me/gXjBw6.gif)
- ✨: Khi bấm vào chọn Phòng khám hiển thị số thứ tự hiện tại đã cấp và số thứ tự đã phục vụ (stt đã khám) tại phòng khám đó
![](https://i.vgy.me/0Mg1qp.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/534

## [v.1.25.1022.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi ghi nhận sai mã bệnh nhân
![](https://i.vgy.me/lTykUk.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/524

## [v.1.25.1010.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal cảnh báo Bệnh nhân có điều trị nội trú, Bệnh án ngoại trú theo đợt , theo ngày khi Quét CCCD, Thẻ BHYT. Toa thuốc #511
![](https://i.vgy.me/UgfKf7.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/511

## [v.1.25.1008.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510081-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi Quét thẻ không lấy đủ thông tin
![](https://i.vgy.me/86IFAI.gif)
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: KIOS BV ĐKTP Cần Thơ quét thẻ BHYT load sai mã bệnh viện đăng ký
![](https://i.vgy.me/JTroUY.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/552

## [v.1.25.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal: Kiểm tra thông tuyến khi quét KIOS bằng toa thuốc
![](https://i.vgy.me/r7OJSo.png)
- 🐛: Lỗi - Ordinal: KIOS BV ĐKTP Cần Thơ quét thẻ BHYT load sai mã bệnh viện đăng ký
![](https://i.vgy.me/42mLvY.png)
- ✨: Tự động lấy hạn dùng củ của thẻ nếu hạn dùng vẫn còn giá trị sử dụng 
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/500
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/552

## [v.1.25.1006.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510064-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510064-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510064-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: KIOS ĐKTP Cần Thơ quét toa thuốc #547
- 🐛: Cập nhật lại thông báo đối với trường hợp quét toa thuốc - thẻ bhyt hết hạn
![](https://i.vgy.me/FeloPa.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/547

## [v.1.25.1006.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510063-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510063-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510063-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - Lấy số tháng tổi của đối tượng trẻ em giống với register
![](https://i.vgy.me/kxGZeE.png)
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.1006.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510062-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi trường hợp ghi nhận sai tuổi đối với đối tượng trẻ em
![](https://i.vgy.me/dSMwJi.png)
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.1006.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Trường hợp thẻ BHYT hết hạn -> Chuyển thành đối tượng thu phí
- ✨: Trường hợp ngày bắt đầu của thẻ BHYT lớn hơn ngày hiện tại -> chuyển thành đối tượng thu phí
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: KIOS ĐKTP Cần Thơ quét toa thuốc #547
- 🐛: Hiện tại khi đăng ký nhận bệnh bằng KIOS thông qua quét mã vạch trên toa thuốc. Một số trường hợp thông tin thẻ BHYT của người bệnh đã hết hạn, KIOS có cảnh báo nhưng vẫn có thể chọn vào phòng khám được -> Hồ sơ bị xuất toán!
![](https://i.vgy.me/SHa8HA.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/547

## [v.1.25.1004.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510042-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung chức năng lấy thông tin từ data khi quét CCCD nhưng không kiểm tra thông tuyến.
![](https://i.vgy.me/pn8KZW.png)
- 🐛: Fix - phát sinh lỗi khi ấn chọn lấy số thứ tự.
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.1004.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510041-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - phát sinh lỗi khi ấn chọn lấy số thứ tự.
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.1004.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - phát sinh lỗi khi ấn chọn lấy số thứ tự.
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.1002.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12510020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật KIOS có hỗ trợ ánh xạ địa chỉ 3 cấp thành 2 cấp để dữ liệu XML được chính xác (Lưu maxa trong current.dmbenhnhan là idxa theo 2 cấp).
- ✨: Thêm option trên KIOS để khách hàng lựa chọn áp dụng: chọn lấy địa chỉ theo thông tin thông tuyến hoặc theo địa chỉ 2 cấp mới
![](https://i.vgy.me/jAfT68.png)
![](https://i.vgy.me/bkKONf.png)
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.0930.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509303-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509303-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509303-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - phát sinh lỗi khi ấn chọn lấy số thứ tự.
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.0930.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509302-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - trùng mabn bảng psdangky.
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.0930.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509301-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - trùng mabn bảng psdangky.
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.0930.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509300-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - trùng mabn bảng psdangky.
- ✨: Ghi nhận `dvtuoi = 2` đối với trẻ e
![](https://i.vgy.me/wOxgwg.png)
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.0928.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - Quét CCCD ghi nhận sai cột bhxh bảng dmbenhnhan.
- ✨: Quét CCCD ghi nhận thêm cột quetcccd.psdangky=1
- ✨: Thứ tự ưu tiên ghi nhận thông tin vào bảng psdangky như sau để hạn chế sai địa chỉ khi gởi cổng giám định BHYT.
Trường hợp kiểm tra được thông tuyến 
-	Khi quét CCCD mà trong bảng dmbenhnhan CÓ tồn tại số CCCD, thông tin thẻ BHYT đúng theo thông tuyến (Ngoại trừ địa chỉ) thì ưu tiên lấy thông tin dữ liệu Bệnh viện và Xét tiếp nếu maxa.dmbenhnhan != id.dmxa4750 thì set maxa.dmbenhnhan=rỗng (Các trường hợp này Presscription không cho khám người dùng sẽ tự điều chỉnh địa chỉ)
-	Khi quét CCCD mà trong bảng dmbenhnhan KHÔNG tồn tại số CCCD thì sẽ dò tiếp mã thẻ BHYT từ bản dmthebhyt  nếu CÓ thì ưu tiên lấy thông tin dữ liệu Bệnh viện. Xét tiếp nếu maxa.dmbenhnhan != id.dmxa4750 thì set maxa.dmbenhnhan=rỗng
 	Trường hợp không kiểm tra được thông tuyến 
-	Khi quét CCCD , Quét Thẻ BHYT mà trong bảng dmbenhnhan CÓ tồn tại số CCCD và bảng dmthebhyt có tồn tại mã thẻ BHYT thì ưu tiên lấy thông tin dữ liệu Bệnh viện. Xét tiếp nếu maxa.dmbenhnhan != id.dmxa4750 thì set maxa.dmbenhnhan=rỗng (Các trường hợp này Presscription không cho khám người dùng sẽ tự điều chỉnh địa chỉ)
-	Các trường hợp khác chuyển về đối tượng thu phí và lấy thông tin từ thẻ được quét
![](![](https://i.vgy.me/YpKnHW.png))
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.0926.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509260-NasDHSolutions.json)</sup></sup></sub>
- ✨: danh sách phòng sắp xếp theo sophong
- ✨: chỉnh sửa lại tiền công khám đối với đối tượng trẻ em
![](![](https://i.vgy.me/YpKnHW.png))
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.0925.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509252-NasDHSolutions.json)</sup></sup></sub>
- ✨: TK - Triển khai KIOS thông minh - BV Phước Long (Bạc Liêu) 
- 🐛: Fix lỗi set sai đối tượng
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.1.25.0925.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509251-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal: KIOS bệnh viện Đa Khoa TPCT #428
- ✨: Bổ sung cảnh báo khi thẻ đã hết hạn sử dụng
![](https://i.vgy.me/7Mqz4W.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/428

## [v.1.25.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal: KIOS bệnh viện Đa Khoa TPCT
- ✨: Bổ sung param `madt` và `tendt`
![](https://i.vgy.me/WFfC9V.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/428

## [v.1.25.0923.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509231-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal: KIOS bệnh viện Đa Khoa TPCT
- ✨: Đối với thẻ đã báo giảm - thông báo 'Thẻ đã báo giảm. Vui lòng ra quầy tiếp nhận để đăng ký' và đồng thời xóa thông tin trên form.
- ✨: Bổ sung thêm nút Xóa thông tin để người dùng có thể clear được thông tin trên form và quét lại !
![](https://i.vgy.me/rboJ7M.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/428

## [v.1.25.0923.0]()
- ✨: Yêu cầu - Ordinal: KIOS bệnh viện Đa Khoa TPCT
- ✨: Đối với thẻ đã báo giảm - thông báo "Thẻ đã báo giảm. Vui lòng ra quầy tiếp nhận để đăng ký" và đồng thời xóa thông tin trên form.
- ✨: Bổ sung thêm nút Xóa thông tin để người dùng có thể clear được thông tin trên form và quét lại !
![](https://i.vgy.me/rboJ7M.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/428

## [v.1.25.0918.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509184-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509184-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509184-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Ordinal Ghi nhận sai: cột mã số CCCD lại gán vào cột mã thẻ BHYT khi quét bằng mã QR CCCD
- ✨: Bổ sung trường hợp Khi không Kiểm tra thông tuyến được thì cập nhật địa chỉ và Giới tính theo CCCD. Hiện tại chưa cập nhật được địa chỉ, Giới tính lấy sai
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0918.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509183-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509183-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509183-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Ordinal Ghi nhận sai: cột mã số CCCD lại gán vào cột mã thẻ BHYT khi quét bằng mã QR CCCD
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0918.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509182-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509182-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509182-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test8
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0918.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509181-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test7
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0918.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test6
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0917.7]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509177-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509177-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509177-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test5
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0917.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509176-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509176-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509176-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test4
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0917.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509175-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509175-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509175-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test3
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0917.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509174-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509174-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509174-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test2
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0917.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509173-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509173-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509173-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0917.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509172-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509172-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509172-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal Ghi nhận sai: cột mã số CCCD lại gán vào cột mã thẻ BHYT khi quét bằng mã QR CCCD
- ✨: Khi Quét CCCD nếu có thông tuyến sẽ ưu tiên lấy thông tin bệnh nhân tự cổng BHYT, Nếu Quét CCCD không kiểm tra thông tuyến được thì dùng mã số CCCD lấy thông tin bệnh nhân từ dữ liệu, Nếu dùng số CCCD mà không lấy được thông tin từ dữ liệu được thì mới set rỗng cột Mã thẻ BHYT
![](https://i.vgy.me/6wyoMp.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0917.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509171-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal Ghi nhận sai: cột mã số CCCD lại gán vào cột mã thẻ BHYT khi quét bằng mã QR CCCD
- 🐛: Trường hợp không thể check thông tuyến thì để thẻ BHYT = rỗng
![](https://i.vgy.me/8mwEy5.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0917.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12509170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal Ghi nhận sai: cột mã số CCCD lại gán vào cột mã thẻ BHYT khi quét bằng mã QR CCCD
![](https://i.vgy.me/tQMppM.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/523

## [v.1.25.0826.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Ordinal: KIOS Bệnh viện Đa khoa TPCT
![](https://i.vgy.me/NchRi3.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/470

## [v.1.25.0812.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - KIOS Bệnh viện Đa Khoa Thành phố Cần Thơ #403
![](https://i.vgy.me/odeEJN.gif);
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/403

## [v.1.25.0805.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - KIOS Bệnh viện Đa Khoa Thành phố Cần Thơ
- ✨: Trường hợp nếu là thẻ trái tuyến (Đối tượng thu phí) thì khi lần đầu đến khám vẫn cho đăng ký nhận bệnh tại KIOS bình thường (Không thông báo ra quầy nhận bệnh)
![](https://i.vgy.me/ZD8jD6.png)
- ✨: Đối tượng Thu Phí không cần hiển thị thông tin thẻ BHYT.
![](https://i.vgy.me/bFyGdm.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/386

## [v.1.25.0804.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12508040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - KIOS Bệnh viện Đa Khoa Thành phố Cần Thơ
- ✨: Khi đăng ký nhận bệnh tại KIOS (Quét CCCD, quét thẻ BHYT). Khi load được thẻ BHYT nếu là cùng tuyến và bệnh nhân lần đầu tiên đến khám (chưa có thông tin trong dữ liệu) -> Thông báo bệnh nhân Vui lòng ra quầy tiếp nhận để đăng ký
![](https://i.vgy.me/cU4QBg.png)
- ✨: Khi đăng ký nhận bệnh tại KIOS (Quét CCCD, quét thẻ BHYT). Khi load được thẻ BHYT nếu là trái tuyến (Đối tượng Thu phí). Thì không hiển thị thông tin thẻ BHYT, hạn thẻ, nơi đăng ký trên phần mềm khám chữa bệnh. (Hiển thị như đối tượng thu phí)
![](https://i.vgy.me/gLzSwP.png)
- ✨: Khi đăng ký nhận bệnh tại KIOS (Quét CCCD, quét thẻ BHYT), cập nhật mặc định sẵn các trường:
		- QG: Việt Nam
		- Dân tộc: 01 - Kinh
		- Tôn giáo: 01 - Không có
		- Nghề nghiệp: 99 - Loại khác
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/386

## [v.1.25.0709.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12507090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12507090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12507090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Ghi nhận sai cột `tienthu` bảng `current.psdangky`
- 🐛: Chưa ghi nhận được tienthu_ktc và ptthu
- ✨: Lưu thêm cột tuyenbv
![](https://i.vgy.me/Lw6nn2.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/405

## [v.1.25.0708.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12507081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12507081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12507081-NasDHSolutions.json)</sup></sup></sub>
- 🐛: fix - Các lỗi phát sinh khi bấm nút Lưu chỉ định cận lâm sàng và Lưu toa thuốc tại Prescription khi nhận bệnh bằng cách quét CCCD tại ordinal
- ✨: Bổ sung lưu thêm các cột `luongtt, tienthu, manoicap, tienthu_kyc, ptthu` vào `current.psdangky`
![](https://i.vgy.me/2pcHlB.gif)
![](https://i.vgy.me/KDeKc1.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/405

## [v.1.25.0708.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12507080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12507080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12507080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Ordinal ghi nhận thiếu cột macc bảng psdangky khi quét CCCD
![](https://i.vgy.me/vL5jZQ.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/405

## [v.1.25.0626.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506263-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506263-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506263-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung cấu hình load backround -> Chép file `backround.jpg` vào thư mục cài đặt của ordinal
![](https://i.vgy.me/aF4Ekp.png)
- ✨: Thêm nút test chức năng kiểm tra thông tuyến nếu không kiểm tra được
- 🐛: Fix lỗi in lần 2 mã Qr bị sai
![](https://i.vgy.me/DR8pVH.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/305

## [v.1.25.0626.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506262-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Update tạo Qr Phụ Sản
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/305

## [v.1.25.0626.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506261-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thêm cảnh báo khi kiểm tra thông tuyến không thành công 
- 🐛: Cập nhật tạo Qr Phụ Sản
![](https://i.vgy.me/JWL5p2.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/305

## [v.1.25.0626.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật tạo QR Phụ Sản

## [v.1.25.0623.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506231-NasDHSolutions.json)</sup></sup></sub>
- 🐛: fix lỗi trường hợp quét CCCD không lấy được ngày sinh sau khi kiểm tra thông tuyến
- 🐛: Fix lỗi lấy sai đối tượng
[video test](https://gofile.me/78TQg/kTRcKGR2n)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0623.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Không sinh chuỗi Qrdata khi công khám 0 đồng
![](https://i.vgy.me/pDo0ip.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0620.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506201-NasDHSolutions.json)</sup></sup></sub>
- 🐛: fix lỗi form thanh toán QR bị mất thông tin bệnh nhân
![](https://i.vgy.me/5FJL5G.png)
- 🐛: fix lỗi - Lần đầu quét mã QR trên CCCD thì hiển thị mã QR thanh toán được. Cũng thẻ CCCD này quét mã QR trên CCCD lần 2 in ra Phiếu số thứ tự có mã QR quét không hợp lệ
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0620.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Ordinal: Quét CCCD gắn chip tại đầu đọc chip chưa load thông tin kiểm tra thông tuyến #361
![](https://i.vgy.me/ooe7JN.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/361

## [v.1.25.0619.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung thêm file âm thanh khi xác minh gương mặt và khi thanh toán thành công
- 🐛: Fix lỗi giao diện load bị mất thiết kế ban đầu của button
- 🐛: Fix lỗi khi xác minh gương mặt không hợp lệ, không đống form thông báo mà tiếp tục quét thì bị đơ máy
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0618.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506185-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506185-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506185-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Ordinal hỗ trợ chỉnh lại giao diện và một số thông tin Bệnh viện Phụ Sản - YEUCAU - dh-issue- #305
- ✨:  ***Hỗ trợ chỉnh giao diện cơ bản đối với các thông tin trên Form.*** ![](https://live.staticflickr.com/65535/54597940651_6e6ae3fa01_b.jpg)![](https://live.staticflickr.com/65535/54598252025_0333fd77e4_b.jpg) ![](https://live.staticflickr.com/65535/54597992321_6794d3141f_b.jpg)
- ✨: Các bước thực hiện: Khi mở chương trình sẽ tự động tạo tệp `UIConfig.xml` trong thư mục cài đặt, tiến hành điều chỉnh các thông tin trong file này, lần mở kế tiếp sẽ áp dụng theo các tham số đã cấu hình. Lưu ý: Muốn lấy lại tất cả thông tin mặc định, xóa  tệp này, mở chương trình lại.
- Các thông số có thể thay đổi: 
```
      <Text></Text> => Thông tin chuỗi 
      <BackColor>255,255,105,180</BackColor> => Màu nền <BackColor>Alpha,Red,Green,Blue</BackColor>, ví dụ: <BackColor>255,255,182,193</BackColor>
      <ForeColor>255,0,0,0</ForeColor> => Màu chữ hoặc màu nội dung hiển thị
      <Font>Microsoft Sans Serif,8.25,0</Font> => <Font>Tên font, kích thước, kiểu (0 (thường), 1 (nghiêng), 2 (đậm), 3 (đậm + nghiêng)</Font>, ví dụ: 
      <Size>1920,1080</Size> => Kích thước: <Size>Chiều rộng, Chiều cao</Size>
      <Location>0,0</Location> => Vị trí (tọa độ): <Location>X ,Y </Location>, lưu ý chỉ thay đổi cơ bản
```
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/305

## [v.1.25.0618.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506184-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506184-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506184-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi khi đăng ký đối với bệnh nhân không có thẻ BHYT
- ✨: Thêm bộ đếm thời gian 5 phút khi mở form QR
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192`

## [v.1.25.0618.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506183-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506183-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506183-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật chức năng nhận diện gương mặt.
- ✨: Cập nhật chức năng thanh toán QR
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0618.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506182-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506182-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506182-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật chức năng nhận diện gương mặt.
- ✨: Cập nhật chức năng thanh toán QR
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0618.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506181-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật chức năng nhận diện gương mặt.
- ✨: Cập nhật chức năng thanh toán QR
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192C:\THONG\CLOUDCODE\dh-hos-code\Ordinal\docs\GITDIFF.md

## [v.1.25.0618.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật chức năng kios thông minh

## [v.1.25.0617.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung form Thanh toán QR đối với KIOS

## [v.1.25.0617.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung form Thanh toán QR đối với KIOS

## [v.1.25.0616.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12506160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật chức năng nhận diện gương mặt trên kios

## [v.1.25.0530.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505301-NasDHSolutions.json)</sup></sup></sub>
- 🐛:Đối với bệnh nhân Quét bằng CCCD hoặc Thẻ BHYT mà trước đó chưa có thông tin trong dữ liệu thì chưa thêm thông tin thẻ BHYT vào bảng dmthebhyt.
![](https://i.vgy.me/gNkOl1.png)
![](https://i.vgy.me/SxmDbQ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0530.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505300-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Nếu là bệnh nhân BHYT Khi kiểm tra thông tuyến nếu sai thông tin nào từ form Quét thẻ so với Thông tin cổng trả về đề nghị cập nhật thông tin theo cổng trả về.
- 🐛: Sau khi bệnh nhân lấy số thứ tự xong đề nghị set rỗng các trường thông tin
![](https://upanh.tv/image/qDtPmXbK6b.Iu9Xs)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0529.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505292-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505292-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505292-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Khi bệnh nhân có thẻ BHYT chọn Loại 'Khám Dịch vụ' Ghi nhận lại đúng giá trị các cột trong bảng chidinhcls giống như Tiếp nhận tại Register (Hiện tại chưa ghi nhận đúng cột: mathe,tile, giabhdm)
- 🐛: Yêu cầu Cột số tiền cần thanh toán bỏ dấu trừ '-' trước số tiền thay bằng dấu hai chấm ':' (Hình kèm theo bên dưới)
![](https://i.vgy.me/MTDbu4.png)
- 🐛: Form Thông tin từ cổng giám định BHYT yêu cầu bổ sung các trường thông tin đúng như trên cổng trả về
![](https://i.vgy.me/5xIJUD.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0529.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505291-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Khi bệnh nhân có thẻ BHYT chọn Loại 'Khám Dịch vụ' Ghi nhận lại đúng giá trị các cột trong bảng chidinhcls giống như Tiếp nhận tại Register (Hiện tại chưa ghi nhận đúng cột: mathe,tile, giabhdm)
- 🐛: Yêu cầu Cột số tiền cần thanh toán bỏ dấu trừ '-' trước số tiền thay bằng dấu hai chấm ':' (Hình kèm theo bên dưới)
![](https://i.vgy.me/MTDbu4.png)
- 🐛: Form Thông tin từ cổng giám định BHYT yêu cầu bổ sung các trường thông tin đúng như trên cổng trả về
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0529.0]()
- 🐛: Khi bệnh nhân có thẻ BHYT chọn Loại "Khám Dịch vụ" Ghi nhận lại đúng giá trị các cột trong bảng chidinhcls giống như Tiếp nhận tại Register (Hiện tại chưa ghi nhận đúng cột: mathe,tile, giabhdm)
- 🐛: Yêu cầu Cột số tiền cần thanh toán bỏ dấu trừ "-" trước số tiền thay bằng dấu hai chấm ":" (Hình kèm theo bên dưới)
![](https://i.vgy.me/MTDbu4.png)
- 🐛: Form Thông tin từ cổng giám định BHYT yêu cầu bổ sung các trường thông tin đúng như trên cổng trả về
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0527.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Khi quét thẻ BHYT, có một số thẻ không lấy được thông tin địa chỉ.
- 🐛: Khi in số thứ tự thì có lỗi sau
![](https://i.postimg.cc/G3YCrQ0q/9b1-PXt-ULq-I.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0526.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đơn vị muốn lấy thông tin thông tuyến của bệnh nhân từ cổng BHXH về để hiển thị lên Kiosk
Hiện tại khi quét bằng QR của thẻ BHYT thì phần mềm đang lấy thông tin trong dữ liệu để hiển thị lên, trường hợp bệnh nhân có thông tin lưu trong dmthebhyt đã hết hạn sử dụng, nhưng thực tế hiện tại thẻ vẫn còn hạn thì không đúng.
![](https://i.ibb.co/DDBsbVRC/Wl-Uxy-Re-TM0.png)
- 🐛: Bệnh nhân trong ngày khi quét thẻ lại thì không trả ra phiếu thông tin cũ mà lại có thể đăng ký phòng khám mới.
![](https://i.ibb.co/yF9F3QWx/Pg-Manager-ECKy-Lecy4f.gif)
- 🐛: Tên phòng khám trong từng ô của danh sách phòng bị không hiển thị hết trong trường hợp tên dài, chỉ khi bấm vào để hiển thị tên phòng - giá tiền công khám mới thấy đầy đủ tên phòng.
![](https://i.ibb.co/84zvYHKH/3i-Ec4si97p.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0520.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505200-NasDHSolutions.json)</sup></sup></sub>
push lại lần 2
- ✨: Yêu cầu: Tùy chỉnh giao diện KIOS Ordinal, Monitor, Speaker(Gọi bệnh) TTYT huyện Châu Thành - Đồng Tháp
- 🐛: Chưa xác định được ưu tiên theo độ tuổi
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/197

## [v.1.25.0519.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Tùy chỉnh giao diện KIOS Ordinal, Monitor, Speaker(Gọi bệnh) TTYT huyện Châu Thành - Đồng Tháp
- 🐛: Chưa xác định được ưu tiên theo độ tuổi
![](https://i.ibb.co/BHmfnP0T/Register-Ordinal-L9c-QB68jm-F.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/197

## [v.1.25.0516.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Tùy chỉnh giao diện KIOS Ordinal, Monitor, Speaker(Gọi bệnh) TTYT huyện Châu Thành - Đồng Tháp
- 🐛: Fix - quét bằng CCCD hoặc toa thuốc thì báo lỗi !
![](https://i.postimg.cc/sDNx0GBg/Register-Ordinal-Ta-PZPRJ7zo.png)
![](https://i.postimg.cc/Kvz4ND8W/Register-Ordinal-T8-P1ps-Enl-E.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/197

## [v.1.25.0515.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ
- 🐛: Giá tiền đang dư một từ VND
![](https://i.imgur.com/HS5z2sY.png)
- 🐛: Ghi nhận sai đối tượng khi đăng ký đối tượng BHYT
![](https://i.imgur.com/UNhmkjr.gif)
- 🐛: Đăng ký bằng quét CCCD lấy được các thông tin cá nhân nhưng không tạo được mã bệnh nhân.
- 🐛: Lỗi không đăng ký được bệnh nhân thu phí qua mã bệnh nhân.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0514.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ
- ✨: Thay đổi theo mô tả : https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/he-thong-so-thu-tu/Kiosk-bat-thu-tu-BV-DKTP-Can-Tho.md
![](https://i.imgur.com/Vu7fMUJ.png)
![](https://i.imgur.com/pXiszcU.png)
![](https://i.imgur.com/5X2rBUd.png)
![](https://i.imgur.com/JQJz0HN.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0513.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12505130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Tùy chỉnh giao diện KIOS Ordinal, Monitor, Speaker(Gọi bệnh) TTYT huyện Châu Thành - Đồng Tháp
- ✨: Hỗ trợ căn cứ vào Danh mục quyền lợi các mã chữ cái có check chọn ưu tiên để xác định bệnh nhân được chọn phân ku ưu tiên.
![](https://i.imgur.com/QF049Uk.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/197

## [v.1.25.0427.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504272-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504272-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504272-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Test - fix lỗi giao diện v2

## [v.1.25.0427.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504271-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Test - fix lỗi giao diện

## [v.1.25.0427.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ
- 🐛: Lỗi - Khi đăng ký khám phòng dịch vụ đối tượng không BHYT và cả đối tượng có BHYT, đã vào đúng phòng hiển thị công khám đúng nhưng chưa có nút check Dịch vụ.
![](https://i.imgur.com/kS8IWJ2.gif)
- 🐛: Lỗi - Riêng đối tượng khám dịch vụ BHYT thì chưa tính được chênh lệch.
![](https://i.imgur.com/PSdBttG.gif)
- 🐛: Đối với phòng khám dịch vụ yêu cầu lấy tất cả các phòng được ghi nhận cột dmphong.dichvu=1 và khoakb=1.
- 🐛: Đối với phòng khám thường, yêu cầu lấy tất cả các phòng được ghi nhận cột khoakb=1.
- 🐛: Lỗi khi thực hiện thao tác chọn phòng, ví dụ bệnh nhân nhấn vào một phòng khám (PK 1) sau đó bệnh nhân nhấn vào phòng khám khác (PK 2) thì khi in vẫn lấy đúng phòng khám cuối cùng người bệnh chọn. Nhưng ở danh sách bệnh nhân đăng ký ghi nhận 2 dòng dữ liệu của bệnh nhân đăng ký 2 phòng khác nhau.
![](https://i.imgur.com/bgFdbRE.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0426.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504263-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504263-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504263-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ
- 🐛: Fix lỗi load phòng -> Phần mềm đang load luôn các phòng có `dmphong.xoa = 1`
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0426.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504262-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ
- 🐛: Fix lỗi sau khi đăng ký không cập nhật lại dmphong.succhua
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0426.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504261-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ
- 🐛: Bổ sung para tenphong
- 🐛: Fix lỗi chính tả
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0426.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ
- 🐛: Fix lỗi không load được giá dịch vụ khi quét mabn
![](https://i.imgur.com/ECbrS4J.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0425.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504252-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ (push lại lần 2)
- ✨: Thực hiện thay đổi theo mô tả
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/he-thong-so-thu-tu/Kiosk-bat-thu-tu-BV-DKTP-Can-Tho.md
![](https://i.imgur.com/2ADAzVP.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0425.1]()
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ (push lại lần 1)
- ✨: Thực hiện thay đổi theo mô tả
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/he-thong-so-thu-tu/Kiosk-bat-thu-tu-BV-DKTP-Can-Tho.md
![](https://i.imgur.com/2ADAzVP.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0425.0]()
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ
- ✨: Thực hiện thay đổi theo mô tả
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/he-thong-so-thu-tu/Kiosk-bat-thu-tu-BV-DKTP-Can-Tho.md
![](https://i.imgur.com/2ADAzVP.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0418.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ	
- 🐛: Load danh sách phòng theo 2 nút khám dịch vụ và khám thu phí
- 🐛: Fix - Khám dịch vụ lấy sai giá 
- 🐛: fix - `current.chidinhcls.ngaykcb` không lấy theo định dạng dd/mm/yyyy hh:mm:ss;
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0416.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Thực hiện tạm lưu vào phòng khám khi quét KIOS, mở danh mục phòng khám cứng theo giao diện hiện tại.
![](https://i.imgur.com/xHUC3GA.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.1.25.0411.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12504110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thực hiện chuyển chức năng KIOS cập nhật theo key chức năng (BV Tim Mạch Cần Thơ -92001)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/189

## [v.1.25.0328.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ tách phiếu cấp số thứ tự (92004)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/154

## [v.1.25.0317.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Đăng ký bệnh nhân từ kiot - quét thẻ bhyt 10 số (BV Ô Môn)
- Kiểm tra thông tuyến sau khi quét thẻ bhyt 10 số để lấy mã thẻ mới 
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/144

## [v.1.25.0311.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503115-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503115-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503115-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test kios VietTinBank 5

## [v.1.25.0311.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503114-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503114-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503114-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test kios VietTinBank 4

## [v.1.25.0311.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503113-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503113-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503113-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test kios VietTinBank

## [v.1.25.0311.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503112-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test kios VietTinBank
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/4

## [v.1.25.0311.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12503111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Test kios VietTinBank

## [v.1.25.0311.0]()
- ✨: Test kios VietTinBank

## [v.1.25.0205.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12502051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12502051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12502051-NasDHSolutions.json)</sup></sup></sub>
- ✨: KIOS - Nâng cấp module Ordinal có tích hợp đầu đọc CCCD và QR ViettinBank
- ✨: Sử dụng chức năng kiểm tra chức năng riêng để mở chức năng theo yêu cầu: `OTH.Adapter.Common.HisPrivateCode.MabvIsUsePrivateCodeBy` với key là `dhkiosqr`
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/4

## [v.1.25.0205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12502050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12502050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12502050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Ordinal quét thẻ BHYT không cho chọn phân khu
- 🐛: Mở cho chọn phân khu thay vì tự động lấy số thứ tự
![](https://i.imgur.com/qfRybUi.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/53

## [v.1.25.0123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: - Mở chức năng lấy số thứ tự từ Kios cho Trung tâm y tế huyện Hồng Dân
- ✨: Sử dụng chức năng kiểm tra chức năng riêng để mở chức năng theo yêu cầu: `OTH.Adapter.Common.HisPrivateCode.MabvIsUsePrivateCodeBy` với key là `dhkios`
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/31

## [v.1.25.0122.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501222-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: - Mở chức năng lấy số thứ tự từ Kios cho Trung tâm y tế huyện Hồng Dân
- ✨: Sử dụng chức năng kiểm tra chức năng riêng để mở chức năng theo yêu cầu: `OTH.Adapter.Common.HisPrivateCode.MabvIsUsePrivateCodeBy` với key là `dhkios`
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/31

## [v.1.25.0122.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501221-NasDHSolutions.json)</sup></sup></sub>
Push lại do push nhầm issuses
- ✨: KIOS - Nâng cấp module Ordinal có tích hợp đầu đọc CCCD và QR ViettinBank
![](https://i.imgur.com/5OPpcYL.gif)
![](https://i.imgur.com/Kfss8kK.gif)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/4

## [v.1.25.0122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501220-NasDHSolutions.json)</sup></sup></sub>
Push lại do push nhầm issuses
- ✨: KIOS - Nâng cấp module Ordinal có tích hợp đầu đọc CCCD và QR ViettinBank
![](https://i.imgur.com/5OPpcYL.gif)
![](https://i.imgur.com/Kfss8kK.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/31

## [v.1.25.0121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12501210-NasDHSolutions.json)</sup></sup></sub>
- ✨: KIOS - Nâng cấp module Ordinal có tích hợp đầu đọc CCCD và QR ViettinBank
![](https://i.imgur.com/5OPpcYL.gif)
![](https://i.imgur.com/Kfss8kK.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/31

## [v.1.24.1224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412242-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Khi quét CCCD xong phần mền chạy KTTT thì phần mêm không hiển thi bảng thông báo Đang nạp dữ liệu.... giống như quét thẻ BHYT
- ☑: https://github.com/dhhiswork/Loi/issues/105

## [v.1.24.1224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412241-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Không lấy được thông tin Mã BN khi quét thẻ BH
- 🐛: Quét CCCD đã lấy được thông tin thẻ BHYT, nhưng vẫn chưa load được mã BN cũ.
- ☑: https://github.com/dhhiswork/Loi/issues/105

## [v.1.24.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412240-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Không lấy được thông tin Mã BN khi quét thẻ BH
- 🐛: Quét CCCD đã lấy được thông tin thẻ BHYT, nhưng vẫn chưa load được mã BN cũ.
- ☑: https://github.com/dhhiswork/Loi/issues/105

## [v.1.24.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Không lấy được thông tin Mã BN khi quét thẻ BH 
- ☑: https://github.com/dhhiswork/Loi/issues/105

## [v.1.24.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Triển khai Kios TTYT quận Cái Răng
- ✨: Mở chức năng nhận bệnh trên Ordinal với `mabvbh = 92006`
- ☑: https://github.com/dhhiswork/YeuCau/issues/42

## [v.1.24.1205.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Triển khai Kios và phát thuốc hiển thị ra Tivi Bệnh viện Tâm Phúc
- ✨: Mở chức năng nhận bệnh trên Ordinal với `mabvbh = 60152`
- ☑: https://github.com/dhhiswork/YeuCau/issues/34

## [v.1.24.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12412050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Triển khai Kios và phát thuốc hiển thị ra Tivi Bệnh viện Tâm Phúc
- ✨: Mở chức năng nhận bệnh trên Ordinal với `mabvbh = 60152`
- ☑: https://github.com/dhhiswork/YeuCau/issues/34

## [v.1.24.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - CHỨC NĂNG FEEDBACK CHO PHÉP SẮP XẾP THỨ TỰ HIỂN THỊ CÂU HỎI
![](https://i.imgur.com/6rD5dFF.gif)
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/17

## [v.1.24.1115.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Ordinal Sa Đéc cho tùy chọn kiểm tra thông tuyến hoặc không
![](https://i.imgur.com/8MP8yfH.png)

## [v.1.24.1115.0]()
- ✨: Yêu Cầu - Ordinal Sa Đéc cho tùy chọn kiểm tra thông tuyến hoặc không
![](https://i.imgur.com/8MP8yfH.png)
- ☑: https://github.com/dh-his/Phieu_Yeu_Cau/issues/1

## [v.1.24.1112.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411121-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411121-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411121-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - Lỗi Ordinal Khi trong bảng dmphankhu cấu hình bhyt=0 thì khi quét thẻ BHYT trên Ordinal không in ra được số thứ tự bệnh nhân, thông tin tự động bị xóa mất
- 🐛: không khóa phân khu cấu hình bhyt = 1.
![](https://i.imgur.com/Hj8HniN.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/370

## [v.1.24.1112.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411120-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411120-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411120-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix - Lỗi Ordinal Khi trong bảng dmphankhu cấu hình bhyt=0 thì khi quét thẻ BHYT trên Ordinal không in ra được số thứ tự bệnh nhân, thông tin tự động bị xóa mất
![](https://i.imgur.com/hHo7AvF.gif)
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/370

## [v.1.24.1108.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411080-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411080-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật hàm kiểm tra thông tuyến dùng riêng cho ordinal

## [v.1.24.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411060-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411060-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12411060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - ORDINAL hiển thị thiếu khi câu hổi feedback quá dài
![](https://i.imgur.com/6mOUhCC.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/30

## [v.1.24.1028.2]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12410282-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12410282-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FRegisterOrdinalexe%2F12410282-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - PHÁT SINH LỖI KHI QUÉT THẺ TẠI ORDINAL
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/2

## [v.1.24.1028.1]()
PUSH TEST
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/2

## [v.1.24.1028.0]()
- 🐛: Lỗi - PHÁT SINH LỖI KHI QUÉT THẺ TẠI ORDINAL
![](https://i.imgur.com/CSuVKbT.gif)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/2

## [v.1.24.1008.0]()
- 🐛: Fix Lỗi - QUÉT CCCD KHÔNG NHẬN PHÍM ENTER
![](https://i.imgur.com/88kudB3.gif)
- ☑: https://github.com/dh-hos/dh.ordinal/issues/3
- 🐛: Khi bệnh nhân sử dụng CCCD hoặc thẻ BHYT hoặc toa thuốc, phiếu chỉ định cls để lấy số thứ tự ưu tiên lấy thông tin từ dữ liệu trước. Nếu không có thông tin thì mới kiểm tra đến cổng BHYT.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/682

## [v.1.24.0929.0]()
- ✨: Thực hiện Yêu cầu - Tích hợp chức năng feedback của bệnh nhân vào phần hệ bắt số thứ tự tại KIOS
![](https://i.imgur.com/Ap4FFbY.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/659

## [v.1.24.0915.1]()
- ✨: Bổ sung bắt số thứ tự trên KIOS cho Bệnh viện Sa Đéc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/647
![](https://i.imgur.com/WtDih4y.png)

## [v.1.24.0915.0]()
- ✨: Bổ sung bắt số thứ tự trên KIOS cho Bệnh viện Sa Đéc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/647
![](https://i.imgur.com/WtDih4y.png)

## [v.1.24.0813.0]()
- 🐛: Fix Lỗi - LỖI TRA CỨU THÔNG TIN, KHÔNG THỂ CẤP STT
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/76

## [v.1.24.0709.0]()
- 🐛: Fix lỗi - LẤY SAI MÃ KB KHI QUÉT CẤP STT PHÁT THUỐC TRÊN ORDINAL, BẢNG KÊ KHÔNG THẤY STT ĐỂ IN #72
- ☑: https://github.com/dh-hos/dhg.hospitalregister/issues/72

## [v.1.24.0629.1]()
- ✨: Tạo lại form bắt số cho PK SaDec
- ☑: https://github.com/dh-hos/dh.ordinal/issues/1

## [v.1.24.0629.0]()
- ✨: Thêm thông báo khi tra cứu thẻ BHXH thất bại

## [v.1.24.0627.0]()
- 🐛: Fix lỗi quét mã nhưng phần mềm không bắt số

## [v.1.24.0626.3]()
- 🐛: fix lỗi không quét được CCCD

## [v.1.24.0626.2]()

## [v.1.24.0626.1]()
- 🐛: fix lỗi không quét được CCCD

## [v.1.24.0626.1]()
- 🐛: fix lỗi không quét được CCCD

## [v.1.24.0626.0]()
- 🐛: fix lỗi không quét được CCCD

## [v.1.24.0625.0]()
- 🐛: Lỗi - TRÀ CÚ - KHÔNG XÁC ĐỊNH ĐƯỢC ƯU TIÊN LẦN KHÁM TRƯỚC VỚI THẺ LẤY THEO MÃ BHXH
- ☑: https://github.com/dh-hos/dh.ordinal/issues/2

## [v.1.24.0624.0]()
- 🐛: Fix không lấy được ưu tiên theo lần khám trước

## [v.1.24.0622.0]()
- 🐛: Fix lỗi khi quét lấy STT tự động, không lấy được ưu tiên theo lần khám trước

## [v.1.24.0618.0]()
- 🐛: Fix lỗi không quét bắt stt được đối với toa thuốc

## [v.1.24.0612.1]()
- 🐛: Fix lỗi para tenphankhu bị thiếu giá trị khi quét và in stt tự động
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/395

## [v.1.24.0612.0]()
- ✨: TỰ ĐỘNG NHẬN DIỆN THẺ BHYT ƯU TIÊN VÀ TỰ ĐỘNG IN STT
- 🐛: Khi quét CCCD, tự động nhận dạng, không cần ấn nút lấy thông tin nửa.
- 🐛: Thông báo khi không tìm thấy mã thẻ BHYT
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/395

## [v.1.24.0611.0]()
- 🐛: Thêm điều kiện uutien = 1 khi check thẻ bhyt có được ưu tiên không theo dmchucai
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.1.24.0607.3]()
- ✨:Build lại
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.1.24.0607.2]()
- 🐛: Fix lỗi không bắt số được khi thêm điều kiện phankhu để get thông tin bệnh nhân

## [v.1.24.0607.1]()
- 🐛: Thêm điều kiện get thông tin bệnh nhân theo phankhu, tránh trường hợp gọi sai STT của phân khu khác

## [v.1.24.0607.0]()
- 🐛: Fix lỗi bắt STT tại quầy thuốc không lưu được, do thiếu điều kiên phankhu trong SQL

## [v.1.24.0606.0]()
- ✨: Thêm giao diện bắt STT tại quầy thuốc
- 🐛: Fix lỗi không bắt số ưu tiên được đối với trường hợp mã thẻ BH là mã định danh
![](https://i.imgur.com/Eq9ipK5.png)

## [v.1.24.0605.1]()
- 🐛: Fix lỗi xữ lý bệnh nhân ưu tiên

## [v.1.24.0605.0]()
- 🐛: Fix lỗi không nhận được bệnh nhân ưu tiên theo tuổi
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.1.24.0604.0]()
- ✨: Thêm chức năng cho bắt số ưu tiên khi đã check ưu tiên từ lần khám trước đó
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.1.24.0602.0]()
- 🐛: sữa lỗi phân khu cuối không bị set ưu tiên mặc định
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.1.24.0601.0]()
- ✨: Bổ sung chức năng nhận diện đối tượng ưu tiên theo mã quyền lợi (3 ký tự đầu của mã thẻ BHYT)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.1.24.0525.1]()
- ✨: Thêm chức năng bắt số thứ tự trên KIOS tại Trà Cú
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.1.24.0525.0]()
- ✨: Testv1

## [v.1.24.0517.0]()
- ✨: test