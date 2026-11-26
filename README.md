# Cổng tài liệu đại biểu

Website tĩnh phục vụ hội nghị mô phỏng, gồm liên kết đến sổ tay đại biểu PDF và biểu đồ lượt đăng ký mới theo tháng.

## Cấu trúc thư mục

```text
.
├── docs/
│   ├── index.html
│   └── files/
│       └── handbook-v1.1.pdf
├── source/
│   └── handbook-v1.1.tex
└── README.md
```

## Nội dung đã cập nhật

- Tiêu đề website: **Cổng tài liệu đại biểu**.
- Giờ khai mạc: **09:00**.
- Phòng họp: **B203**.
- Số liệu: Tháng 7: 24; tháng 8: 37; tháng 9: 42; tháng 10: 51; tháng 11: 46.
- Tổng số lượt: **200 lượt đăng ký**.
- Biểu đồ: biểu đồ đường (Line Chart), thể hiện xu hướng tăng giảm theo thời gian.
- Sổ tay: phiên bản **1.1**, bổ sung mục liên hệ ban tổ chức với thông tin giả định.

## Giải thích lựa chọn biểu đồ

Biểu đồ đường phù hợp vì dữ liệu được sắp xếp theo thời gian từ tháng 7 đến tháng 11. Các điểm dữ liệu được nối liên tục giúp người đọc nhận biết nhanh xu hướng tăng từ tháng 7 đến tháng 10 và giảm nhẹ vào tháng 11. Trục tung ghi rõ đơn vị là lượt đăng ký.

## Chạy thử trên máy

Mở trực tiếp `docs/index.html` bằng trình duyệt khi có kết nối Internet để tải thư viện Chart.js từ CDN.

## Phát hành bằng GitHub Pages

1. Tạo một repository **Public** trên GitHub.
2. Đưa toàn bộ nội dung trong thư mục dự án lên nhánh `main`, giữ nguyên cấu trúc thư mục.
3. Mở **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, thư mục `/docs`, sau đó nhấn **Save**.
6. Chờ GitHub Pages triển khai, mở URL được cung cấp trong mục Pages để kiểm tra.

## Kiểm tra sau phát hành

- Website hiển thị tiêu đề “Cổng tài liệu đại biểu” và giờ 09:00.
- Biểu đồ có đủ năm tháng theo đúng thứ tự; tháng 9 là 42 lượt.
- Tổng số lượt hiển thị là 200.
- Liên kết mở đúng `files/handbook-v1.1.pdf`.
- Ở màn hình rộng không quá 600px, hai khối xếp dọc.
- Kiểm tra website và PDF trong cửa sổ ẩn danh.

## Lưu ý

Thông tin email và số điện thoại trong sổ tay là dữ liệu giả định dùng cho bài tập, không phải đầu mối liên hệ có thật.
