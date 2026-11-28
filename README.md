# Bài A5: Phân tích dữ liệu đặt phòng khách sạn

- **Môn/Lớp:** Mã lớp học phần 2611COMP1804 - GVHD: ThS. Lương Trần Hy Hiến
- **Nhóm 4:** Phan Lê Mỹ Huyền (50.01.104.067), Nguyễn Kim Thùy Hương (50.01.104.056), Lê Thị Thanh Ngân (50.01.104.097), Nguyễn Thị Anh Thu (50.01.104.155)
- **Phân công:** TV1 Lê Thị Thanh Ngân - Giới thiệu, đọc và kiểm tra dữ liệu; TV2 Nguyễn Thị Anh Thu - Làm sạch; TV3 Nguyễn Kim Thùy Hương - Phân tích thống kê; TV4 Phan Lê Mỹ Huyền - Trực quan hóa; cả nhóm - Kết luận
- **Dataset:** Hotel Booking Demand, 119.390 dòng, 32 cột - https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand
- **Công cụ:** Python, Pandas, NumPy, Matplotlib, Seaborn (Google Colab)
- **Cách chạy:** 1) Tải `hotel_bookings.csv`  2) Sửa đường dẫn ở ô đọc dữ liệu (Drive hoặc cùng thư mục)  3) Chạy tất cả các ô theo thứ tự
- **Cấu trúc notebook:** Giới thiệu → Đọc/kiểm tra → Làm sạch → Phân tích → Trực quan → Kết luận
- **Kết quả chính:**
  - Giá phòng có mùa vụ rõ rệt: cao nhất tháng 8 (~151 EUR/đêm), thấp nhất tháng 1 (~70 EUR/đêm).
  - Khoảng 27,5% lượt đặt bị hủy; City Hotel hủy nhiều hơn Resort Hotel (30,10% so với 23,48%).
  - Đơn bị hủy thường đặt sớm hơn; khách có yêu cầu đặc biệt ít hủy hơn.
