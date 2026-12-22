# gpm-proxy

Proxy server cho Linux: **HTTP và SOCKS5 trên cùng một port**, chọn TCP/IP fingerprint (Windows, macOS, iOS, Android, Linux) riêng cho từng user, có trang quản trị web.

Hỗ trợ Debian / Ubuntu dùng systemd, **amd64** và **arm64**.

## Cài đặt

**1. Thêm kho và cài**

```bash
sudo apt update && sudo apt install -y curl ca-certificates
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://ngochoaitn.github.io/gpm-proxy-apt/key.gpg | sudo tee /etc/apt/keyrings/gpm-proxy.gpg >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/gpm-proxy.gpg] https://ngochoaitn.github.io/gpm-proxy-apt stable main" | sudo tee /etc/apt/sources.list.d/gpm-proxy.list
sudo apt update && sudo apt install -y gpm-proxy
```

**2. Đổi user và mật khẩu** (bắt buộc, file mẫu có sẵn 4 user dùng mật khẩu ai cũng biết)

```bash
sudo nano /etc/gpm-proxy/config.yaml
```

```yaml
users:
  - username: user1
    password: "mat-khau-cua-ban"
    os: windows        # windows | macos | ios | android | linux | auto
```

**3. Chạy**

```bash
sudo systemctl enable --now gpm-proxy
```

**4. Mở firewall** (nếu dùng `ufw`; VPS có firewall riêng thì mở cả ở trang quản lý)

```bash
sudo ufw allow 1080/tcp
sudo ufw allow 20000:20999/udp
```

## Sử dụng

```
http://user1:mat-khau@IP_SERVER:1080
socks5://user1:mat-khau@IP_SERVER:1080
```

Đổi OS ngay trong username, không cần sửa config: `user1-os-macos`, `user1-os-android`...

Kiểm tra nhanh:

```bash
curl -x http://user1:mat-khau@IP_SERVER:1080 https://api.ipify.org
```

## Trang quản trị web

Mặc định tắt. Sửa trong `config.yaml`:

```yaml
web:
  enabled: true
  username: admin
  password: "tu-10-ky-tu-tro-len"
```

```bash
sudo systemctl restart gpm-proxy
sudo ufw allow from IP_CUA_BAN to any port 10880 proto tcp
```

Mở `https://IP_SERVER:10880`. Trình duyệt sẽ cảnh báo vì chứng chỉ tự tạo. Khi đã bật web, thêm và sửa user trên web thay vì trong file.

## Lệnh thường dùng

| Việc | Lệnh |
|---|---|
| Nạp lại user sau khi sửa config | `sudo systemctl reload gpm-proxy` |
| Kiểm tra config | `sudo gpm-proxy -check` |
| Xem log | `sudo journalctl -u gpm-proxy -f` |
| Nâng cấp (giữ config, ngắt kết nối đang mở) | `sudo apt update && sudo apt install --only-upgrade gpm-proxy` |
| Gỡ, giữ config | `sudo apt remove gpm-proxy` |
| Gỡ và xoá sạch config, user | `sudo apt purge gpm-proxy` |
