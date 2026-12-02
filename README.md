# Niko - bản thử giao diện "Phòng của Niko"

Bản thử giao diện (web) cho ứng dụng Niko: căn phòng 3D nhỏ với chú mèo tam thể Niko.

- Nhấn giữ trên sàn: Niko chạy lại chỗ bạn.
- Nhấn giữ vào giường: Niko nhảy lên giường ngủ. Nhấn giữ vào cửa sổ: Niko nhảy lên bàn ngắm trời.
- Chạm vào Niko: mở khung trò chuyện.
- Thỉnh thoảng Niko nhảy lên giường cuộn tròn ngủ.
- Cài đặt → Chế độ hiển thị: xem căn phòng buổi tối.
- Nắng ngoài cửa sổ đổi theo giờ (sáng, trưa, chiều, chập tối, tối có trăng); Cài đặt → Giờ và thời tiết để xem trước, kể cả trời mưa.
- Chạm vào rèm hoặc dây kéo để kéo rèm lên, thả xuống.
- Khi Niko đi vào góc phòng đang khuất (ví dụ lên giường), khung hình trượt theo.

Nếu máy không hiển thị được 3D (WebGL), trang tự dùng căn phòng vẽ tay.

Số liệu và câu trả lời trong bản thử là dữ liệu mẫu, chưa nối với AI.

## Ghi công

- Căn phòng 3D dựa trên ["Tiny Isometric Room"](https://sketchfab.com/3d-models/tiny-isometric-room-6db0b351424141099e30834c6115f40a) của [3DECraft](https://sketchfab.com/3DECraft), giấy phép [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). Đã giảm kích thước ảnh, gộp bóng đổ vào màu và bỏ bớt lớp ảnh phụ để chạy nhẹ trên điện thoại. Giấy phép gốc: `assets/LICENSE-tiny-isometric-room.txt`.
- Mèo 3D dựa trên ["Cats - Rigged and Posed"](https://sketchfab.com/3d-models/cats-rigged-and-posed-f38f91b5fa7b43968b8c45d5160b0268) của [Bunnyyyy](https://sketchfab.com/bunnylovesu), giấy phép [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). Chỉ giữ lại một chú mèo tam thể, chuyển chất liệu và giảm dung lượng ảnh. Giấy phép gốc: `assets/LICENSE-cats-rigged-and-posed.txt`.
- [three.js](https://threejs.org) (MIT) và [GSAP](https://gsap.com) (giấy phép GreenSock tiêu chuẩn).
