# Cẩm nang sử dụng TournamentOS

Trang hướng dẫn sử dụng (HDSD) cho hệ thống quản lý giải đấu **TournamentOS**, gồm 3 cẩm nang cho 3 nhóm người dùng:

- **Super Admin** — tạo & thiết lập giải đấu
- **Ban tổ chức (BTC)** — vận hành giải (duyệt VĐV, chia bảng, nhập kết quả…)
- **Đơn vị tham gia (Org Portal)** — đăng ký vận động viên & nội dung thi đấu

> Đây là một **trang web tĩnh** (chỉ gồm HTML + CSS, không cần máy chủ, không cần build). Đây là project **độc lập**, không liên quan tới mã nguồn của Tournament[...]

---

## 📁 Cấu trúc thư mục

```
tournament-hdsd/
├── index.html          ← Trang chủ (giới thiệu + 3 thẻ dẫn tới cẩm nang)
├── super-admin.html    ← Cẩm nang Super Admin
├── btc.html            ← Cẩm nang Ban tổ chức
├── org-portal.html     ← Cẩm nang Đơn vị
├── assets/
│   └── style.css       ← Giao diện dùng chung (2 tông màu: xanh lá / xanh dương)
├── .nojekyll           ← Cần cho GitHub Pages (bỏ qua xử lý Jekyll)
└── README.md           ← File này
```

---

## 👀 Xem thử trên máy (không bắt buộc)

Chỉ cần mở `index.html` bằng trình duyệt là xem được. Nếu trình duyệt chặn file cục bộ, chạy một máy chủ tĩnh đơn giản:

```bash
# Trong thư mục dự án
python3 -m http.server 8000
# rồi mở http://localhost:8000 trên trình duyệt
```

---

## 🚀 Đưa lên mạng bằng GitHub Pages

### Bước 1 — Tạo kho lưu trữ (repository) trên GitHub
1. Đăng nhập GitHub → bấm **New repository**.
2. Đặt tên, ví dụ `tournament-hdsd`. Để **Public**. Bấm **Create repository**.

### Bước 2 — Đẩy code lên (chạy trong thư mục dự án)
```bash
git init
git add .
git commit -m "Cẩm nang sử dụng TournamentOS"
git branch -M main
git remote add origin https://github.com/<TÊN-CỦA-BẠN>/tournament-hdsd.git
git push -u origin main
```
> Thay `<TÊN-CỦA-BẠN>` bằng tên tài khoản GitHub của bạn.

*(Không quen dòng lệnh? Bạn có thể bấm **Add file → Upload files** trên trang repository, kéo-thả toàn bộ nội dung thư mục này vào, rồi **Commit**.)*

### Bước 3 — Bật GitHub Pages
1. Vào repository → tab **Settings** → mục **Pages** (cột bên trái).
2. Phần **Source**, chọn **Deploy from a branch**.
3. Chọn nhánh **main** và thư mục **/ (root)** → bấm **Save**.
4. Đợi khoảng 1 phút. GitHub sẽ hiện đường dẫn dạng:
   ```
   https://<TÊN-CỦA-BẠN>.github.io/tournament-hdsd/
   ```
   Mở đường dẫn đó — trang cẩm nang đã chạy online. 🎉

> File `.nojekyll` đã có sẵn để Pages hiển thị trang tĩnh đúng cách. Không cần làm gì thêm.

---

## ✏️ Chỉnh sửa nội dung

- Muốn sửa chữ/hướng dẫn: mở file `.html` tương ứng bằng bất kỳ trình soạn thảo nào (kể cả Notepad), sửa phần chữ rồi lưu lại.
- Muốn đổi màu/giao diện chung: sửa `assets/style.css`.
- Mỗi cẩm nang dùng 1 trong 2 tông màu, đặt ở thẻ `<body>`:
  - `class="theme-emerald"` → tông **xanh lá** (Super Admin, BTC)
  - `class="theme-blue"` → tông **xanh dương** (Đơn vị)
- Sau khi sửa, đẩy lại lên GitHub (`git add . && git commit -m "..." && git push`) là trang tự cập nhật.

---

## ℹ️ Ghi chú

- Các màn hình minh hoạ trong cẩm nang được **dựng lại bằng HTML/CSS** cho gọn nhẹ và luôn hiển thị đúng (không phụ thuộc ảnh chụp).
- Trang chạy tốt cả trên máy tính lẫn điện thoại.
