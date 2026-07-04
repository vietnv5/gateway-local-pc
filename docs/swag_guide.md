# Hướng dẫn quản lý SWAG (Secure Web Application Gateway)

Tài liệu này hướng dẫn cách mở rộng hệ thống SWAG của bạn bao gồm:
1. Cấu hình Port Forwarding trên Router.
2. Thêm Domain mới + cấp chứng chỉ SSL.
3. Thêm Subdomain mới.

---

## 1. Cấu hình Port Forwarding trên Router

Để SWAG có thể xin chứng chỉ SSL từ Let's Encrypt (qua phương thức HTTP-01 validation) và người dùng ngoài Internet truy cập được vào ứng dụng của bạn, bạn bắt buộc phải cấu hình mở cổng (Port Forwarding) trên Router mạng của mình.

### Bước 1: Xác định IP tĩnh của máy tính chạy Docker (Windows host)
1. Mở PowerShell/CMD trên Windows.
2. Chạy lệnh: `ipconfig`.
3. Tìm dòng **IPv4 Address** của cổng mạng bạn đang dùng (ví dụ: `192.168.1.100` hoặc `192.168.1.15`).
4. *Khuyến nghị:* Nên đặt IP tĩnh (Static IP) cho máy tính này trong cài đặt Windows hoặc cài đặt DHCP Reservation trên Router để tránh bị đổi IP khi khởi động lại máy.

### Bước 2: Cài đặt Port Forwarding trên Router
1. Đăng nhập vào trang quản trị Router của bạn (thường là `192.168.1.1` hoặc `192.168.0.1`).
2. Tìm đến mục **Port Forwarding**, **Virtual Server**, hoặc **NAT Server** (tùy thuộc vào dòng Router: TP-Link, Asus, Viettel, FPT, VNPT...).
3. Tạo 2 rule mới như sau:

| Rule Name | External Port (WAN) | Internal IP (LAN) | Internal Port (LAN) | Protocol |
| :--- | :--- | :--- | :--- | :--- |
| **HTTP** | `80` | IP máy Windows (ở Bước 1) | `80` | TCP |
| **HTTPS** | `443` | IP máy Windows (ở Bước 1) | `443` | TCP |

4. Nhấn **Save** hoặc **Apply** để lưu cấu hình.

---

## 2. Thêm Domain mới và xin SSL

Nếu sau này bạn mua tên miền riêng (ví dụ `vsoft.vn` hoặc `myweb.com`), bạn có thể cấu hình SWAG tự động xin và quản lý SSL cho domain mới này cùng lúc với domain cũ.

### Bước 1: Trỏ DNS của Domain mới
Đăng nhập vào trang quản lý tên miền bạn đã mua và thêm bản ghi (DNS Records):
* Bản ghi `A` trỏ tên miền chính (ví dụ `@`) về địa chỉ IP Public của nhà mạng bạn (tìm bằng cách vào website `canyouseeme.org` hoặc `whatismyip.com`).

### Bước 2: Cập nhật `docker-compose.yml` của SWAG
Mở file [docker-compose.yml](../docker-compose.yml) của SWAG, tìm phần môi trường (environment) và thêm biến `EXTRA_DOMAINS` như sau:

```yaml
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Ho_Chi_Minh
      - URL=vsoft.sytes.net
      - SUBDOMAINS=
      - VALIDATION=http
      - EMAIL=vietnv.th@gmail.com
      - EXTRA_DOMAINS=vsoft.vn,myweb.com  # Thêm các domain mới tại đây (cách nhau bằng dấu phẩy)
```

### Bước 3: Tạo file cấu hình Nginx cho Domain mới
1. Đi tới thư mục [swag/nginx/site-confs](../swag/nginx/site-confs).
2. Tạo một file cấu hình mới (ví dụ: `vsoft.vn.conf`).
3. Dán mẫu cấu hình Nginx sau vào file (ở đây ví dụ redirect tới ứng dụng chạy ở port `3000` trên Windows):

```nginx
server {
    listen 80;
    server_name vsoft.vn www.vsoft.vn;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name vsoft.vn www.vsoft.vn;

    include /config/nginx/ssl.conf;
    client_max_body_size 0;

    location / {
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        
        # Proxy tới ứng dụng chạy ở cổng 3000 trên Windows
        proxy_pass http://host.docker.internal:3000;
    }
}
```

### Bước 4: Khởi động lại SWAG để cập nhật SSL
Chạy lệnh sau tại thư mục `Gateway`:
```powershell
docker compose down
docker compose up -d
```
SWAG sẽ tự phát hiện ra domain mới trong `EXTRA_DOMAINS` và gửi yêu cầu xin cấp chứng chỉ Let's Encrypt cho domain đó.

---

## 3. Thêm Subdomain mới (ví dụ: `immich.vsoft.sytes.net`)

Nếu bạn muốn tạo các subdomain thuộc domain chính (ví dụ: `immich.vsoft.sytes.net`, `api.vsoft.sytes.net`), bạn làm như sau:

### Bước 1: Cấu hình DNS của Subdomain
* Nếu dùng No-IP: tạo thêm Hostname loại Subdomain tương ứng.
* Nếu dùng domain riêng (Cloudflare...): thêm bản ghi `CNAME` hoặc bản ghi `A` trỏ subdomain đó về IP của bạn.

### Bước 2: Cập nhật `docker-compose.yml`
Thêm subdomain vào biến môi trường `SUBDOMAINS`:

```yaml
    environment:
      ...
      - URL=vsoft.sytes.net
      - SUBDOMAINS=immich,api  # Thêm các subdomain (cách nhau bởi dấu phẩy)
      ...
```

### Bước 3: Tạo file cấu hình Nginx riêng cho Subdomain
1. Tạo một file cấu hình mới trong `site-confs` với định dạng tên: `<subdomain>.<domain>.conf`. 
   Ví dụ: `immich.subdomain.conf` hoặc `immich.vsoft.sytes.net.conf`.
2. Định nghĩa cấu hình reverse proxy:

```nginx
server {
    listen 443 ssl;
    server_name immich.vsoft.sytes.net;

    include /config/nginx/ssl.conf;
    client_max_body_size 0;

    location / {
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        proxy_pass http://host.docker.internal:2283;
    }
}
```

### Bước 4: Khởi động lại SWAG
```powershell
docker compose down
docker compose up -d
```

---
*Chúc bạn cấu hình thành công! Nếu gặp lỗi chứng chỉ hoặc lỗi Gateway, hãy kiểm tra lại log của SWAG bằng lệnh `docker logs -f swag`.*
