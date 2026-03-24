# 🚀 Hướng dẫn Bắt đầu Nhanh

## Cài đặt trong 3 bước

### Bước 1: Cài đặt dependencies
```bash
npm install
```

### Bước 2: Chạy ứng dụng
```bash
npm start
```

### Bước 3: Mở ứng dụng trên thiết bị
- Quét QR code bằng **Expo Go** app (Android/iOS)
- Hoặc nhấn `a` cho Android emulator
- Hoặc nhấn `i` cho iOS simulator

## 📱 Sử dụng cơ bản

### Tạo thói quen đầu tiên
1. Mở app
2. Chuyển sang tab **Habits** (tab thứ 2)
3. Nhấn nút **"+ Thêm mới"**
4. Điền thông tin:
   - Tên: "Uống nước"
   - Icon: 💧
   - Màu: Xanh dương
   - Mục tiêu: 8 lần/ngày
5. Nhấn **"Tạo mới"**

### Check-in thói quen
1. Quay lại tab **Today** (tab đầu tiên)
2. Nhấn vào ⭕ bên trái thói quen
3. Thấy ✓ màu xanh → Hoàn thành!

### Xem thống kê
1. Chuyển sang tab **Insights** (tab thứ 4)
2. Xem biểu đồ và thống kê chi tiết

### Chat với AI Coach
1. Chuyển sang tab **Coach** (tab cuối)
2. Nhập câu hỏi như: "Làm sao để duy trì thói quen?"
3. AI sẽ tư vấn và gợi ý

## ⚙️ Cấu hình AI Coach (Tùy chọn)

Để sử dụng AI thật với Google Gemini:

1. Lấy API key miễn phí tại: https://makersuite.google.com/app/apikey
2. Mở file: `src/screens/CoachScreen.js`
3. Dòng 10, thay đổi:
```javascript
const GEMINI_API_KEY = 'your-api-key-here';
```

**Lưu ý:** Nếu không có API key, AI vẫn hoạt động với câu trả lời có sẵn!

## 🎨 Tùy chỉnh

### Thêm icon emoji mới
File: `src/screens/HabitEditScreen.js` (Dòng 14)
```javascript
const ICONS = ['🌱', '💪', '📚', 'YOUR_NEW_EMOJI'];
```

### Thêm màu sắc mới
File: `src/screens/HabitEditScreen.js` (Dòng 15)
```javascript
const COLORS = ['#1976d2', '#e91e63', '#YOUR_COLOR'];
```

## 🐛 Sửa lỗi thường gặp

### Lỗi: Metro bundler không chạy
```bash
npx expo start -c
```

### Lỗi: Module không tìm thấy
```bash
npm install
rm -rf node_modules
npm install
```

### App không kết nối
- Đảm bảo máy tính và điện thoại cùng Wi-Fi
- Tắt VPN nếu đang bật
- Khởi động lại Expo

## 📊 Tính năng chính

| Màn hình | Chức năng |
|----------|-----------|
| **Today** | Check-in nhanh, xem tiến độ hôm nay |
| **Habits** | Quản lý thói quen (CRUD), tìm kiếm, lọc |
| **Calendar** | Lịch heatmap, xem lịch sử |
| **Insights** | Thống kê, biểu đồ, phân tích |
| **Coach** | AI chatbot, tư vấn, gợi ý |

## 💡 Mẹo sử dụng

1. **Bắt đầu nhỏ**: Tạo 2-3 thói quen dễ dàng trước
2. **Check-in hàng ngày**: Mở app mỗi sáng/tối để check-in
3. **Xem Calendar**: Động lực từ việc thấy các ngày hoàn thành (màu xanh)
4. **Dùng AI Coach**: Hỏi khi cần động lực hoặc gặp khó khăn
5. **Đặt reminder**: Nhập giờ nhắc nhở khi tạo thói quen

## 🎯 Mục tiêu đề xuất

### Sức khỏe
- 💧 Uống 8 ly nước/ngày
- 🏃 Tập thể dục 30 phút
- 😴 Ngủ đủ 8 tiếng
- 🥗 Ăn rau củ

### Học tập
- 📚 Đọc sách 20 phút
- ✍️ Viết nhật ký
- 🧠 Học ngoại ngữ 15 phút
- 📝 Ôn bài

### Cá nhân
- 🧘 Thiền 10 phút
- 🙏 Tập biết ơn
- 📱 Giảm dùng điện thoại
- 🎨 Sáng tạo

## 📞 Hỗ trợ

Nếu gặp vấn đề:
1. Xem file `README.md` để biết thêm chi tiết
2. Kiểm tra console log để debug
3. Xóa cache: `npm start -- --clear`

---

**Chúc bạn xây dựng thói quen tốt! 🌟**

*Thời gian ước tính để tạo thói quen mới: 21-66 ngày*

