# COMPLETE BLOCKS REFERENCE - THAM KHẢO BLOCKS HOÀN CHỈNH

## PHẦN 1: GLOBAL VARIABLES

### Global Variables cần thiết:

```
Name: APIKey
Type: text
Initial value: ""
Purpose: Lưu API Key của Gemini

---

Name: ChatMessages
Type: list
Initial value: [] (empty list)
Purpose: Lưu danh sách tin nhắn hiện tại

---

Name: AllChats
Type: list
Initial value: []
Purpose: Lưu danh sách tất cả cuộc chat

---

Name: isLoading
Type: boolean
Initial value: false
Purpose: Kiểm tra xem có đang chờ phản hồi API

---

Name: CurrentChatID
Type: text
Initial value: ""
Purpose: ID của cuộc chat hiện tại

---

Name: SystemPrompt
Type: text
Initial value: "Bạn là một trợ lý AI thông minh, hữu ích. Trả lời bằng tiếng Việt."
Purpose: Hướng dẫn AI cách hành xử
```

---

## PHẦN 2: INTRO SCREEN BLOCKS

### IntroScreen.Initialize

```blocks
when IntroScreen.Initialize
  do
    set IntroScreen.Title to "AI Chat Bot"
    set IntroScreen.AlignHorizontal to: Center
```

### StartButton.Click

```blocks
when StartButton.Click
  do
    open another screen screenName: "ChatScreen"
```

---

## PHẦN 3: CHAT SCREEN BLOCKS (QUAN TRỌNG)

### 3.1 ChatScreen.Initialize

```blocks
when ChatScreen.Initialize
  do
    call LoadAPIKeyFromStorage
    call LoadCurrentChatMessages
    call RefreshChatDisplay
    set StatusLabel.Text to "✅ Sẵn sàng"
```

### 3.2 LoadAPIKeyFromStorage Procedure

```blocks
to procedure LoadAPIKeyFromStorage
  do
    set global APIKey to (call TinyDB1.GetValue tag: "api_key" valueIfTagNotFound: "")
    if (global APIKey = "") then
      do
        set StatusLabel.Text to "⚠️ Chưa cài API Key"
      end if
```

### 3.3 LoadCurrentChatMessages Procedure

```blocks
to procedure LoadCurrentChatMessages
  do
    set global ChatMessages to (call TinyDB1.GetValue
      tag: "current_messages"
      valueIfTagNotFound: [])
```

### 3.4 RefreshChatDisplay Procedure

```blocks
to procedure RefreshChatDisplay
  do
    set DisplayList to []

    for each ChatMessage in (global ChatMessages)
      do
        set Role to (call dictionary.LookUp key: "role" in: ChatMessage)
        set Content to (call dictionary.LookUp key: "content" in: ChatMessage)

        if (Role = "user") then
          do
            set DisplayText to (join strings: "👤 Bạn: " Content)
          end if
        else
          do
            set DisplayText to (join strings: "🤖 AI: " Content)
          end if

        set DisplayList to (call list.AppendItem list: DisplayList item: DisplayText)
      end for

    set ChatListView.Elements to DisplayList
```

### 3.5 SendButton.Click Handler (CORE)

```blocks
when SendButton.Click
  do
    set UserMessage to (MessageInput.Text)

    if (UserMessage = "") then
      do
        show alert message: "Vui lòng nhập tin nhắn"
      end if
    else
      do
        set MessageInput.Text to ""

        # Add user message to history
        call AddMessageToHistory role: "user" content: UserMessage
        call RefreshChatDisplay

        # Disable send button and show loading
        set SendButton.Enabled to false
        set StatusLabel.Text to "⏳ Đang chờ..."
        set global isLoading to true

        # Send to API
        call SendToGeminiAPI message: UserMessage
```

### 3.6 AddMessageToHistory Procedure

```blocks
to procedure AddMessageToHistory text role text content
  do
    set MessageObject to (call dictionary.Create
      key: "role" value: role
      key: "content" value: content
      key: "timestamp" value: (call clockObject.Now)
    )

    set global ChatMessages to (call list.AppendItem
      list: (global ChatMessages)
      item: MessageObject
    )

    call TinyDB1.StoreValue tag: "current_messages" valueToStore: (global ChatMessages)
```

### 3.7 SendToGeminiAPI Procedure (CRITICAL)

```blocks
to procedure SendToGeminiAPI text message
  do
    # Validate API Key
    if (global APIKey = "") then
      do
        show alert message: "❌ API Key không hợp lệ. Vào Settings để cài đặt."
        set SendButton.Enabled to true
        set global isLoading to false
      end if
    else
      do
        # Build API URL
        set ApiUrl to (join strings:
          "https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
          global APIKey
        )

        # Build request body
        set PartObject to (call dictionary.Create
          key: "text" value: message
        )

        set PartsArray to (call list.Create1D item: PartObject)

        set ContentObject to (call dictionary.Create
          key: "parts" value: PartsArray
        )

        set ContentsArray to (call list.Create1D item: ContentObject)

        set RequestBody to (call dictionary.Create
          key: "contents" value: ContentsArray
        )

        # Send POST request
        call Web1.PostJson url: ApiUrl json: RequestBody
```

### 3.8 Web1.GotResponse Handler (CRITICAL)

```blocks
when Web1.GotResponse response_code status_code response_type response_content
  do
    set global isLoading to false
    set SendButton.Enabled to true

    if (status_code ≠ 200) then
      do
        show alert message: (join strings: "❌ Lỗi API: " status_code)
        set StatusLabel.Text to "❌ Lỗi"
      end if
    else
      do
        # Parse JSON response
        set ParsedResponse to (call YailList.ParseJson text: response_content)

        # Extract text from candidates
        set Candidates to (call dictionary.LookUp key: "candidates" in: ParsedResponse)

        if (call list.Length list: Candidates) > 0 then
          do
            set FirstCandidate to (call list.Select list: Candidates index: 1)
            set ContentObject to (call dictionary.LookUp key: "content" in: FirstCandidate)
            set Parts to (call dictionary.LookUp key: "parts" in: ContentObject)

            if (call list.Length list: Parts) > 0 then
              do
                set FirstPart to (call list.Select list: Parts index: 1)
                set AIResponse to (call dictionary.LookUp key: "text" in: FirstPart)

                # Add AI response to history
                call AddMessageToHistory role: "ai" content: AIResponse
                call RefreshChatDisplay

                set StatusLabel.Text to "✅ Sẵn sàng"
              end if
            else
              do
                show alert message: "❌ Không nhận được phản hồi từ AI"
                set StatusLabel.Text to "❌ Lỗi"
              end if
          end if
        else
          do
            show alert message: "❌ Không có dữ liệu từ API"
            set StatusLabel.Text to "❌ Lỗi"
          end if
```

### 3.9 HistoryBtn.Click

```blocks
when HistoryBtn.Click
  do
    open another screen screenName: "HistoryScreen"
```

### 3.10 SettingsBtn.Click

```blocks
when SettingsBtn.Click
  do
    open another screen screenName: "SettingsScreen"
```

### 3.11 NewChatBtn.Click

```blocks
when NewChatBtn.Click
  do
    # Save current chat to all chats
    set AllChats to (call TinyDB1.GetValue tag: "all_chats" valueIfTagNotFound: [])

    set ChatSnapshot to (call dictionary.Create
      key: "messages" value: global ChatMessages
      key: "timestamp" value: (call clockObject.Now)
      key: "id" value: (call text.Join text: "chat_" number: (random 1 to: 999999))
    )

    set AllChats to (call list.AppendItem list: AllChats item: ChatSnapshot)
    call TinyDB1.StoreValue tag: "all_chats" valueToStore: AllChats

    # Reset current chat
    set global ChatMessages to []
    call TinyDB1.StoreValue tag: "current_messages" valueToStore: []

    call RefreshChatDisplay
    set StatusLabel.Text to "✅ Bắt đầu cuộc chat mới"
```

---

## PHẦN 4: HISTORY SCREEN BLOCKS

### HistoryScreen.Initialize

```blocks
when HistoryScreen.Initialize
  do
    call LoadAllChatsFromStorage
    call RefreshHistoryDisplay
```

### LoadAllChatsFromStorage Procedure

```blocks
to procedure LoadAllChatsFromStorage
  do
    set global AllChats to (call TinyDB1.GetValue
      tag: "all_chats"
      valueIfTagNotFound: [])
```

### RefreshHistoryDisplay Procedure

```blocks
to procedure RefreshHistoryDisplay
  do
    set HistoryDisplayList to []

    for each Chat in (global AllChats)
      do
        set ChatID to (call dictionary.LookUp key: "id" in: Chat)
        set Timestamp to (call dictionary.LookUp key: "timestamp" in: Chat)
        set DisplayItem to (join strings: ChatID " - " Timestamp)

        set HistoryDisplayList to (call list.AppendItem
          list: HistoryDisplayList
          item: DisplayItem
        )
      end for

    set HistoryListView.Elements to HistoryDisplayList
```

### LoadBtn.Click

```blocks
when LoadBtn.Click
  do
    set SelectedIndex to (HistoryListView.Selection)

    if (SelectedIndex = 0) then
      do
        show alert message: "Vui lòng chọn một cuộc chat"
      end if
    else
      do
        set SelectedChat to (call list.Select list: (global AllChats) index: SelectedIndex)
        set global ChatMessages to (call dictionary.LookUp key: "messages" in: SelectedChat)

        call TinyDB1.StoreValue tag: "current_messages" valueToStore: (global ChatMessages)

        close screen
```

### DeleteBtn.Click

```blocks
when DeleteBtn.Click
  do
    set SelectedIndex to (HistoryListView.Selection)

    if (SelectedIndex = 0) then
      do
        show alert message: "Vui lòng chọn một cuộc chat"
      end if
    else
      do
        set global AllChats to (call list.RemoveItemRange
          list: (global AllChats)
          start: SelectedIndex
          end: SelectedIndex
        )

        call TinyDB1.StoreValue tag: "all_chats" valueToStore: (global AllChats)
        call RefreshHistoryDisplay

        show alert message: "✅ Đã xóa cuộc chat"
```

### BackBtn.Click

```blocks
when HistoryScreen.BackPressed
  do
    close screen
```

---

## PHẦN 5: SETTINGS SCREEN BLOCKS

### SettingsScreen.Initialize

```blocks
when SettingsScreen.Initialize
  do
    set APIKeyInput.Text to (call TinyDB1.GetValue
      tag: "api_key"
      valueIfTagNotFound: "")
```

### SaveBtn.Click

```blocks
when SaveBtn.Click
  do
    set InputKey to (APIKeyInput.Text)

    if (InputKey = "") then
      do
        show alert message: "Vui lòng nhập API Key"
      end if
    else
      do
        call TinyDB1.StoreValue tag: "api_key" valueToStore: InputKey
        set global APIKey to InputKey

        show alert message: "✅ API Key đã lưu thành công"
        close screen
```

### BackBtn.Click

```blocks
when SettingsScreen.BackPressed
  do
    close screen
```

---

## PHẦN 6: HELPER PROCEDURES

### Procedure: CreateDictionary (Tạo dictionary dễ hơn)

```blocks
to procedure CreateDictionary key1 text value1 key2 text value2 ...
  report (call dictionary.Create
    key: key1 value: value1
    key: key2 value: value2
  )
```

### Procedure: CreateList (Tạo list từ items)

```blocks
to procedure CreateList item1 item2 item3
  report (call list.Create1D
    item: item1
    item: item2
    item: item3
  )
```

### Procedure: LogMessage (Giúp debug)

```blocks
to procedure LogMessage text message
  do
    set StatusLabel.Text to message
```

---

## PHẦN 7: ERROR HANDLING EXAMPLES

### Handle Network Error

```blocks
when Web1.GotError response_code message
  do
    show alert message: (join strings: "❌ Lỗi mạng: " message)
    set SendButton.Enabled to true
    set global isLoading to false
```

### Validate API Key Format

```blocks
to procedure IsValidAPIKey text key
  report (call text.Length text: key) > 30
```

### Check Internet Connection

```blocks
to procedure HasInternetConnection
  report (call call.ActivityStarter getIntent)
```

---

## PHẦN 8: ADVANCED FEATURES

### Add Message Counter

```blocks
to procedure GetMessageCount
  report (call list.Length list: (global ChatMessages))
```

### Export Chat as Text

```blocks
to procedure ExportChatAsText
  do
    set ExportText to ""
    for each Message in (global ChatMessages)
      do
        set Role to (call dictionary.LookUp key: "role" in: Message)
        set Content to (call dictionary.LookUp key: "content" in: Message)
        set ExportText to (join strings: ExportText Role ": " Content "\n")
      end for
    report ExportText
```

### Clear Chat History

```blocks
when ClearHistoryBtn.Click
  do
    set global ChatMessages to []
    call TinyDB1.StoreValue tag: "current_messages" valueToStore: []
    call RefreshChatDisplay
    show alert message: "✅ Đã xóa lịch sử chat"
```

---

## PHẦN 9: DEBUGGING BLOCKS

### Log All Variables

```blocks
when DebugBtn.Click
  do
    show alert message: (join strings:
      "APIKey: " global APIKey "\n"
      "ChatMessages count: " (call list.Length list: (global ChatMessages)) "\n"
      "isLoading: " global isLoading
    )
```

### Test API Connection

```blocks
when TestAPIBtn.Click
  do
    call SendToGeminiAPI message: "Xin chào"
```

---

**Gợi ý:** Copy-paste code từ file này vào MIT App Inventor. Nếu cảm thấy khó hiểu, hãy xem file `03_GEMINI_API_LOGIC.md` để giải thích chi tiết.
