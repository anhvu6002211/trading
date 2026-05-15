# Hướng dẫn sử dụng Freqtrade Bot (Dry-run)

Bot của bạn đã được thiết lập và đang chạy ở chế độ **Dry-run** (giao dịch tiền ảo trên thị trường thật).

## 1. Thông tin đăng nhập Web UI
Bạn có thể theo dõi bot trực quan qua trình duyệt:
- **Địa chỉ:** [http://localhost:8080](http://localhost:8080)
- **Username:** `freqtrader`
- **Password:** `super_secret_password`

## 2. Các lệnh quản lý cơ bản (Chạy tại thư mục `freqtrade`)

### Khởi động / Dừng Bot
- **Khởi động:** `docker compose up -d`
- **Dừng bot:** `docker compose down`
- **Khởi động lại (sau khi sửa code):** `docker compose restart`

### Xem nhật ký hoạt động
- `docker compose logs -f` (Nhấn `Ctrl+C` để thoát xem log)

### Kiểm tra lịch sử (Backtesting)
Trước khi đổi chiến lược, hãy chạy lệnh này để xem quá khứ:
- `docker compose run --rm freqtrade backtesting --strategy RsiStrategy --timeframe 5m`

### Tải thêm dữ liệu mới
- `docker compose run --rm freqtrade download-data --days 30`

## 3. Cấu trúc thư mục quan trọng
- `user_data/strategies/`: Nơi chứa các file chiến lược (.py). Hiện tại đang dùng `RsiStrategy.py`.
- `user_data/config.json`: File cấu hình chính (Sàn giao dịch, cặp tiền, số vốn...).
- `user_data/data/`: Nơi lưu trữ dữ liệu nến đã tải về.

## 4. Cách tối ưu hóa chiến lược (Hyperopt)
Để AI tự tìm các con số tốt nhất cho chiến lược của bạn:
```bash
docker compose run --rm freqtrade hyperopt --strategy RsiStrategy --hyperopt-loss SharpeHyperOptLoss --epochs 10
```

---
*Chúc bạn giao dịch thành công! Nếu cần hỗ trợ thêm về code chiến lược, hãy hỏi Antigravity.*
