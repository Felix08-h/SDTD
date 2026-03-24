# SDTD - Smart Document To Display 📱

Ứng dụng Flutter để tạo, định dạng và lưu trữ tài liệu một cách đẹp mắt với hỗ trợ hình ảnh.

## ✨ Tính năng chính

✅ **Khung nội dung** - Nhập nội dung hoặc dán từ clipboard  
✅ **Thêm hình ảnh** - Chọn nhiều hình ảnh cùng lúc từ thiết bị  
✅ **Định dạng thông minh** - Tự động làm nổi bật từ khóa quan trọng  
✅ **Lưu trữ local** - Lưu vĩnh viễn tài liệu trên thiết bị  
✅ **Xem lịch sử** - Quản lý tất cả tài liệu đã tạo  
✅ **Giao diện đẹp** - UI hiện đại, dễ sử dụng  
✅ **Cross-platform** - Chạy trên Android và iOS  

## 🛠️ Công nghệ sử dụng

- **Framework**: Flutter (Dart)
- **Database**: SQLite (sqflite)
- **Image Picker**: image_picker
- **UI**: Material Design 3

## 📋 Yêu cầu hệ thống

- Flutter 3.0+
- Dart 3.0+
- Android SDK hoặc Xcode (cho iOS)
- Device hoặc Emulator

## 🚀 Cài đặt & Chạy

### 1. Clone repository
```bash
git clone https://github.com/Felix08-h/sdtd.git
cd sdtd
```

### 2. Cài đặt dependencies
```bash
flutter pub get
```

### 3. Chạy ứng dụng
```bash
flutter run
```

Hoặc chạy trên thiết bị cụ thể:
```bash
# Android
flutter run -d android

# iOS
flutter run -d ios
```

## 📖 Hướng dẫn sử dụng

### Bước 1: Nhập nội dung
- Mở app SDTD
- Nhập nội dung vào khung "Khung nội dung"
- Hoặc dán nội dung từ clipboard

### Bước 2: Thêm hình ảnh (tùy chọn)
- Nhấn nút "Thêm hình ảnh"
- Chọn một hoặc nhiều ảnh từ thư viện
- Ảnh đã chọn sẽ hiển thị ở dưới

### Bước 3: Bắt đầu định dạng
- Nhấn nút "START" (xanh lá cây)
- App sẽ phân tích nội dung và làm nổi bật từ khóa

### Bước 4: Lưu tài liệu
- Nhập tiêu đề cho tài liệu
- Nhấn "LƯU TRỮ" để lưu vĩnh viễn
- Tài liệu sẽ xuất hiện trong "Lịch sử tài liệu"

### Bước 5: Xem & Quản lý
- Nhấn vào tài liệu trong danh sách để xem chi tiết
- Nhấn biểu tượng thùng rác để xóa tài liệu

## 📁 Cấu trúc thư mục

```
lib/
├── main.dart                    # Entry point
├── models/
│   └── document.dart           # Model tài liệu
├── database/
│   └── db_helper.dart          # SQLite helper
├── services/
│   └── content_formatter.dart   # Định dạng nội dung
└── screens/
    ├── home_screen.dart        # Màn hình chính
    ├── create_screen.dart      # Màn hình tạo tài liệu
    └── detail_screen.dart      # Xem chi tiết tài liệu
```

## 🎨 Giao diện

### Màn hình chính
- Khung nhập nội dung
- Nút thêm hình ảnh
- Nút START để bắt đầu
- Danh sách lịch sử tài liệu

### Màn hình tạo
- Nhập tiêu đề
- Xem nội dung đã định dạng
- Từ khóa được làm nổi bật
- Hiển thị hình ảnh
- Nút lưu trữ

### Màn hình chi tiết
- Tiêu đề và ngày tạo
- Nội dung đầy đủ
- Hình ảnh được tổ chức
- Dễ đọc và hiểu

## 💾 Lưu trữ dữ liệu

App sử dụng SQLite để lưu trữ local:
- ✅ Không cần internet
- ✅ Dữ liệu an toàn trên thiết bị
- ✅ Tự động lưu khi bạn nhấn "LƯU TRỮ"
- ✅ Có thể xóa bất kỳ lúc nào

## 🔄 Tính năng sắp tới

- [ ] Export to PDF
- [ ] Share documents
- [ ] Search function
- [ ] Dark mode
- [ ] Cloud backup
- [ ] Rich text editor
- [ ] Voice input
- [ ] Multiple themes

## 🐛 Báo cáo lỗi

Nếu bạn tìm thấy lỗi, vui lòng:
1. Tạo issue trên GitHub
2. Mô tả lỗi chi tiết
3. Kèm theo steps để reproduce

## 📝 License

MIT License - bạn có thể sử dụng project này cho bất kỳ mục đích nào.

## 👨‍💻 Tác giả

**Felix08-h**

---

**Made with ❤️ for beautiful document creation**