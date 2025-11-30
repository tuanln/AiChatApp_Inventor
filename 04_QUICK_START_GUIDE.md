# QUICK START GUIDE - HƯỚNG DẪN NHANH

## 5 BƯỚC ĐỂ BẮT ĐẦU

### BƯỚC 1: Tạo Project Mới (5 phút)
```
1. Truy cập https://appinventor.mit.edu/
2. Login bằng Google Account
3. Click "Create apps!"
4. Chọn "New project"
5. Đặt tên: AIChat_Gemini
```

### BƯỚC 2: Setup Screens (10 phút)
```
Designer Tab:
1. Đổi tên Screen1 → IntroScreen
2. Thêm Screen mới → ChatScreen
3. Thêm Screen mới → HistoryScreen
4. Thêm Screen mới → SettingsScreen
```

### BƯỚC 3: Thêm Components Quan Trọng (5 phút)
```
Để ChatScreen:
1. Palette > Storage > Kéo Web vào
2. Palette > Storage > Kéo TinyDB vào
3. Palette > Arrangement > Kéo VerticalArrangement
4. Palette > Basic > Kéo ListView
5. Palette > Basic > Kéo TextBox (MessageInput)
6. Palette > Basic > Kéo Button (SendButton)
```

### BƯỚC 4: Tạo Global Variables (5 phút)
```
Blocks Tab:
1. Click "My Blocks" > "My Global Variables"
2. Thêm: APIKey (text)
3. Thêm: ChatMessages (list)
4. Thêm: isLoading (boolean)
```

### BƯỚC 5: Viết Logic Gửi Tin Nhắn (15 phút)
```
Blocks Tab:
1. Kéo SendButton.Click event
2. Kéo Web1.PostJson block
3. Kéo dictionary blocks
4. Kéo json parsing blocks
```

---

## COPY-PASTE CODE BLOCKS CHÍNH

### Code 1: Gửi tin nhắn đến Gemini API

Khi bạn click "SendButton", hãy dùng blocks sau:

```blocks
when SendButton.Click
  do call SendMessageToAPI text: MessageInput.Text

to procedure SendMessageToAPI text message
  do
    set URL to join strings:
      "https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
      call TinyDB1.GetValue tag: "api_key" valueIfTagNotFound: ""

    set RequestJson to create empty dictionary
    set ContentList to create empty list
    set ContentDict to create empty dictionary
    set PartsList to create empty list
    set PartDict to create empty dictionary

    call dictionary.SetPair key: "text" value: message
    set PartsList to append item: PartDict to list: PartsList
    call dictionary.SetPair key: "parts" value: PartsList
    set ContentList to append item: ContentDict to list: ContentList
    call dictionary.SetPair key: "contents" value: ContentList

    call dictionary.SetPair key: "Content-Type" value: "application/json"
    call Web1.PostJson url: URL json: RequestJson
```

### Code 2: Xử lý phản hồi từ API

```blocks
when Web1.GotResponse response_code status_code response_type response_content
  do
    if (status_code ≠ 200) then
      show alert message: "Lỗi API"
    else
      do
        # Parse JSON response
        set ParsedJson to call YailList.ParseJson text: response_content
        set Candidates to call dictionary.LookUp key: "candidates" in: ParsedJson

        if (call list.Length list: Candidates) > 0 then
          do
            set FirstCandidate to call list.Select list: Candidates index: 1
            set Content to call dictionary.LookUp key: "content" in: FirstCandidate
            set Parts to call dictionary.LookUp key: "parts" in: Content
            set FirstPart to call list.Select list: Parts index: 1
            set AIResponse to call dictionary.LookUp key: "text" in: FirstPart

            # Thêm vào chat
            set ChatListView.Elements to call list.AppendItem list: ChatListView.Elements item: join strings: "🤖 AI: " AIResponse

            set MessageInput.Text to ""
          end if
      end if
  end if
```

### Code 3: Lưu API Key vào Settings

```blocks
when SettingsScreen.Initialize
  do
    set APIKeyInput.Text to call TinyDB1.GetValue tag: "api_key" valueIfTagNotFound: ""

when SaveBtn.Click
  do
    if (APIKeyInput.Text = "") then
      show alert message: "Vui lòng nhập API Key"
    else
      do
        call TinyDB1.StoreValue tag: "api_key" valueToStore: APIKeyInput.Text
        show alert message: "✅ Lưu thành công"
        close screen
      end if
```

### Code 4: Lưu lịch sử chat

```blocks
when NewChatBtn.Click
  do
    # Lưu chat hiện tại
    set AllChats to call TinyDB1.GetValue tag: "all_chats" valueIfTagNotFound: []
    set AllChats to call list.AppendItem list: AllChats item: call list.ToString list: ChatListView.Elements
    call TinyDB1.StoreValue tag: "all_chats" valueToStore: AllChats

    # Reset chat
    set ChatListView.Elements to []
    set MessageInput.Text to ""
```

### Code 5: Load lịch sử chat

```blocks
when HistoryListView.ItemClick index
  do
    set AllChats to call TinyDB1.GetValue tag: "all_chats" valueIfTagNotFound: []
    set SelectedChat to call list.Select list: AllChats index: index

    set ChatListView.Elements to call YailList.ParseJson text: SelectedChat
    close screen
```

---

## CÔNG CỤ HỖ TRỢ HỮUÍCH

### Công cụ JSON Parser:
- https://www.jsonlint.com/

### Kiểm tra API Gemini:
- https://aistudio.google.com/ (test trực tiếp)

### MIT App Inventor Docs:
- https://appinventor.mit.edu/explore/ai-block

---

## TROUBLESHOOTING

### ❌ Lỗi: "API Key is not valid"
**Giải pháp:**
1. Kiểm tra API Key trong Settings
2. Đảm bảo API Key được copy đầy đủ (không có space)
3. Kiểm tra API Key còn hoạt động: https://aistudio.google.com/app/apikeys

### ❌ Lỗi: "No response from API"
**Giải pháp:**
1. Kiểm tra kết nối internet
2. Kiểm tra URL API đúng
3. Kiểm tra JSON format đúng
4. Mở Chrome DevTools → Network tab để debug

### ❌ Tin nhắn không hiển thị
**Giải pháp:**
1. Kiểm tra ChatListView được set Elements đúng
2. Kiểm tra list format đúng (phải là list of strings)
3. Kiểm tra ChatListView height không bị 0

### ❌ App crash khi click SendButton
**Giải pháp:**
1. Kiểm tra variable MessageInput tồn tại
2. Kiểm tra Web1 component được thêm vào
3. Mở Android Studio logcat để xem lỗi chi tiết

---

## VIDEO TUTORIAL STEPS

### Để hiểu rõ hơn từng bước:

1. **Setup Project**: Xem file `01_SETUP_PROJECT.md`
2. **Thiết kế UI**: Xem file `02_UI_DESIGN_DETAILED.md`
3. **Viết Logic**: Xem file `03_GEMINI_API_LOGIC.md`
4. **Test & Debug**: Xem section "TESTING CHECKLIST"

---

## CÂU HỎI THƯỜNG GẶP (FAQ)

### Q: Làm sao để thêm Avatar cho AI?
**A:** Thêm `Image` component trước mỗi tin nhắn AI

### Q: Làm sao để lưu chat vĩnh viễn?
**A:** Dùng `TinyDB.StoreValue` sau mỗi tin nhắn

### Q: Làm sao để thay đổi màu tin nhắn?
**A:** Dùng `Label` thay vì `ListItem`, set BackgroundColor khác nhau

### Q: Làm sao để thêm tính năng tìm kiếm?
**A:** Thêm `TextBox` + loop qua `ChatListView.Elements` để filter

### Q: Làm sao để tối ưu hóa hiệu suất?
**A:**
- Giới hạn lịch sử chat (chỉ lưu 50 tin nhắn gần nhất)
- Dùng `Web.BuildJson` thay vì `dictionary`
- Cache API responses

---

## ĐẶC BIỆT: CẤU TRÚC THỐNG NHẤT TẤT CẢ FILES

```
📁 AppAIChat_Gemini
├── 📄 01_SETUP_PROJECT.md (Setup project mới)
├── 📄 02_UI_DESIGN_DETAILED.md (Thiết kế giao diện)
├── 📄 03_GEMINI_API_LOGIC.md (Logic kết nối API)
├── 📄 04_QUICK_START_GUIDE.md (Bạn đang xem)
├── 📄 COMPLETE_BLOCKS_REFERENCE.md (Tham khảo blocks)
└── 📄 TEST_PLAN.md (Plan test)
```

---

## NEXT STEPS

**Sau khi làm xong:**
1. ✅ Tạo project trong MIT App Inventor
2. ✅ Thêm 4 screens
3. ✅ Thêm Web & TinyDB components
4. ✅ Viết blocks logic
5. ✅ Test trên điện thoại hoặc emulator
6. ✅ Debug & Optimize

**Bước cuối cùng:**
- Build APK file: Menu > Build > App (provide QR code)
- Share APK cho bạn bè
- Publish trên Google Play Store (nếu muốn)

---

**Chúc bạn thành công! 🚀**
