# Kiến thức cần biết để hiểu báo cáo

Tài liệu này gom những kiến thức nền bạn cần nắm để đọc hiểu và bảo vệ được báo cáo. Đọc theo thứ tự từ trên xuống: mỗi mục dùng lại khái niệm của mục trước. Cách đo cụ thể nằm ở [HUONG-DAN-DO-DAC.md](HUONG-DAN-DO-DAC.md).

**Tóm tắt đề tài trong ba câu:**

1. Độ trễ của một gói gồm phần *đi đường* (cố định, phụ thuộc đường dài hay ngắn) và phần *xếp hàng* (chỉ xuất hiện khi đường bị tắc, có thể rất lớn).
2. Chọn đường ngắn giảm phần đi đường (44 ms còn 22 ms), nhưng không cứu được khi tắc (vẫn hơn 420 ms).
3. Chia tải ra hai đường làm không đường nào tắc, nên phần xếp hàng biến mất (456 ms còn 33 ms, giảm khoảng 93%).

---

## 1. Mạng cơ bản

| Khái niệm | Hiểu ngắn gọn | Trong đề tài |
|---|---|---|
| Gói tin (packet) | Dữ liệu được cắt thành từng mẩu nhỏ, mỗi mẩu có tiêu đề ghi địa chỉ nguồn và đích | Truy vấn của client (vài chục byte), gói tải của loadgen (1000 byte) |
| Địa chỉ IP, mạng con `/24` | `10.0.1.20/24` nghĩa là máy `.20` thuộc mạng `10.0.1.0`, 24 bit đầu là phần mạng | Mỗi đoạn dây là một mạng `/24` riêng: `10.0.12.0`, `10.0.13.0`, `10.0.23.0`... |
| Router | Thiết bị nối các mạng với nhau. Nhận gói, tra bảng định tuyến, đẩy ra cổng phù hợp | R1, R2, R3 là máy Linux bật `ip_forward=1` |
| Gateway | Router mà máy tính gửi gói tới khi đích nằm ngoài mạng của nó | Client và loadgen dùng gateway `10.0.1.1` (R1) |
| Bảng định tuyến | Danh sách "muốn tới mạng X thì gửi cho hàng xóm Y" | Đổi lượt thử nghiệm = đổi một dòng trong bảng này |
| Chặng (hop) | Một lần gói đi qua một router và một đoạn dây | Đường dài 2 đoạn dây giữa R1 và R3, đường ngắn 1 đoạn |
| Cổng (port) | Số phân biệt các chương trình trên cùng một máy | Server nghe cổng 9000, loadgen gửi từ cổng 20000 đến 20031 |
| Luồng (flow) | Các gói có cùng IP nguồn, IP đích, cổng nguồn, cổng đích, giao thức | Loadgen tạo 32 luồng, client là 1 luồng |

**UDP và TCP.** Cả hai là giao thức tầng giao vận. TCP có bắt tay, gửi lại gói mất và *tự giảm tốc khi mạng tắc*. UDP chỉ gửi đi, không kiểm tra gì. Đề tài dùng UDP vì loadgen cần gửi đúng 12 Mbit/s ở cả ba lượt để điều kiện so sánh giống nhau. Nếu dùng TCP, nó tự giảm tốc khi tắc nên mỗi lượt lại có một mức tải khác.

**Mô hình TCP/IP (Hình 2.4).** Mỗi phần của đề tài nằm ở một tầng:

| Tầng | Thành phần của đề tài |
|---|---|
| Ứng dụng | Ba chương trình C: `client`, `server`, `loadgen` |
| Giao vận | UDP |
| Mạng | IP, bảng định tuyến, chia tải ECMP |
| Liên kết | Card mạng ảo, `tc` giả lập độ trễ và băng thông |

---

## 2. Các chỉ số hiệu năng

### 2.1. Băng thông và thông lượng

- **Băng thông** (bandwidth): mức *tối đa* đường truyền chở được mỗi giây. Mỗi đoạn dây giữa hai router là 10 Mbit/s.
- **Thông lượng** (throughput): lượng dữ liệu *thực tế* tới được đích mỗi giây. Thông lượng không bao giờ vượt băng thông của đoạn hẹp nhất trên đường đi.

**Đơn vị, chỗ dễ nhầm nhất:** băng thông tính bằng **bit**, kích thước gói và hàng đợi tính bằng **byte**. 1 byte = 8 bit.

```
Tải của loadgen = 1500 gói/giây × 1000 byte × 8 = 12 000 000 bit/giây = 12 Mbit/s
```

### 2.2. Độ trễ và bốn thành phần của nó (Hình 2.1)

Trên mỗi chặng, độ trễ = xử lý + xếp hàng + phát + truyền.

| Thành phần | Là gì | Phụ thuộc vào | Trong đề tài |
|---|---|---|---|
| (1) Xử lý | Router đọc tiêu đề, tra bảng, chọn cổng ra | Tốc độ thiết bị | Rất nhỏ, bỏ qua |
| (2) Xếp hàng | Gói nằm trong hàng đợi chờ tới lượt | **Mức tải** | Gần 0 khi rảnh, khoảng 400 ms khi tắc |
| (3) Phát | Đẩy hết các bit của gói lên dây = kích thước gói / băng thông | Kích thước gói, băng thông | Gói 1000 byte ở 10 Mbit/s mất 0,8 ms |
| (4) Truyền | Tín hiệu chạy hết chiều dài dây | Khoảng cách | Giả lập 10 ms mỗi đoạn dây |

Điểm cần nhớ: ba thành phần (1), (3), (4) gần như **cố định**, chỉ có (2) **thay đổi theo tải**. Đề tài xoay quanh đúng hai thứ: đường ngắn giảm (4), chia tải giảm (2).

### 2.3. RTT (thời gian khứ hồi)

RTT = thời gian từ lúc client gửi truy vấn đến lúc nhận được trả lời, tức độ trễ chiều đi cộng chiều về. Đề tài đo RTT thay vì độ trễ một chiều vì chỉ cần một đồng hồ (của client). Đo một chiều đòi hỏi đồng hồ hai máy khớp nhau từng mili giây, rất khó.

Tính RTT lúc mạng rảnh (mỗi đoạn dây 10 ms):

| Lượt | Chiều đi | Chiều về | RTT lý thuyết | RTT đo được |
|---|---|---|---|---|
| base | 2 đoạn = 20 ms | 2 đoạn = 20 ms | 40 ms | 43,9 ms |
| short | 1 đoạn = 10 ms | 1 đoạn = 10 ms | 20 ms | 22,4 ms |
| balance | một đường | đường còn lại | 30 ms | 32,6 ms |

Vài mili giây dư ra là thời gian xử lý của các máy ảo và các đoạn dây LAN. Ở lượt balance, chiều đi do R1 chọn đường, chiều về do R3 chọn, hai lần chọn độc lập nhau nên luồng của client rơi vào hai đường khác nhau: 20 + 10 = 30 ms.

### 2.4. Jitter

Jitter là mức độ RTT **dao động** giữa các gói liên tiếp. Đề tài tính bằng trung bình của |RTT gói này − RTT gói trước|. Gọi video cần jitter thấp vì hình và tiếng phải tới đều.

Kết quả đáng chú ý: ở lượt base, jitter khi có tải vẫn thấp (1,4 ms) dù RTT rất cao. Lý do: hàng đợi *luôn đầy*, nên gói nào cũng chờ một khoảng gần bằng nhau. RTT cao nhưng đều. Jitter chỉ tăng vọt trong khoảng 2 giây hàng đợi đang dồn lên.

### 2.5. Mất gói

Khi hàng đợi đầy, router bỏ gói tới sau. Trong đề tài:

- **Gói tải bị mất khoảng 20%** ở lượt base và short: gửi 12, server nhận 9,6 Mbit/s.
- **Client không mất gói nào.** Hàng đợi giới hạn theo *byte*: khi gần đầy, gói 1000 byte không còn chỗ nên bị bỏ, còn truy vấn vài chục byte của client vẫn lọt vào, nhưng phải chờ sau cả hàng.

**Vì sao server nhận 9,6 mà không phải 10 Mbit/s?** Giới hạn 10 Mbit/s tính trên cả gói gồm tiêu đề (Ethernet 14 + IP 20 + UDP 8 = 42 byte), còn server chỉ đếm phần dữ liệu 1000 byte: 10 × 1000 / 1042 ≈ 9,6.

---

## 3. Tắc nghẽn và hàng đợi (Hình 2.2)

Mỗi cổng ra của router có một hàng đợi kiểu **FIFO** (vào trước ra trước). Khi lưu lượng vào lớn hơn băng thông ra, phần dư dồn lại trong hàng đợi. Giống trạm thu phí: xe tới nhanh hơn tốc độ thu phí thì hàng dài ra.

**Thời gian chờ khi hàng đầy** = dung lượng hàng đợi / băng thông:

```
500 KB × 1000 × 8 bit  /  10 000 000 bit/giây  =  0,4 giây  =  400 ms
```

Vì vậy RTT khi có tải ≈ RTT lúc rảnh + 400 ms:

| Lượt | RTT lúc rảnh | + xếp hàng | RTT có tải đo được |
|---|---|---|---|
| base | 43,9 | ≈ 400 | 455,9 ms |
| short | 22,4 | ≈ 400 | 421,6 ms |
| balance | 32,6 | 0 | 32,9 ms |

**Hàng đợi đầy mất bao lâu?** Vào khoảng 12,5 Mbit/s (tính cả tiêu đề), ra 10 Mbit/s, dư 2,5 Mbit/s ≈ 310 KB mỗi giây. Hàng 500 KB đầy sau chưa tới 2 giây. Đó là đoạn dốc đứng ở giây 15 đến 17 trên Hình 4.4.

**Vì sao chỉ có chiều đi bị tắc?** Gói tải không có trả lời, nên chiều về chỉ có vài trả lời nhỏ cho client. Điểm tắc là cổng ra của R1 trên đường được chọn.

**Vì sao tải 12 Mbit/s?** Phải lớn hơn một đường (10) để gây tắc khi dồn vào một đường, và nhỏ hơn hai đường (20) để hết tắc khi chia ra. Khi chia, mỗi đường chở khoảng 6 đến 7 Mbit/s, dưới 10, nên hàng đợi luôn rỗng.

---

## 4. Định tuyến và chia tải

### 4.1. Định tuyến tĩnh

Đường đi được người quản trị ghi thẳng vào bảng định tuyến bằng lệnh `ip route`, router không tự tìm đường. Ba lượt chỉ khác nhau một dòng trên R1 (R3 tương tự cho chiều về), xem [lab/r1.sh](lab/r1.sh):

```
base:     ip route replace 10.0.3.0/24 via 10.0.12.2                      # gửi cho R2
short:    ip route replace 10.0.3.0/24 via 10.0.13.3                      # gửi thẳng R3
balance:  ip route replace 10.0.3.0/24 nexthop via 10.0.12.2 weight 1 \
                                       nexthop via 10.0.13.3 weight 1     # cả hai
```

### 4.2. ECMP: chia tải theo luồng (Hình 2.3)

ECMP (Equal-Cost Multi-Path) là khi bảng định tuyến có nhiều đường ngang giá tới cùng một đích. Router chọn đường cho từng gói như sau:

1. Lấy 5 giá trị trong tiêu đề gói: IP nguồn, IP đích, cổng nguồn, cổng đích, giao thức.
2. Đưa qua **hàm băm** (hash), ra một con số.
3. Con số đó quyết định gói đi đường nào.

Hai hệ quả:

- **Gói cùng luồng luôn đi cùng đường**, vì 5 giá trị giống nhau cho ra cùng kết quả băm. Nhờ vậy gói không tới đích sai thứ tự.
- **Luồng khác nhau có thể đi đường khác nhau.** Đây là lý do loadgen phải tạo 32 luồng (32 cổng nguồn khác nhau). Một luồng duy nhất thì không chia được.

Hàm băm chia theo kiểu "ngẫu nhiên", nên càng nhiều luồng càng đều. Với 8 luồng từng bị lệch 6/2. Với 32 luồng, kết quả đo là khoảng 6,7 và 5,9 Mbit/s.

Trên Linux, `net.ipv4.fib_multipath_hash_policy=1` bật chế độ băm theo cả cổng. Mặc định (0) chỉ băm theo IP, khi đó 32 luồng cùng IP nguồn và đích sẽ dồn hết vào một đường.

---

## 5. Công cụ dùng trong đề tài

| Công cụ | Là gì | Dùng để |
|---|---|---|
| EVE-NG | Nền tảng giả lập mạng, chạy nhiều máy ảo và nối dây giữa chúng qua giao diện web | Dựng lab `net-perf` gồm 6 node |
| Alpine Linux | Bản Linux rất nhẹ | Hệ điều hành của cả 6 node |
| `ip` (iproute2) | Lệnh cấu hình địa chỉ và bảng định tuyến | Đặt IP, đổi đường đi theo lượt |
| `tc netem` | Giả lập độ trễ trên card mạng | Thêm 10 ms cho mỗi đoạn dây |
| `tc tbf` | Token Bucket Filter, giới hạn tốc độ | Băng thông 10 Mbit/s, hàng đợi tối đa 400 ms |
| Socket UDP trong C | Giao diện lập trình để gửi nhận gói | Viết `client`, `server`, `loadgen` |
| gnuplot | Vẽ biểu đồ từ tệp CSV | Sinh các Hình 4.4 đến 4.8 |
| Network namespace | Tạo nhiều "máy" ảo ngay trong một nhân Linux | Mini-lab dự phòng, không cần EVE |

**Vì sao phải giả lập 10 ms?** Các máy ảo nằm chung một laptop, gói đi giữa chúng chưa tới 1 ms. Không có 10 ms giả lập thì chênh lệch giữa đường dài và đường ngắn nhỏ hơn cả sai số đo.

**Ba chương trình đo:**

- `server`: trả lời truy vấn của client, đếm số byte nhận được mỗi giây.
- `client`: gửi 20 truy vấn mỗi giây, mỗi truy vấn có số thứ tự. Ghi giờ gửi, khi có trả lời thì lấy giờ nhận trừ giờ gửi ra RTT.
- `loadgen`: gửi 1500 gói × 1000 byte mỗi giây qua 32 luồng, không cần trả lời.

---

## 6. Cách đọc các hình kết quả

**Hình 4.4 (RTT ba lượt)**, hình quan trọng nhất:

- Trục ngang là thời gian trong lượt (0 đến 60 giây). Trục dọc là RTT (ms).
- Trước giây 15: cả ba đường nằm sát đáy, mạng rảnh.
- Giây 15 đến 17: đường đỏ (base) và cam (short) dựng đứng. Đây là lúc hàng đợi đang đầy dần.
- Sau giây 17: đỏ và cam nằm ngang ở khoảng 450 và 420 ms. Hàng đợi đã đầy, không tăng thêm được nữa nên RTT đứng yên.
- Đường xanh (balance) nằm ngang sát đáy suốt 60 giây: không có hàng chờ.
- Khoảng cách giữa đỏ và cam (khoảng 30 ms) chính là lợi ích của đường ngắn. Khoảng cách giữa cam và xanh (khoảng 390 ms) là lợi ích của chia tải.

**Hình 4.5 (phóng to dưới 80 ms):** Hình 4.4 có trục dọc tới 500 nên ba đường lúc rảnh dính vào nhau. Hình này phóng to để thấy rõ 44, 22 và 33 ms.

**Hình jitter:** có một gai nhọn ở giây 15 đến 17 của base và short (hàng đợi đang dồn), sau đó thấp trở lại.

**Hình thông lượng:** base và short bị chặn ở 9,6 Mbit/s, balance đạt 12.

**Hình lưu lượng từng đường:** base chỉ có đường dài chạy kín 10 Mbit/s, short chỉ có đường ngắn, balance có hai đường cùng ở mức 6 đến 7.

**Con số 93%:**

```
(455,9 − 32,9) / 455,9 × 100 ≈ 92,8%
```

---

## 7. Bản đồ báo cáo

| Chương | Nội dung | Kiến thức cần ở tài liệu này |
|---|---|---|
| 1. Tổng quan | Lý do chọn đề tài, mục tiêu, phạm vi | Tóm tắt đầu trang |
| 2. Cơ sở lý thuyết | Chỉ số hiệu năng, hàng đợi, ECMP, công cụ | Mục 1 đến 5 |
| 3. Phân tích | Bài toán, điều kiện thực nghiệm, ba kịch bản, tiêu chí đánh giá | Mục 2.3, 3, 4 |
| 4. Thiết kế và hiện thực | Sơ đồ, IP, lab EVE-NG, chương trình đo, kết quả | Mục 5, 6 và [HUONG-DAN-DO-DAC.md](HUONG-DAN-DO-DAC.md) |
| 5. Kết luận | Kết quả đạt được, hạn chế, hướng phát triển | Mục 8 |

---

## 8. Hạn chế cần nói được

1. **Định tuyến tĩnh:** router không tự biết đường nào đang tắc. Hướng phát triển là định tuyến động (OSPF) hoặc tự đo rồi chọn.
2. **Chia theo luồng:** một luồng lớn đơn lẻ không chia được, ít luồng thì chia lệch.
3. **Hai đường cùng băng thông:** nếu khác nhau phải đặt `weight` tương ứng.
4. **Tải là UDP tốc độ cố định**, chưa mô phỏng TCP tự điều chỉnh.
5. **Môi trường ảo:** con số tuyệt đối sẽ khác trên thiết bị thật, nhưng xu hướng so sánh vẫn đúng.

---

## 9. Tự kiểm tra

Nếu trả lời trôi chảy các câu dưới đây là bạn đã hiểu báo cáo. Đáp án đều nằm ở các mục trên, các câu hỏi hội đồng hay gặp có thêm ở cuối [KICH-BAN-DEMO.md](KICH-BAN-DEMO.md).

1. Vì sao RTT lúc rảnh của base là khoảng 40 ms còn short là 20 ms? (mục 2.3)
2. Con số 400 ms từ đâu ra? (mục 3)
3. Vì sao đường ngắn vẫn chậm khi có tải? (mục 3)
4. Vì sao RTT ở balance lúc rảnh lại là 33 ms, nằm giữa hai đường? (mục 2.3)
5. Vì sao loadgen phải dùng 32 luồng? (mục 4.2)
6. Vì sao client không mất gói dù hàng đợi đầy? (mục 2.5)
7. Vì sao server chỉ nhận 9,6 Mbit/s ở base và short? (mục 2.5)
8. Vì sao jitter thấp dù RTT tới 450 ms? (mục 2.4)
9. Vì sao dùng UDP mà không dùng TCP? (mục 1)
10. Vì sao đo RTT thay vì độ trễ một chiều? (mục 2.3)
