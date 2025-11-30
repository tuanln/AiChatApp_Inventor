# 🤖 AI Chatbot App - MIT App Inventor 2

[![GitHub](https://img.shields.io/badge/GitHub-tuanln/AiChatApp_Inventor-blue?logo=github)](https://github.com/tuanln/AiChatApp_Inventor)
[![License](https://img.shields.io/badge/License-MIT-green)]()
[![Android](https://img.shields.io/badge/Platform-Android-green?logo=android)]()

Ứng dụng AI Chatbot đơn giản trên Android, kết nối với **Gemini API** của Google. Được xây dựng bằng **MIT App Inventor 2**, dễ hiểu cho học sinh cấp 2.

---

## 🎯 Tính Năng Chính

✅ **Chat với AI**
- Gửi tin nhắn text đến Gemini AI
- Nhận phản hồi thông minh từ AI
- Hiển thị cuộc hội thoại theo thời gian thực

✅ **Lịch Sử Chat**
- Lưu tất cả các cuộc hội thoại
- Tải lại các cuộc chat cũ
- Xóa các cuộc chat không cần thiết
- Bắt đầu cuộc chat mới

✅ **Giao Diện Thân Thiện**
- Carousel giới thiệu tính năng
- Hiển thị tin nhắn User vs AI với icon khác nhau
- Status indicator (sẵn sàng, đang chờ, lỗi)
- Responsive design cho các kích thước màn hình khác nhau

✅ **Lưu Trữ Dữ Liệu**
- TinyDB lưu dữ liệu local
- API Key được bảo mật trong TinyDB
- Chat history được giữ lại khi đóng app

---

## 🏗️ Cấu Trúc Ứng Dụng

### Screens (Màn hình):
```
1. IntroScreen
   ├── Carousel giới thiệu
   └── Nút "Bắt đầu"

2. ChatScreen (MAIN)
   ├── ListView (Hiển thị chat)
   ├── TextBox (Nhập tin nhắn)
   ├── SendButton (Gửi)
   └── Navigation Buttons (History, New Chat, Settings)

3. HistoryScreen
   ├── ListView (Danh sách chat cũ)
   ├── Load Button (Tải chat)
   ├── Delete Button (Xóa chat)
   └── Back Button

4. SettingsScreen
   ├── API Key Input
   ├── About/Info
   ├── Save Button
   └── Back Button
```

### Components Sử Dụng:
- **Web** - HTTP requests to Gemini API
- **TinyDB** - Local data storage
- **ListView** - Hiển thị danh sách
- **TextBox** - Nhập dữ liệu
- **Button** - Điều khiển
- **Label** - Hiển thị text
- **Image** - Hiển thị ảnh

---

## 🔧 Yêu Cầu

### Phần Cứng:
- Android 5.0+ (API Level 21+)
- Kết nối Internet

### Phần Mềm:
- MIT App Inventor 2 (để chỉnh sửa)
- Gemini API Key từ Google

---

## 🚀 Quick Start

### 1. Lấy API Key Gemini
```
1. Truy cập: https://aistudio.google.com/app/apikeys
2. Click "Create API Key"
3. Copy API Key
```

### 2. Mở MIT App Inventor
```
1. Truy cập: https://appinventor.mit.edu/
2. Login Google Account
3. Click "Create apps!"
```

### 3. Import Project (Nếu có file .aia)
```
1. Menu > Import project
2. Chọn file .aia
3. Project được import
```

### 4. Chạy Ứng Dụng
```
1. Connect > Companion App
2. Scan QR code từ điện thoại
3. App load trực tiếp
```

### 5. Setup API Key
```
1. Click "Settings" button
2. Nhập Gemini API Key
3. Click "Save"
4. Bắt đầu chat!
```

---

## 📱 Cách Sử Dụng

### Chat Với AI:
1. Mở ứng dụng
2. Nhập câu hỏi hoặc tin nhắn
3. Click nút "Gửi"
4. Chờ phản hồi từ AI
5. Xem cuộc hội thoại được lưu lại

### Quản Lý Lịch Sử:
1. Click "Lịch sử" để xem các cuộc chat cũ
2. Click "Tải" để tải lại một cuộc chat
3. Click "Xóa" để xóa một cuộc chat
4. Click "Chat mới" để bắt đầu cuộc chat mới

### Cài Đặt:
1. Click "Cài đặt"
2. Nhập hoặc cập nhật API Key
3. Click "Lưu"
4. Quay lại chat

---

## 📚 Tài Liệu

Dự án này đi kèm với **9 tệp hướng dẫn chi tiết**:

| File | Mục Đích | Đọc Khi |
|------|---------|--------|
| `START_HERE.md` | Điểm bắt đầu | Lần đầu tiên |
| `01_SETUP_PROJECT.md` | Setup project | Khởi tạo dự án |
| `02_UI_DESIGN_DETAILED.md` | Thiết kế giao diện | Thiết kế UI |
| `03_GEMINI_API_LOGIC.md` | Logic kết nối API | Viết code logic |
| `04_QUICK_START_GUIDE.md` | Hướng dẫn nhanh | Cần giải pháp nhanh |
| `05_COMPLETE_BLOCKS_REFERENCE.md` | Tham khảo code | Xem toàn bộ code |
| `06_TEST_PLAN.md` | Kế hoạch test | Test ứng dụng |
| `07_IMPLEMENTATION_CHECKLIST.md` | Danh sách kiểm tra | Theo dõi tiến độ |
| `08_COPY_PASTE_CODE_EXAMPLES.md` | Code sẵn sàng | Copy code blocks |

---

## 🔌 Gemini API Integration

### Request Format:
```json
{
  "contents": [{
    "parts": [{"text": "Xin chào, bạn là ai?"}]
  }]
}
```

### Response Format:
```json
{
  "candidates": [{
    "content": {
      "parts": [{"text": "Xin chào! Tôi là AI Assistant..."}]
    }
  }]
}
```

### API Endpoint:
```
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=[API_KEY]
```

---

## 💾 Data Storage

### TinyDB Tags:
```
"api_key" → Lưu API Key Gemini
"current_messages" → Tin nhắn cuộc chat hiện tại
"all_chats" → Danh sách tất cả cuộc chat
```

### Message Format:
```
{
  "role": "user" | "ai",
  "content": "text message",
  "timestamp": "timestamp"
}
```

---

## 🎓 Học Tập

Dự án này giúp bạn học:

✅ **MIT App Inventor Basics**
- Block-based programming
- UI components & layouts
- Event handling

✅ **API Integration**
- HTTP requests (POST)
- JSON parsing
- API authentication

✅ **Mobile Development**
- Data persistence
- User interaction
- Error handling
- App architecture

✅ **Best Practices**
- Code organization
- Testing strategies
- Debugging techniques

---

## 🐛 Troubleshooting

### ❌ API returns 401 error
**Giải pháp**: API Key không hợp lệ
- Kiểm tra API Key tại https://aistudio.google.com/app/apikeys
- Tạo API Key mới nếu cần
- Lưu vào Settings app

### ❌ No response from API
**Giải pháp**: Kiểm tra kết nối
- Xác minh internet connection
- Kiểm tra URL API đúng
- Kiểm tra JSON format

### ❌ Messages not displaying
**Giải pháp**: Kiểm tra component
- Xác minh ChatListView component tồn tại
- Kiểm tra ListView.Elements assignment
- Test với message đơn giản

### ❌ App crashes
**Giải pháp**: Debug logic
- Kiểm tra component names match
- Xác minh TinyDB component thêm vào
- Check error messages

---

## 📈 Improvements & Future Features

**Đã hoàn thành:**
- ✅ Chat với AI
- ✅ Lịch sử chat
- ✅ API Key management
- ✅ Data persistence

**Có thể thêm:**
- [ ] Avatar/Profile cho AI
- [ ] Typing animation
- [ ] Emoji support
- [ ] Chat themes
- [ ] Voice input/output
- [ ] User authentication
- [ ] Cloud sync
- [ ] Multi-language support

---

## 📄 License

MIT License - Tự do sử dụng, sửa đổi, và phân phối

---

## 👨‍💻 Tác Giả

**Tuấn Lê** (tuanln)
- GitHub: [@tuanln](https://github.com/tuanln)
- Project: [AiChatApp_Inventor](https://github.com/tuanln/AiChatApp_Inventor)

---

## 🤝 Đóng Góp

Nếu bạn muốn:
- Report bugs
- Suggest features
- Contribute code
- Improve documentation

Hãy tạo **Issue** hoặc **Pull Request** trên GitHub!

---

## 📞 Support

### Có câu hỏi?
1. Kiểm tra `06_TEST_PLAN.md` troubleshooting section
2. Đọc `04_QUICK_START_GUIDE.md` FAQ
3. Xem `05_COMPLETE_BLOCKS_REFERENCE.md` for code reference

### Cần giúp setup?
- Đọc `01_SETUP_PROJECT.md`
- Theo dõi `07_IMPLEMENTATION_CHECKLIST.md`

### Cần code examples?
- Copy từ `08_COPY_PASTE_CODE_EXAMPLES.md`

---

## 📊 Project Statistics

- **Screens**: 4 (Intro, Chat, History, Settings)
- **Components**: 15+
- **Global Variables**: 6
- **Procedures**: 10+
- **Event Handlers**: 20+
- **Lines of Documentation**: 1000+
- **Code Examples**: 22+
- **Test Cases**: 40+

---

## 🎯 Getting Started

### Step 1: Read Documentation
```
START_HERE.md → 01_SETUP_PROJECT.md → 02_UI_DESIGN_DETAILED.md
```

### Step 2: Setup Project
```
Create project in MIT App Inventor → Get API Key → Create screens
```

### Step 3: Design UI
```
Add components → Set properties → Style interface
```

### Step 4: Write Logic
```
Copy from 08_COPY_PASTE_CODE_EXAMPLES.md → Modify for your needs → Test
```

### Step 5: Test & Deploy
```
Use 06_TEST_PLAN.md → Fix bugs → Build APK → Share
```

---

## ⭐ Star & Follow

Nếu dự án này hữu ích, hãy:
- ⭐ Star repository
- 👀 Watch for updates
- 🔗 Share with friends

---

## 📝 Changelog

### Version 1.0 (30/11/2025)
- ✅ Initial release
- ✅ 4 screens implementation
- ✅ Gemini API integration
- ✅ Complete documentation (9 files)
- ✅ 22 code examples
- ✅ 40+ test cases

---

## 🚀 Ready to Build?

```
git clone https://github.com/tuanln/AiChatApp_Inventor.git
cd AiChatApp_Inventor
cat START_HERE.md
```

**Happy Coding! 💪**

---

**Last Updated**: 30/11/2025
**Version**: 1.0
**Status**: ✅ Production Ready

---

*Made with ❤️ for learning & education*
