# HƯỚNG DẪN KẾT NỐI GEMINI API & LOGIC CHATBOT

## PHẦN 1: CHUẨN BỊ COMPONENTS VÀ BIẾN TOÀN CẦU

### 1.1 Thêm Web Component
Trong **Designer Tab > Palette > Web**:
- Kéo thả **Web** component (không cần đặt tên đặc biệt, sẽ là `Web1`)

### 1.2 Tạo Biến Toàn Cầu (Global Variables)

Vào **Blocks Tab** và tạo các biến sau:

```blocks
initialize global APIKey to ""
initialize global CurrentChatID to ""
initialize global ChatMessages to []
initialize global isLoading to false
initialize global AllChats to []
initialize global SystemPrompt to "Bạn là một trợ lý AI thông minh, hữu ích và thân thiện. Bạn sẵn sàng trả lời mọi câu hỏi của người dùng."
```

### 1.3 Thêm TinyDB Component
Trong **Designer Tab > Palette > Storage**:
- Kéo thả **TinyDB** component (sẽ là `TinyDB1`)

---

## PHẦN 2: LOGIC KHI APP KHỞI ĐỘNG

### 2.1 Blocks cho Screen2 (ChatScreen) - When Screen Initialize

```blocks
when ChatScreen.Initialize
  do
    call LoadAPIKeyFromStorage
    call LoadChatMessagesFromStorage
    call UpdateChatListView
```

### 2.2 Procedure: LoadAPIKeyFromStorage

```blocks
to procedure LoadAPIKeyFromStorage
  do
    set global APIKey to call TinyDB1.GetValue tag: "api_key" valueIfTagNotFound: ""
    if (APIKey = "") then
      do
        set StatusLabel.Text to "⚠️ Chưa cài đặt API Key!"
        show alert message: "Vui lòng vào Settings để cài đặt API Key"
      end if
    else
      do
        set StatusLabel.Text to "✅ API Key đã được cài đặt"
      end if
  end if
```

### 2.3 Procedure: LoadChatMessagesFromStorage

```blocks
to procedure LoadChatMessagesFromStorage
  do
    set global ChatMessages to call TinyDB1.GetValue tag: "current_chat_messages" valueIfTagNotFound: []
```

---

## PHẦN 3: LOGIC GỬI TIN NHẮN (CORE FEATURE)

### 3.1 SendButton.Click Handler

```blocks
when SendButton.Click
  do
    if (MessageInput.Text = "") then
      do
        show alert message: "Vui lòng nhập tin nhắn"
      end if
    else
      do
        set UserMessage to MessageInput.Text
        set MessageInput.Text to ""
        call AddMessageToChat userRole: "user" message: UserMessage
        call UpdateChatListView
        set SendButton.Enabled to false
        set StatusLabel.Text to "⏳ Đang chờ phản hồi..."
        call SendToGeminiAPI message: UserMessage
      end if
  end if
```

### 3.2 Procedure: AddMessageToChat

```blocks
to procedure AddMessageToChat userRole text message
  do
    set MessageObject to create empty dictionary
    call dictionary.SetPair key: "role" value: userRole
    call dictionary.SetPair key: "content" value: message
    call dictionary.SetPair key: "timestamp" value: [current timestamp]

    set global ChatMessages to append item: MessageObject to list: ChatMessages

    call TinyDB1.StoreValue tag: "current_chat_messages" valueToStore: ChatMessages
```

### 3.3 Procedure: SendToGeminiAPI

```blocks
to procedure SendToGeminiAPI text message
  do
    if (global APIKey = "") then
      do
        set StatusLabel.Text to "❌ API Key không hợp lệ"
        show alert message: "Vui lòng cài đặt API Key trong Settings"
      end if
    else
      do
        # Build request body
        set RequestBody to create empty dictionary

        set ContentsArray to create empty list
        set ContentObj to create empty dictionary

        set PartsArray to create empty list
        set PartObj to create empty dictionary
        call dictionary.SetPair key: "text" value: message
        set PartsArray to append item: PartObj to list: PartsArray

        call dictionary.SetPair key: "parts" value: PartsArray
        set ContentsArray to append item: ContentObj to list: ContentsArray

        call dictionary.SetPair key: "contents" value: ContentsArray

        # Build URL with API Key
        set URL to join strings:
          "https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
          global APIKey

        # Set headers
        call Web1.Set Header: "Content-Type" To: "application/json"

        # Send POST request
        call Web1.PostJson url: URL json: RequestBody
      end if
  end if
```

### 3.4 Web1.GotResponse Handler

```blocks
when Web1.GotResponse
  do
    if (status_code ≠ 200) then
      do
        show alert message: join strings: "Lỗi API: " status_code
        set StatusLabel.Text to "❌ Lỗi API"
        set SendButton.Enabled to true
      end if
    else
      do
        try to parse responseContent as JSON

        # Extract AI response
        set ResponseText to ""
        if (call dictionary.LookUp key: "candidates" in: [parse result]) then
          do
            set Candidates to call dictionary.LookUp key: "candidates" in: [parse result]
            if (length of Candidates > 0) then
              do
                set FirstCandidate to item 1 of Candidates
                if (call dictionary.LookUp key: "content" in: FirstCandidate) then
                  do
                    set ContentObj to call dictionary.LookUp key: "content" in: FirstCandidate
                    if (call dictionary.LookUp key: "parts" in: ContentObj) then
                      do
                        set Parts to call dictionary.LookUp key: "parts" in: ContentObj
                        if (length of Parts > 0) then
                          do
                            set FirstPart to item 1 of Parts
                            set ResponseText to call dictionary.LookUp key: "text" in: FirstPart
                          end if
                      end if
                  end if
              end if
          end if
        end if

        # Add AI response to chat
        if (ResponseText ≠ "") then
          do
            call AddMessageToChat userRole: "ai" message: ResponseText
            call UpdateChatListView
            set StatusLabel.Text to "✅ Sẵn sàng"
          end if
        else
          do
            show alert message: "Không nhận được phản hồi từ AI"
            set StatusLabel.Text to "❌ Lỗi phản hồi"
          end if

        set SendButton.Enabled to true
      end if
  end if
```

### 3.5 Procedure: UpdateChatListView

```blocks
to procedure UpdateChatListView
  do
    set FormattedMessages to create empty list

    for each item in global ChatMessages
      do
        set Role to call dictionary.LookUp key: "role" in: item
        set Content to call dictionary.LookUp key: "content" in: item

        if (Role = "user") then
          do
            set FormattedMessage to join strings:
              "👤 Bạn: "
              Content
          end if
        else
          do
            set FormattedMessage to join strings:
              "🤖 AI: "
              Content
          end if

        set FormattedMessages to append item: FormattedMessage to list: FormattedMessages
      end for

    set ChatListView.Elements to FormattedMessages

    # Scroll to bottom
    call ChatListView.ScrollBy dx: 0 dy: 999999
```

---

## PHẦN 4: LOGIC SETTINGS SCREEN

### 4.1 SettingsScreen - SaveButton.Click

```blocks
when SettingsBtn.Click (in ChatScreen)
  open another screen screenName: "SettingsScreen"

when SettingsScreen.Initialize
  do
    set APIKeyInput.Text to call TinyDB1.GetValue tag: "api_key" valueIfTagNotFound: ""

when SaveBtn.Click (in SettingsScreen)
  do
    if (APIKeyInput.Text = "") then
      show alert message: "Vui lòng nhập API Key"
    else
      do
        call TinyDB1.StoreValue tag: "api_key" valueToStore: APIKeyInput.Text
        set global APIKey to APIKeyInput.Text
        show alert message: "✅ API Key đã lưu thành công"
        close screen
      end if

when BackBtn.Click (in SettingsScreen)
  close screen
```

---

## PHẦN 5: LOGIC HISTORY SCREEN

### 5.1 HistoryScreen Blocks

```blocks
when HistoryBtn.Click (in ChatScreen)
  open another screen screenName: "HistoryScreen"

when HistoryScreen.Initialize
  do
    call LoadAllChatsFromStorage
    call UpdateHistoryListView

to procedure LoadAllChatsFromStorage
  do
    set global AllChats to call TinyDB1.GetValue tag: "all_chats" valueIfTagNotFound: []

to procedure UpdateHistoryListView
  do
    set HistoryListView.Elements to global AllChats

when LoadBtn.Click (in HistoryScreen)
  do
    if (HistoryListView.Selection = "") then
      show alert message: "Vui lòng chọn một cuộc chat"
    else
      do
        set SelectedChat to HistoryListView.Selection
        # Load chat details...
        close screen
      end if

when DeleteBtn.Click (in HistoryScreen)
  do
    if (HistoryListView.Selection = "") then
      show alert message: "Vui lòng chọn một cuộc chat"
    else
      do
        # Remove from AllChats
        # Update TinyDB
        # Refresh ListView
        show alert message: "✅ Đã xóa cuộc chat"
      end if

when BackBtn.Click (in HistoryScreen)
  close screen
```

### 5.2 Procedure: NewChatButton.Click

```blocks
when NewChatBtn.Click (in ChatScreen)
  do
    # Save current chat to AllChats
    set NewChatID to call GenerateRandomID
    set ChatData to create dictionary
    call dictionary.SetPair key: "id" value: NewChatID
    call dictionary.SetPair key: "messages" value: global ChatMessages
    call dictionary.SetPair key: "timestamp" value: [current timestamp]

    set global AllChats to append item: ChatData to list: global AllChats
    call TinyDB1.StoreValue tag: "all_chats" valueToStore: global AllChats

    # Clear current chat
    set global ChatMessages to []
    call UpdateChatListView
    set StatusLabel.Text to "✅ Bắt đầu cuộc chat mới"

to procedure GenerateRandomID
  report join strings: "chat_" call random integer from: 1 to: 999999
```

---

## PHẦN 6: CẤU TRÚC DỮ LIỆU GEMINI API

### Request Format:
```json
{
  "contents": [
    {
      "parts": [
        {
          "text": "Xin chào, bạn là ai?"
        }
      ]
    }
  ]
}
```

### Response Format:
```json
{
  "candidates": [
    {
      "content": {
        "parts": [
          {
            "text": "Xin chào! Tôi là AI Assistant được tạo bởi Google Gemini..."
          }
        ]
      }
    }
  ]
}
```

---

## PHẦN 7: GỢI Ý NÂNG CAO

### Thêm System Prompt:
```blocks
# Thay vì gửi chỉ user message, gửi cả system prompt:
"Bạn là trợ lý AI thân thiện. Trả lời bằng tiếng Việt. Câu hỏi: " + message
```

### Thêm Loading Animation:
```blocks
when isLoading = true
  set SendButton.Text to "⏳ Đang gửi..."
when isLoading = false
  set SendButton.Text to "Gửi"
```

### Thêm Error Handling:
```blocks
# Check network connection
# Check API response errors
# Show meaningful error messages
```

---

## PHẦN 8: TESTING CHECKLIST

- [ ] Nhập tin nhắn và kiểm tra phản hồi từ AI
- [ ] Kiểm tra nút "Gửi" vô hiệu hóa trong lúc chờ phản hồi
- [ ] Kiểm tra lịch sử chat được lưu và load
- [ ] Kiểm tra Settings lưu API Key đúng
- [ ] Kiểm tra Navigation giữa các screens
- [ ] Kiểm tra xử lý lỗi khi API Key không hợp lệ

---

**Bước tiếp theo**: Xem file `04_COMPLETE_EXAMPLE.md` để xem ví dụ code block hoàn chỉnh
