# HƯỚNG DẪN SETUP CHATBOT APP TRÊN MIT APP INVENTOR 2

## PHẦN 1: CHUẨN BỊ BAN ĐẦU

### 1.1 Tải và cài đặt MIT App Inventor 2
- Truy cập: https://appinventor.mit.edu/
- Click "Create apps!" để đăng nhập (dùng tài khoản Google)
- Chọn "New project"
- Đặt tên: **AIChat_Gemini**

### 1.2 Chuẩn bị API Key Gemini
- Truy cập: https://aistudio.google.com/app/apikeys
- Click "Create API Key"
- Sao chép API Key (ví dụ: `AIzaSyD...`)
- **LƯU Ý**: Giữ bí mật API Key này!

---

## PHẦN 2: CẤUS TRÚC DỰ ÁN

Ứng dụng sẽ có 4 màn hình chính:

```
┌─────────────────────────────┐
│  Screen1: IntroScreen       │ (Giới thiệu)
│  - Carousel ảnh             │
│  - Nút "Bắt đầu"           │
└─────────────────────────────┘
              ↓
┌─────────────────────────────┐
│  Screen2: ChatScreen        │ (Chat chính)
│  - ChatList (ListView)      │
│  - Input TextBox            │
│  - Send Button              │
│  - Bottom Navigation        │
├─────────────────────────────┤
│  Screen3: HistoryScreen     │ (Lịch sử)
│  - Danh sách các cuộc chat  │
│  - Delete/Load chat         │
├─────────────────────────────┤
│  Screen4: SettingsScreen    │ (Cài đặt)
│  - API Key input            │
│  - About/Thông tin tác giả  │
└─────────────────────────────┘
```

---

## PHẦN 3: COMPONENTS CẦN THIẾT

### Các Extensions/Components cần dùng:
1. **Web** (HTTP requests to Gemini API)
2. **TinyDB** (Lưu lịch sử chat local)
3. **ListView** (Hiển thị danh sách chat)
4. **HorizontalScrollArrangement** (Carousel ảnh intro)
5. **TextBox** (Nhập tin nhắn)
6. **Button** (Gửi, xóa, etc.)

### Các biến toàn cục cần thiết:
```
- APIKey (API Key của Gemini)
- CurrentChatID (ID của cuộc chat hiện tại)
- ChatHistory (Lịch sử tin nhắn trong cuộc chat)
- AllChats (Danh sách tất cả các cuộc chat)
- isLoading (Kiểm tra xem đang chờ phản hồi API)
```

---

## PHẦN 4: CÁC BƯỚC THỰC HIỆN

### Bước 1: Tạo Screen1 - IntroScreen
**Designer Tab:**
- Thêm `Screen` mới, đặt tên: **IntroScreen**
- Thêm components:
  - `VerticalArrangement` (Main container)
    - `HorizontalScrollArrangement` (Carousel ảnh)
      - `Image` components (3-5 ảnh)
    - `Button` "Bắt đầu" (Màu xanh)

**Properties:**
- Màu nền: nhẹ (ví dụ: #F5F5F5)
- Font: "Roboto" hoặc tương tự

---

### Bước 2: Tạo Screen2 - ChatScreen (MAIN)
**Designer Tab:**
- Thêm `Screen` mới, đặt tên: **ChatScreen**
- Layout chính:
  ```
  ┌─ VerticalArrangement
  │  ├─ Label (Tiêu đề: "AI Chat")
  │  ├─ ListView (ChatListView) - Hiển thị chat
  │  ├─ TextBox (MessageInput) - Nhập text
  │  ├─ Button (SendButton) - Gửi tin nhắn
  │  └─ HorizontalArrangement (Navigation buttons)
  │     ├─ Button: History
  │     ├─ Button: Settings
  │     └─ Label: Status
  ```

**Properties:**
- ChatListView:
  - Height: 400 pixels (hoặc Fill Parent)
  - Elements: Rỗng (được populate bằng code)
- MessageInput:
  - Hint: "Nhập tin nhắn..."
  - MultiLine: true
  - Height: 80 pixels
- SendButton:
  - Text: "Gửi"
  - BackgroundColor: Xanh (#0066CC)
  - TextColor: Trắng

---

### Bước 3: Tạo Screen3 - HistoryScreen
**Designer Tab:**
- Thêm `Screen` mới, đặt tên: **HistoryScreen**
- Components:
  - `ListView` (HistoryListView) - Danh sách chat cũ
  - `HorizontalArrangement`:
    - Button "Load"
    - Button "Delete"
    - Button "New Chat"
    - Button "Back"

---

### Bước 4: Tạo Screen4 - SettingsScreen
**Designer Tab:**
- Thêm `Screen` mới, đặt tên: **SettingsScreen**
- Components:
  - `TextBox` (APIKeyInput)
  - `Label` (thông tin tác giả)
  - `Button` "Save"
  - `Button` "Back"

---

## PHẦN 5: PROPERTIES CHI TIẾT

### IntroScreen:
```
Title: "AI Chat Bot"
AlignHorizontal: Center
BackgroundColor: #F5F5F5
```

### ChatScreen:
```
Title: "Chat với AI"
AlignHorizontal: Stretch
BackgroundColor: #FFFFFF
```

### HistoryScreen:
```
Title: "Lịch sử Chat"
AlignHorizontal: Stretch
BackgroundColor: #FFFFFF
```

### SettingsScreen:
```
Title: "Cài đặt"
AlignHorizontal: Stretch
BackgroundColor: #FFFFFF
```

---

## PHẦN 6: KIỂM TRA LẠI

Sau khi setup xong, bạn nên có:
- ✅ 4 Screens (IntroScreen, ChatScreen, HistoryScreen, SettingsScreen)
- ✅ Web component (cho API requests)
- ✅ TinyDB component (cho lưu trữ)
- ✅ Các UI elements cơ bản

**Bước tiếp theo**: Xem file `02_UI_DESIGN.md` để chi tiết hoá giao diện UI
