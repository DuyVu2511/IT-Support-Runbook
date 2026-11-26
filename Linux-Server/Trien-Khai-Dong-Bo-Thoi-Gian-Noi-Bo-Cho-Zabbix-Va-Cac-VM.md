# Runbook: Triển Khai Đồng Bộ Thời Gian Nội Bộ (Chrony NTP) Cho Zabbix & Oracle DB

## 1. Bối Cảnh & Kiến Trúc Giải Pháp

**Sự cố thực tế:** Zabbix cảnh báo `Linux: System time is out of sync (diff with Zabbix server > 60s)` trên máy chủ Oracle DB (`<ORACLE_DB_IP>`).

### Nguyên nhân gốc rễ

- Phân vùng mạng `<NETWORK_CIDR>` bị tường lửa chặn chiều ra (Outbound) cổng UDP 123 đi Internet (`chronyc sources -v` báo `^?` và `Reach = 0`).
- Gateway nội bộ (`<GATEWAY_IP>`) không bật dịch vụ cấp giờ NTP.
- Máy chủ Zabbix (`<NTP_MASTER_HOST>` - `<NTP_MASTER_IP>`) chưa cài đặt dịch vụ NTP (`NTP service: n/a`), chạy nhanh hơn thực tế và bị lệch đồng hồ phần cứng RTC time (+7 tiếng so với UTC).

### Mô hình giải pháp (Single Point of Administration)

- **NTP Master** (`<NTP_MASTER_HOST>` - `<NTP_MASTER_IP>`): Cấu hình `local stratum 10` để tự phát giờ chuẩn cho mạng nội bộ.
- **NTP Client** (`<ORACLE_DB_HOST>` - `<ORACLE_DB_IP>`): Trỏ duy nhất về IP `<NTP_MASTER_IP>`.
- **Lợi ích:** Sau này chỉ cần chỉnh giờ trên 1 máy duy nhất (`<NTP_MASTER_HOST>`), máy chủ Oracle DB sẽ tự động điều chỉnh nhịp đồng hồ mượt mà (slew), tránh nhảy lùi giờ đột ngột gây lỗi giao dịch DB.

---

## 2. Cấu Hình Trên Máy Chủ Master (`<NTP_MASTER_HOST>` - Ubuntu)

### Bước 1: Cài đặt Chrony và mở quyền phát giờ nội bộ

```bash
sudo apt update && sudo apt install -y chrony

# Vô hiệu hóa các nguồn NTP Internet mặc định
sudo sed -i 's/^\(server\|pool\)/#\1/g' /etc/chrony/chrony.conf

# Cho phép dải mạng nội bộ lấy giờ và bật chế độ nguồn phát cục bộ
echo -e "\nallow <NETWORK_CIDR>\nlocal stratum 10" | sudo tee -a /etc/chrony/chrony.conf
```

### Bước 2: Chỉnh chuẩn giờ thực tế và khóa đồng hồ phần cứng (RTC)

> [!warning] Lưu ý
> Luôn tạm dừng `zabbix-server` trước khi chỉnh lùi giờ để tránh trùng lặp timestamp trong cơ sở dữ liệu giám sát.

```bash
sudo systemctl stop chrony zabbix-server
sudo timedatectl set-time "YYYY-MM-DD HH:MM:SS"
sudo hwclock --systohc
sudo systemctl enable --now chrony
sudo systemctl start zabbix-server
sudo ufw allow 123/udp 2>/dev/null
```

### Bước 3: Kiểm tra trạng thái Master

```bash
timedatectl
ss -ulnp | grep :123
systemctl is-active zabbix-server
```

> [!success] Kết quả đạt
> - `Local time` khớp giờ thực tế, `RTC time` trùng khớp `Universal time` (chuẩn UTC).
> - Cổng `0.0.0.0:123` đang lắng nghe (`UNCONN`).
> - `zabbix-server` báo `active`.
>
> Dòng `System clock synchronized: no` trên Master nội bộ là bình thường.

---

## 3. Cấu Hình Trên Máy Chủ Client (`<ORACLE_DB_HOST>` - Oracle Linux / RHEL)

### Bước 1: Trỏ nguồn NTP duy nhất về Zabbix Server (`<NTP_MASTER_IP>`)

```bash
# Vô hiệu hóa các nguồn NTP cũ
sudo sed -i 's/^\(server\|pool\)/#\1/g' /etc/chrony.conf

# Khai báo IP của Zabbix Master
echo "server <NTP_MASTER_IP> iburst" | sudo tee -a /etc/chrony.conf
```

### Bước 2: Kích hoạt đồng bộ tự động và ép khớp giờ ban đầu

> [!warning] Cảnh báo
> Chỉ chạy `chronyc makestep` ở lần cấu hình đầu tiên khi đồng hồ DB đang chậm hơn thực tế. Không chạy lệnh này khi DB đang hoạt động bình thường nếu giờ bị nhanh hơn thực tế.

```bash
sudo systemctl enable --now chronyd
sudo systemctl restart chronyd
sudo timedatectl set-ntp true
sudo chronyc makestep
sudo hwclock --systohc
```

### Bước 3: Kiểm tra trạng thái đồng bộ trên Client

```bash
chronyc sources -v
timedatectl
```

> [!success] Kết quả đạt
> - Trong `chronyc sources -v`: Dòng `<NTP_MASTER_IP>` hiển thị ký hiệu `^*` ở đầu, cột `Reach` > 0.
> - Trong `timedatectl`: Dòng `NTP synchronized` hiển thị `yes`, `RTC time` khớp với `Universal time`.

---

## 4. Quy Trình Bảo Trì Định Kỳ (Chỉ Sửa Trên 1 Máy)

Khi đồng hồ máy ảo bị trôi lệch sau vài tháng vận hành, tuyệt đối không chỉnh tay trên `<ORACLE_DB_HOST>`. Chỉ cần SSH vào duy nhất máy `<NTP_MASTER_HOST>` (`<NTP_MASTER_IP>`) và chạy cụm lệnh sau:

```bash
sudo systemctl stop chrony zabbix-server
sudo timedatectl set-time "YYYY-MM-DD HH:MM:SS"
sudo hwclock --systohc
sudo systemctl start chrony zabbix-server
```

---

## 5. Tư Duy SysAdmin & Kinh Nghiệm Xử Lý Sự Cố

> [!question] Tại sao không chỉnh giờ bằng tay trực tiếp trên Oracle DB?
> Đồng hồ máy ảo luôn bị trôi theo nhịp CPU host. Nếu chỉnh lùi giờ đột ngột trên server chạy Oracle DB (đặc biệt là Oracle RAC), hệ thống có thể gặp lỗi heartbeat eviction hoặc sai lệch thứ tự giao dịch trong Redo Log. Dùng `chronyd` giúp điều chỉnh tốc độ đồng hồ từ từ từng mili-giây nên thời gian luôn trôi liền mạch.

> [!bug] Bẫy lệch múi giờ RTC (`RTC in local TZ: no`)
> Nếu RTC time lưu giờ địa phương (+07) trong khi cờ `RTC in local TZ` là `no`, máy chủ sẽ bị nhảy vọt thêm 7 tiếng ngay khi reboot. Luôn chạy `sudo hwclock --systohc` sau mỗi lần đặt lại giờ bằng `timedatectl`.
````