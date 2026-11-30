# Presentation Slides (`slides/`)

Thư mục lưu mã nguồn LaTeX (Beamer 16:9, mẫu HCMUT) và các file PDF slide thuyết trình cho môn **CO5177 -- Data Analytics & Visualization**.

## Cấu trúc thư mục

```text
slides/
├── Makefile        # Lệnh chuẩn để khởi tạo, biên dịch, kiểm tra và dọn dẹp slide
├── README.md       # Hướng dẫn sử dụng (cho người dùng & AI Agent)
├── starter/        # Bộ khung sạch đã cấu hình sẵn tiếng Việt & metadata CO5177 (dùng cho `make init`)
└── template/       # Template gốc HCMUT_Slide (tham khảo nguyên bản)
```

## Cách sử dụng nhanh

Từ thư mục `slides/`:

1. **Khởi tạo bộ slide mới** (ví dụ `final`, `tabular`, `text`, hoặc `image`):
   ```bash
   make init NAME=final
   ```
   Lệnh này sao chép `slides/starter/` sang `slides/final/` với cấu trúc tách theo từng phần (`sections/*.tex`).

2. **Biên dịch PDF**:
   ```bash
   make build TARGET=final
   ```
   Hoặc biên dịch kèm kiểm tra số trang, lỗi tham chiếu (`??` / undefined citations) và cảnh báo tràn khung (`Overfull hbox/vbox`):
   ```bash
   make check TARGET=final
   ```

3. **Biên dịch tự động khi sửa file (`watch`)**:
   ```bash
   make watch TARGET=final
   ```

4. **Dọn file tạm sau khi biên dịch**:
   ```bash
   make clean TARGET=final       # Xoá file tạm (.aux, .log, .nav, .snm, .vrb, ...)
   make distclean TARGET=final   # Xoá cả file tạm và slide.pdf
   ```

5. **Biên dịch thử template gốc**:
   ```bash
   make template
   ```

## Quy ước dành cho AI Agent & Cộng tác viên

- **Chỉnh sửa theo module:** Giữ `slide.tex` gọn nhẹ (chỉ chứa metadata trang bìa và `\input{sections/...}`). Viết nội dung từng phần vào `sections/*.tex`.
- **Ngôn ngữ:** `hcmut-slide.sty` đã cấu hình sẵn UTF-8 tiếng Việt (`vntex`, `T5`, `babel[english,vietnamese]`). Nếu thuyết trình bằng tiếng Anh, đổi `\RequirePackage[english,vietnamese]{babel}` thành `\RequirePackage[english]{babel}` và chỉnh tiêu đề trong `hcmut-slide.sty`.
- **Hình ảnh & Biểu đồ:**
  - Đặt hình vào `figures/` trong thư mục slide tương ứng (hoặc tái sử dụng hình đã xuất từ `reports/final/figures/`).
  - Dùng `width=\linewidth` hoặc `max height=0.7\textheight` (với `adjustbox`) để tránh tràn khung `Overfull \vbox`.
- **Bảng biểu:** Dùng `booktabs` (`\toprule`, `\midrule`, `\bottomrule`), giữ bảng gọn để dễ đọc trên màn chiếu 16:9.
- **Không tự bịa số liệu:** Mọi metric, bảng so sánh, số lượng mẫu trên slide phải khớp hoàn toàn với báo cáo và output notebook.
