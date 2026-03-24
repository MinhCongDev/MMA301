# 🌱 Habit Tracker - Ứng dụng Theo dõi Thói quen

Ứng dụng Habit Tracker giúp bạn xây dựng và duy trì các thói quen tốt hàng ngày với giao diện đẹp mắt và nhiều tính năng hữu ích.

## ✨ Tính năng chính

### 1. 📅 Today (Hôm nay)
- Hiển thị tất cả thói quen cần thực hiện trong ngày
- Check-in nhanh cho từng thói quen
- Xem tỷ lệ hoàn thành hôm nay
- Thông báo động viên dựa trên tiến độ

### 2. 📋 Habits (Quản lý thói quen)
- Thêm, sửa, xóa thói quen
- Tìm kiếm và lọc thói quen
- Nhóm thói quen theo danh mục
- Tùy chỉnh icon, màu sắc cho từng thói quen
- Đặt mục tiêu (theo ngày/tuần)
- Nhắc nhở thời gian

### 3. 📆 Calendar (Lịch)
- Xem lịch sử hoàn thành theo tháng
- Heatmap trực quan với mã màu
- Xem chi tiết từng ngày
- Thống kê ngày hoàn hảo, tỷ lệ thực hiện

### 4. 📊 Insights (Phân tích)
- Thống kê tổng quan (7 ngày, 30 ngày, 1 năm)
- Biểu đồ mẫu hình theo ngày trong tuần
- Xếp hạng hiệu suất từng thói quen
- Tính toán chuỗi hoàn thành (streak)
- Lời khuyên dựa trên tiến độ

### 5. 🤖 AI Coach
- Chatbot AI hỗ trợ và tư vấn
- Tạo thói quen từ mô tả tự nhiên
- Phân tích tiến độ cá nhân
- Đưa ra lời khuyên cải thiện
- Động viên và tăng động lực

## 🚀 Cài đặt và Chạy

### Yêu cầu
- Node.js (v14 trở lên)
- npm hoặc yarn
- Expo CLI
- Thiết bị Android/iOS hoặc emulator

### Các bước cài đặt

1. **Cài đặt dependencies:**
```bash
npm install
```

2. **Chạy ứng dụng:**
```bash
npm start
```

3. **Chạy trên nền tảng cụ thể:**
```bash
# Android
npm run android

# iOS
npm run ios

# Web
npm run web
```

## 🔧 Cấu hình

### API Key cho AI Coach
Để sử dụng tính năng AI Coach với Google Gemini:

1. Lấy API key từ [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Mở file `src/screens/CoachScreen.js`
3. Thay thế `YOUR_GEMINI_API_KEY_HERE` bằng API key của bạn:

```javascript
const GEMINI_API_KEY = 'your-actual-api-key';
```

**Lưu ý:** Trong production, nên sử dụng environment variables hoặc secure storage để lưu API key.

## 📱 Cấu trúc ứng dụng

```
ASS2/
├── App.js                      # Entry point, Navigation setup
├── src/
│   ├── components/            # Reusable components
│   │   ├── HabitCard.js      # Card hiển thị thói quen
│   │   └── SearchBar.js      # Thanh tìm kiếm
│   ├── context/              # State management
│   │   └── HabitContext.js   # Global state cho habits & logs
│   ├── models/               # Data models
│   │   ├── Habit.js          # Model thói quen
│   │   └── HabitLog.js       # Model log/check-in
│   ├── screens/              # Các màn hình
│   │   ├── TodayScreen.js    # Màn hình hôm nay
│   │   ├── HabitsScreen.js   # Danh sách thói quen
│   │   ├── HabitEditScreen.js # Tạo/sửa thói quen
│   │   ├── CalendarScreen.js # Lịch và heatmap
│   │   ├── InsightsScreen.js # Thống kê phân tích
│   │   └── CoachScreen.js    # AI chatbot
│   ├── services/             # Services (nếu cần)
│   └── utils/                # Utilities
│       └── storage.js        # AsyncStorage helpers
└── package.json
```

## 💾 Lưu trữ dữ liệu

Ứng dụng sử dụng **AsyncStorage** để lưu trữ dữ liệu local:
- Tất cả thói quen và logs được lưu tự động
- Dữ liệu không bị mất khi tắt app
- Không cần kết nối internet (trừ AI Coach)

## 🎨 Tùy chỉnh

### Thêm icon mới
Mở `src/screens/HabitEditScreen.js` và thêm emoji vào mảng `ICONS`:
```javascript
const ICONS = ['🌱', '💪', '📚', '🏃', '🧘', '💧', '🎯', '✍️', 'your-new-icon'];
```

### Thêm màu sắc mới
Mở `src/screens/HabitEditScreen.js` và thêm mã màu vào mảng `COLORS`:
```javascript
const COLORS = ['#1976d2', '#e91e63', 'your-new-color'];
```

### Thêm nhóm mới
Mở `src/screens/HabitEditScreen.js` và thêm nhóm vào mảng `GROUPS`:
```javascript
const GROUPS = ['Sức khỏe', 'Học tập', 'Your New Group'];
```

## 📖 Hướng dẫn sử dụng

### Tạo thói quen mới
1. Vào tab **Habits**
2. Nhấn nút **"+ Thêm mới"**
3. Điền thông tin: tên, icon, màu, nhóm, mục tiêu
4. Nhấn **"Tạo mới"**

### Check-in thói quen
1. Vào tab **Today**
2. Nhấn vào ô tròn bên trái thói quen
3. Dấu ✓ xanh xuất hiện khi hoàn thành

### Xem thống kê
1. Vào tab **Insights**
2. Chọn khoảng thời gian (7 ngày, 30 ngày, 1 năm)
3. Xem biểu đồ và thống kê chi tiết

### Sử dụng AI Coach
1. Vào tab **Coach**
2. Nhập câu hỏi hoặc chọn hành động nhanh
3. AI sẽ trả lời và tư vấn

## 🛠️ Công nghệ sử dụng

- **React Native** - Framework mobile
- **Expo** - Development platform
- **React Navigation** - Navigation library
- **AsyncStorage** - Local storage
- **Google Gemini AI** - AI chatbot
- **Context API** - State management

## 🐛 Xử lý lỗi thường gặp

### Lỗi: "Unable to resolve module"
```bash
npm install
npm start --clear
```

### Lỗi: Metro bundler
```bash
npx expo start -c
```

### AI Coach không hoạt động
- Kiểm tra API key đã được cấu hình
- Kiểm tra kết nối internet
- Ứng dụng sẽ sử dụng fallback responses nếu không có API key

## 📝 TODO - Tính năng tương lai

- [ ] Push notifications cho nhắc nhở
- [ ] Backup/Restore dữ liệu lên cloud
- [ ] Chia sẻ tiến độ lên mạng xã hội
- [ ] Widget cho home screen
- [ ] Dark mode
- [ ] Multi-language support
- [ ] Habit templates
- [ ] Rewards/Gamification system

## 📄 License

MIT License - Bạn có thể tự do sử dụng và chỉnh sửa ứng dụng này.

## 👨‍💻 Tác giả

Phát triển bởi AI Assistant với ❤️

## 🤝 Đóng góp

Mọi đóng góp đều được chào đón! Hãy tạo pull request hoặc mở issue nếu bạn có ý tưởng cải thiện.

---

**Chúc bạn xây dựng thói quen tốt và đạt được mục tiêu của mình! 🌟**
