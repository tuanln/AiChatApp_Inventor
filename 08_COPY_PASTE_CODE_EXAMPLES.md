# COPY-PASTE CODE EXAMPLES - CÁC ĐOẠN CODE SẴN SÀN

Các đoạn code này bạn có thể copy trực tiếp vào MIT App Inventor Blocks.

---

## HƯỚNG DẪN COPY-PASTE

1. **Mở MIT App Inventor**
2. **Switch sang Blocks Tab**
3. **Từng phần một, copy-paste các block từ file này**
4. **Test sau mỗi phần để đảm bảo hoạt động**

---

## BLOCK 1: GLOBAL VARIABLES

**Location**: Blocks Tab > Variables

**Cách thêm:**
1. Click "Variables" > "Initialize global variable"
2. Lặp lại cho tất cả 6 biến

```
Variable 1:
Name: APIKey
Type: text
Initial value: (empty string)

---

Variable 2:
Name: ChatMessages
Type: list
Initial value: [] (empty list)

---

Variable 3:
Name: AllChats
Type: list
Initial value: []

---

Variable 4:
Name: isLoading
Type: boolean
Initial value: false

---

Variable 5:
Name: CurrentChatID
Type: text
Initial value: ""

---

Variable 6:
Name: SystemPrompt
Type: text
Initial value: "Bạn là một trợ lý AI thông minh, hữu ích và thân thiện. Trả lời bằng tiếng Việt."
```

---

## BLOCK 2: INTRO SCREEN - START BUTTON

**Location**: Blocks Tab > IntroScreen > StartButton.Click

```blocks
when StartButton.Click
  do open another screen screenName: "ChatScreen"
```

**Test**: Click nút "Bắt đầu" → Chuyển sang ChatScreen

---

## BLOCK 3: CHAT SCREEN - INITIALIZE

**Location**: Blocks Tab > ChatScreen > ChatScreen.Initialize

```blocks
when ChatScreen.Initialize
  do call LoadAPIKeyFromStorage
  do call LoadCurrentChatMessages
  do call UpdateChatListView
  do set StatusLabel.Text to "✅ Sẵn sàng"
```

**Test**: Mở ChatScreen, kiểm tra Status label

---

## BLOCK 4: PROCEDURE - LOAD API KEY

**Location**: Blocks Tab > My Blocks > My Definitions

**Cách tạo:**
1. Click "My Blocks" > "My Definitions"
2. Click "Create" > "Define procedure" > "LoadAPIKeyFromStorage"

```blocks
to procedure LoadAPIKeyFromStorage
  do set global APIKey to (call TinyDB1.GetValue
    tag: "api_key"
    valueIfTagNotFound: "")

  if (global APIKey = "") then
    do set StatusLabel.Text to "⚠️ Chưa cài API Key"
  else
    do set StatusLabel.Text to "✅ API Key đã được cài"
```

**Test**: Kiểm tra status label

---

## BLOCK 5: PROCEDURE - LOAD CHAT MESSAGES

```blocks
to procedure LoadCurrentChatMessages
  do set global ChatMessages to (call TinyDB1.GetValue
    tag: "current_messages"
    valueIfTagNotFound: [])
```

**Test**: Messages load từ TinyDB

---

## BLOCK 6: PROCEDURE - UPDATE CHAT LIST VIEW

**This is important! Copy carefully!**

```blocks
to procedure UpdateChatListView
  do
    set DisplayList to []

    for each Message in (global ChatMessages)
      do
        set Role to (call dictionary.LookUp
          key: "role"
          in: Message)

        set Content to (call dictionary.LookUp
          key: "content"
          in: Message)

        if (Role = "user") then
          do set DisplayText to (join strings: "👤 Bạn: " Content)
        else
          do set DisplayText to (join strings: "🤖 AI: " Content)

        set DisplayList to (call list.AppendItem
          list: DisplayList
          item: DisplayText)

    set ChatListView.Elements to DisplayList
```

**Test**: Send message, verify display

---

## BLOCK 7: SEND BUTTON - CLICK EVENT

**Location**: Blocks Tab > ChatScreen > SendButton.Click

```blocks
when SendButton.Click
  do
    set UserMessage to (MessageInput.Text)

    if (UserMessage = "") then
      do show alert message: "Vui lòng nhập tin nhắn"
    else
      do
        set MessageInput.Text to ""

        # Add user message to chat
        call AddMessageToChat
          role: "user"
          content: UserMessage

        call UpdateChatListView

        # Disable button and show loading
        set SendButton.Enabled to false
        set StatusLabel.Text to "⏳ Đang chờ..."

        # Send to API
        call SendToGeminiAPI message: UserMessage
```

**Test**: Gửi tin nhắn

---

## BLOCK 8: PROCEDURE - ADD MESSAGE TO CHAT

```blocks
to procedure AddMessageToChat text role text content
  do
    set MessageObject to (call dictionary.Create
      key: "role" value: role
      key: "content" value: content
      key: "timestamp" value: (call clockObject.Now))

    set global ChatMessages to (call list.AppendItem
      list: (global ChatMessages)
      item: MessageObject)

    call TinyDB1.StoreValue
      tag: "current_messages"
      valueToStore: (global ChatMessages)
```

**Test**: Message saved to TinyDB

---

## BLOCK 9: PROCEDURE - SEND TO GEMINI API

**This is the CORE block! Copy carefully!**

```blocks
to procedure SendToGeminiAPI text message
  do
    if (global APIKey = "") then
      do
        show alert message: "❌ API Key không hợp lệ. Vào Settings để cài."
        set SendButton.Enabled to true
    else
      do
        # Build API URL
        set ApiUrl to (join strings:
          "https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key="
          global APIKey)

        # Build request body - IMPORTANT!
        set PartObject to (call dictionary.Create
          key: "text" value: message)

        set PartsArray to (call list.Create1D item: PartObject)

        set ContentObject to (call dictionary.Create
          key: "parts" value: PartsArray)

        set ContentsArray to (call list.Create1D item: ContentObject)

        set RequestBody to (call dictionary.Create
          key: "contents" value: ContentsArray)

        # Send POST request
        call Web1.PostJson
          url: ApiUrl
          json: RequestBody
```

**Test**: Check Gemini API receives request

---

## BLOCK 10: WEB1 - GOT RESPONSE

**Location**: Blocks Tab > Web1 > Web1.GotResponse**

**This is critical! Pay attention!**

```blocks
when Web1.GotResponse
  response_code status_code response_type response_content
  do
    set SendButton.Enabled to true

    if (status_code ≠ 200) then
      do
        show alert message: (join strings: "❌ Lỗi: " status_code)
        set StatusLabel.Text to "❌ Lỗi"
    else
      do
        # Parse JSON response
        set ParsedResponse to (call YailList.ParseJson
          text: response_content)

        # Get candidates array
        set Candidates to (call dictionary.LookUp
          key: "candidates"
          in: ParsedResponse)

        # Check if we have response
        if (call list.Length list: Candidates) > 0 then
          do
            set FirstCandidate to (call list.Select
              list: Candidates
              index: 1)

            set ContentObject to (call dictionary.LookUp
              key: "content"
              in: FirstCandidate)

            set Parts to (call dictionary.LookUp
              key: "parts"
              in: ContentObject)

            if (call list.Length list: Parts) > 0 then
              do
                set FirstPart to (call list.Select
                  list: Parts
                  index: 1)

                set AIResponse to (call dictionary.LookUp
                  key: "text"
                  in: FirstPart)

                # Add AI response to chat
                call AddMessageToChat
                  role: "ai"
                  content: AIResponse

                call UpdateChatListView

                set StatusLabel.Text to "✅ Sẵn sàng"
            else
              do show alert message: "❌ Không có phản hồi"
        else
          do show alert message: "❌ Không có dữ liệu"
```

**Test**: Send message, receive response from AI

---

## BLOCK 11: HISTORY BUTTON

**Location**: Blocks Tab > ChatScreen > HistoryBtn.Click**

```blocks
when HistoryBtn.Click
  do open another screen screenName: "HistoryScreen"
```

**Test**: Navigate to HistoryScreen

---

## BLOCK 12: SETTINGS BUTTON

**Location**: Blocks Tab > ChatScreen > SettingsBtn.Click**

```blocks
when SettingsBtn.Click
  do open another screen screenName: "SettingsScreen"
```

**Test**: Navigate to SettingsScreen

---

## BLOCK 13: NEW CHAT BUTTON

**Location**: Blocks Tab > ChatScreen > NewChatBtn.Click**

```blocks
when NewChatBtn.Click
  do
    # Get all chats
    set AllChats to (call TinyDB1.GetValue
      tag: "all_chats"
      valueIfTagNotFound: [])

    # Create snapshot of current chat
    set ChatSnapshot to (call dictionary.Create
      key: "messages" value: global ChatMessages
      key: "timestamp" value: (call clockObject.Now))

    # Add to all chats
    set AllChats to (call list.AppendItem
      list: AllChats
      item: ChatSnapshot)

    # Save all chats
    call TinyDB1.StoreValue
      tag: "all_chats"
      valueToStore: AllChats

    # Clear current chat
    set global ChatMessages to []
    call TinyDB1.StoreValue
      tag: "current_messages"
      valueToStore: []

    # Update display
    call UpdateChatListView
    set StatusLabel.Text to "✅ Bắt đầu chat mới"
```

**Test**: Start new chat, old chat saved

---

## BLOCK 14: SETTINGS SCREEN - INITIALIZE

**Location**: Blocks Tab > SettingsScreen > SettingsScreen.Initialize**

```blocks
when SettingsScreen.Initialize
  do
    set APIKeyInput.Text to (call TinyDB1.GetValue
      tag: "api_key"
      valueIfTagNotFound: "")
```

**Test**: APIKey loads in settings

---

## BLOCK 15: SETTINGS SCREEN - SAVE BUTTON

**Location**: Blocks Tab > SettingsScreen > SaveBtn.Click**

```blocks
when SaveBtn.Click
  do
    set InputKey to (APIKeyInput.Text)

    if (InputKey = "") then
      do show alert message: "Vui lòng nhập API Key"
    else
      do
        # Save to TinyDB
        call TinyDB1.StoreValue
          tag: "api_key"
          valueToStore: InputKey

        # Update global variable
        set global APIKey to InputKey

        show alert message: "✅ API Key đã lưu"
        close screen
```

**Test**: Save API Key, verify in ChatScreen

---

## BLOCK 16: SETTINGS SCREEN - BACK BUTTON

**Location**: Blocks Tab > SettingsScreen > SettingsScreen.BackPressed**

```blocks
when SettingsScreen.BackPressed
  do close screen
```

**Test**: Back button closes settings

---

## BLOCK 17: HISTORY SCREEN - INITIALIZE

**Location**: Blocks Tab > HistoryScreen > HistoryScreen.Initialize**

```blocks
when HistoryScreen.Initialize
  do
    call LoadAllChatsFromStorage
    call RefreshHistoryDisplay
```

**Test**: History screen loads

---

## BLOCK 18: PROCEDURE - LOAD ALL CHATS

```blocks
to procedure LoadAllChatsFromStorage
  do
    set global AllChats to (call TinyDB1.GetValue
      tag: "all_chats"
      valueIfTagNotFound: [])
```

**Test**: All chats loaded

---

## BLOCK 19: PROCEDURE - REFRESH HISTORY DISPLAY

```blocks
to procedure RefreshHistoryDisplay
  do
    set HistoryDisplayList to []

    for each Chat in (global AllChats)
      do
        set ChatID to (call dictionary.LookUp
          key: "id"
          in: Chat)

        set Timestamp to (call dictionary.LookUp
          key: "timestamp"
          in: Chat)

        set DisplayItem to (join strings:
          "Chat - " Timestamp)

        set HistoryDisplayList to (call list.AppendItem
          list: HistoryDisplayList
          item: DisplayItem)

    set HistoryListView.Elements to HistoryDisplayList
```

**Test**: History list displays

---

## BLOCK 20: HISTORY SCREEN - LOAD BUTTON

**Location**: Blocks Tab > HistoryScreen > LoadBtn.Click**

```blocks
when LoadBtn.Click
  do
    set SelectedIndex to (HistoryListView.Selection)

    if (SelectedIndex ≤ 0) then
      do show alert message: "Vui lòng chọn một chat"
    else
      do
        set SelectedChat to (call list.Select
          list: (global AllChats)
          index: SelectedIndex)

        set global ChatMessages to (call dictionary.LookUp
          key: "messages"
          in: SelectedChat)

        call TinyDB1.StoreValue
          tag: "current_messages"
          valueToStore: (global ChatMessages)

        close screen
```

**Test**: Load old chat

---

## BLOCK 21: HISTORY SCREEN - DELETE BUTTON

**Location**: Blocks Tab > HistoryScreen > DeleteBtn.Click**

```blocks
when DeleteBtn.Click
  do
    set SelectedIndex to (HistoryListView.Selection)

    if (SelectedIndex ≤ 0) then
      do show alert message: "Vui lòng chọn một chat"
    else
      do
        set global AllChats to (call list.RemoveItemRange
          list: (global AllChats)
          start: SelectedIndex
          end: SelectedIndex)

        call TinyDB1.StoreValue
          tag: "all_chats"
          valueToStore: (global AllChats)

        call RefreshHistoryDisplay

        show alert message: "✅ Đã xóa chat"
```

**Test**: Delete chat from history

---

## BLOCK 22: HISTORY SCREEN - BACK BUTTON

**Location**: Blocks Tab > HistoryScreen > HistoryScreen.BackPressed**

```blocks
when HistoryScreen.BackPressed
  do close screen
```

**Test**: Back button closes history

---

## TESTING GUIDE

### Test 1: Basic Flow
1. [ ] Open app → IntroScreen appears
2. [ ] Click "Bắt đầu" → ChatScreen appears
3. [ ] Status shows "✅ Sẵn sàng" → API Key loaded
4. [ ] Type "Xin chào" → Send
5. [ ] Wait for response → AI replies
6. [ ] Message appears in chat list

### Test 2: Settings Flow
1. [ ] Click "Settings" → SettingsScreen
2. [ ] Input your Gemini API Key
3. [ ] Click "Save" → Alert shows
4. [ ] Back to ChatScreen
5. [ ] Status shows "✅ API Key đã được cài"
6. [ ] Try sending message → Should work

### Test 3: History Flow
1. [ ] Send several messages
2. [ ] Click "New Chat" → Chat resets
3. [ ] Click "History" → HistoryScreen
4. [ ] See old chat listed
5. [ ] Click "Load" → Chat loaded
6. [ ] Back to ChatScreen → Old messages appear

### Test 4: Error Handling
1. [ ] Remove API Key from Settings
2. [ ] Try to send message
3. [ ] Should show error: "❌ API Key không hợp lệ"
4. [ ] Add API Key back
5. [ ] Should work again

---

## DEBUGGING TIPS

### If blocks not working:
1. Check spelling of variable names
2. Check component names match (ChatListView, MessageInput, etc.)
3. Check JSON structure is correct
4. Use StatusLabel to display debug info

### If API not responding:
1. Verify API Key is correct
2. Check URL is exact: https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=YOUR_KEY
3. Check JSON request format
4. Test API directly: https://aistudio.google.com/

### If data not saving:
1. Verify TinyDB1 component added
2. Check tag names are consistent
3. Verify data type (text vs list)
4. Check TinyDB has storage permission

---

## QUICK REFERENCE

**Component Names to use:**
```
ChatListView - ListView in ChatScreen
MessageInput - TextBox in ChatScreen
SendButton - Button to send message
HistoryListView - ListView in HistoryScreen
APIKeyInput - TextBox in SettingsScreen
StatusLabel - Label showing status
```

**TinyDB Tags to use:**
```
"api_key" - Store API Key
"current_messages" - Store current chat messages
"all_chats" - Store all chats history
```

**Global Variables:**
```
APIKey - API Key string
ChatMessages - List of messages
AllChats - List of all chats
isLoading - Boolean loading state
```

---

**Happy Coding! Good luck with your project! 🚀**
