# IMPLEMENTATION CHECKLIST - DANH SÁCH KIỂM TRA TRIỂN KHAI

Sử dụng danh sách này để theo dõi tiến độ xây dựng ứng dụng của bạn.

---

## PHASE 1: PROJECT SETUP (15-20 phút)

### 1.1 MIT App Inventor Setup
- [ ] Truy cập https://appinventor.mit.edu/
- [ ] Login bằng Google Account
- [ ] Tạo project mới: "AIChat_Gemini"
- [ ] Kiểm tra dashboard project

### 1.2 Get Gemini API Key
- [ ] Truy cập https://aistudio.google.com/app/apikeys
- [ ] Click "Create API Key"
- [ ] Copy API Key
- [ ] Lưu API Key vào một file an toàn
- [ ] **LƯU Ý**: Không share API Key công khai!

### 1.3 Create Basic Screens
- [ ] Rename Screen1 → "IntroScreen"
- [ ] Create new Screen → "ChatScreen"
- [ ] Create new Screen → "HistoryScreen"
- [ ] Create new Screen → "SettingsScreen"

**Status**:
- [ ] Phase 1 COMPLETE ✅

---

## PHASE 2: UI DESIGN (30-45 phút)

### 2.1 IntroScreen Components
- [ ] VerticalArrangement (Main)
  - [ ] Label (Title: "AI Chat Bot")
  - [ ] HorizontalScrollArrangement (Carousel)
    - [ ] Image 1 (ảnh giới thiệu 1)
    - [ ] Image 2 (ảnh giới thiệu 2)
    - [ ] Image 3 (ảnh giới thiệu 3)
  - [ ] Label (Description)
  - [ ] Button (Start)

**Notes**: _______________________

### 2.2 ChatScreen Components
- [ ] VerticalArrangement (Main)
  - [ ] HorizontalArrangement (Header)
    - [ ] Label (Title: "Chat")
    - [ ] Label (Status)
  - [ ] ListView (ChatListView)
  - [ ] TextBox (MessageInput)
  - [ ] HorizontalArrangement (Send)
    - [ ] Button (SendButton)
  - [ ] HorizontalArrangement (Navigation)
    - [ ] Button (HistoryBtn)
    - [ ] Button (NewChatBtn)
    - [ ] Button (SettingsBtn)

**Notes**: _______________________

### 2.3 HistoryScreen Components
- [ ] VerticalArrangement (Main)
  - [ ] Label (Title)
  - [ ] ListView (HistoryListView)
  - [ ] HorizontalArrangement (Buttons)
    - [ ] Button (LoadBtn)
    - [ ] Button (DeleteBtn)
    - [ ] Button (BackBtn)

**Notes**: _______________________

### 2.4 SettingsScreen Components
- [ ] VerticalArrangement (Main)
  - [ ] Label (Title)
  - [ ] Label (API Key Label)
  - [ ] TextBox (APIKeyInput)
  - [ ] Label (About/Info)
  - [ ] HorizontalArrangement (Buttons)
    - [ ] Button (SaveBtn)
    - [ ] Button (BackBtn)

**Notes**: _______________________

### 2.5 Set Screen Properties
- [ ] IntroScreen: Màu nền #F5F5F5, Title: "AI Chat Bot"
- [ ] ChatScreen: Màu nền #FFFFFF, Title: "Chat"
- [ ] HistoryScreen: Màu nền #FFFFFF, Title: "Lịch sử"
- [ ] SettingsScreen: Màu nền #FFFFFF, Title: "Cài đặt"

**Status**:
- [ ] Phase 2 COMPLETE ✅

---

## PHASE 3: ADD COMPONENTS (10 phút)

### 3.1 Add Essential Components
**In ChatScreen:**
- [ ] Web component (Web1) - để gửi HTTP requests
- [ ] TinyDB component (TinyDB1) - để lưu dữ liệu

**Check**: Xác nhận cả 2 component xuất hiện trong "Non-visible components" section

**Status**:
- [ ] Web component thêm thành công
- [ ] TinyDB component thêm thành công

---

## PHASE 4: CREATE GLOBAL VARIABLES (10 phút)

**Switch to Blocks Tab:**

### 4.1 Create Global Variables
- [ ] APIKey (text) - lưu API Key Gemini
- [ ] ChatMessages (list) - lưu danh sách tin nhắn
- [ ] AllChats (list) - lưu tất cả cuộc chat
- [ ] isLoading (boolean) - kiểm tra đang chờ API
- [ ] CurrentChatID (text) - ID cuộc chat hiện tại
- [ ] SystemPrompt (text) - hướng dẫn AI

**Verify**:
- [ ] Mỗi biến có initial value đúng
- [ ] Có thể access tất cả biến trong blocks

**Status**:
- [ ] Phase 4 COMPLETE ✅

---

## PHASE 5: BASIC SCREEN NAVIGATION (15 phút)

### 5.1 IntroScreen Navigation
- [ ] Add `when StartButton.Click` block
- [ ] Add `open another screen` block
- [ ] Set screenName to "ChatScreen"
- [ ] Test: Click nút → Chuyển sang ChatScreen

**Result**: [ ] PASS [ ] FAIL

### 5.2 ChatScreen Navigation
- [ ] Add `when SettingsBtn.Click` block → open SettingsScreen
- [ ] Add `when HistoryBtn.Click` block → open HistoryScreen
- [ ] Add `when NewChatBtn.Click` block → logic
- [ ] Test: Các nút điều hướng hoạt động

**Result**: [ ] PASS [ ] FAIL

### 5.3 Settings & History Back Buttons
- [ ] Add `when SettingsScreen.BackPressed` block → `close screen`
- [ ] Add `when HistoryScreen.BackPressed` block → `close screen`
- [ ] Test: Quay lại chat screen từ settings/history

**Result**: [ ] PASS [ ] FAIL

**Status**:
- [ ] Phase 5 COMPLETE ✅

---

## PHASE 6: CORE LOGIC - SAVE/LOAD API KEY (15 phút)

### 6.1 Load API Key on App Start
- [ ] Add `when ChatScreen.Initialize` block
- [ ] Add `call TinyDB1.GetValue` (tag: "api_key")
- [ ] Set `global APIKey` to retrieved value
- [ ] Update StatusLabel based on APIKey

**Code Reference**:
```
File: 03_GEMINI_API_LOGIC.md - Section 2.2
File: 05_COMPLETE_BLOCKS_REFERENCE.md - Section 3.2
```

**Test**: [ ] API Key loaded correctly

### 6.2 Save API Key in Settings
- [ ] Add `when ChatScreen.Initialize` block in SettingsScreen
- [ ] Load APIKeyInput.Text from TinyDB
- [ ] Add `when SaveBtn.Click` block
- [ ] Validate: Input không rỗng
- [ ] Save to TinyDB: `TinyDB1.StoreValue`
- [ ] Show alert: "✅ Lưu thành công"
- [ ] Close screen

**Code Reference**:
```
File: 03_GEMINI_API_LOGIC.md - Section 4.1
File: 05_COMPLETE_BLOCKS_REFERENCE.md - Section 5
```

**Test**: [ ] API Key saved & loaded correctly

**Status**:
- [ ] Phase 6 COMPLETE ✅

---

## PHASE 7: CORE LOGIC - SEND MESSAGE (30-45 phút)

### 7.1 SendButton.Click Logic
- [ ] Get text từ MessageInput
- [ ] Validate: text ≠ ""
- [ ] Clear MessageInput.Text
- [ ] Disable SendButton
- [ ] Change StatusLabel to "⏳ Đang chờ..."
- [ ] Call SendToGeminiAPI procedure

**Code Reference**:
```
File: 03_GEMINI_API_LOGIC.md - Section 3.1
File: 04_QUICK_START_GUIDE.md - Code 1
File: 05_COMPLETE_BLOCKS_REFERENCE.md - Section 3.5
```

**Test**: [ ] SendButton works, API called

### 7.2 SendToGeminiAPI Procedure
- [ ] Create procedure: `SendToGeminiAPI message`
- [ ] Validate APIKey not empty
- [ ] Build Gemini API URL:
  ```
  https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=[API_KEY]
  ```
- [ ] Create JSON request body:
  ```json
  {
    "contents": [{
      "parts": [{"text": "message"}]
    }]
  }
  ```
- [ ] Call `Web1.PostJson` with URL and JSON body

**Code Reference**:
```
File: 03_GEMINI_API_LOGIC.md - Section 3.6
File: 04_QUICK_START_GUIDE.md - Code 1
File: 05_COMPLETE_BLOCKS_REFERENCE.md - Section 3.7
```

**Test**: [ ] Request sent to Gemini API

### 7.3 Web1.GotResponse Handler
- [ ] Create `when Web1.GotResponse` event
- [ ] Check status_code ≠ 200
- [ ] Parse JSON response: `YailList.ParseJson`
- [ ] Extract text from: `candidates[0].content.parts[0].text`
- [ ] Add AI response to chat
- [ ] Update ChatListView
- [ ] Enable SendButton
- [ ] Show "✅ Sẵn sàng" in StatusLabel

**Code Reference**:
```
File: 03_GEMINI_API_LOGIC.md - Section 3.4
File: 04_QUICK_START_GUIDE.md - Code 2
File: 05_COMPLETE_BLOCKS_REFERENCE.md - Section 3.8
```

**Test**: [ ] Response received & displayed

**Status**:
- [ ] Phase 7 COMPLETE ✅

---

## PHASE 8: PERSISTENCE - SAVE/LOAD MESSAGES (20 phút)

### 8.1 AddMessageToChat Procedure
- [ ] Create procedure: `AddMessageToChat role content`
- [ ] Create message object (dictionary):
  - role: "user" hoặc "ai"
  - content: tin nhắn text
  - timestamp: current time
- [ ] Append to global ChatMessages
- [ ] Save to TinyDB: `TinyDB1.StoreValue` (tag: "current_messages")

**Code Reference**:
```
File: 03_GEMINI_API_LOGIC.md - Section 3.2
File: 05_COMPLETE_BLOCKS_REFERENCE.md - Section 3.6
```

**Test**: [ ] Messages saved to TinyDB

### 8.2 LoadChatMessages Procedure
- [ ] Create procedure: `LoadCurrentChatMessages`
- [ ] Retrieve from TinyDB: `TinyDB1.GetValue` (tag: "current_messages")
- [ ] Set global ChatMessages

**Code Reference**:
```
File: 03_GEMINI_API_LOGIC.md - Section 2.3
File: 05_COMPLETE_BLOCKS_REFERENCE.md - Section 3.3
```

**Test**: [ ] Messages loaded from TinyDB

### 8.3 UpdateChatListView Procedure
- [ ] Create procedure: `UpdateChatListView`
- [ ] Loop through global ChatMessages
- [ ] Format: "👤 Bạn: [text]" hoặc "🤖 AI: [text]"
- [ ] Set ChatListView.Elements
- [ ] Scroll to bottom

**Code Reference**:
```
File: 03_GEMINI_API_LOGIC.md - Section 3.5
File: 05_COMPLETE_BLOCKS_REFERENCE.md - Section 3.6
```

**Test**: [ ] Chat history displays correctly

**Status**:
- [ ] Phase 8 COMPLETE ✅

---

## PHASE 9: HISTORY SCREEN (20 phút)

### 9.1 Load All Chats
- [ ] Create `LoadAllChatsFromStorage` procedure
- [ ] Retrieve from TinyDB: (tag: "all_chats")
- [ ] Set global AllChats

**Test**: [ ] All chats loaded

### 9.2 Display History
- [ ] Create `RefreshHistoryDisplay` procedure
- [ ] Loop through AllChats
- [ ] Format display items
- [ ] Set HistoryListView.Elements

**Test**: [ ] History list displays

### 9.3 Load Selected Chat
- [ ] Add `when LoadBtn.Click` handler
- [ ] Get selected item từ HistoryListView
- [ ] Load messages từ selected chat
- [ ] Update global ChatMessages
- [ ] Close screen (back to ChatScreen)
- [ ] ChatScreen should show loaded messages

**Test**: [ ] Can load old chats

### 9.4 Delete Selected Chat
- [ ] Add `when DeleteBtn.Click` handler
- [ ] Remove selected from AllChats
- [ ] Save to TinyDB
- [ ] Refresh display
- [ ] Show alert: "✅ Đã xóa"

**Test**: [ ] Can delete chats

**Status**:
- [ ] Phase 9 COMPLETE ✅

---

## PHASE 10: NEW CHAT FUNCTIONALITY (10 phút)

### 10.1 NewChatBtn.Click Handler
- [ ] Save current chat to AllChats
- [ ] Create chat snapshot (dictionary):
  - messages: global ChatMessages
  - timestamp: current time
  - id: generate unique ID
- [ ] Append to AllChats
- [ ] Save to TinyDB (tag: "all_chats")
- [ ] Clear current chat:
  - Reset global ChatMessages = []
  - Clear ChatListView
  - Save empty messages to TinyDB
- [ ] Show status: "✅ Bắt đầu cuộc chat mới"

**Code Reference**:
```
File: 03_GEMINI_API_LOGIC.md - Section 3.11
File: 05_COMPLETE_BLOCKS_REFERENCE.md - Section 3.11
```

**Test**: [ ] New chat works, old chat saved

**Status**:
- [ ] Phase 10 COMPLETE ✅

---

## PHASE 11: ERROR HANDLING (15 phút)

### 11.1 API Error Handling
- [ ] In Web1.GotResponse: check status_code
- [ ] Show appropriate error messages
- [ ] Re-enable SendButton on error
- [ ] Update status label

**Test Cases**:
- [ ] Invalid API Key → 401 error
- [ ] Network error → timeout
- [ ] Malformed JSON → parsing error

### 11.2 Input Validation
- [ ] Check empty MessageInput
- [ ] Check empty APIKey before API call
- [ ] Handle empty responses

**Test**: [ ] All errors handled gracefully

**Status**:
- [ ] Phase 11 COMPLETE ✅

---

## PHASE 12: TESTING & OPTIMIZATION (1-2 giờ)

### 12.1 Functional Testing
Sử dụng file `06_TEST_PLAN.md`:

**Intro Screen Tests**:
- [ ] IntroScreen loads correctly
- [ ] Carousel works
- [ ] Start button navigation

**Chat Screen Tests**:
- [ ] Send message works
- [ ] Receive response works
- [ ] Status updates correctly
- [ ] Messages display correctly

**API Tests**:
- [ ] API Key saves correctly
- [ ] API requests work
- [ ] API responses parse correctly
- [ ] Error handling works

**History Tests**:
- [ ] Load old chat works
- [ ] Delete chat works
- [ ] New chat works

**Persistence Tests**:
- [ ] Close & reopen app
- [ ] Messages still there
- [ ] API Key still there

### 12.2 Performance Testing
- [ ] App doesn't lag
- [ ] ListView scrolls smooth
- [ ] No crashes

### 12.3 UI/UX Testing
- [ ] Layout responsive
- [ ] Text readable
- [ ] Buttons clickable
- [ ] Colors consistent

**Status**:
- [ ] Phase 12 COMPLETE ✅

---

## PHASE 13: FINAL POLISH (15 phút)

### 13.1 Code Quality
- [ ] Remove unused variables/blocks
- [ ] Organize procedures logically
- [ ] Add comments to complex logic

### 13.2 User Experience
- [ ] Loading indicators clear
- [ ] Error messages helpful
- [ ] Confirmations for destructive actions

### 13.3 Documentation
- [ ] Document custom procedures
- [ ] Note any limitations
- [ ] Write release notes

**Status**:
- [ ] Phase 13 COMPLETE ✅

---

## PHASE 14: BUILD & DEPLOYMENT (15 phút)

### 14.1 Build APK
- [ ] Go to Build menu
- [ ] Select "App (provide QR code)"
- [ ] Wait for build to complete
- [ ] Download APK

### 14.2 Test on Device
- [ ] Install APK on phone
- [ ] Test all features
- [ ] Verify API Key needed for first time

### 14.3 Ready for Distribution
- [ ] [ ] Can share APK link
- [ ] [ ] Can publish to Google Play Store (optional)

**Status**:
- [ ] Phase 14 COMPLETE ✅

---

## FINAL CHECKLIST ✅

### Functionality
- [ ] All 4 screens work
- [ ] Navigation works
- [ ] API integration works
- [ ] Data persistence works
- [ ] Error handling works

### Performance
- [ ] No crashes
- [ ] No lag
- [ ] Fast response times

### Design
- [ ] Clean UI
- [ ] Consistent colors
- [ ] Responsive layout

### Testing
- [ ] Tested on device
- [ ] All major features work
- [ ] Edge cases handled

### Documentation
- [ ] Code documented
- [ ] User instructions clear
- [ ] API key setup instructions

---

## 🎉 PROJECT COMPLETE!

Chúc mừng! Bạn đã hoàn thành xây dựng AI Chatbot App!

### Next Steps:
1. ✅ Share với bạn bè
2. ✅ Collect feedback
3. ✅ Plan for improvements
4. ✅ Optional: Publish to Play Store

---

## 📝 NOTES & OBSERVATIONS

### What went well:
_________________________________
_________________________________

### What was challenging:
_________________________________
_________________________________

### Future improvements:
_________________________________
_________________________________

### Lessons learned:
_________________________________
_________________________________

---

**Total Time Spent**: __________ hours
**Completion Date**: __________
**Version**: 1.0

---

Keep this checklist for future reference! 📌
