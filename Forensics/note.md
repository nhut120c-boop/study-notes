- Đây là task 4, về Linux DF
  ## 1. Các loại file system linux
- nhóm ext

- ext2: quản lí bằng các khối block, không có sổ nhật kí
- ext3: thêm cơ chế sổ giao dịch - Journaling
- ext4: chuẩn mặc định trên ubuntu và kali hiện nay, nâng cấp về tốc độ sức chứa và thời gian tạo file

ext 4 gồm block, mỗi block group gồm 6 thành phần, và chia nhỏ các dữ liệu thành các block đều nhau với kích thước 4 kb 

gồm: 
- superblock: bảng thông tin tổng của cả phân vùng (kích thước 1 block = 4 KB, tổng số block, tổng số inode, thời gian mount gần nhất, trạng thái ổ đĩa clean hay errors). dữ liệu nặng 1024 bytes, nằm ở đầu phân vùng và có các bản sao dự phòng ở các cụm sau

- Group Descriptors: Là bảng mục lục nằm ngay sau Superblock (thường ở Block 1), lưu các con số tọa độ (số thứ tự của Block) chỉ đường cho hệ điều hành biết Block Bitmap, Inode Bitmap và Inode Table của từng Block Group đang nằm ở block số mấy (kèm theo số block trống và inode trống của cụm đó)

