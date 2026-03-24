# 📸 Hướng dẫn Trực quan Các Màn hình

## Tổng quan Navigation

```
┌─────────────────────────────────────┐
│      📱 Habit Tracker App           │
├─────────────────────────────────────┤
│                                     │
│         [Nội dung màn hình]        │
│                                     │
│                                     │
├─────────────────────────────────────┤
│  ☀️    📋    📅    📊    🤖        │
│ Today Habits Calendar Insights Coach│
└─────────────────────────────────────┘
```

---

## 1. ☀️ Today Screen

### Layout
```
┌─────────────────────────────────┐
│ ████████████████████████████   │ Blue header
│ Thứ Hai                        │
│ 30 tháng 10, 2025              │
│                                 │
├─────────────────────────────────┤
│  ┌───────────────────────────┐ │
│  │  ○  80%   🎉 Tuyệt vời!   │ │ Stats card
│  │           5/6 hoàn thành  │ │
│  └───────────────────────────┘ │
│                                 │
│  Thói quen hôm nay             │
│                                 │
│  ┌───────────────────────────┐ │
│  │ ○ 💧 Uống nước            │ │
│  │   Mục tiêu: 8 lần/ngày    │ │ Habit cards
│  │   ⏰ 08:00                 │ │
│  └───────────────────────────┘ │
│                                 │
│  ┌───────────────────────────┐ │
│  │ ✓ 🏃 Tập thể dục          │ │
│  │   Mục tiêu: 1 lần/ngày    │ │
│  └───────────────────────────┘ │
│                                 │
│  ┌───────────────────────────┐ │
│  │ 💡 Mẹo nhỏ               │ │ Tips
│  │ • Hoàn thành cùng giờ     │ │
│  └───────────────────────────┘ │
└─────────────────────────────────┘
```

### Key Elements
- **Header:** Blue gradient với ngày hiện tại
- **Stats Card:** Circle progress + message động viên
- **Habit List:** Check-in nhanh, show mục tiêu
- **Tips Card:** Màu vàng nhạt với gợi ý

### Interactions
- Tap ○ → Check-in → ✓ màu xanh
- Pull down → Refresh
- Empty state → Show hướng dẫn thêm habit

---

## 2. 📋 Habits Screen

### Layout
```
┌─────────────────────────────────┐
│ Thói Quen      [+ Thêm mới]    │ Header
├─────────────────────────────────┤
│ ┌─────────────────────┐         │
│ │ 🔍 Tìm kiếm...     ✕│         │ Search bar
│ └─────────────────────┘         │
│                                 │
│ [Tất cả][Đang hoạt động][Dừng] │ Filters
│                                 │
│ Sức khỏe                        │ Group header
│                                 │
│ ┌───────────────────────────┐  │
│ │ ○ 💧 Uống nước   ✏️ 🗑️  │  │
│ │   8 lần/ngày              │  │ Habit card
│ └───────────────────────────┘  │
│                                 │
│ ┌───────────────────────────┐  │
│ │ ○ 🏃 Tập thể dục  ✏️ 🗑️  │  │
│ └───────────────────────────┘  │
│                                 │
│ Học tập                         │
│ ┌───────────────────────────┐  │
│ │ ○ 📚 Đọc sách    ✏️ 🗑️  │  │
│ └───────────────────────────┘  │
├─────────────────────────────────┤
│   6        5        3          │ Stats footer
│ Tổng số  Hoạt động  Nhóm       │
└─────────────────────────────────┘
```

### Key Elements
- **Add Button:** Top-right, blue pill
- **Search:** Real-time filter
- **Filter Pills:** 3 options, active = blue
- **Groups:** Section headers
- **Actions:** ✏️ Edit, 🗑️ Delete
- **Footer:** Fixed bottom stats

### Interactions
- Tap "Thêm mới" → Navigate to Edit
- Type in search → Filter list
- Tap filter → Change active filter
- Tap ✏️ → Edit screen với data
- Tap 🗑️ → Confirm dialog → Delete

---

## 3. ✏️ Habit Edit Screen

### Layout
```
┌─────────────────────────────────┐
│ Tạo thói quen mới               │
│                                 │
│ Tên thói quen *                 │
│ ┌─────────────────────────────┐ │
│ │ Uống nước                   │ │
│ └─────────────────────────────┘ │
│                                 │
│ Chọn biểu tượng                 │
│ [🌱][💪][📚][🏃][🧘][💧]...   │ Icon grid
│                                 │
│ Chọn màu                        │
│ [●][●][●][●][●][●]...          │ Color grid
│                                 │
│ Nhóm                            │
│ [Sức khỏe][Học tập][Thể dục]   │ Group pills
│                                 │
│ Mục tiêu                        │
│ [Mỗi ngày] [Mỗi tuần]          │
│ ┌─────────────────────────────┐ │
│ │ 8                           │ │
│ └─────────────────────────────┘ │
│                                 │
│ Thời gian nhắc nhở             │
│ ┌─────────────────────────────┐ │
│ │ 08:00                       │ │
│ └─────────────────────────────┘ │
│                                 │
│ Độ khó                          │
│ [⭐][⭐][⭐][☆][☆]             │ Star rating
│                                 │
│ Đang hoạt động        [●]       │ Switch
│                                 │
│ ┌─────────────────────────────┐ │
│ │        Tạo mới              │ │ Save button
│ └─────────────────────────────┘ │
│ ┌─────────────────────────────┐ │
│ │         Hủy                 │ │ Cancel
│ └─────────────────────────────┘ │
└─────────────────────────────────┘
```

### Key Elements
- **Text Input:** Name (required)
- **Icon Grid:** 14 emojis, 7x2 layout
- **Color Grid:** 10 colors, circle buttons
- **Group Pills:** 7 categories, toggle
- **Goal Toggle:** 2 options
- **Number Input:** Goal value
- **Time Input:** HH:mm format
- **Star Rating:** 5 stars, tap to select
- **Switch:** Active/Inactive
- **Buttons:** Save (blue) + Cancel (white)

### Validation
- Name required → Alert if empty
- Success alert → Navigate back
- Pre-fill data in edit mode

---

## 4. 📅 Calendar Screen

### Layout
```
┌─────────────────────────────────┐
│ ████████████████████████████   │
│ Lịch Thói Quen                 │
│                                 │
├─────────────────────────────────┤
│  ←  Tháng 10, 2025  →          │ Month nav
├─────────────────────────────────┤
│ CN T2 T3 T4 T5 T6 T7           │ Day headers
│                                 │
│ ●  ●  ●  ●  ●  ●  ●           │
│ 1  2  3  4  5  6  7           │ Calendar grid
│ ●  ●  ●  ●  ●  ●  ●           │ (Colored dots)
│ 8  9  10 11 12 13 14          │
│ ...                            │
│                                 │
├─────────────────────────────────┤
│ Chú thích:                     │
│ □ 0%  □ <33%  □ 33-66%        │ Legend
│ □ 66-99%  □ 100%              │
│                                 │
├─────────────────────────────────┤
│ Chi tiết 30/10/2025            │
│ ┌─────────────────────────┐   │
│ │ 💧 Uống nước  [✓ Hoàn] │   │
│ │ 🏃 Tập thể dục [✓ Hoàn] │   │ Selected day
│ │ 📚 Đọc sách   [✕ Chưa] │   │
│ └─────────────────────────┘   │
│                                 │
│ Thống kê tháng này             │
│ ┌─────┐ ┌─────┐ ┌─────┐       │
│ │ 15  │ │ 20  │ │ 75% │       │ Monthly stats
│ │Hoàn │ │Hoạt │ │Tỷ lệ│       │
│ └─────┘ └─────┘ └─────┘       │
└─────────────────────────────────┘
```

### Key Elements
- **Month Nav:** Arrows to change month
- **Calendar Grid:** 7x6 cells
- **Colored Dots:** Heatmap visualization
- **Mini Count:** x/y on each day
- **Legend:** 5 colors explained
- **Selected Details:** List of habits + status
- **Monthly Stats:** 3 metric cards

### Colors
- Gray (#f0f0f0): 0%
- Light red (#ffcccc): <33%
- Orange (#ffaa88): 33-66%
- Light blue (#88ccff): 66-99%
- Green (#4caf50): 100%

---

## 5. 📊 Insights Screen

### Layout
```
┌─────────────────────────────────┐
│ ████████████████████████████   │
│ Phân Tích & Báo Cáo            │
│                                 │
├─────────────────────────────────┤
│ [7 ngày][30 ngày][1 năm]       │ Time range
│                                 │
│ ┌──────┐ ┌──────┐ ┌──────┐    │
│ │  45  │ │ 80%  │ │  6   │    │ Overall stats
│ │Hoàn  │ │Tỷ lệ │ │Thói  │    │
│ └──────┘ └──────┘ └──────┘    │
│                                 │
│ 🏆 Thói quen xuất sắc nhất     │
│ ┌─────────────────────────┐   │
│ │ 💧 Uống nước      95%   │   │ Best habit
│ │ 38/40 hoàn thành        │   │
│ └─────────────────────────┘   │
│                                 │
│ 📊 Mẫu hình theo ngày tuần     │
│ ┌─────────────────────────┐   │
│ │    ▂▅█▅▃▂▁            │   │ Bar chart
│ │   T2 T3 T4 T5 T6 T7 CN │   │
│ └─────────────────────────┘   │
│                                 │
│ 📈 Hiệu suất từng thói quen    │
│ ┌─────────────────────────┐   │
│ │#1 💧 Uống nước  ▓▓▓▓▓ 95%│   │
│ │#2 🏃 Tập thể dục ▓▓▓▓ 80%│   │ Rankings
│ │#3 📚 Đọc sách   ▓▓▓ 60% │   │
│ └─────────────────────────┘   │
│                                 │
│ 🔥 Chuỗi hoàn thành            │
│ ┌─────────────────────────┐   │
│ │ 💧 Uống nước      21 ngày│   │ Streaks
│ │ 🏃 Tập thể dục    14 ngày│   │
│ └─────────────────────────┘   │
│                                 │
│ 💡 Lời khuyên                  │
│ Tuyệt vời! Tiếp tục duy trì... │ Motivation
└─────────────────────────────────┘
```

### Key Elements
- **Time Range:** 3 buttons, toggle
- **Stats Cards:** Big numbers, labels
- **Best Habit:** Gold border highlight
- **Bar Chart:** Custom built, 7 bars
- **Rankings:** Numbered list with progress bars
- **Streaks:** Fire emoji + day count
- **Motivation:** Blue card with message

### Chart Details
- Bar height = completion rate %
- Color coding: Green (≥80%), Orange (≥50%), Red (<50%)
- Labels: Day names + percentages

---

## 6. 🤖 Coach Screen

### Layout
```
┌─────────────────────────────────┐
│ ████████████████████████████   │
│ 🤖 AI Coach                    │
│ Trợ lý thông minh của bạn      │
│                                 │
├─────────────────────────────────┤
│ ┌─────────────────────┐         │
│ │ Xin chào! Tôi là   │         │
│ │ AI Coach...        │         │ Bot message
│ │              08:30 │         │
│ └─────────────────────┘         │
│                                 │
│ Hành động nhanh:               │
│ ┌───────────────────────────┐  │
│ │ 💪 Tạo thói quen tập...   │  │
│ ┌───────────────────────────┐  │ Quick actions
│ │ 📊 Xem tiến độ            │  │
│ ┌───────────────────────────┐  │
│ │ 💡 Lời khuyên             │  │
│ └───────────────────────────┘  │
│                                 │
│          ┌─────────────────┐   │
│          │ Tạo thói quen  │   │ User message
│          │ tập thể dục    │   │
│          │          09:15 │   │
│          └─────────────────┘   │
│                                 │
│ ┌─────────────────────┐         │
│ │ Dựa vào tin nhắn   │         │
│ │ của bạn, tôi đề    │         │ Bot reply
│ │ xuất...            │         │
│ │              09:15 │         │
│ └─────────────────────┘         │
│                                 │
├─────────────────────────────────┤
│ ┌─────────────────────┐ [➤]    │ Input
└─────────────────────────────────┘
```

### Key Elements
- **Welcome Message:** Bot's first message
- **Quick Actions:** 4 pre-written questions
- **Message Bubbles:**
  - Bot: Left, white background
  - User: Right, blue background
- **Timestamps:** Small gray text
- **Loading:** Spinner + "Đang suy nghĩ..."
- **Input Bar:** Text field + send button
- **Keyboard:** Avoiding view handles keyboard

### Interactions
- Tap quick action → Fill input
- Type message → Enable send button
- Tap send → Add to messages → Show loading → Bot reply
- Auto-scroll to bottom on new message

### AI Features
- With API key: Real Gemini responses
- Without key: Smart fallback responses
- Keywords: tạo, tiến độ, lời khuyên, khó khăn, động lực

---

## 📱 Bottom Tab Navigation

```
┌─────────────────────────────────┐
│  ☀️      📋      📅     📊    🤖 │
│ Today  Habits Calendar Insights Coach│
│                                 │
│ Active tab = Blue (#1976d2)    │
│ Inactive = Gray                │
└─────────────────────────────────┘
```

### Tab Details
1. **Today** - sunny/sunny-outline
2. **Habits** - list-circle/outline
3. **Calendar** - calendar/outline
4. **Insights** - analytics/outline
5. **Coach** - chatbubbles/outline

### Stack Navigation
**Habits Tab** có sub-stack:
- HabitsList (main)
- HabitEdit (modal-like)

Back button tự động xuất hiện khi ở Edit screen.

---

## 🎨 Visual Design Tokens

### Shadows
```css
shadowColor: '#000'
shadowOpacity: 0.05-0.1
shadowRadius: 4-8
shadowOffset: { width: 0, height: 2-4 }
elevation: 2-5
```

### Border Radius
- Cards: 10-12px
- Buttons: 6-8px  (small), 20px (pill)
- Inputs: 10px
- Progress: 3px

### Spacing
- Padding: 12-20px
- Margin: 6-16px
- Gap: 8-12px

### Font Sizes
- Header: 24px
- Title: 18-21px
- Body: 14-16px
- Caption: 11-13px

---

## 🎯 Key User Flows

### Flow 1: Tạo thói quen mới
```
Today → Habits → + Thêm mới → 
Fill form → Tạo mới → 
Success alert → Back to Habits → 
See new habit in list
```

### Flow 2: Check-in hàng ngày
```
Open app (Today screen) → 
Tap checkbox trên habit → 
See checkmark ✓ → 
Progress updates → 
Motivational message
```

### Flow 3: Xem tiến độ
```
Today → Calendar → 
See heatmap → 
Tap on day → 
See details → 
Navigate months
```

### Flow 4: Phân tích thói quen
```
Today → Insights → 
Change time range → 
Scroll through stats → 
See best habit → 
View bar chart → 
Check rankings
```

### Flow 5: Chat với AI
```
Today → Coach → 
Tap quick action OR type → 
Send → 
Wait for response → 
Read advice → 
Continue conversation
```

---

## ✅ Checklist Trước Khi Release

### Functionality
- [ ] Tất cả screens load đúng
- [ ] Navigation hoạt động
- [ ] CRUD habits work
- [ ] Check-in saves correctly
- [ ] Calendar displays properly
- [ ] Stats calculate correctly
- [ ] AI responds (with/without key)
- [ ] Data persists after restart

### UI/UX
- [ ] No visual bugs
- [ ] Consistent styling
- [ ] Smooth animations
- [ ] Keyboard doesn't cover input
- [ ] Empty states show
- [ ] Loading states show
- [ ] Success alerts appear

### Performance
- [ ] No lag when scrolling
- [ ] Fast app launch
- [ ] Quick data save/load
- [ ] Smooth transitions

### Documentation
- [ ] README complete
- [ ] Quick start guide
- [ ] Features documented
- [ ] Code comments added

---

**Document End**

*Tất cả màn hình đã được thiết kế và implement đầy đủ!*

