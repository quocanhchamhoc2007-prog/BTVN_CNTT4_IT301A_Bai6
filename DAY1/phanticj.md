- Phép `batch / 2` cho kiểu dữ liệu float số thực 
- biểu thức làm tròn : batch = (batch+1) //2 
- kiểm tra với 625 đơn (625+1)// 2 = 313 lô còn lại 625 - 313 = 312 tổng 625 đơn 
- chạy tay với trường hợp 1000 đơn câpcity = 500 - điều kiện `batch >= capacity`
lần 1 : 1000 đúng(1000>=500)
lần 2 : 500 đúng(500>= 500)
lần 3 : sai (250 <=500)
nguyên nhân vì dấu >= capacity nên khi = 500 vẫn đúng điều kiện nên chương trình vẫn chạy thêm 1 lần nữa sửa thành > capacity 
với capacity = 0 và công thức batch = (batch + 1) //2 
lượt đầu 100 -> 50 
lượt 2 50 -> 25 
lượt 8 1 đúng 1 
vì khi batch giảm về còn 1 thì công thức (1+1)//2 luôn luôn đúng 
cách sủa thêm điều kiện capacity<=0 thì kết thúc
n = 1000 -> 500
n = 10 000 -> 5.000 -> 2.500 -> 1.250 -> 625 -> 313
n = 100.000  100.000 -> 50.000 -> 25.000 -> 12.500 -> 6.250 -> 3.125 -> 1.563 -> 782 -> 391
n = 1.000.000 1.000.000 -> ... -> 1.954 -> 977 -> 489
khi n tăng gấp 10 lần thì số lần chia tăng khoảng 3-4 lần chính sác là log2(10)
- Vì sao Big-O của hàm là O(log n) chứ không phải O(n)? Vì sao tài liệu không cần ghi cơ số của log? 
vì điều tệ nhất khi 0⁠(n) phải mất tới 1000 bước lấy n = 1000 
còn o(logn) chỉ mất 10 bước 
vì sao k ghi cơ số : vì đổi cơ số chỉ là nhân với một hằng số, mà Big-O bỏ qua mọi hằng số nhân

vơi capacity = 500 - Một kho nhận 8.000.000 đơn: ước lượng số lần chia mà không chạy chương trình, rồi chạy để kiểm chứng.
thì mất khoảng 14 lần // 2  lô lớn nhất còn 489 đơn.

