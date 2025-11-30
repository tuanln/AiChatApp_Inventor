# TEST PLAN - KỀ HOẠCH KIỂM TRA VÀ TEST ỨNG DỤNG

## PHẦN 1: TEST ENVIRONMENT SETUP

### Chuẩn bị Test:
```
1. Điện thoại Android (hoặc emulator)
2. MIT App Inventor Companion App (cài từ Google Play)
3. API Key Gemini (đã chuẩn bị)
4. Kết nối internet ổn định
```

### Cách test trên điện thoại:
```
Step 1: Mở MIT App Inventor trên máy tính
Step 2: Click "Connect" > "Connect with Companion"
Step 3: Mở MIT App Inventor Companion trên điện thoại
Step 4: Scan QR code từ máy tính
Step 5: App của bạn sẽ load trên điện thoại (live testing)
```

---

## PHẦN 2: TEST CASES

### TEST CATEGORY 1: INTRO SCREEN

#### Test 1.1: Intro Screen Loads Correctly
```
Test Case ID: TC_1.1
Objective: Kiểm tra màn hình intro hiển thị đúng
Steps:
  1. Mở app
  2. Xem màn hình intro
Expected Result:
  - Tiêu đề "AI Chat Bot" hiển thị
  - Có carousel ảnh giới thiệu
  - Nút "Bắt đầu" hiển thị rõ
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 1.2: Start Button Navigation
```
Test Case ID: TC_1.2
Objective: Kiểm tra nút "Bắt đầu" chuyển màn hình đúng
Steps:
  1. Ở màn hình intro
  2. Click nút "Bắt đầu"
Expected Result:
  - Chuyển sang màn hình Chat
  - Màn hình Chat load đầy đủ
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 1.3: Image Carousel Works
```
Test Case ID: TC_1.3
Objective: Kiểm tra carousel ảnh có thể lướt
Steps:
  1. Ở màn hình intro
  2. Lướt trái/phải trên carousel ảnh
Expected Result:
  - Ảnh thay đổi khi lướt
  - Không bị lag
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

---

### TEST CATEGORY 2: CHAT SCREEN - BASIC

#### Test 2.1: Chat Screen UI Elements
```
Test Case ID: TC_2.1
Objective: Kiểm tra tất cả UI elements của chat screen
Steps:
  1. Vào Chat Screen
  2. Kiểm tra từng element
Expected Result:
  - [ ] ChatListView hiển thị
  - [ ] TextBox MessageInput hiển thị
  - [ ] SendButton hiển thị
  - [ ] Navigation buttons hiển thị
  - [ ] Status label hiển thị
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 2.2: Text Input Functionality
```
Test Case ID: TC_2.2
Objective: Kiểm tra nhập text vào MessageInput
Steps:
  1. Click vào MessageInput
  2. Nhập "Xin chào"
  3. Xem text hiển thị
Expected Result:
  - Text "Xin chào" hiển thị trong TextBox
  - Có thể xóa text
  - Có thể nhập nhiều dòng
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 2.3: Send Button Click Without Text
```
Test Case ID: TC_2.3
Objective: Kiểm tra click Send khi TextBox rỗng
Steps:
  1. Để MessageInput rỗng
  2. Click SendButton
Expected Result:
  - Hiển thị alert "Vui lòng nhập tin nhắn"
  - Không gửi request đến API
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

---

### TEST CATEGORY 3: API INTEGRATION

#### Test 3.1: Settings - Save API Key
```
Test Case ID: TC_3.1
Objective: Kiểm tra lưu API Key
Steps:
  1. Click "Settings" button
  2. Nhập API Key vào TextBox (ngoài phần khóa, dùng key giả)
  3. Click "Save"
Expected Result:
  - Hiển thị alert "✅ API Key đã lưu thành công"
  - API Key được lưu vào TinyDB
  - Quay lại Chat Screen
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 3.2: Send Message to API - Valid Key
```
Test Case ID: TC_3.2
Objective: Kiểm tra gửi tin nhắn đến Gemini API với API Key hợp lệ
Steps:
  1. Đảm bảo API Key hợp lệ đã được lưu
  2. Nhập "Xin chào, bạn là ai?" vào MessageInput
  3. Click SendButton
  4. Chờ phản hồi
Expected Result:
  - Status label thay đổi thành "⏳ Đang chờ..."
  - SendButton vô hiệu hóa (disabled)
  - Sau 2-5 giây, nhận được phản hồi từ AI
  - Tin nhắn AI hiển thị trong ChatListView
  - Status label thay đổi thành "✅ Sẵn sàng"
  - SendButton được kích hoạt lại (enabled)
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 3.3: Send Message - Invalid API Key
```
Test Case ID: TC_3.3
Objective: Kiểm tra xử lý API Key không hợp lệ
Steps:
  1. Nhập API Key không hợp lệ vào Settings
  2. Nhập tin nhắn "Xin chào"
  3. Click SendButton
Expected Result:
  - Hiển thị alert "❌ Lỗi API: 401"
  - SendButton vẫn khả dụng
  - Không có tin nhắn AI được thêm
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 3.4: Send Message - No API Key
```
Test Case ID: TC_3.4
Objective: Kiểm tra khi chưa cài API Key
Steps:
  1. Xóa API Key từ TinyDB (nếu có)
  2. Nhập tin nhắn
  3. Click SendButton
Expected Result:
  - Hiển thị alert "❌ API Key không hợp lệ. Vào Settings để cài đặt."
  - SendButton vẫn khả dụng
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 3.5: Multiple Messages in Sequence
```
Test Case ID: TC_3.5
Objective: Kiểm tra gửi nhiều tin nhắn liên tiếp
Steps:
  1. Gửi tin nhắn 1: "Xin chào"
  2. Chờ phản hồi
  3. Gửi tin nhắn 2: "Bạn tên gì?"
  4. Chờ phản hồi
  5. Gửi tin nhắn 3: "Cảm ơn!"
Expected Result:
  - Tất cả 3 tin nhắn user được hiển thị
  - Tất cả 3 tin nhắn AI được hiển thị
  - Thứ tự đúng trong ChatListView
  - Không có tin nhắn bị trùng lặp
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

---

### TEST CATEGORY 4: CHAT HISTORY & PERSISTENCE

#### Test 4.1: Messages Saved to TinyDB
```
Test Case ID: TC_4.1
Objective: Kiểm tra tin nhắn được lưu vào TinyDB
Steps:
  1. Gửi tin nhắn "Test message"
  2. Chờ phản hồi
  3. Close app
  4. Mở app lại
  5. Vào Chat Screen
Expected Result:
  - Tin nhắn "Test message" và phản hồi AI vẫn hiển thị
  - ChatListView không rỗng
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 4.2: New Chat Button
```
Test Case ID: TC_4.2
Objective: Kiểm tra tạo cuộc chat mới
Steps:
  1. Gửi vài tin nhắn
  2. Click "New Chat" button
  3. Kiểm tra ChatListView
Expected Result:
  - Cuộc chat cũ được lưu vào AllChats
  - ChatListView được reset (rỗng)
  - Status: "✅ Bắt đầu cuộc chat mới"
  - Có thể gửi tin nhắn mới
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 4.3: History Screen - Load Old Chat
```
Test Case ID: TC_4.3
Objective: Kiểm tra load lại cuộc chat cũ
Steps:
  1. Gửi tin nhắn ở cuộc chat 1
  2. Click "New Chat"
  3. Gửi tin nhắn khác ở cuộc chat 2
  4. Click "History"
  5. Click vào cuộc chat 1
  6. Click "Load"
Expected Result:
  - ChatListView hiển thị lại tin nhắn của cuộc chat 1
  - Tin nhắn của cuộc chat 2 biến mất
  - Quay lại Chat Screen
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 4.4: History Screen - Delete Chat
```
Test Case ID: TC_4.4
Objective: Kiểm tra xóa cuộc chat từ lịch sử
Steps:
  1. Có ít nhất 2 cuộc chat trong lịch sử
  2. Click "History"
  3. Chọn 1 cuộc chat
  4. Click "Delete"
Expected Result:
  - Hiển thị alert "✅ Đã xóa cuộc chat"
  - Cuộc chat biến mất khỏi danh sách
  - Vẫn có cuộc chat khác
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

---

### TEST CATEGORY 5: NAVIGATION

#### Test 5.1: Navigation Between Screens
```
Test Case ID: TC_5.1
Objective: Kiểm tra điều hướng giữa các screens
Steps:
  1. Vào Chat Screen
  2. Click "Settings" → Kiểm tra SettingsScreen
  3. Click "Back" → Quay lại Chat Screen
  4. Click "History" → Kiểm tra HistoryScreen
  5. Click "Back" → Quay lại Chat Screen
Expected Result:
  - Điều hướng mượt mà
  - Dữ liệu được giữ lại đúng
  - Không có lỗi
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 5.2: Back Button on Android
```
Test Case ID: TC_5.2
Objective: Kiểm tra nút Back trên Android
Steps:
  1. Vào SettingsScreen
  2. Ấn nút Back vật lý trên điện thoại
Expected Result:
  - Quay lại Chat Screen
  - Hoặc close screen tùy cài đặt
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

---

### TEST CATEGORY 6: UI/UX

#### Test 6.1: Responsive Layout
```
Test Case ID: TC_6.1
Objective: Kiểm tra giao diện trên các kích thước màn hình khác nhau
Steps:
  1. Test trên điện thoại 5"
  2. Test trên điện thoại 6.5"
  3. Test ở chế độ landscape
Expected Result:
  - UI không bị chồng chéo
  - Text không bị cắt
  - ChatListView có scroll đầy đủ
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 6.2: Message Display Format
```
Test Case ID: TC_6.2
Objective: Kiểm tra hiển thị tin nhắn đúng format
Steps:
  1. Gửi tin nhắn user
  2. Kiểm tra format "👤 Bạn: ..."
  3. Nhận phản hồi AI
  4. Kiểm tra format "🤖 AI: ..."
Expected Result:
  - Format đúng
  - Emoji hiển thị đúng
  - Text không bị cắt
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 6.3: Status Label Updates
```
Test Case ID: TC_6.3
Objective: Kiểm tra status label cập nhật đúng
Steps:
  1. Mở app
  2. Kiểm tra status
  3. Gửi tin nhắn
  4. Kiểm tra status thay đổi
Expected Result:
  - "✅ Sẵn sàng" khi khởi động
  - "⏳ Đang chờ..." khi gửi
  - "✅ Sẵn sàng" sau khi nhận phản hồi
  - "⚠️ ..." nếu có lỗi
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

---

### TEST CATEGORY 7: EDGE CASES

#### Test 7.1: Very Long Message
```
Test Case ID: TC_7.1
Objective: Kiểm tra gửi tin nhắn rất dài
Steps:
  1. Copy-paste một đoạn text dài (500+ ký tự)
  2. Gửi đi
Expected Result:
  - Tin nhắn được gửi thành công
  - Phản hồi hiển thị đúng
  - Không bị cắt
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 7.2: Special Characters
```
Test Case ID: TC_7.2
Objective: Kiểm tra ký tự đặc biệt
Steps:
  1. Gửi tin nhắn với ký tự: "!@#$%^&*()"
  2. Gửi tin nhắn với emoji: "😀😃😄"
  3. Gửi tin nhắn với tiếng Nhật: "こんにちは"
Expected Result:
  - Tất cả được hiển thị đúng
  - API xử lý đúng
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 7.3: Offline Mode
```
Test Case ID: TC_7.3
Objective: Kiểm tra app khi không có internet
Steps:
  1. Tắt WiFi/Mobile data
  2. Cố gắng gửi tin nhắn
Expected Result:
  - Hiển thị lỗi mạng
  - Không crash app
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 7.4: Rapid Sending
```
Test Case ID: TC_7.4
Objective: Kiểm tra gửi nhanh chóng
Steps:
  1. Gửi tin nhắn 1
  2. Ngay lập tức gửi tin nhắn 2 (trước khi có phản hồi)
Expected Result:
  - SendButton vô hiệu hóa
  - Cả 2 tin nhắn được lưu đúng
  - Phản hồi đến theo thứ tự
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

---

### TEST CATEGORY 8: DATA PERSISTENCE

#### Test 8.1: App Restart
```
Test Case ID: TC_8.1
Objective: Kiểm tra dữ liệu sau khi restart app
Steps:
  1. Gửi vài tin nhắn
  2. Close app hoàn toàn
  3. Mở app lại
Expected Result:
  - Tin nhắn vẫn hiển thị
  - API Key vẫn được nhớ
  - Lịch sử vẫn được giữ
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

#### Test 8.2: Phone Rotation
```
Test Case ID: TC_8.2
Objective: Kiểm tra app khi xoay màn hình
Steps:
  1. Ở Chat Screen, có vài tin nhắn
  2. Xoay điện thoại từ vertical → horizontal
  3. Xoay lại
Expected Result:
  - Tin nhắn vẫn hiển thị đúng
  - Không mất dữ liệu
  - Layout thích ứng
Status: [ ] PASS [ ] FAIL
Notes: ___________
```

---

## PHẦN 3: BUG REPORT TEMPLATE

Nếu tìm thấy bug, báo cáo theo format này:

```
BUG REPORT #[Number]
Title: [Tên bug]
Severity: [ ] Critical [ ] High [ ] Medium [ ] Low

Description:
[Mô tả bug chi tiết]

Steps to Reproduce:
1. ...
2. ...
3. ...

Expected Result:
[Kết quả mong muốn]

Actual Result:
[Kết quả thực tế]

Attachments:
[Screenshot hoặc log file nếu có]

Environment:
- Device: [Model điện thoại]
- Android Version: [Version]
- API Key: [Valid/Invalid]
- Network: [WiFi/Mobile]
```

---

## PHẦN 4: PERFORMANCE CHECKLIST

- [ ] App không lag khi gửi tin nhắn
- [ ] ChatListView scroll smooth
- [ ] API response < 5 giây
- [ ] Không có memory leak
- [ ] App không crash

---

## PHẦN 5: TEST SUMMARY

Sau khi hoàn thành tất cả tests, điền:

```
Total Test Cases: [Số lượng]
Passed: [Số lượng]
Failed: [Số lượng]
Pass Rate: [%]

Major Issues:
1. ...
2. ...

Recommendations:
1. ...
2. ...

Status: [ ] Ready for Release [ ] Need Fixes [ ] Under Development
```

---

**Lưu ý:** Hãy test kỹ lưỡng trước khi release app cho người khác!
