# Runbook: Triển Khai Synology Active Backup for Business (VMware) & Xử Lý Sự Cố CBT Snapshot

## 1. Bối cảnh & Mục tiêu (Overview)
- **Hệ thống nguồn:** Cụm ảo hóa VMware vCenter Server (`10.xxx.xxx.200`).
- **Hệ thống đích:** Thiết bị lưu trữ Synology RackStation NAS (`10.xxx.xxx.102`).
- **Công cụ sao lưu:** Synology Active Backup for Business (ABB).
- **Mục tiêu:** 
  - Tích hợp vCenter vào nền tảng quản trị ABB.
  - Khởi tạo tác vụ sao lưu cụm máy ảo dịch vụ (`LGSP` và các VM phụ trợ).
  - Thiết lập chính sách bảo mật tài khoản dịch vụ theo nguyên tắc đặc quyền tối thiểu (Least Privilege).
  - Khắc phục sự cố không kích hoạt được Changed Block Tracking (CBT) trên máy chủ cơ sở dữ liệu.

---

## 2. Quy trình Cấu hình & Triển khai (Implementation)

### Bước 1: Tích hợp VMware vCenter vào ABB
1. Truy cập giao diện quản trị Synology DSM > Mở **Active Backup for Business**.
2. Điều hướng tới mục: `Virtual Machine` > tab `VMware vSphere`.
3. Chọn `Manage Hypervisor` > Bấm `Add`:
   - **Server Address:** `10.xxx.xxx.200`
   - **Cổng kết nối:** `443`
   - **Tài khoản xác thực:** `administrator@vsphere.local` (Tài khoản quản trị SSO vSphere).
4. Xác nhận chứng chỉ SSL/TLS (Accept Certificate) để đồng bộ hóa cây thư mục máy ảo.

### Bước 2: Thiết lập Tác vụ Sao lưu (Backup Task)
- **Tên Task:** `Backup_LGSP_MST_SS_DVC`
- **Thư mục lưu trữ:** `/ActiveBackupforBusiness/` (Hệ thống tập tin Btrfs hỗ trợ nén và chống trùng lặp toàn cục).
- **Thông số kỹ thuật:**
  - `Changed Block Tracking (CBT):` **Enabled** (Yêu cầu bắt buộc để chạy Incremental).
  - `Data transfer compression:` **Enabled** (Tối ưu băng thông mạng nội bộ).
  - `Compression at destination:` **Enabled** (Tiết kiệm dung lượng lưu trữ trên NAS).
  - `Data encryption:` **Disabled** (Tránh rủi ro mất khóa giải mã ngoài ý muốn).
  - `VMware Datastore usage detection:` **Enabled (Threshold 10%)** (Bảo vệ an toàn Datastore, tự hủy job nếu dung lượng trống < 10% nhằm tránh nghẽn I/O).
  - `Max concurrent devices:` **2** (Giới hạn 2 máy ảo xử lý đồng thời để tránh thắt cổ chai IOPS hệ thống lưu trữ SAN).

---

## 3. Quản trị Tài khoản & Phân quyền An toàn (Security & Privileges)

Để tuân thủ tiêu chuẩn an toàn thông tin, không sử dụng tài khoản `admin` mặc định cho các dịch vụ ứng dụng:

1. **Khởi tạo Service Account:**
   - Tạo tài khoản cục bộ: `lgspbak` tại `Control Panel` > `User & Group`.
2. **Thiết lập Nguyên tắc Đặc quyền Tối thiểu (Least Privilege):**
   - **Quyền Đọc/Ghi (Read/Write):** Chỉ cấp quyền duy nhất vào thư mục `ActiveBackupforBusiness`.
   - **Chặn truy cập (No Access):** Cấm tuyệt đối truy cập vào các thư mục nhạy cảm khác (`baknhansu`, `bkmail`, `backup_vanban`...).
   - **Quyền ứng dụng:** Cấp phép sử dụng ứng dụng `Active Backup for Business`.
3. **Phân quyền Phục hồi (Restoration Privilege):**
   - Gán quyền phục hồi máy ảo trong tác vụ cho tài khoản `admin` và tài khoản dịch vụ `lgspbak`.

---

## 4. Chiến lược Lịch trình & Lưu giữ (Schedule & Retention)

- **Cơ chế lưu trữ:** Synology Forever Incremental kết hợp công nghệ Synthetic Full (Mọi điểm khôi phục đều có giá trị tương đương một bản Full hoàn chỉnh mà không tốn dung lượng thực tế).
- **Lịch chạy tự động (Schedule):** Chạy hàng ngày vào khung giờ thấp điểm (`03:00 AM`).
- **Chính sách lưu giữ (Retention Policy):** Giữ lại các phiên bản trong vòng **14 ngày (2 tuần)**. Hệ thống tự động xoay vòng và hợp nhất dữ liệu của ngày thứ 15.

---

## 5. Xử lý Sự cố Thực chiến: Warning Lỗi CBT trên VM Database

### Triệu chứng (Symptom):
Sau khi hoàn thành lần chạy đầu tiên, trạng thái tổng thể đạt **`Successful`**, nhưng xuất hiện cảnh báo (Warning):
> `Unable to enable Change Block Tracking for device Mysql-02 - 10.xxx.xxx.58 during task Backup_LGSP_MST_SS_DVC. To resolve this, delete all snapshots on the virtual machine. Until then, a full backup will be performed to ensure data integrity.`

### Phân tích Kỹ thuật (Root Cause Analysis):
- Máy chủ `Mysql-02` đang tồn tại bản **Snapshot cũ** chưa được hợp nhất trên vCenter.
- Cơ chế của VMware vSphere cấm kích hoạt tính năng CBT trên các máy ảo đang chạy trên đĩa Delta (Snapshot disk).
- Synology ABB tự động chuyển sang cơ chế **Full Backup độc lập** cho máy ảo này để bảo vệ tính toàn vẹn của dữ liệu (Data Integrity).

### Biện pháp Khắc phục (Resolution):
1. **Xử lý trên vCenter:** Truy cập vCenter > Chọn máy ảo `Mysql-02` và `DichVu-Svr` > Điều hướng tới `Snapshots` > Thực hiện **Delete All Snapshots / Consolidate Disks** để dọn sạch đĩa ảo.
2. **Kế hoạch Nghiệm thu:** 
   - Không chạy lại backup thủ công ngay trong giờ hành chính nhằm tránh tác động đến hiệu năng I/O của hệ quản trị cơ sở dữ liệu MySQL đang phục vụ người dùng.
   - Để tiến trình tự động chạy vào lịch định kỳ lúc `03:00 AM`. CBT sẽ tự động kích hoạt thành công và cảnh báo sẽ tự triệt tiêu.