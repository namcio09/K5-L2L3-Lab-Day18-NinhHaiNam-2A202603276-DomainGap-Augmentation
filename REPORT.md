# Báo cáo Day 18

Mã số: 2A202603276  
Link fork GitHub: https://github.com/namcio09/K5-L2L3-Lab-Day18-NinhHaiNam-2A202603276-DomainGap-Augmentation  
Nơi train và thiết bị: Kaggle, GPU T4 x2

## 1. Dữ liệu và rà nhãn

Tôi rà 24 ảnh test và 30 ảnh train bằng mắt. Ở test có 101 car, 25 person; so với nhãn gán sẵn, tôi giữ 117 box, chỉnh 7, thêm 2 và xóa 19. Ở train có 133 car, 15 person; tôi giữ 130 box, chỉnh 9, thêm 9 và xóa 38. Các lỗi thường gặp là box thừa, box lệch khỏi phần nhìn thấy và vật thể nhỏ bị bỏ sót. Trong r011.jpg, người đi bộ ở xa giữa xe cộ khó đóng box sát phần nhìn thấy; r020.jpg có nhiều xe nhỏ tại giao lộ và người ở gần cửa hàng, cần rà kỹ lớp và vị trí box.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 62.5

| Baseline   | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
| ---------- | --------: | ------------------: | ---------------------: | ---------: |
| real_only  |      52.0 |                63.9 |                   40.2 |       86.7 |
| synth_only |      33.0 |                38.8 |                   27.1 |       95.5 |

Mô hình synth_only đạt AP50 95.5 trên ảnh mô phỏng nhưng chỉ 33.0 trên ảnh thật, chênh 62.5 điểm. Trong r028.jpg, mô hình bỏ sót nhiều xe và người ở các vị trí xa hoặc bị che một phần. Ảnh thật như r011.jpg có bóng cây, ánh sáng tự nhiên và giao thông dày; ảnh mô phỏng như g001.jpg có phong cách dựng 3D, mặt đường sáng và ít chi tiết nền hơn. Khác biệt này có thể góp phần làm mô hình học từ synthetic khó tổng quát sang ảnh thật.

## 3. Quá trình thử nghiệm

Tôi dùng seed mặc định 0, không đặt bộ lọc điều kiện hay danh sách loại ảnh; các lượt trộn lấy 200 hoặc 100 ảnh từ 448 ảnh synthetic, cùng 30 ảnh thật. Mọi lượt giữ 400 iterations, imgsz 480 và freeze 10. `thu1` thêm 200 ảnh, không augmentation; AP50 thật đạt 57.2 nên giả thuyết synthetic giúp cải thiện được ủng hộ. `thu2` giảm còn 100 ảnh, AP50 là 56.6; precision tăng lên 80.7 nhưng AP50 thấp hơn `thu1`. `thu3` giữ 100 ảnh và bật fliplr 0.5; AP50 giảm còn 54.9, dù recall tăng lên 56.3, nên lật ngang chưa cải thiện điểm tổng. `thu4` thêm mosaic 0.5 bên cạnh fliplr; AP50 tăng lại lên 57.0 nhưng vẫn thấp hơn `thu1` 0.2 điểm. Ảnh `thu3_batch.jpg` cho thấy xe và người vẫn có box quanh vật thể sau lật; `thu4_batch.jpg` minh họa các cảnh ghép mosaic, box đi theo vật thể nhưng bối cảnh giữa các ô thay đổi đột ngột. Tôi giữ từng thay đổi riêng để so tác động của số ảnh synthetic, lật ngang và mosaic.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật |  car | person | Recall | Precision | AP50 synth |
| ---------- | -------------- | ---: | ----: | -----: | --------: | ---: | -----: | -----: | --------: | ---------: |
| real_only  | 30+0+0         |  400 |   480 |     10 |      52.0 | 63.9 |   40.2 |   54.8 |      73.4 |       86.7 |
| synth_only | 0+448+0        |  400 |   480 |     10 |      33.0 | 38.8 |   27.1 |   26.2 |      78.6 |       95.5 |
| thu1       | 30+200+0       |  400 |   480 |     10 |      57.2 | 71.0 |   43.4 |   55.6 |      76.9 |       99.6 |
| thu2       | 30+100+0       |  400 |   480 |     10 |      56.6 | 67.5 |   45.8 |   53.2 |      80.7 |       99.8 |
| thu3       | 30+100+0       |  400 |   480 |     10 |      54.9 | 69.2 |   40.5 |   56.3 |      74.0 |       99.8 |
| thu4       | 30+100+0       |  400 |   480 |     10 |      57.0 | 72.4 |   41.5 |   56.3 |      74.0 |       99.8 |

Tôi chọn `thu1` vì AP50 trên 24 ảnh thật cao nhất, 57.2, tăng 5.2 điểm so với `real_only`. `thu4` gần tương đương với 57.0 và có AP50 car cao nhất trong các lượt trộn, còn `thu2` có precision cao nhất. Kết luận còn giới hạn vì chỉ chọn cấu hình trên cùng 24 ảnh thật, số ảnh đánh giá nhỏ và chưa lặp lại nhiều seed; thứ hạng có thể đổi trên tập chấm riêng.
