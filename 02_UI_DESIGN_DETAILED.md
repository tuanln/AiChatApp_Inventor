# HƯỚNG DẪN CHI TIẾT THIẾT KẾ GIAO DIỆN (UI DESIGN)

## PHẦN 1: SCREEN1 - INTRO SCREEN (Màn hình giới thiệu)

### 1.1 Cấu trúc Components

```
Screen1 (IntroScreen)
└── VerticalArrangement (Main) [Width: Fill Parent, Height: Fill Parent]
    ├── Label (TitleLabel) [Text: "AI Chat Bot"]
    ├── HorizontalScrollArrangement (ImageCarousel) [Width: Fill Parent, Height: 300]
    │   ├── Image1 [Giới thiệu tính năng 1]
    │   ├── Image2 [Giới thiệu tính năng 2]
    │   └── Image3 [Giới thiệu tính năng 3]
    ├── Label (DescriptionLabel) [Text: "Mô tả ứng dụng"]
    └── Button (StartButton) [Text: "Bắt đầu"]
```

### 1.2 Cấu hình chi tiết từng Component

#### TitleLabel
```
Text: "AI Chat Bot - Powered by Gemini"
FontSize: 24
TextColor: #0066CC (xanh đậm)
FontBold: true
Alignment: Center
Margin: 20px top
```

#### ImageCarousel (HorizontalScrollArrangement)
```
Width: Fill Parent
Height: 300 pixels
BackgroundColor: #F0F0F0
Padding: 10px
```

#### Image1, Image2, Image3
```
Width: 280 pixels
Height: 250 pixels
ScaleTo: Fill XY (hoặc Center Image)
Margin: 5px
Source: [ảnh của bạn hoặc placeholder]
```

#### DescriptionLabel
```
Text: "Một AI chatbot thông minh, có thể trả lời các câu hỏi của bạn"
FontSize: 14
TextColor: #666666
Alignment: Center
Width: Fill Parent
Margin: 20px
```

#### StartButton
```
Text: "Bắt đầu"
BackgroundColor: #0066CC (xanh)
TextColor: #FFFFFF (trắng)
FontSize: 16
FontBold: true
Width: 200 pixels
Height: 50 pixels
Shape: Rounded (radius: 10)
Margin: 20px
```

### 1.3 Blocks Logic cho Screen1

```blocks
when StartButton.Click
    open another screen screenName: "ChatScreen"
```

---

## PHẦN 2: SCREEN2 - CHAT SCREEN (Màn hình chat chính)

### 2.1 Cấu trúc Components

```
Screen2 (ChatScreen)
└── VerticalArrangement (MainContainer) [Fill Parent]
    ├── HorizontalArrangement (HeaderBar)
    │   ├── Label (TitleLabel) [Text: "Chat với AI"]
    │   └── Label (StatusLabel) [Hiển thị trạng thái]
    ├── ListView (ChatListView) [Hiển thị chat history]
    ├── HorizontalArrangement (InputContainer)
    │   ├── TextBox (MessageInput) [Nhập tin nhắn]
    │   └── Button (SendButton) [Gửi]
    └── HorizontalArrangement (BottomNavigation)
        ├── Button (HistoryBtn) [Lịch sử]
        ├── Button (NewChatBtn) [Chat mới]
        └── Button (SettingsBtn) [Cài đặt]
```

### 2.2 Cấu hình chi tiết

#### HeaderBar
```
Width: Fill Parent
Height: 50 pixels
BackgroundColor: #0066CC
Padding: 10px
```

#### TitleLabel
```
Text: "Chat với AI"
FontSize: 18
TextColor: #FFFFFF
FontBold: true
Width: 200 pixels
```

#### StatusLabel
```
Text: "Sẵn sàng"
FontSize: 12
TextColor: #FFFF99
TextAlignment: Right
Width: Fill Parent
```

#### ChatListView
```
Width: Fill Parent
Height: 400 pixels (hoặc Fill Parent minus input area)
BackgroundColor: #FFFFFF
Striped: false
Elements: (rỗng - fill bằng code)
```

#### MessageInput (TextBox)
```
Hint: "Nhập tin nhắn của bạn..."
MultiLine: true
Width: Fill Parent - 50px
Height: 80 pixels
BackgroundColor: #F5F5F5
BorderColor: #CCCCCC
BorderWidth: 1
```

#### SendButton
```
Text: "Gửi"
BackgroundColor: #0066CC
TextColor: #FFFFFF
Width: 50 pixels
Height: 80 pixels
FontSize: 12
Image: [Optional icon]
```

#### BottomNavigation Buttons
```
HistoryBtn: Text: "📋 Lịch sử", Width: Fill Parent
NewChatBtn: Text: "➕ Mới", Width: Fill Parent
SettingsBtn: Text: "⚙️ Cài đặt", Width: Fill Parent

BackgroundColor: #F5F5F5
TextColor: #0066CC
Height: 40 pixels
```

### 2.3 Dữ liệu ChatListView Format

Mỗi item trong ChatListView sẽ là một string theo format:
```
[USER]: Xin chào, bạn là ai?
[AI]: Tôi là một AI chatbot được tạo bởi Google Gemini...
[USER]: Bạn có thể làm gì?
[AI]: Tôi có thể...
```

**Hoặc với format tốt hơn (HTML-like):**
```
User: Xin chào
ai_response: Xin chào, tôi là AI chatbot. Có gì tôi giúp bạn?
```

---

## PHẦN 3: SCREEN3 - HISTORY SCREEN (Lịch sử chat)

### 3.1 Cấu trúc Components

```
Screen3 (HistoryScreen)
└── VerticalArrangement (MainContainer)
    ├── Label (TitleLabel) [Text: "Lịch sử Chat"]
    ├── ListView (HistoryListView) [Danh sách các cuộc chat]
    └── HorizontalArrangement (ButtonBar)
        ├── Button (LoadBtn) [Load cuộc chat]
        ├── Button (DeleteBtn) [Xóa]
        └── Button (BackBtn) [Quay lại]
```

### 3.2 Cấu hình chi tiết

#### HistoryListView
```
Width: Fill Parent
Height: Fill Parent - 60px
BackgroundColor: #FFFFFF
Elements: [
  "Chat 1 - 30/11/2025 10:30",
  "Chat 2 - 30/11/2025 14:45",
  "Chat 3 - 29/11/2025 09:15"
]
```

#### Buttons
```
LoadBtn: Text: "📂 Load", Width: Fill Parent, Height: 50px
DeleteBtn: Text: "🗑️ Xóa", Width: Fill Parent, Height: 50px
BackBtn: Text: "⬅️ Quay lại", Width: Fill Parent, Height: 50px

BackgroundColor: #0066CC
TextColor: #FFFFFF
```

---

## PHẦN 4: SCREEN4 - SETTINGS SCREEN (Cài đặt)

### 4.1 Cấu trúc Components

```
Screen4 (SettingsScreen)
└── VerticalArrangement (MainContainer)
    ├── Label (TitleLabel) [Text: "Cài đặt"]
    ├── VerticalArrangement (SettingsContainer)
    │   ├── Label (APIKeyLabel) [Text: "API Key Gemini:"]
    │   ├── TextBox (APIKeyInput) [Nhập API Key]
    │   ├── Label (InfoLabel) [Thông tin tác giả]
    │   └── Label (VersionLabel) [Phiên bản]
    └── HorizontalArrangement (ButtonBar)
        ├── Button (SaveBtn) [Lưu]
        └── Button (BackBtn) [Quay lại]
```

### 4.2 Cấu hình chi tiết

#### APIKeyLabel
```
Text: "Nhập API Key Gemini:"
FontSize: 14
FontBold: true
TextColor: #0066CC
```

#### APIKeyInput
```
Hint: "Dán API Key của bạn tại đây..."
MultiLine: true
Width: Fill Parent
Height: 100 pixels
BackgroundColor: #F5F5F5
BorderColor: #CCCCCC
```

#### InfoLabel
```
Text: """
Về ứng dụng này:
- Ứng dụng AI Chat Bot được phát triển cho học sinh
- Kết nối với Gemini API của Google
- Giúp học sinh tương tác với AI
"""
FontSize: 12
TextColor: #666666
```

#### VersionLabel
```
Text: "Phiên bản: 1.0 | Tác giả: [Tên bạn]"
FontSize: 10
TextColor: #999999
```

#### SaveBtn
```
Text: "💾 Lưu"
BackgroundColor: #00CC00 (xanh lá)
TextColor: #FFFFFF
Width: Fill Parent
Height: 50px
```

#### BackBtn
```
Text: "⬅️ Quay lại"
BackgroundColor: #0066CC
TextColor: #FFFFFF
Width: Fill Parent
Height: 50px
```

---

## PHẦN 5: CÔNG THỨC MÀU SẮC KHUYÊN DÙNG

```
Primary Color (Xanh chính): #0066CC
Success Color (Xanh lá): #00CC00
Warning Color (Vàng): #FFAA00
Error Color (Đỏ): #CC0000
Light Gray (Xám nhạt): #F5F5F5
Dark Gray (Xám đậm): #333333
Text Color: #000000
Light Text: #666666
```

---

## PHẦN 6: GỢI Ý THIẾT KẾ TỐT HƠNP

### Kiểu tin nhắn User vs AI (với màu khác nhau):
- **User message**: Nền xanh (#DCE5FF), text trắng, align phải
- **AI message**: Nền xám (#E8E8E8), text đen, align trái

### Example:
```
┌──────────────────────────────────────┐
│                                      │
│  ┌─────────────────────┐             │
│  │ Xin chào AI?        │ (User)      │
│  │ (Xanh, align phải)  │             │
│  └─────────────────────┘             │
│                                      │
│  ┌─────────────────────┐             │
│  │ Xin chào! Tôi là AI│ (AI)        │
│  │ (Xám, align trái)   │             │
│  └─────────────────────┘             │
│                                      │
└──────────────────────────────────────┘
```

---

## PHẦN 7: BƯỚC TIẾP THEO

**Sau khi hoàn thành UI Design:**
1. Check lại tất cả Screens
2. Test các buttons điều hướng
3. Xem file `03_GEMINI_API_LOGIC.md` để coding logic kết nối API
