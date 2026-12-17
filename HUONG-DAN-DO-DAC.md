# Hướng dẫn đo đạc

Tài liệu này chỉ cách đo từ đầu đến cuối: đo cái gì, ở đâu, chạy lệnh nào, đọc số liệu ra sao và kiểm tra kết quả có đúng không. Kiến thức nền (RTT, jitter, hàng đợi, ECMP) nằm ở [KIEN-THUC-NEN.md](KIEN-THUC-NEN.md).

Mọi lệnh chạy **bên trong máy ảo EVE-NG**, tại thư mục `/root/onejack`. Nếu chưa dựng lab, làm mục 4 của [README.md](README.md) trước.

---

## 1. Đo cái gì, ở đâu

| Đại lượng | Đo ở node | Chương trình đo | Cách đo |
|---|---|---|---|
| RTT, jitter, mất gói | Client | [src/client.c](src/client.c), [src/stats.c](src/stats.c) | Ghi giờ gửi từng truy vấn, lấy giờ nhận trả lời trừ đi |
| Thông lượng nhận được | Server | [src/server.c](src/server.c) | Cộng số byte nhận được trong mỗi giây |
| Lưu lượng trên từng đường | R1 | [scripts/linkmon.sh](scripts/linkmon.sh) | Đọc bộ đếm byte gửi ra của card `eth2` (đường dài) và `eth3` (đường ngắn) mỗi giây, lấy hiệu |
| Đường đi đang dùng | R1 | `ip route` | Ghi lại bảng định tuyến ở đầu lượt |

Một lượt đo dài 60 giây và diễn ra như sau:

```
giây 0            giây 15                               giây 60
  |-- mạng rảnh ----|----------- có tải 12 Mbit/s ---------|
  client gửi 20 truy vấn/giây suốt cả lượt
                    loadgen bắt đầu gửi
```

Nhờ vậy một lượt cho cả hai số: RTT lúc rảnh và RTT lúc có tải.

---

## 2. Chuẩn bị

```
ssh root@<EVE_IP>
cd /root/onejack
scripts/lab-up.sh
```

`lab-up.sh` bật 6 node, chép chương trình và cấu hình vào từng node, rồi kiểm tra. Mất khoảng 40 giây và **phải in `SẴN SÀNG`** mới đo tiếp. Chạy lại lệnh này mỗi lần bật máy ảo EVE.

---

## 3. Đo

### Cách 1: có màn hình theo dõi (dùng khi demo)

```
scripts/tmux-demo.sh base        # mọi lưu lượng đi đường dài
scripts/tmux-demo.sh short       # mọi lưu lượng đi đường ngắn
scripts/tmux-demo.sh balance     # chia tải ra hai đường
```

Mỗi lệnh chạy 60 giây. Xong một lượt thì gõ `exit` rồi chạy lượt tiếp. Màn hình chia 4 ô:

| Ô | Hiển thị | Cần nhìn gì |
|---|---|---|
| Trên trái | RTT, jitter, mất gói của client mỗi giây | RTT trước và sau giây 15 |
| Dưới trái | Lưu lượng R1 gửi ra đường dài và đường ngắn | Đường nào đang chở tải, có vượt 10 Mbit/s không |
| Trên phải | Thông lượng server nhận được | Có đủ 12 Mbit/s không |
| Dưới phải | Tiến trình: đường đi đang dùng, lúc bắt đầu tải | Dòng `BẮT ĐẦU TẢI NẶNG` |

### Cách 2: chạy một lèo cả ba lượt (dùng khi lấy số liệu)

```
scripts/run-all.sh
```

Chạy base, short, balance liên tiếp (khoảng 3,5 phút) rồi tự vẽ biểu đồ và in bảng so sánh.

### Cách 3: chạy lại riêng một lượt, không có màn hình

```
LAB=eve scripts/demo.sh balance
```

Lưu ý: `demo.sh` và `reset.sh` gọi trực tiếp thì mặc định là mini-lab (`LAB=netns`), nên trên EVE phải thêm `LAB=eve` ở đầu. `tmux-demo.sh`, `run-all.sh` và `lab-up.sh` đã mặc định là EVE.

### Một lượt đo làm những gì

[scripts/demo.sh](scripts/demo.sh) tự làm các bước sau, bạn không cần gõ tay:

1. Dừng mọi chương trình đo của lượt trước.
2. Cấu hình lại R1, R2, R3 theo lượt (`sh r1.sh long|short|balance`), ghi lại bảng định tuyến của R1.
3. Bật `server` trên Server, `linkmon.sh` trên R1, `client` trên Client.
4. Chờ 15 giây, bật `loadgen` trên Loadgen, chạy 45 giây.
5. Chờ client chạy đủ 60 giây, dừng tất cả, thu số liệu về `results/`.

---

## 4. Số liệu thu được

Mỗi lượt sinh ra các tệp trong `results/` (`<lượt>` là `base`, `short` hoặc `balance`):

| Tệp | Nội dung |
|---|---|
| `client_<lượt>.csv` | Số liệu của client theo từng giây, **tệp chính** |
| `server_<lượt>.csv` | Thông lượng server nhận được theo từng giây |
| `link_<lượt>.csv` | Byte R1 gửi ra mỗi đường theo từng giây |
| `events_<lượt>.log` | Mốc thời gian: đường đi đang dùng, lúc bắt đầu tải, lúc kết thúc |
| `client_<lượt>.log`, `server_<lượt>.log`, `loadgen_<lượt>.log` | Dòng chữ các chương trình in ra, để tra khi có lỗi |

Bộ số liệu dùng trong báo cáo được giữ ở [results/eve/](results/eve/). `run-all.sh` ghi vào `results/`, **không đè** lên `results/eve/`.

### client_<lượt>.csv

```
t,sent,recv,loss_pct,rtt_avg_ms,jitter_ms
14,20,20,0.0,43.40,0.59
15,20,20,0.0,43.44,0.69
16,20,16,0.0,127.15,11.09      <- tải vừa bắt đầu, hàng đợi đang dồn
17,20,16,0.0,328.09,12.59
18,20,19,0.0,451.93,3.87
19,20,20,0.0,451.63,1.18       <- hàng đợi đã đầy, RTT đứng yên
```

| Cột | Ý nghĩa |
|---|---|
| `t` | Giây thứ mấy trong lượt |
| `sent`, `recv` | Số truy vấn gửi đi và số trả lời nhận được trong giây đó |
| `loss_pct` | Tỷ lệ mất gói (%). Truy vấn quá 1 giây chưa có trả lời thì tính là mất |
| `rtt_avg_ms` | RTT trung bình của các trả lời nhận trong giây đó |
| `jitter_ms` | Trung bình độ lệch RTT giữa hai trả lời liên tiếp |

Ở giây 16 và 17, `recv` là 16 nhưng `loss_pct` vẫn 0: các trả lời còn thiếu chưa mất, chúng đang trên đường về và được tính vào giây sau, vì RTT lúc này đã lên vài trăm mili giây.

### server_<lượt>.csv

```
t,recv_pkts,recv_mbit
15,20,0.002          <- chỉ có 20 truy vấn của client
16,1154,9.114        <- tải bắt đầu
17,1215,9.594
```

`recv_mbit` là thông lượng tính trên phần dữ liệu của gói (không tính tiêu đề).

### link_<lượt>.csv

```
t,eth2,eth3
18,832558,734708
```

Đơn vị là **byte/giây**. Đổi sang Mbit/s: nhân 8 rồi chia 1 000 000. Ví dụ trên: `eth2` = 6,66 Mbit/s (đường dài), `eth3` = 5,88 Mbit/s (đường ngắn).

---

## 5. Tính kết quả và vẽ biểu đồ

```
scripts/plot.sh                # dùng số liệu trong results/
scripts/plot.sh results/eve    # dùng bộ số liệu của báo cáo
```

Lệnh in bảng so sánh và sinh 5 biểu đồ trong cùng thư mục: `rtt.png`, `rtt_low.png`, `jitter.png`, `throughput.png`, `paths.png` (tương ứng Hình 4.4 đến 4.8 của báo cáo). Lấy về máy thật:

```
scp root@<EVE_IP>:/root/onejack/results/*.png .
```

### Cách tính trung bình

| Giá trị | Lấy trung bình các giây | Lý do |
|---|---|---|
| Lúc chưa tải | 2 đến 14 | Bỏ giây 1 vì chương trình vừa khởi động |
| Lúc có tải | 17 đến 59 | Bỏ giây 16 vì hàng đợi đang dồn lên, bỏ giây 60 vì tải dừng giữa chừng |

Tự tính lại để kiểm tra một con số trong bảng, ví dụ RTT có tải của base (cột 5 của tệp client):

```
awk -F, 'NR > 1 && $1 > 16 && $1 < 60 { s += $5; n++ } END { print s / n }' results/eve/client_base.csv
```

Kết quả là 455,85, khớp với 455,9 ms trong báo cáo. Đổi `$5` thành `$6` để tính jitter, đổi tệp và cột để tính các giá trị khác.

Mức giảm độ trễ so với base:

```
(RTT có tải của base − RTT có tải của balance) / RTT có tải của base × 100
= (455,9 − 32,9) / 455,9 × 100 ≈ 92,8%
```

---

## 6. Kiểm tra kết quả có hợp lý không

Sau khi đo, đối chiếu với giá trị tính tay. Lệch nhiều là có vấn đề (xem mục 9).

| Kiểm tra | Giá trị mong đợi | Vì sao |
|---|---|---|
| RTT chưa tải, base | khoảng 40 đến 45 ms | 4 lần qua đoạn dây 10 ms |
| RTT chưa tải, short | khoảng 20 đến 23 ms | 2 lần qua đoạn dây 10 ms |
| RTT chưa tải, balance | 22, 33 hoặc 44 ms | Tùy chiều đi và chiều về của client rơi vào đường nào |
| RTT có tải, base và short | RTT chưa tải + khoảng 400 ms | Hàng đợi 500 KB ở 10 Mbit/s |
| RTT có tải, balance | gần bằng lúc chưa tải | Không đường nào quá tải |
| Server nhận, base và short | khoảng 9,6 Mbit/s | Một đường chỉ chở được 10 Mbit/s tính cả tiêu đề |
| Server nhận, balance | 12,0 Mbit/s | Không mất gói tải |
| Lưu lượng từng đường, balance | mỗi đường dưới 10 Mbit/s | Nếu một đường chạm 10 là chia lệch |
| Mất gói của client | 0% | Truy vấn nhỏ vẫn lọt vào hàng đợi |

Hàm băm chia luồng dùng một giá trị ngẫu nhiên sinh lúc router khởi động, nên sau mỗi lần bật lại lab, tỷ lệ chia hai đường và RTT của lượt balance có thể khác đôi chút so với báo cáo. Miễn là mỗi đường dưới 10 Mbit/s thì kết luận không đổi.

---

## 7. Đo tay từng bước (để hiểu script làm gì)

Phần này không bắt buộc, nhưng làm một lần sẽ giúp bạn trả lời được câu "em đo bằng cách nào". Lệnh `scripts/node-run.sh <node> "<lệnh>"` chạy một lệnh trên một node qua SSH.

```
export LAB=eve          # để node-run.sh và reset.sh dùng lab EVE trong phiên này
```

**Xem R1 đang chọn đường nào:**

```
scripts/node-run.sh r1 "sh /root/r1.sh short"            # đổi R1 sang đường ngắn
scripts/node-run.sh r3 "sh /root/r3.sh short"            # đổi cả chiều về
scripts/node-run.sh r1 "ip route show 10.0.3.0/24"
```

**Đo RTT bằng `ping`:**

```
scripts/node-run.sh client "ping -c 5 10.0.3.10"
```

Đường dài cho khoảng 40 ms, đường ngắn khoảng 20 ms. Đây là cách nhanh nhất để thấy tác dụng của đường ngắn.

**Xem gói đi qua những router nào:**

```
scripts/node-run.sh client "traceroute -n 10.0.3.10"
```

Đường dài đi qua ba router R1, R2, R3 rồi tới server, đường ngắn không có R2.

**Xem hàng đợi của R1 khi đang có tải** (chạy trong lúc một lượt base đang ở giây 20 trở đi, từ một cửa sổ SSH khác):

```
scripts/node-run.sh r1 "tc -s qdisc show dev eth2"
```

Dòng của `tbf` có `backlog` là số byte đang nằm trong hàng đợi (gần 500 KB khi tắc) và `dropped` là số gói đã bị bỏ.

**Xem bộ đếm mà `linkmon.sh` dùng:**

```
scripts/node-run.sh r1 "cat /sys/class/net/eth2/statistics/tx_bytes"
```

Chạy hai lần cách nhau 1 giây rồi lấy hiệu là ra byte/giây.

**Tự chạy chương trình đo** (mở 3 cửa sổ SSH vào EVE, mỗi cửa sổ đều `cd /root/onejack` và `export LAB=eve`):

```
# cửa sổ 1: server
scripts/node-run.sh server "/root/server"

# cửa sổ 2: client đo 30 giây
scripts/node-run.sh client "/root/client -s 10.0.3.10 -r 20 -d 30"

# cửa sổ 3: sau vài giây, bật tải 12 Mbit/s trong 15 giây
scripts/node-run.sh loadgen "/root/loadgen -s 10.0.3.10 -r 1500 -l 1000 -f 32 -d 15"
```

Cửa sổ 2 sẽ in RTT tăng vọt khi tải bật và giảm lại khi tải tắt. Xong thì dọn dẹp:

```
scripts/reset.sh
```

Các lệnh trong mục này được viết theo mã nguồn và cấu hình của lab, mình chưa chạy thử từng lệnh trên máy bạn. Nếu lệnh nào báo lỗi, phần đo chính ở mục 3 không bị ảnh hưởng.

---

## 8. Đổi thông số thí nghiệm

Thông số nằm ở đầu [scripts/demo.sh](scripts/demo.sh):

| Biến | Mặc định | Ý nghĩa |
|---|---|---|
| `DURATION` | 60 | Thời gian một lượt (giây) |
| `LOAD_AT` | 15 | Giây bắt đầu có tải |
| `CLIENT_RATE` | 20 | Số truy vấn mỗi giây của client |
| `LOAD_RATE` | 1500 | Số gói mỗi giây của loadgen |
| `LOAD_SIZE` | 1000 | Kích thước gói tải (byte) |
| `LOAD_FLOWS` | 32 | Số luồng tải |

Tải (Mbit/s) = `LOAD_RATE` × `LOAD_SIZE` × 8 / 1 000 000. Nếu đổi `DURATION` hoặc `LOAD_AT`, sửa cả hai biến cùng tên ở đầu [scripts/plot.sh](scripts/plot.sh), nếu không trung bình sẽ tính sai khoảng thời gian.

Độ trễ và băng thông của đoạn dây đặt bằng biến `LINK_DELAY` (mặc định `10ms`) và `LINK_RATE` (mặc định `10mbit`) trong `lab/r1.sh`, `r2.sh`, `r3.sh`.

Vài thí nghiệm nên thử để hiểu sâu hơn:

- `LOAD_FLOWS=1`: ở lượt balance, tải dồn hết vào một đường và RTT lại tăng vọt. Chứng minh chia tải là theo luồng.
- `LOAD_RATE=1000` (8 Mbit/s): tải dưới băng thông một đường, cả ba lượt đều không tắc.
- `LOAD_RATE=2700` (21,6 Mbit/s): tải vượt cả hai đường cộng lại, balance cũng tắc.

Số liệu trong báo cáo dùng thông số mặc định. Thử xong nhớ trả lại như cũ.

---

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| `lab-up.sh` không in `SẴN SÀNG` | Node chưa khởi động xong hoặc máy ảo EVE thiếu RAM. Chờ một phút rồi chạy lại |
| Lệnh báo không mở được network namespace hoặc không thấy node | Quên `LAB=eve` khi gọi `demo.sh`, `reset.sh` hoặc `node-run.sh` |
| RTT chưa tải chỉ vài ms | Router chưa được cấu hình `tc`. Chạy lại `scripts/lab-up.sh` |
| RTT có tải của balance vẫn cao | Xem `link_balance.csv`: nếu một đường gần 10 Mbit/s thì chia lệch. Kiểm tra `LOAD_FLOWS` còn là 32 không |
| Tệp CSV rỗng | Lượt trước chưa dừng hẳn. Chạy `LAB=eve scripts/reset.sh` rồi đo lại |
| `plot.sh` báo thiếu `client_base.csv` | Chưa chạy lượt base, hoặc chỉ sai thư mục |
| Không có `gnuplot` | `apt-get install -y gnuplot-nox` trong máy ảo EVE |

---

## 10. Không có EVE: mini-lab bằng network namespace

Cùng mô hình, cùng script, chạy trên một máy Ubuntu bất kỳ, không cần máy ảo:

```
make
sudo lab/netns-up.sh
sudo LAB=netns scripts/lab-up.sh
sudo LAB=netns scripts/run-all.sh
sudo lab/netns-down.sh
```

Kết quả cho cùng xu hướng, con số có thể lệch vài mili giây so với EVE.

---

## 11. Trình bày cách đo trong một phút

> Em đo trên một mô hình 6 node. Client gửi 20 truy vấn nhỏ mỗi giây tới server, ghi giờ gửi và giờ nhận trả lời để tính RTT, jitter và mất gói. Mỗi lượt 60 giây: 15 giây đầu mạng rảnh, sau đó loadgen gửi 12 Mbit/s, lớn hơn băng thông 10 Mbit/s của một đường. Cùng lúc, server đếm thông lượng nhận được và R1 đếm lưu lượng gửi ra từng đường. Em chạy ba lượt, chỉ thay bảng định tuyến của R1 và R3, mọi thông số khác giữ nguyên, rồi so sánh RTT trung bình lúc rảnh và lúc có tải.
