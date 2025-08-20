# CRT


  * **Mã hóa ảnh**: Chia một hình ảnh thành `N` shares (mặc định là 5) và phân phối chúng đến các "client" (khách hàng) khác nhau.
  * **Khôi phục ảnh**: Khôi phục lại hình ảnh gốc từ một tập hợp gồm `k` shares (với `k` là một giá trị nhỏ hơn `N` do người dùng xác định).
  * **Kết hợp CRT và XOR**: Sử dụng CRT để tạo các shares mật mã và XOR để thêm một lớp bảo mật trực quan, đảm bảo rằng một mình các shares không thể tiết lộ thông tin của hình ảnh gốc.
  * **Xử lý song song**: Tăng tốc độ mã hóa và khôi phục bằng cách sử dụng đa luồng (multithreading) để xử lý nhiều tệp hình ảnh cùng lúc.

-----

## Hướng dẫn sử dụng

### Cấu trúc thư mục

Cấu trúc thư mục sau:

```
.
├── Your_Image_Folder/
│   ├── image1.png
│   ├── image2.jpg
│   └── ...
├── Client_0/
├── Client_1/
├── ...
├── Client_4/
├── server_crt/
```

  * **`Your_Image_Folder/`**: Thư mục chứa các hình ảnh mà bạn muốn mã hóa.
  * **`Client_0` đến `Client_4`**: Các thư mục sẽ lưu trữ các shares được tạo cho mỗi client.
  * **`server_crt/`**: Nơi các tệp metadata (siêu dữ liệu) cần thiết cho việc khôi phục sẽ được lưu trữ.

### Chạy chương trình

Chạy tập tin chính từ terminal:

Một menu sẽ xuất hiện, cho phép bạn chọn một trong hai chức năng:

  * **Mã hóa**: Chọn **1** để chia ảnh thành các shares.
  * **Khôi phục**: Chọn **2** để khôi phục ảnh từ các shares đã có.

-----

## Chi tiết các hàm

### Chức năng Mã hóa (Encoding)

`encode_images_from_folder(folder, k)`

  * **Mô tả**: Đây là hàm chính để xử lý toàn bộ quá trình mã hóa. Nó duyệt qua tất cả các file ảnh hợp lệ trong một thư mục và mã hóa chúng thành các shares. Hàm này sử dụng đa luồng để xử lý nhiều ảnh song song.
  * **Tham số**:
      * `folder`: Đường dẫn đến thư mục chứa ảnh gốc.
      * `k`: Số lượng shares tối thiểu cần thiết để khôi phục ảnh.
  * **Quá trình**:
    1.  Đọc danh sách các tệp ảnh hợp lệ.
    2.  Sử dụng `ThreadPoolExecutor` để tạo một luồng riêng cho mỗi tệp ảnh.
    3.  Gọi hàm `process_image_thread` cho mỗi luồng.
    4.  Sau khi tất cả các luồng hoàn thành, cập nhật tệp `meta_index.csv` với thông tin của các ảnh đã được xử lý.

`process_image_thread(filename, folder, meta_index_df, k)`

  * **Mô tả**: Xử lý việc mã hóa một hình ảnh duy nhất.
  * **Quá trình**:
    1.  Đọc ảnh gốc.
    2.  Gọi `vss_1.encode_vss` để áp dụng kỹ thuật VSS cho ảnh, tạo ra một **khóa VSS** và ảnh đã được VSS hóa.
    3.  Tạo một `image_id` ngẫu nhiên duy nhất cho ảnh.
    4.  Tạo `N_CLIENTS` số ngẫu nhiên nguyên tố cùng nhau (`moduli`) bằng hàm `random_coprime_moduli`.
    5.  Sử dụng `crt.CRT.encode_shares` để chia ảnh đã VSS hóa thành các shares dựa trên các `moduli` vừa tạo.
    6.  Lưu các shares vào các thư mục client bằng hàm `save_client_files`.
    7.  Lưu metadata (bao gồm `moduli`, `k`, `key_vss`) vào thư mục `server_crt` bằng hàm `save_server_files`.
    8.  Trả về `image_id` và tên tệp meta để cập nhật vào `meta_index.csv`.

`random_coprime_moduli(n, min_val, max_val)`

  * **Mô tả**: Tạo một danh sách `n` số nguyên tố cùng nhau. Các số này được sử dụng làm `moduli` trong thuật toán CRT.

`save_client_files(shares, client_ids, image_id)`

  * **Mô tả**: Lưu các shares đã được mã hóa vào các tệp JSON tương ứng với mỗi client. Hàm này sử dụng `ThreadPoolExecutor` để lưu đồng thời, giúp tăng tốc độ.

`save_server_files(moduli, client_ids, image_id, k, shape, key_vss)`

  * **Mô tả**: Lưu thông tin cần thiết để khôi phục ảnh (metadata) vào một tệp JSON trong thư mục `server_crt`.

### Chức năng Khôi phục (Recovery)

`batch_recover_from_share_folder()`

  * **Mô tả**: Hàm chính để quản lý quá trình khôi phục hàng loạt. Nó hướng dẫn người dùng nhập các `image_id` và các thư mục chứa shares.
  * **Quá trình**:
    1.  Yêu cầu người dùng nhập các `image_id` muốn khôi phục.
    2.  Yêu cầu người dùng cung cấp đường dẫn đến các thư mục chứa shares cho mỗi client.
    3.  Tập hợp thông tin về tất cả các shares có sẵn thành một DataFrame của pandas.
    4.  Sử dụng `ThreadPoolExecutor` để chạy hàm `recover_single_image` cho từng `image_id` đã chọn, xử lý song song.

`recover_single_image(image_id, df, meta_dir)`

  * **Mô tả**: Khôi phục một hình ảnh duy nhất từ các shares.
  * **Tham số**:
      * `image_id`: ID của hình ảnh cần khôi phục.
      * `df`: DataFrame chứa thông tin về các shares đã tìm thấy.
      * `meta_dir`: Thư mục chứa các tệp metadata.
  * **Quá trình**:
    1.  Đọc tệp metadata (`meta_<image_id>.json`) để lấy `moduli`, `k` và `key_vss`.
    2.  Lọc DataFrame để chỉ lấy các shares thuộc về `image_id` này và chọn `k` shares đầu tiên.
    3.  Đọc dữ liệu từ các tệp shares đã chọn.
    4.  Sử dụng `crt.CRT.decode_secret` để khôi phục ảnh đã VSS hóa từ các shares và `moduli` tương ứng.
    5.  Áp dụng `vss_1.decode_vss` để giải mã ảnh đã VSS hóa, khôi phục lại ảnh gốc.
    6.  Lưu ảnh đã khôi phục vào một tệp mới có tên `reconstructed_<image_id>.png`.
