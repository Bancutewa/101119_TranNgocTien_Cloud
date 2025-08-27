# Hướng Dẫn Git Cho Người Mới Bắt Đầu

## Mục tiêu
- Hiểu **Git** và **GitHub**.
- Phân biệt **local** và **remote**.
- Làm việc với **branches**.
- Thực hiện thay đổi và đồng bộ hóa repository.
- Sử dụng **GitHub Desktop** để quản lý Git.

---

## Bước 0: Cài đặt Git và tạo tài khoản GitHub
1. Tải **Git** từ [git-scm.com](https://git-scm.com/downloads).
2. Tải **GitHub Desktop** từ [desktop.github.com](https://desktop.github.com).
3. Tạo tài khoản miễn phí trên [GitHub](https://github.com).

**Git** là công cụ quản lý phiên bản, **GitHub** là nền tảng lưu trữ mã nguồn. **Remotes** là các nền tảng như GitHub, GitLab, giúp chia sẻ mã nguồn.

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 1: Tạo local repository
1. Mở **terminal** (Command Prompt hoặc Terminal).
2. Di chuyển đến thư mục dự án:
   ```bash
   cd ~/Desktop/projects
   ```
3. Tạo thư mục mới:
   ```bash
   mkdir MyFirstRepo
   cd MyFirstRepo
   ```
4. Sao chép tệp (ví dụ: `Mongoose 101.docx`) vào thư mục.
5. Khởi tạo repository:
   ```bash
   git init
   ```
6. Kiểm tra nội dung thư mục:
   ```bash
   dir /b  # Windows
   ls       # macOS/Linux
   ```

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 2: Theo dõi tệp
1. Kiểm tra trạng thái repository:
   ```bash
   git status
   ```
   Git nhận biết tệp mới (như `Mongoose 101.docx`) nhưng chưa theo dõi.
2. **Staging environment**: Nơi chuẩn bị tệp trước khi **commit**.
3. **Commit**: Bản ghi chép thay đổi.

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 3: Thêm tệp vào staging environment
1. Thêm tệp vào **staging**:
   ```bash
   git add Mongoose\ 101.docx
   ```

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 4: Tạo commit
1. Tạo **commit**:
   ```bash
   git commit -m "Thêm tệp Mongoose 101.docx"
   ```
   Mô tả **commit** cần rõ ràng, ý nghĩa.

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 5: Tạo branch
1. Tạo và chuyển sang branch mới:
   ```bash
   git checkout -b new-feature
   ```
2. Kiểm tra branch:
   ```bash
   git branch
   ```
   Branch có `*` là branch hiện tại.
3. **Branch** giúp phát triển tính năng mà không ảnh hưởng **primary branch** (`main` hoặc `master`).

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 6: Tạo repository trên GitHub
1. Đăng nhập [GitHub](https://github.com).
2. Nhấn `+` > **New repository**, điền tên (ví dụ: `MyFirstRepo`) và mô tả.
3. Liên kết **local repository** với GitHub:
   ```bash
   git remote add origin https://github.com/username/MyFirstRepo.git
   git branch -M main
   git push -u origin main
   ```
   Thay `username` bằng tên người dùng GitHub.

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 7: Đẩy branch lên GitHub
1. Tạo branch mới:
   ```bash
   git checkout -b security-update
   ```
2. Thêm tệp `Security.pdf`.
3. Kiểm tra trạng thái:
   ```bash
   git status
   ```
4. Thêm và **commit**:
   ```bash
   git add Security.pdf
   git commit -m "Thêm tài liệu Security.pdf"
   ```
5. Đẩy branch:
   ```bash
   git push origin security-update
   ```

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 8: Tạo Pull Request (PR)
1. Trên GitHub, vào tab **Pull Requests** > **New Pull Request**.
2. Chọn branch `security-update` để so sánh với `main`.
3. Điền mô tả và nhấn **Create Pull Request**.

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 9: Hợp nhất Pull Request
1. Nhấn **Merge pull request** để hợp nhất branch vào `main`.
2. Xóa branch `security-update`.
3. Kiểm tra lịch sử **commit** trong tab **Commits**.

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 10: Đồng bộ thay đổi về máy
1. Chuyển về **primary branch**:
   ```bash
   git checkout main
   ```
2. Kéo thay đổi:
   ```bash
   git pull origin main
   ```
3. Xem lịch sử **commit**:
   ```bash
   git log
   ```

**[Chèn hình ảnh minh họa tại đây]**

---

## Bước 11: Sử dụng GitHub Desktop
1. Cài đặt **GitHub Desktop** từ [desktop.github.com](https://desktop.github.com).
2. Clone repository: **File** > **Clone Repository**.
3. Thực hiện **commit**, **push**, **pull**, tạo **branch** trên giao diện.
4. Tham khảo: [GitHub Docs](https://docs.github.com/en/desktop).

**[Chèn hình ảnh minh họa tại đây]**

---

## Kết luận
Bạn đã học cách sử dụng Git và GitHub cơ bản! Tham khảo thêm:
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Desktop Documentation](https://docs.github.com/en/desktop)

**[Chèn hình ảnh minh họa tại đây]**