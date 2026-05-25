

- Môi trường Dev
    - Mục đích: Hỗ trợ lập trình viên debug nhanh.
    - Cấu hình: In log ra console, mức DEBUG để thấy chi tiết.
    - Ưu điểm: Dễ quan sát ngay trên IDE/terminal, không cần lưu file.

- Môi trường Prod
    - Mục đích: Giám sát hệ thống lâu dài, tránh mất log khi server restart.
    - Cấu hình: Lưu log ra file `app.log`, mức INFO để giảm nhiễu.
    - Có cơ chế RollingFileAppender: tự động cắt file khi vượt 10MB, giữ tối đa 30 ngày.
    - Ưu điểm: Không làm đầy ổ cứng, log được lưu trữ lâu dài để phân tích sự cố.  
