# HKD Kế Toán - TT 152/2025/TT-BTC

## CÀI ĐẶT LÊN ĐIỆN THOẠI (PWA)

### Cách 1: Dùng qua trình duyệt (dễ nhất)
1. Upload file index.html lên GitHub Pages hoặc Firebase Hosting
2. Mở link trên điện thoại bằng Chrome
3. Chrome sẽ hiện banner "Thêm vào màn hình chính"
4. Nhấn Cài đặt → App xuất hiện như app thật

### Cách 2: Test nhanh trên máy tính
1. Mở Terminal/CMD trong thư mục này
2. Chạy: python3 -m http.server 8080
3. Mở Chrome: http://localhost:8080
4. Chrome DevTools → Application → Manifest để test PWA

## ĐĂNG NHẬP

### Admin
- SĐT: admin
- MK: admin123
- Vào tab ⚙️ Cài đặt → dán Firebase config

### User khách hàng
- Nhấn "Đăng ký miễn phí" → nhập SĐT + mật khẩu

## ADMIN DUYỆT ĐƠN PRO
1. Đăng nhập admin → tab 📋 Đơn hàng
2. User gửi yêu cầu → xuất hiện trong danh sách (trạng thái "pending")
3. Kiểm tra TK ngân hàng → nhấn ✓ Duyệt
4. User nhận thông báo TỨC THÌ qua Firebase RTDB

## CẤU TRÚC DỮ LIỆU
- IndexedDB: tx, products, ledger, kv (dữ liệu offline, per-record)
- localStorage: users, orders, support (cache, sync với Firebase)
- Firebase RTDB: mỗi record lưu riêng /tt152/users/{id}, /tt152/orders/{id}
  → KHÔNG ghi đè toàn mảng khi có nhiều user cùng lúc

## FIRESTORE RULES
```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /{document=**} {
      allow read, write: if true; // Thay bằng auth rules khi production
    }
  }
}
```
