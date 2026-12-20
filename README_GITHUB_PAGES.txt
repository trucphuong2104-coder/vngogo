BẢN WEBSITE ĐÃ SỬA LỖI HIỂN THỊ

Các sửa đổi:
- Bản đồ: sửa CSS khung ghim bản đồ bị co về chiều rộng 0; căn khung ghim trùng với hình dáng bản đồ và tối ưu màn hình nhỏ.
- Phở và bánh mì: giữ ảnh cục bộ trong assets/ và bỏ lazy-load để tránh ảnh bị trì hoãn.
- Tour Hà Nội và Character Design: giữ đúng đường dẫn ảnh cục bộ.
- Video: giữ MP4 H.264/AAC, dùng preload metadata và đường dẫn tương đối.
- Game: giữ racing-game/index.html và đường dẫn iframe tương đối; tải khi trang mở.
- Slide: giữ đủ 8 ảnh trong assets/presentation/ và bỏ lazy-load.
- GitHub Pages: dùng index.html tại thư mục gốc và .nojekyll.

CÁCH ĐƯA LÊN GITHUB:
1. Giải nén ZIP này.
2. Mở repository https://github.com/trucphuong2104-coder/vngogo
3. Upload TOÀN BỘ NỘI DUNG bên trong ZIP lên thư mục gốc của nhánh main.
   Không upload nguyên thư mục bao ngoài và không chỉ upload index.html.
4. Nếu GitHub hỏi ghi đè, chọn thay thế các file cũ.
5. Commit changes.
6. Settings > Pages > Deploy from a branch > main > /(root) > Save.
7. Đợi Actions/Pages báo deploy thành công.
8. Mở https://trucphuong2104-coder.github.io/vngogo/ rồi nhấn Ctrl+F5.

Cấu trúc thư mục gốc cần có:
index.html
.nojekyll
assets/
racing-game/
Vietnam_Heritage_Presentation.pptx

Lưu ý: cần upload đúng vào repository vngogo. Không đổi tên các file trong assets hoặc racing-game.
