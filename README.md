
# BÀI TẬP LỚN

## HỌC PHẦN: LẬP TRÌNH WEB

### Đề tài: Xây dựng hạ tầng máy chủ đa tên miền (Multi-domain Hosting) và tích hợp dịch vụ RESTful API bằng Docker, Nginx, Node-RED, Cloudflare Tunnel


---

## THÔNG TIN SINH VIÊN THỰC HIỆN

**Họ và tên:** Lưu Minh Trí

**Mã sinh viên:** K235480106104

**Lớp:** K59.KTP

**Học phần:** Lập trình Web

---


## PHẦN 0. CẤU TRÚC DỰ ÁN VÀ SƠ ĐỒ HỆ THỐNG

### 0.1. Cấu trúc thư mục dự án

Thư mục gốc làm việc trên máy ảo Linux bắt buộc có họ tên và mã sinh viên:

```text
BTL_Web_LuuMinhTri_K235480106104/
├── docker-compose.yml
├── .gitignore
├── README.md
├── images/               (toàn bộ ảnh minh chứng)
├── nginx/
│   └── conf.d/
│       ├── web1.conf
│       └── web2.conf
├── sites/
│   ├── web1/
│   │   └── index.html
│   └── web2/
│       └── index.html
├── nodered/
│   └── data/             (chứa flows.json của Node-RED)
└── mariadb/
    └── data/             (dữ liệu CSDL, KHÔNG đẩy lên GitHub)
```

### 0.2. Sơ đồ luồng truy cập của hệ thống

```text
Người dùng (Internet)
        │  HTTPS
        ▼
   Cloudflare (DNS + SSL + Tunnel)
        │  Cloudflare Tunnel (kết nối đi ra từ máy ảo, không cần mở port)
        ▼
  Container cloudflared
        │  http://nginx:80
        ▼
  Container nginx  ──── server_name web1.lmtbot.id.vn ──► /usr/share/nginx/sites/web1
        │
        ├─────────────── server_name web2.lmtbot.id.vn ──► /usr/share/nginx/sites/web2
        │
        └── location /api/ ──► proxy_pass http://nodered:1880/api/
                                      │
                                      ▼
                              Container nodered (RESTful API)

  Container mariadb  ◄──── Container phpmyadmin (quản trị CSDL)
```

### 0.3. Bảng phân chia tên miền

**web1.lmtbot.id.vn** là website tĩnh số 1, do Nginx phục vụ từ thư mục `sites/web1`.

**web2.lmtbot.id.vn** là website số 2, do Nginx phục vụ từ thư mục `sites/web2`, đồng thời Nginx chuyển tiếp đường dẫn `/api/` sang Node-RED.

---

# BÀI TẬP 1. XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

## 1. Thiết lập môi trường hệ điều hành Linux bằng VMware

### Bước 1.1. Chuẩn bị phần mềm và file cài đặt

**1.1.1.** Tải và cài đặt VMware Workstation (bản Pro hoặc Player) trên máy tính Windows.

VMware sau khi cài xong, mở menu `Help > About VMware Workstation` để thấy phiên bản.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/099a2ec5-26c5-4b06-b26d-70df5664405e" />

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/410f9256-4612-41ee-bf19-dfa0107eeb80" />

Cài đặt VMware Workstation

**1.1.2.** Tải file ISO Ubuntu Server 24.04 LTS từ trang chủ `https://ubuntu.com/download/server`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/3f95a6c4-4848-4b38-be04-fb4a50771b05" />


### Bước 1.2. Tạo máy ảo mới trong VMware

**1.2.1.** Mở VMware, chọn `File > New Virtual Machine...`, chọn **Typical (recommended)** rồi bấm `Next`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/d62e466a-c230-43da-80f0-35e5c98c223a" />

Tạo máy ảo mới

**1.2.2.** Chọn **Installer disc image file (iso)**, bấm `Browse...` và trỏ tới file ISO Ubuntu Server vừa tải, bấm `Next`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/be1567c9-f0be-4c9d-a9ef-f7a59ddbef94" />

Chọn file ISO

**1.2.3.** Đặt tên máy ảo là `Ubuntu_K235480106104_LuuMinhTri` và chọn thư mục lưu máy ảo, bấm `Next`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/748b22ee-6598-46ce-9b5f-75e09521f809" />

Đặt tên máy ảo

**1.2.4.** Cấu hình dung lượng đĩa: nhập **40 GB**, chọn **Store virtual disk as a single file**, bấm `Next`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2f74e009-c0c3-4020-8b71-5674d3ef287d" />


**1.2.5.** Bấm `Customize Hardware...` để cấu hình tài nguyên:

Memory: **4096 MB** (tối thiểu 2048 MB).

Processors: **2** nhân.

Network Adapter: chọn **NAT**.

Bấm `Close`, sau đó bấm `Finish`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/006e3d79-208f-47c6-b015-cf1058450772" />

Cấu hình phần cứng máy ảo

### Bước 1.3. Cài đặt Ubuntu Server

**1.3.1.** Bấm `Power on this virtual machine`. Ở màn hình boot chọn **Try or Install Ubuntu Server** rồi nhấn `Enter`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/3d103ba3-ea07-4c56-a675-6368bb73af17" />

Khởi động trình cài Ubuntu

**1.3.2.** Chọn ngôn ngữ **English**, bàn phím **English (US)**, chọn kiểu cài **Ubuntu Server**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/67920eb3-d158-4889-ac5a-c52800ec956c" />


**1.3.3.** Ở bước **Network configuration** giữ mặc định (DHCP qua NAT). Ghi nhớ địa chỉ IP được cấp (ví dụ `192.168.x.x`).

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/b4b4d831-a587-40f5-b65b-712bd805b758" />


Cấu hình mạng Ubuntu

**1.3.4.** Bước Proxy để trống, bước Mirror giữ mặc định, bước Storage chọn **Use an entire disk** (mặc định).

**1.3.5.** Ở bước **Profile setup**, điền thông tin định danh:

Your name: `Luu Minh Tri`

Your server's name: `ubuntu-k235480106104`

Pick a username: `luuminhtri`

Password: đặt mật khẩu và ghi nhớ.

<img width="1911" height="1078" alt="image" src="https://github.com/user-attachments/assets/2251173c-6f79-4cdd-82b7-9e23ab5d6697" />

Thông tin tài khoản Ubuntu

**1.3.6.** Ở bước **SSH configuration**, tích chọn **Install OpenSSH server** để có thể điều khiển từ máy Windows.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/43435147-5dd0-4093-b0af-dc0800e2c90b" />

Cài OpenSSH server

**1.3.7.** Bước Featured Server Snaps **không chọn gì** (Docker sẽ cài thủ công ở phần sau). Chờ quá trình cài đặt hoàn tất, khi hiện `Reboot Now` thì bấm chọn.

Nếu máy báo "Please remove the installation medium", nhấn `Enter`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/488d4922-1209-41cc-a118-881583130125" />


Hoàn tất cài Ubuntu

### Bước 1.4. Đăng nhập và kiểm tra hệ thống

**1.4.1.** Đăng nhập bằng tài khoản `luuminhtri`. Chạy các lệnh sau để cập nhật hệ thống:

```bash
sudo apt update && sudo apt upgrade -y
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/0992c108-3705-4702-8bc9-45ad64269ffa" />

Cập nhật hệ thống Ubuntu

**1.4.2.** Kiểm tra phiên bản hệ điều hành và địa chỉ IP:

```bash
lsb_release -a
ip a
hostname
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/c8f8e2ce-272d-4034-b3fb-0c139efff5db" />

Thông tin hệ thống Ubuntu

**1.4.3.** Từ Windows, mở PowerShell hoặc Windows Terminal và SSH vào máy ảo để thao tác thuận tiện, chụp được toàn màn hình kèm taskbar:

```bash
ssh luuminhtri@<dia-chi-ip-may-ao>
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2f929886-0cc7-4e9e-9119-3c2a4c0656bf" />

Kết nối SSH từ Windows

---

## 2. Cài đặt và cấu hình Docker cùng Docker Compose

### Bước 2.1. Gỡ các gói xung đột (nếu có)

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove -y $pkg; done
```

### Bước 2.2. Thêm kho lưu trữ chính thức của Docker

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/16787c6f-fbba-4ee6-b25d-32ef34c18389" />

Thêm kho lưu trữ Docker

### Bước 2.3. Cài đặt Docker Engine và Docker Compose plugin

```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

<img width="1907" height="1078" alt="image" src="https://github.com/user-attachments/assets/b65a6849-86d6-46e0-9133-102d784419d2" />

Cài đặt Docker

### Bước 2.4. Cho phép chạy Docker không cần sudo

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Bước 2.5. Kiểm tra cài đặt

```bash
docker --version
docker compose version
docker run hello-world
sudo systemctl status docker --no-pager
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/49ab1275-7127-4780-b5b0-77001180409e" />

Kiểm tra Docker

---

## 3. Chuẩn bị tên miền và Cloudflare Tunnel

### Bước 3.1. Đưa tên miền `lmtbot.id.vn` về quản lý bởi Cloudflare

**3.1.1.** Đăng nhập `https://dash.cloudflare.com`, chọn `Add a domain` (hoặc `Onboard a domain`), nhập `lmtbot.id.vn`, chọn gói **Free**.


**3.1.2.** Cloudflare hiển thị hai Nameserver (dạng `xxx.ns.cloudflare.com`). Đăng nhập trang quản lý của nhà đăng ký tên miền `.id.vn` (nơi bạn mua tên miền), vào mục quản lý **DNS / Nameserver** và thay bằng hai Nameserver của Cloudflare.


**3.1.3.** Quay lại Cloudflare, bấm `Check nameservers now`, chờ trạng thái chuyển thành **Active** (có thể mất từ vài phút đến vài giờ).

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/20c114b2-70b6-4ab6-a197-208b7cc5b0fd" />

Tên miền Active trên Cloudflare

### Bước 3.2. Tạo Cloudflare Tunnel và lấy Token

**3.2.1.** Trên Cloudflare vào **Zero Trust** (hoặc `Networking > Tunnels` tùy giao diện mới), chọn `Create a tunnel`.

**3.2.2.** Chọn loại **Cloudflared**, đặt tên tunnel là `tunnel-k235480106104`, bấm `Save tunnel`.

<img width="1912" height="1078" alt="image" src="https://github.com/user-attachments/assets/f099921b-aa57-4ffa-bd37-3c8536e6edc2" />

Tạo Cloudflare Tunnel

**3.2.3.** Ở màn hình chọn môi trường, chọn **Docker**. Trang sẽ hiển thị lệnh dạng `docker run cloudflare/cloudflared:latest tunnel --no-autoupdate run --token eyJh...`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/99be9fef-1108-4317-b391-50865c63326a" />

Token của Tunnel

---

## 4. Triển khai hệ thống dịch vụ bằng docker-compose.yml

### Bước 4.1. Tạo cấu trúc thư mục dự án

```bash
mkdir -p ~/BTL_Web_LuuMinhTri_K235480106104
cd ~/BTL_Web_LuuMinhTri_K235480106104

mkdir -p images
mkdir -p nginx/conf.d
mkdir -p sites/web1 sites/web2
mkdir -p nodered/data
mkdir -p mariadb/data

# Node-RED trong container chạy bằng user có UID 1000, cần cấp quyền ghi
sudo chown -R 1000:1000 nodered/data

tree -a -L 3 || ls -R
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/a0087e8a-0768-4e92-a60c-e66aaa5368e4" />


Cây thư mục dự án

### Bước 4.2. Tạo file `.gitignore`

Mật khẩu MariaDB và token Cloudflare Tunnel được khai báo trực tiếp trong `docker-compose.yml` ở bước 4.3.

Tạo file `.gitignore` để không đẩy dữ liệu CSDL và các file tạm của Node-RED lên GitHub:

```bash
cat > .gitignore << 'EOF'
mariadb/data/
nodered/data/node_modules/
nodered/data/.npm/
nodered/data/.config*
nodered/data/.flows*.backup
nodered/data/*_cred.json
nodered/data/.runtime.json
nodered/data/.sessions.json
EOF
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/4e6133ee-9df7-42d0-b057-c6d6051b0a10" />

Tạo gitignore

### Bước 4.3. Viết file `docker-compose.yml`

```bash
nano docker-compose.yml
```


```yaml
name: btl_web_k235480106104

services:
  # ---------- Web server / Reverse proxy ----------
  nginx:
    image: nginx:stable
    container_name: nginx_k235480106104
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./sites:/usr/share/nginx/sites:ro
    depends_on:
      - nodered
    networks:
      - btl_net

  # ---------- Backend API ----------
  nodered:
    image: nodered/node-red:latest
    container_name: nodered_k235480106104
    restart: unless-stopped
    environment:
      - TZ=Asia/Ho_Chi_Minh
    ports:
      - "1880:1880"
    volumes:
      - ./nodered/data:/data
    networks:
      - btl_net

  # ---------- Cơ sở dữ liệu ----------
  mariadb:
    image: mariadb:11
    container_name: mariadb_k235480106104
    restart: unless-stopped
    environment:
      - MARIADB_ROOT_PASSWORD=Root@K235480106104
      - MARIADB_DATABASE=btl_web
      - MARIADB_USER=luuminhtri
      - MARIADB_PASSWORD=Tri@K235480106104
      - TZ=Asia/Ho_Chi_Minh
    volumes:
      - ./mariadb/data:/var/lib/mysql
    networks:
      - btl_net

  # ---------- Quản trị CSDL ----------
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin_k235480106104
    restart: unless-stopped
    environment:
      - PMA_HOST=mariadb
      - PMA_PORT=3306
    ports:
      - "8081:80"
    depends_on:
      - mariadb
    networks:
      - btl_net

  # ---------- Cloudflare Tunnel ----------
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared_k235480106104
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      - TUNNEL_TOKEN=eyJhIjoiOTg4MTkxYTdiYjQxNWRmOTVlMDlhNzAzMzMyNTRlNzciLCJ0IjoiZDgxMmViNGItY2Y4NC00ODM2LTkwYWQtM2IwNWEwOGM5MmIwIiwicyI6Ik5qazROamhrTnprdE1UWmtOeTAwWmpFeExUaG1NR0V0TUdSalltUXlORGxtTURRMiJ9
    depends_on:
      - nginx
    networks:
      - btl_net

networks:
  btl_net:
    driver: bridge
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/fe27a252-f503-4a27-b359-97b041dafaec" />

File docker-compose

Giải thích nhanh các thành phần:

**nginx**: web server và reverse proxy, nhận mọi request từ tunnel và phân phối theo tên miền.

**nodered**: dịch vụ backend, dùng để xây dựng RESTful API ở Bài tập 2.

**mariadb**: hệ quản trị cơ sở dữ liệu.

**phpmyadmin**: giao diện web quản trị MariaDB, kết nối tới host `mariadb` trong cùng mạng Docker.

**cloudflared**: kết nối đi ra Cloudflare, đưa traffic từ Internet vào Nginx mà không cần mở port trên router hay máy ảo.

**btl_net**: mạng bridge riêng để các container gọi nhau bằng tên dịch vụ (`nginx`, `nodered`, `mariadb`).

### Bước 4.4. Tạo trang web cho Website 1

```bash
nano sites/web1/index.html
```

Nội dung:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 1 - Lưu Minh Trí - K235480106104</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: "Segoe UI", Arial, sans-serif;
      background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
      color: #fff;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .card {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.2);
      border-radius: 16px;
      padding: 40px;
      max-width: 560px;
      width: 92%;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
    }
    h1 { margin-top: 0; font-size: 26px; }
    table { width: 100%; border-collapse: collapse; margin-top: 16px; }
    td { padding: 10px 6px; border-bottom: 1px solid rgba(255, 255, 255, 0.15); }
    td:first-child { color: #9bd3ff; width: 40%; }
    .badge { display: inline-block; margin-top: 18px; padding: 6px 14px; border-radius: 20px; background: #1f9d55; font-size: 14px; }
    footer { margin-top: 20px; font-size: 13px; opacity: 0.75; }
  </style>
</head>
<body>
  <div class="card">
    <h1>WEBSITE 1 - BÀI TẬP LỚN LẬP TRÌNH WEB</h1>
    <table>
      <tr><td>Họ và tên</td><td>Lưu Minh Trí</td></tr>
      <tr><td>Mã sinh viên</td><td>K235480106104</td></tr>
      <tr><td>Lớp</td><td>K59.KTP</td></tr>
      <tr><td>Học phần</td><td>Lập trình Web</td></tr>
      <tr><td>Tên miền</td><td>web1.lmtbot.id.vn</td></tr>
    </table>
    <span class="badge">Phục vụ bởi Nginx trong Docker qua Cloudflare Tunnel</span>
    <footer>Trang tĩnh số 1 trong hệ thống Multi-domain Hosting</footer>
  </div>
</body>
</html>
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/b5766e47-c610-47a2-be04-11e017235390" />


### Bước 4.5. Tạo trang web tạm cho Website 2 

```bash
nano sites/web2/index.html
```

Nội dung:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 2 - Lưu Minh Trí - K235480106104</title>
  <style>
    body { font-family: "Segoe UI", Arial, sans-serif; background: #fff7ed; color: #431407; display: flex; align-items: center; justify-content: center; min-height: 100vh; margin: 0; }
    .card { background: #fff; border-radius: 16px; padding: 40px; max-width: 560px; width: 92%; box-shadow: 0 10px 30px rgba(0,0,0,.15); border-top: 6px solid #ea580c; }
    td { padding: 10px 6px; border-bottom: 1px solid #fed7aa; }
    td:first-child { color: #c2410c; width: 40%; }
    table { width: 100%; border-collapse: collapse; }
  </style>
</head>
<body>
  <div class="card">
    <h1>WEBSITE 2 - BÀI TẬP LỚN LẬP TRÌNH WEB</h1>
    <table>
      <tr><td>Họ và tên</td><td>Lưu Minh Trí</td></tr>
      <tr><td>Mã sinh viên</td><td>K235480106104</td></tr>
      <tr><td>Lớp</td><td>K59.KTP</td></tr>
      <tr><td>Học phần</td><td>Lập trình Web</td></tr>
      <tr><td>Tên miền</td><td>web2.lmtbot.id.vn</td></tr>
    </table>
  </div>
</body>
</html>
```
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/a5c95efa-a559-4016-bcca-243c969c0a95" />



### Bước 4.6. Cấu hình Nginx Virtual Host cho 02 tên miền

**Tạo file `nginx/conf.d/web1.conf`:**

```bash
nano nginx/conf.d/web1.conf
```

```nginx
server {
    listen 80;
    server_name web1.lmtbot.id.vn;

    root /usr/share/nginx/sites/web1;
    index index.html;

    access_log /var/log/nginx/web1.access.log;
    error_log  /var/log/nginx/web1.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/61928cc3-c672-474d-9976-7b5b4759df97" />

**Tạo file `nginx/conf.d/web2.conf`**:

```bash
nano nginx/conf.d/web2.conf
```

```nginx
server {
    listen 80;
    server_name web2.lmtbot.id.vn;

    root /usr/share/nginx/sites/web2;
    index index.html;

    access_log /var/log/nginx/web2.access.log;
    error_log  /var/log/nginx/web2.error.log;

    location / {
        try_files $uri $uri/ =404;
    }

    # Reverse proxy: chuyển mọi request /api/... sang Node-RED
    location /api/ {
        proxy_pass http://nodered:1880/api/;

        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;

        proxy_connect_timeout 10s;
        proxy_read_timeout    30s;

        add_header Cache-Control "no-store";
    }
}
```
<img width="1915" height="1078" alt="image" src="https://github.com/user-attachments/assets/8b9d1fac-0635-4930-9373-057054b2fd90" />

Cấu hình Nginx web1 và web2

Giải thích: mỗi khối `server` có `server_name` khác nhau, Nginx đọc header `Host` của request để biết nên phục vụ website nào. Đây chính là cơ chế **Virtual Host (name-based)** cho phép một máy chủ chạy nhiều website độc lập.

### Bước 4.7. Kiểm tra cú pháp và khởi chạy toàn bộ dịch vụ

**4.7.1.** Kiểm tra cú pháp file compose:

```bash
docker compose config --quiet && echo "docker-compose.yml hop le"
```

**4.7.2.** Khởi chạy tất cả container ở chế độ nền:

```bash
docker compose up -d
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2bfef80e-7519-43c7-a55d-c51a15c41c51" />


Chạy docker compose up

**4.7.3.** Kiểm tra trạng thái các container (cả 5 dịch vụ phải ở trạng thái `Up`):

```bash
docker compose ps
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/0b36e557-eb06-4ae5-977b-877cb8f7c6bd" />

Kiểm tra docker compose ps

**4.7.4.** Kiểm tra nhật ký Nginx và cloudflared để chắc chắn không có lỗi:

```bash
docker compose logs nginx --tail=20
docker compose logs cloudflared --tail=20
```

Ở log của cloudflared phải thấy dòng có nội dung `Registered tunnel connection` (nhiều kết nối).

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/67145e4f-cef4-4c6a-a592-da46490d0e4c" />

Log cloudflared

**4.7.5.** Kiểm tra Nginx hoạt động ngay trong máy ảo, giả lập header `Host` của từng tên miền:

```bash
curl -s -H "Host: web1.lmtbot.id.vn" http://localhost | grep -i "<title>"
curl -s -H "Host: web2.lmtbot.id.vn" http://localhost | grep -i "<title>"
```

Kết quả phải ra hai tiêu đề khác nhau, chứng minh Nginx tách biệt được 2 website.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/be008478-b343-472a-941d-d33e7aaa1210" />

Kiểm tra Virtual Host bằng curl

**4.7.6.** Kiểm tra truy cập từ máy Windows tới các dịch vụ quản trị bằng địa chỉ IP của máy ảo:

phpMyAdmin: `http://<ip-may-ao>:8081` (đăng nhập user `root` hoặc `luuminhtri` với mật khẩu khai báo trong `docker-compose.yml`).

Node-RED: `http://<ip-may-ao>:1880`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/e3709cca-a269-4591-bfd9-4612fa344cbb" />


Giao diện phpMyAdmin

<img width="1912" height="1078" alt="image" src="https://github.com/user-attachments/assets/7afd5959-403c-4925-9e0a-bc5fbf467571" />

Giao diện Node-RED

---

## 5. Cấu hình Public Hostname trong Cloudflare Tunnel (đưa 02 website ra Internet)

### Bước 5.1. Thêm Public Hostname cho Website 1

**5.1.1.** Trên Cloudflare, mở tunnel `tunnel-k235480106104`, chọn `Edit`, sang tab **Public Hostname** (hoặc **Published application routes**), bấm `Add a public hostname`.

**5.1.2.** Điền thông tin:

Subdomain: `web1`

Domain: `lmtbot.id.vn`

Path: để trống

Type: `HTTP`

URL: `nginx:80`

Bấm `Save hostname`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/47bec557-379c-40bb-8a51-945090640fec" />

Public Hostname web1

### Bước 5.2. Thêm Public Hostname cho Website 2

Lặp lại các thao tác trên với:

Subdomain: `web2`

Domain: `lmtbot.id.vn`

Type: `HTTP`

URL: `nginx:80`

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/dc3e4aa1-885b-4553-af38-19656570bdd3" />

Public Hostname web2


### Bước 5.3. Kiểm tra bản ghi DNS được tự động tạo

Vào `DNS > Records` của tên miền `lmtbot.id.vn`, phải thấy hai bản ghi **CNAME** `web1` và `web2` trỏ tới `<tunnel-id>.cfargotunnel.com` ở trạng thái **Proxied** (đám mây màu cam).

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/04352276-7af1-4d8e-8a14-399ad8918e73" />

Bản ghi DNS Cloudflare

### Bước 5.4. Kiểm tra trạng thái tunnel

Tại trang `Tunnels`, tunnel phải ở trạng thái **HEALTHY**.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/83795509-827d-4331-91eb-28bb7b372d99" />

Tunnel Healthy

---

## 6. Kết quả vận hành thực tế trên trình duyệt qua tên miền thật

**6.1.** Mở trình duyệt trên Windows, truy cập `https://web1.lmtbot.id.vn`. Phải hiển thị trang Website 1 có thông tin Lưu Minh Trí, K235480106104, K59.KTP, Lập trình Web, kèm ổ khóa HTTPS.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/4c079fe2-6a0b-4bb8-ad7d-627eeeae7fc4" />

Kết quả truy cập web1

**6.2.** Truy cập `https://web2.lmtbot.id.vn`. Phải hiển thị trang Website 2, nội dung khác Website 1.

<img width="1912" height="1078" alt="image" src="https://github.com/user-attachments/assets/36654d9e-ee96-46ee-aae2-62380496dc8f" />


Kết quả truy cập web2


---

## 7. TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM (BÀI TẬP 1)

### 7.1. Những gì đã hoàn thành

Dựng thành công máy ảo Ubuntu Server 24.04 trên VMware.

Cài đặt Docker và Docker Compose từ kho chính thức.

Khởi chạy đồng thời 5 dịch vụ: nginx, nodered, mariadb, phpmyadmin, cloudflared bằng một file `docker-compose.yml`.

Cấu hình Nginx Virtual Host chạy độc lập 2 website ứng với 2 tên miền phụ `web1.lmtbot.id.vn` và `web2.lmtbot.id.vn`.

Công khai ra Internet qua Cloudflare Tunnel với HTTPS mà không cần mở port hay IP tĩnh.

### 7.2. Các lỗi kỹ thuật thường gặp, cách khắc phục và kiến thức rút ra

**Lỗi 1: Tên miền không chuyển sang trạng thái Active trên Cloudflare.**

Nguyên nhân: chưa đổi Nameserver tại nhà đăng ký tên miền, hoặc đổi chưa lan truyền xong.

Khắc phục: kiểm tra lại đúng 2 Nameserver Cloudflare cung cấp, chờ và bấm `Check nameservers now`; kiểm tra bằng lệnh `nslookup -type=NS lmtbot.id.vn`.

Kiến thức rút ra: Cloudflare Tunnel chỉ tạo được DNS tự động khi domain đã Active trên Cloudflare.

**Lỗi 2: `permission denied while trying to connect to the Docker daemon socket`.**

Nguyên nhân: user chưa thuộc nhóm `docker`.

Khắc phục: chạy `sudo usermod -aG docker $USER` rồi đăng xuất đăng nhập lại hoặc dùng `newgrp docker`.

Kiến thức rút ra: Docker daemon chạy với quyền root, user thường cần được cấp vào nhóm `docker`.

**Lỗi 3: Container Node-RED liên tục khởi động lại (`Restarting`), log báo `EACCES: permission denied` ở thư mục `/data`.**

Nguyên nhân: thư mục `nodered/data` trên máy host thuộc root, trong khi Node-RED chạy với UID 1000.

Khắc phục: `sudo chown -R 1000:1000 nodered/data` rồi `docker compose restart nodered`.

Kiến thức rút ra: quyền sở hữu thư mục bind mount phải khớp với user chạy trong container.

**Lỗi 4: Nginx báo `host not found in upstream "nodered"` và container thoát.**

Nguyên nhân: Nginx khởi động trước khi Node-RED sẵn sàng hoặc hai container không cùng mạng.

Khắc phục: khai báo `depends_on` và đặt cùng mạng `btl_net`.

Kiến thức rút ra: tên dịch vụ chỉ phân giải được trong cùng mạng Docker do DNS nội bộ của Docker cấp.

**Lỗi 5: Truy cập cả hai tên miền đều ra cùng một trang hoặc ra trang mặc định của Nginx.**

Nguyên nhân: file `default.conf` mặc định còn tồn tại, hoặc `server_name` viết sai chính tả.

Khắc phục: mount thư mục `./nginx/conf.d` đè lên `/etc/nginx/conf.d` (loại bỏ `default.conf`), kiểm tra lại `server_name`, chạy `docker compose exec nginx nginx -t` rồi `docker compose restart nginx`.

Kiến thức rút ra: Nginx chọn server block theo header `Host`, nếu không khớp sẽ dùng server block đầu tiên.

**Lỗi 6: Cloudflare hiển thị lỗi 502 Bad Gateway hoặc Error 1033.**

Nguyên nhân: sai URL dịch vụ (ví dụ nhập `localhost:80` thay vì `nginx:80`), hoặc container cloudflared chưa chạy, token sai.

Khắc phục: sửa URL thành `nginx:80`, kiểm tra `docker compose logs cloudflared`, kiểm tra lại token trong `docker-compose.yml`.

Kiến thức rút ra: `localhost` trong container cloudflared là chính nó, không phải Nginx.

**Lỗi 7: Chạy `docker compose up` báo lỗi cú pháp YAML (`yaml: line xx: mapping values are not allowed` hoặc `did not find expected key`).**

Nguyên nhân: sai thụt lề (YAML không cho dùng phím Tab) hoặc thiếu khoảng trắng sau dấu `:` và `-`.

Khắc phục: dùng 2 khoảng trắng cho mỗi cấp thụt lề, chạy `docker compose config` để xem dòng lỗi và sửa.

Kiến thức rút ra: YAML rất nhạy với thụt lề, luôn kiểm tra file bằng `docker compose config --quiet` trước khi chạy.

### 7.3. Bài học rút ra

Container hóa giúp triển khai nhanh, đồng nhất, dễ tái lập chỉ bằng một lệnh `docker compose up -d`.

Reverse proxy và Virtual Host cho phép một máy chủ phục vụ nhiều tên miền.

Cloudflare Tunnel giải quyết bài toán công khai dịch vụ từ mạng nội bộ an toàn, không cần mở port, có sẵn HTTPS.

Không bao giờ đưa mật khẩu và token thật lên GitHub công khai, phải thay bằng chuỗi mẫu trước khi `git push`.

---

# BÀI TẬP 2. XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API 

## 1. Thiết kế API

### Bước 1.1. Mô tả bài toán và thuật toán tự thiết kế

**Bài toán:** API quản lý danh sách sinh viên đóng quỹ lớp (`name`, `money`), cho phép lọc, tìm kiếm, sắp xếp và tự động thống kê.

**Endpoint:** `GET https://web2.lmtbot.id.vn/api/dssv`

**Tham số truy vấn (query string):**

`sort` có giá trị `asc` hoặc `desc` (mặc định `desc`): sắp xếp theo số tiền.

`min` là số, chỉ lấy sinh viên có `money >= min` (mặc định `0`).

`q` là chuỗi, chỉ lấy sinh viên có tên chứa chuỗi này (không phân biệt hoa thường).

**Thuật toán xử lý trong node function:**

Bước A: đọc và kiểm tra hợp lệ tham số, nếu sai trả về `ok = 0` kèm mã HTTP 400.

Bước B: lọc danh sách theo `min` và `q`.

Bước C: sắp xếp theo `money` tăng hoặc giảm.

Bước D: gán thứ hạng `hang` cho từng sinh viên sau khi sắp xếp.

Bước E: tính tổng tiền, trung bình, người nhiều nhất, người ít nhất.

Bước F: đóng gói JSON và trả về.

**Định dạng JSON phản hồi (đúng mẫu đề bài, bổ sung thêm trường thống kê):**

```json
{
  "ok": 1,
  "msg": "thành công",
  "tong": 1650,
  "trungbinh": 275,
  "dssv": [
    { "hang": 1, "name": "Lưu Minh Trí", "money": 500 },
    { "hang": 2, "name": "David", "money": 456 }
  ]
}
```

## 2. Xây dựng Backend API bằng Node-RED

### Bước 2.1. Mở giao diện Node-RED

Truy cập `http://<ip-may-ao>:1880` từ trình duyệt trên Windows.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/f60267d7-a671-4fec-9a33-3bd36ce94b3d" />

Giao diện Node-RED trống

### Bước 2.2. Kéo thả node `http in`

**2.2.1.** Từ palette bên trái, kéo node **http in** vào vùng làm việc, nhấp đúp để cấu hình:

Method: `GET`

URL: `/api/dssv`

Name: `GET /api/dssv`

Bấm `Done`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/ecf1c152-dd10-4810-93b9-96f861821cad" />

Node http in

### Bước 2.3. Kéo thả node `function`

**2.3.1.** Kéo node **function** vào, nhấp đúp, đặt Name là `Xu ly danh sach SV`, dán đoạn mã sau vào tab **On Message**:

```javascript
// ===== DỮ LIỆU MẪU =====
const dssv = [
  { name: "Lưu Minh Trí", money: 500 },
  { name: "Cốp",          money: 123 },
  { name: "David",        money: 456 },
  { name: "Nguyễn Văn A", money: 210 },
  { name: "Trần Thị B",   money: 90  },
  { name: "Lê Văn C",     money: 271 }
];

// ===== BƯỚC A: ĐỌC VÀ KIỂM TRA THAM SỐ =====
const query   = (msg.req && msg.req.query) ? msg.req.query : {};
const sort    = String(query.sort || "desc").toLowerCase();
const min     = (query.min === undefined || query.min === "") ? 0 : Number(query.min);
const keyword = String(query.q || "").toLowerCase().trim();

if (!["asc", "desc"].includes(sort) || Number.isNaN(min)) {
  msg.statusCode = 400;
  msg.payload = {
    ok: 0,
    msg: "Tham số không hợp lệ: sort=asc|desc, min=số",
    dssv: []
  };
  return msg;
}

// ===== BƯỚC B: LỌC =====
let ds = dssv.filter(sv =>
  sv.money >= min && sv.name.toLowerCase().includes(keyword)
);

// ===== BƯỚC C: SẮP XẾP =====
ds.sort((a, b) => sort === "asc" ? a.money - b.money : b.money - a.money);

// ===== BƯỚC D: GÁN THỨ HẠNG =====
ds = ds.map((sv, i) => ({ hang: i + 1, name: sv.name, money: sv.money }));

// ===== BƯỚC E: THỐNG KÊ =====
const tong = ds.reduce((s, sv) => s + sv.money, 0);
const trungbinh = ds.length ? Math.round((tong / ds.length) * 100) / 100 : 0;

// ===== BƯỚC F: ĐÓNG GÓI KẾT QUẢ =====
msg.statusCode = 200;
msg.payload = {
  ok: 1,
  msg: "thành công",
  tong: tong,
  trungbinh: trungbinh,
  dssv: ds
};
return msg;
```

Bấm `Done`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/b43bf0df-b793-49fd-9407-166a0bc6365e" />

Node function

### Bước 2.4. Kéo thả node `http response`

**2.4.1.** Kéo node **http response** vào, nhấp đúp, cấu hình:

Bấm `Done`.

<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/20d640ba-718d-4c61-bac5-71a2269b08c4" />

Node http response

### Bước 2.5. Nối dây và triển khai (Deploy)

**2.5.1.** Nối `http in` → `function` → `http response`, sau đó bấm nút đỏ **Deploy** ở góc trên bên phải.

Trạng thái phải hiện thông báo "Successfully deployed".

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/7c8467c4-e35a-4131-8563-4f68f41e959f" />

Luồng Node-RED hoàn chỉnh

### Bước 2.6. Kiểm tra API trực tiếp tại Node-RED (chưa qua Nginx)

Mở trình duyệt Windows truy cập: `http://<ip-may-ao>:1880/api/dssv`

Phải thấy JSON trả về đúng định dạng.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/00b5b1ed-38c1-4337-995d-9e2a89a531b4" />

API gọi trực tiếp cổng 1880

Kiểm tra thêm bằng `curl` trong máy ảo:

```bash
curl -s "http://localhost:1880/api/dssv?sort=asc&min=100" | head -c 600
curl -s -i "http://localhost:1880/api/dssv?sort=abc"
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/5d4be612-1ada-4469-ad3c-e297aab38cc8" />

Kiểm tra API bằng curl

### Bước 2.7. Lưu flow vào thư mục dự án

Node-RED tự lưu luồng vào `nodered/data/flows.json` (do đã mount volume). Kiểm tra:

```bash
ls -la nodered/data/
cat nodered/data/flows.json | head -n 30
```

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/48c1efd5-a8c9-484a-8a38-1b375f300f2c" />
File flows.json

---

## 3. Định tuyến API qua Reverse Proxy Nginx

### Bước 3.1. Giải thích vấn đề CORS và Mixed Content

**CORS:** nếu trang web ở `https://web2.lmtbot.id.vn` gọi API ở một origin khác (ví dụ `http://IP:1880`), trình duyệt sẽ chặn do khác origin.

**Mixed Content:** trang chạy HTTPS (do Cloudflare cấp) mà gọi API qua HTTP sẽ bị trình duyệt chặn.

**Giải pháp:** dùng Nginx làm reverse proxy, để trang web gọi API bằng **đường dẫn tương đối `/api/dssv`** cùng tên miền, cùng giao thức HTTPS. Khi đó request là **same-origin**, không phát sinh CORS lẫn Mixed Content.

### Bước 3.2. Cấu hình location và proxy_pass

Cấu hình này đã được viết sẵn ở file `nginx/conf.d/web2.conf`. Mở lại file để xác nhận:

```bash
cat nginx/conf.d/web2.conf
```

Đoạn quan trọng:

```nginx
location /api/ {
    proxy_pass http://nodered:1880/api/;

    proxy_http_version 1.1;
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;

    add_header Cache-Control "no-store";
}
```

### Bước 3.3. Kiểm tra cú pháp và nạp lại cấu hình Nginx

```bash
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
```

Phải thấy `syntax is ok` và `test is successful`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/bc138c06-914c-4d15-b6ab-6fac2a777a3e" />

Nginx test và reload

### Bước 3.4. Kiểm tra API đi qua Nginx

Trong máy ảo:

```bash
curl -s -H "Host: web2.lmtbot.id.vn" "http://localhost/api/dssv?sort=desc"
```

Từ trình duyệt Windows truy cập: `https://web2.lmtbot.id.vn/api/dssv`

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/0ac73c12-7601-4d7e-b775-ac36d66b786a" />


API qua tên miền thật

---

## 4. Tích hợp Frontend (fetch API) hiển thị dữ liệu trực quan

### Bước 4.1. Viết lại trang Website 2

```bash
nano sites/web2/index.html
```

Xóa nội dung cũ và dán toàn bộ mã sau:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Website 2 + API - Lưu Minh Trí - K235480106104</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; font-family: "Segoe UI", Arial, sans-serif; background: #f1f5f9; color: #0f172a; }
    header { background: linear-gradient(90deg, #1e3a8a, #2563eb); color: #fff; padding: 24px 16px; text-align: center; }
    header h1 { margin: 0 0 6px; font-size: 24px; }
    .info { display: inline-block; text-align: left; margin-top: 10px; background: rgba(255,255,255,.15); padding: 10px 18px; border-radius: 10px; line-height: 1.7; }
    main { max-width: 860px; margin: 24px auto; padding: 0 16px; }
    .panel { background: #fff; border-radius: 12px; padding: 20px; box-shadow: 0 4px 14px rgba(0,0,0,.08); margin-bottom: 20px; }
    .controls { display: flex; flex-wrap: wrap; gap: 12px; align-items: end; }
    label { display: flex; flex-direction: column; font-size: 14px; gap: 4px; }
    input, select, button { padding: 9px 12px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 15px; }
    button { background: #2563eb; color: #fff; border: none; cursor: pointer; }
    button:hover { background: #1d4ed8; }
    .stats { display: flex; gap: 16px; flex-wrap: wrap; margin-bottom: 14px; }
    .stat { flex: 1; min-width: 150px; background: #eff6ff; border-radius: 10px; padding: 12px; text-align: center; }
    .stat b { display: block; font-size: 22px; color: #1d4ed8; }
    table { width: 100%; border-collapse: collapse; }
    th, td { padding: 10px; border-bottom: 1px solid #e2e8f0; text-align: left; }
    th { background: #f8fafc; }
    .bar-wrap { background: #e2e8f0; border-radius: 6px; height: 14px; overflow: hidden; }
    .bar { background: #22c55e; height: 100%; }
    #status { margin: 8px 0; font-weight: 600; }
    .err { color: #dc2626; }
    .ok { color: #16a34a; }
    pre { background: #0f172a; color: #e2e8f0; padding: 14px; border-radius: 10px; overflow-x: auto; font-size: 13px; }
  </style>
</head>
<body>
  <header>
    <h1>WEBSITE 2 - TÍCH HỢP RESTful API (NODE-RED)</h1>
    <div class="info">
      Họ và tên: <b>Lưu Minh Trí</b><br>
      Mã sinh viên: <b>K235480106104</b><br>
      Lớp: <b>K59.KTP</b><br>
      Học phần: <b>Lập trình Web</b>
    </div>
  </header>

  <main>
    <section class="panel">
      <h3>Bộ lọc dữ liệu (gọi API /api/dssv)</h3>
      <div class="controls">
        <label>Sắp xếp
          <select id="sort">
            <option value="desc">Tiền giảm dần</option>
            <option value="asc">Tiền tăng dần</option>
          </select>
        </label>
        <label>Tiền tối thiểu
          <input type="number" id="min" value="0" min="0">
        </label>
        <label>Tìm theo tên
          <input type="text" id="q" placeholder="Nhập tên...">
        </label>
        <button id="btnLoad">Tải dữ liệu</button>
      </div>
    </section>

    <section class="panel">
      <div id="status"></div>
      <div class="stats">
        <div class="stat">Số sinh viên<b id="sCount">0</b></div>
        <div class="stat">Tổng tiền<b id="sTong">0</b></div>
        <div class="stat">Trung bình<b id="sTB">0</b></div>
      </div>
      <table>
        <thead>
          <tr><th>Hạng</th><th>Họ tên</th><th>Số tiền</th><th style="width:30%">Biểu đồ</th></tr>
        </thead>
        <tbody id="tbody"></tbody>
      </table>
    </section>

    <section class="panel">
      <h3>JSON thô nhận từ API</h3>
      <pre id="raw">Chưa có dữ liệu</pre>
    </section>
  </main>

  <script>
    const API_URL = "/api/dssv"; // đường dẫn tương đối -> cùng origin, không bị CORS / Mixed Content

    const el = id => document.getElementById(id);

    function td(text) {
      const cell = document.createElement("td");
      cell.textContent = text; // dùng textContent để tránh chèn mã độc (XSS)
      return cell;
    }

    function setStatus(text, ok) {
      const s = el("status");
      s.textContent = text;
      s.className = ok ? "ok" : "err";
    }

    async function loadData() {
      const params = new URLSearchParams({
        sort: el("sort").value,
        min: el("min").value || 0,
        q: el("q").value
      });

      setStatus("Đang tải dữ liệu...", true);

      try {
        const res = await fetch(`${API_URL}?${params.toString()}`);
        const data = await res.json();
        el("raw").textContent = JSON.stringify(data, null, 2);

        if (!data.ok) {
          setStatus("Lỗi từ API: " + data.msg, false);
          el("tbody").replaceChildren();
          return;
        }

        setStatus("API trả về: " + data.msg, true);
        el("sCount").textContent = data.dssv.length;
        el("sTong").textContent = data.tong;
        el("sTB").textContent = data.trungbinh;

        const max = Math.max(...data.dssv.map(sv => sv.money), 1);
        const tbody = el("tbody");
        tbody.replaceChildren();

        data.dssv.forEach(sv => {
          const tr = document.createElement("tr");
          tr.append(td(sv.hang), td(sv.name), td(sv.money));

          const barCell = document.createElement("td");
          const wrap = document.createElement("div");
          wrap.className = "bar-wrap";
          const bar = document.createElement("div");
          bar.className = "bar";
          bar.style.width = (sv.money / max * 100) + "%";
          wrap.appendChild(bar);
          barCell.appendChild(wrap);
          tr.appendChild(barCell);

          tbody.appendChild(tr);
        });
      } catch (err) {
        setStatus("Không gọi được API: " + err.message, false);
      }
    }

    el("btnLoad").addEventListener("click", loadData);
    loadData(); // tự động tải khi mở trang
  </script>
</body>
</html>
```
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/1d1567f6-a975-40d2-a373-fc61d61388a3" />

Mã nguồn HTML JS web2
### Bước 4.2. Kiểm tra giao diện

Vì thư mục `sites` được mount trực tiếp, chỉ cần tải lại trình duyệt (`Ctrl + F5`), không cần khởi động lại container.

**4.2.1.** Truy cập `https://web2.lmtbot.id.vn`. Trang phải hiển thị thông tin sinh viên, bảng danh sách, thống kê và biểu đồ thanh.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/ac0d8ed5-eeef-4a84-ad3b-bc13cc702513" />

Web2 hiển thị dữ liệu

**4.2.2.** Thử đổi bộ lọc: chọn **Tiền tăng dần**, nhập `Tiền tối thiểu = 200`, bấm `Tải dữ liệu`.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2985d074-be06-4a57-9977-d638a869b4a8" />

Web2 lọc và sắp xếp


Thử trường hợp lỗi: truy cập `https://web2.lmtbot.id.vn/api/dssv?sort=abc` để thấy API trả `ok: 0` và mã 400.

<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/d668ed4d-3a2a-42e8-afab-6016ee19c044" />

API trả lỗi 400

### Bước 4.3. Kiểm chứng website 1 vẫn hoạt động độc lập

Truy cập lại `https://web1.lmtbot.id.vn` để chứng minh việc thêm API không ảnh hưởng Website 1.

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/5756ee51-7c81-440e-9fcb-7eab1984d399" />

Web1 vẫn hoạt động

---

## 5. TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM (BÀI TẬP 2)

### 5.1. Những gì đã hoàn thành

Xây dựng RESTful API `GET /api/dssv` bằng Node-RED với ba node `http in`, `function`, `http response`.

Tự thiết kế thuật toán lọc, tìm kiếm, sắp xếp, xếp hạng và thống kê, có kiểm tra tham số đầu vào.

Cấu hình Nginx `location /api/` kèm `proxy_pass` để định tuyến API cùng origin với website.

Lập trình `fetch` API ở frontend, hiển thị dữ liệu dạng bảng, thống kê và biểu đồ thanh.

### 5.2. Các lỗi kỹ thuật thường gặp, cách khắc phục và kiến thức rút ra

**Lỗi 1: API trả về 404 Not Found khi gọi `/api/dssv`.**

Nguyên nhân: chưa bấm Deploy trong Node-RED, hoặc URL ở node `http in` viết thiếu dấu `/` đầu.

Khắc phục: kiểm tra URL là `/api/dssv`, bấm Deploy.

**Lỗi 2: Trình duyệt báo `Mixed Content` hoặc `CORS policy` khi trang HTTPS gọi `http://IP:1880/...`.**

Nguyên nhân: gọi API khác origin và khác giao thức.

Khắc phục: đổi mã JavaScript sang đường dẫn tương đối `/api/dssv` và để Nginx proxy tới Node-RED.

Kiến thức rút ra: reverse proxy gom frontend và backend về một origin, tránh được cả hai lỗi này mà không cần cấu hình CORS.

**Lỗi 3: Nginx báo 502 Bad Gateway khi gọi `/api/...`.**

Nguyên nhân: Nginx không kết nối được tới `nodered:1880` (container Node-RED đang lỗi hoặc sai tên dịch vụ, sai cổng).

Khắc phục: `docker compose ps`, `docker compose logs nodered`, kiểm tra tên dịch vụ trong `proxy_pass`.

**Lỗi 4: Đường dẫn bị nhân đôi hoặc mất (`/api/api/dssv` hoặc `/dssv`).**

Nguyên nhân: viết `proxy_pass` có hoặc không có dấu `/` ở cuối không khớp với `location`.

Khắc phục: dùng `location /api/` đi với `proxy_pass http://nodered:1880/api/;` để đường dẫn được giữ nguyên.

Kiến thức rút ra: Nginx xử lý URI khác nhau tùy việc `proxy_pass` có phần đường dẫn hay không.

**Lỗi 5: Sửa `index.html` nhưng trình duyệt vẫn hiện bản cũ.**

Nguyên nhân: bộ nhớ đệm (cache) của trình duyệt hoặc của Cloudflare.

Khắc phục: nhấn `Ctrl + F5`, hoặc vào Cloudflare chọn `Caching > Purge Cache`.

**Lỗi 6: Tiếng Việt bị lỗi font (`?` hoặc ký tự lạ).**

Nguyên nhân: thiếu `<meta charset="UTF-8">` hoặc thiếu `charset=utf-8` trong header JSON.

Khắc phục: thêm đầy đủ cả hai.

**Lỗi 7: Node-RED không lưu được flow sau khi khởi động lại container.**

Nguyên nhân: chưa mount volume `/data` hoặc sai quyền thư mục.

Khắc phục: mount `./nodered/data:/data` và `chown -R 1000:1000`.

### 5.3. Bài học rút ra

Hiểu cơ chế same-origin và cách dùng reverse proxy để tích hợp frontend, backend an toàn.

Nắm cách dựng API nhanh bằng Node-RED và thiết kế thuật toán xử lý dữ liệu trong node function.

Biết kiểm thử API ở nhiều tầng: trực tiếp (1880), qua Nginx, qua tên miền thật, và bằng DevTools.

Luôn kiểm tra tham số đầu vào của API và dùng `textContent` ở frontend để hạn chế lỗ hổng XSS.

