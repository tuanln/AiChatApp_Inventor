# 🚀 START HERE - BẮT ĐẦU TỪ ĐÂY

Chào mừng! Bạn sắp xây dựng một **AI Chatbot App** trên Android bằng MIT App Inventor 2.

---

## 📚 DANH SÁCH TẤT CẢ CÁC TỆP (8 Files)

Dưới đây là tất cả các tệp hướng dẫn theo thứ tự nên đọc:

### **1️⃣ 01_SETUP_PROJECT.md** (15-20 phút) ⭐ START HERE
- Cài đặt MIT App Inventor 2
- Tạo project "AIChat_Gemini"
- Tạo 4 screens cơ bản
- Lấy API Key Gemini

**Khi nào dùng**: ĐẦU TIÊN khi bắt đầu project

---

### **2️⃣ 02_UI_DESIGN_DETAILED.md** (30-45 phút)
- Thiết kế chi tiết mỗi screen
- Cấu hình properties UI elements
- Layout, colors, fonts

**Khi nào dùng**: SAU khi hoàn thành setup

---

### **3️⃣ 03_GEMINI_API_LOGIC.md** (45+ phút)
- Logic core: gửi/nhận tin nhắn
- Kết nối Gemini API
- Lưu/load dữ liệu TinyDB
- Điều hướng screens

**Khi nào dùng**: Để hiểu logic, khi viết blocks

---

### **4️⃣ 04_QUICK_START_GUIDE.md** (10 phút reference)
- 5 bước nhanh chóng
- Copy-paste code blocks
- Troubleshooting thường gặp
- FAQ

**Khi nào dùng**: KHI CẦN THAM KHẢO NHANH

---

### **5️⃣ 05_COMPLETE_BLOCKS_REFERENCE.md** (Reference)
- Tất cả global variables
- Tất cả procedures
- Tất cả event handlers
- Advanced features

**Khi nào dùng**: Để xem TOÀN BỘ code blocks

---

### **6️⃣ 06_TEST_PLAN.md** (1-2 giờ testing)
- 40+ test cases
- Bug report template
- Performance checklist

**Khi nào dùng**: SAU khi code xong, để test

---

### **7️⃣ 07_IMPLEMENTATION_CHECKLIST.md** (Tracking)
- 14 phases checklist
- Từng bước cần làm
- ✅ Tick khi hoàn thành

**Khi nào dùng**: Để THEO DÕI TIẾN ĐỘ

---

### **8️⃣ 08_COPY_PASTE_CODE_EXAMPLES.md** (Code reference)
- 22 code blocks ready to copy
- Copy-paste trực tiếp vào MIT App Inventor
- Testing guide

**Khi nào dùng**: KHI VIẾT CODE, để copy-paste

---

## 🎯 RECOMMENDED WORKFLOW

```
Step 1 (15 min): Đọc 01_SETUP_PROJECT.md + Làm setup
                ↓
Step 2 (30 min): Đọc 02_UI_DESIGN_DETAILED.md + Design UI
                ↓
Step 3 (20 min): Đọc 07_IMPLEMENTATION_CHECKLIST.md (Phase 1-3)
                ↓
Step 4 (45 min): Đọc 03_GEMINI_API_LOGIC.md + Viết logic
         (tham khảo 05 & 08 khi viết code)
                ↓
Step 5 (30 min): Đọc 07_IMPLEMENTATION_CHECKLIST.md (Phase 4-14)
                ↓
Step 6 (1-2 h):  Dùng 06_TEST_PLAN.md + Test app
                ↓
Step 7 (15 min): Build APK + Share
```

---

## ✅ QUICK CHECKLIST FOR TODAY

Hôm nay, hãy hoàn thành ít nhất:

- [ ] Tải MIT App Inventor 2
- [ ] Lấy API Key Gemini
- [ ] Đọc file 01_SETUP_PROJECT.md
- [ ] Tạo 4 screens: IntroScreen, ChatScreen, HistoryScreen, SettingsScreen
- [ ] Thêm Web & TinyDB components

**Thời gian**: ~45 phút - 1 giờ

---

## 🔑 KEY POINTS TO REMEMBER

### 1. API Key is Everything
- Gemini API Key là chìa khóa để app hoạt động
- Lưu an toàn trong TinyDB
- Không chia sẻ công khai

### 2. Data Persistence
- TinyDB lưu dữ liệu local
- Tin nhắn được lưu mỗi lần gửi
- Lịch sử được giữ lại khi đóng/mở app

### 3. Block Structure
- GlobalVariables: lưu data
- Procedures: organize logic
- Event Handlers: respond to user actions

### 4. Testing is Important
- Test từng phần riêng lẻ
- Dùng StatusLabel để debug
- Kiểm tra lỗi API

---

## 🐛 MOST COMMON MISTAKES

❌ **Mistake 1**: API Key không hợp lệ
✅ **Fix**: Kiểm tra API Key từ https://aistudio.google.com/app/apikeys

❌ **Mistake 2**: JSON format sai
✅ **Fix**: Copy-paste format đúng từ file 08

❌ **Mistake 3**: Component names không match
✅ **Fix**: Dùng tên giống như file guide (ChatListView, MessageInput, etc.)

❌ **Mistake 4**: Quên thêm TinyDB component
✅ **Fix**: Designer > Palette > Storage > Drag TinyDB

❌ **Mistake 5**: Không load/save data
✅ **Fix**: Dùng TinyDB.GetValue & TinyDB.StoreValue

---

## 💡 HELPFUL HINTS

### Tip 1: Test API Trực Tiếp
Trước khi integrate vào app, test API tại: https://aistudio.google.com/

### Tip 2: Use Status Label
Dùng StatusLabel để hiển thị debug info thay vì print statements

### Tip 3: Copy-Paste Blocks
File 08 có sẵn tất cả code, đừng viết lại từ đầu

### Tip 4: Take Breaks
Nếu stuck, đóng app, uống nước, và quay lại với tâm trí sạch sẽ

### Tip 5: Read Error Messages
Thông báo lỗi thường có hints về vấn đề

---

## 📱 WHAT YOU'LL BUILD

```
┌─ IntroScreen ─────────────────┐
│ • Carousel giới thiệu         │
│ • Nút "Bắt đầu"             │
└───────────────┬───────────────┘
                ▼
┌─ ChatScreen ──────────────────┐
│ • Chat list                   │
│ • Input message               │
│ • Send button                 │
│ • History, New Chat, Settings │
└───────────────────────────────┘
                ▼
┌─ HistoryScreen & SettingsScreen
│ • Load/Delete old chats       │
│ • Configure API Key           │
└───────────────────────────────┘
```

---

## 🎯 YOUR GOALS

✅ **Goal 1**: Build a working AI chatbot app
✅ **Goal 2**: Connect to Gemini API
✅ **Goal 3**: Save/load conversation history
✅ **Goal 4**: Have a clean, modern UI
✅ **Goal 5**: Learn MIT App Inventor blocks
✅ **Goal 6**: Share app with friends

---

## 📈 PROGRESS TRACKING

Use the **07_IMPLEMENTATION_CHECKLIST.md** to track your progress:

```
Phase 1: Setup ..................... [████░░░░░░] 40%
Phase 2: UI Design ................ [██░░░░░░░░] 20%
Phase 3: API Integration .......... [░░░░░░░░░░] 0%
Phase 4: Testing .................. [░░░░░░░░░░] 0%

Overall Progress: ................. [████░░░░░░] 12%
```

---

## ❓ NEED HELP?

### If stuck on setup:
→ Check file **01_SETUP_PROJECT.md** section "TROUBLESHOOTING"

### If UI not displaying:
→ Check file **02_UI_DESIGN_DETAILED.md** for properties

### If API not working:
→ Check file **03_GEMINI_API_LOGIC.md** section on API integration
→ Or file **04_QUICK_START_GUIDE.md** troubleshooting

### If blocks confusing:
→ Check file **05_COMPLETE_BLOCKS_REFERENCE.md** for full reference
→ Or file **08_COPY_PASTE_CODE_EXAMPLES.md** to copy ready code

### If need to test:
→ Use file **06_TEST_PLAN.md** for test cases

---

## 🚀 LET'S GET STARTED!

### RIGHT NOW:
1. Open **01_SETUP_PROJECT.md**
2. Follow step by step
3. Come back here when done

### IN 45 MINUTES:
1. Should have project created
2. Should have 4 screens
3. Should have API Key ready

### BY END OF DAY:
1. Should have UI designed
2. Should have some blocks written
3. Should see first message from AI

---

## 📝 NOTES FOR YOURSELF

Keep track of:
- [ ] When you started: __________
- [ ] API Key saved safely at: __________
- [ ] Current blockers: __________
- [ ] Questions to ask: __________

---

## 🎓 LEARNING OUTCOMES

After completing this project, you will know:
✅ How MIT App Inventor works
✅ How to design mobile UIs
✅ How to integrate cloud APIs
✅ How to handle data persistence
✅ How to debug mobile apps
✅ How to build for Android

---

## 📚 FILES SUMMARY

| File | Purpose | Read Time |
|------|---------|-----------|
| 01 | Setup project | 15-20 min |
| 02 | Design UI | 30-45 min |
| 03 | Logic & API | 45+ min |
| 04 | Quick ref | 10 min |
| 05 | Blocks ref | 20 min |
| 06 | Testing | 1-2 hours |
| 07 | Checklist | ongoing |
| 08 | Code samples | reference |

---

## ✨ YOU GOT THIS!

Building an AI app is challenging but rewarding. You have:
- ✅ A clear roadmap
- ✅ Step-by-step guides
- ✅ Code examples
- ✅ Test cases
- ✅ Troubleshooting help

**Just take it one step at a time and don't rush.**

Good luck! 🎉

---

**P.S.** - Don't forget to have fun building! Technology should be exciting!

---

**Ready to start?** → Open **01_SETUP_PROJECT.md** now!
