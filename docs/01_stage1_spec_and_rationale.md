# Báo cáo Giai đoạn 1: Đặt vấn đề, Cơ sở Lý thuyết & Thông số Thiết kế

---

## 1. Đặt vấn đề & Mục tiêu (Motivation)

### 1.1. Bối cảnh bài toán
Trong các hệ thống xử lý tín hiệu số (DSP) và truyền thông số (Digital Communications), tín hiệu thu được từ kênh truyền luôn bị lẫn nhiễu tần số cao. Bộ lọc số đáp ứng xung hữu hạn (**FIR — Finite Impulse Response**) được dùng để loại bỏ nhiễu ngoài băng thông với phương trình sai phân:
$$y[n] = \sum_{k=0}^{N-1} h[k] \cdot x[n-k] = h[0]x[n] + h[1]x[n-1] + \dots + h[N-1]x[n-N+1]$$

Trên phần mềm (MATLAB, Python), phép tính này chạy tuần tự trên CPU bằng chuẩn số thực **IEEE 754 Floating-Point**. Dù dễ lập trình, cách làm này có hai hạn chế lớn khi đưa xuống phần cứng vi mạch (FPGA/ASIC):
1. **Chi phí phần cứng của Floating-Point:** Mỗi số IEEE 754 `float32` gồm 3 trường (`1 bit dấu + 8 bit mũ + 23 bit định trị`). Chỉ riêng một phép cộng hai số thực đòi hỏi phần cứng phải tách trường, so sánh số mũ, dịch bit căn chỉnh dấu phẩy, cộng, chuẩn hóa lại và làm tròn — tiêu tốn rất nhiều cổng logic (LUTs), năng lượng và gây trễ lớn.
2. **Tốc độ xử lý tuần tự:** CPU tính từng phép nhân-cộng lần lượt qua nhiều chu kỳ lệnh để ra được một mẫu $y[n]$, khó đáp ứng tốc độ dòng dữ liệu liên tục (real-time high-throughput).

### 1.2. Mục tiêu đồ án
Thiết kế lõi tăng tốc phần cứng cho bộ lọc FIR $N$-tap bằng Verilog HDL hướng tới mục tiêu **tối ưu diện tích và thông lượng (High-Throughput)**:
- Thay thế Floating-Point bằng số học **Fixed-Point (Dấu phẩy tĩnh)** chạy hoàn toàn trên bộ cộng/nhân số nguyên bù 2.
- Áp dụng **Song song hóa không gian** (nhân song song $N$ nhánh cùng lúc) kết hợp **Đường ống (Pipelining)** để xuất ra **1 mẫu kết quả trên mỗi chu kỳ clock** ở tần số $F_{max}$ cao.

---

## 2. Cơ sở Lý thuyết (Theoretical Background)

*(Mục này trình bày ngắn gọn các nền tảng toán học và phần cứng dùng làm cơ sở để lựa chọn thông số thiết kế ở Mục 3).*

### 2.1. Biểu diễn số có dấu Bù 2 (Two's Complement) & Mở rộng dấu
Mạch số biểu diễn số nguyên có dấu $W$-bit $b_{W-1}b_{W-2}\dots b_0$ theo quy ước Bù 2:
- Bit cao nhất (MSB, $b_{W-1}$) **vừa làm bit dấu vừa mang trọng số âm** $-2^{W-1}$ (`0` là không âm, `1` là âm).
- Các bit còn lại mang trọng số dương $2^i$.
- **Mở rộng dấu (Sign Extension):** Khi đưa một số từ thanh ghi nhỏ sang thanh ghi lớn hơn (ví dụ 8-bit $\to$ 16-bit), bit MSB được nhân bản sang trái để giữ nguyên giá trị số học (số dương bù thêm `0`, số âm bù thêm `1`).

### 2.2. Số học Fixed-Point (Dấu phẩy tĩnh $Q_{m.n}$)
Phần cứng không hiểu dấu phẩy `.`, nên kỹ sư quy ước **cố định vị trí dấu phẩy ảo** ngay trong dãy $W$ bit nguyên:
- **Quy ước ký hiệu trong tài liệu này:** Ký hiệu **$Q_{m.n}$** có tổng độ rộng $W = m + n$ bit (trong đó $m$ bit bên trái dấu phẩy ảo đã **bao gồm bit dấu MSB**, và $n$ bit bên phải dấu phẩy ảo). *(Lưu ý: theo quy ước ARM/Project F; một số tài liệu của TI/MATLAB tách riêng bit dấu nên gọi $Q_{1.15}$ là `Q0.15` hoặc `Q15`).*
- **Trọng số từng bit:** Giống hệ thập phân dùng $10^{-1}, 10^{-2}$, các bit bên phải dấu phẩy trong hệ nhị phân mang trọng số giảm một nửa: $2^{-1} = 0.5$, $2^{-2} = 0.25, \dots$, bit cuối cùng là $1\text{ LSB} = 2^{-n}$.
- **Khoảng giá trị (Dynamic Range) và Độ phân giải (Resolution):**
  $$\text{Dải giá trị} = \left[ -2^{m-1}, \; +2^{m-1} - 2^{-n} \right], \qquad \text{Độ phân giải (1 LSB)} = 2^{-n}$$
- **Chuyển đổi thực $\leftrightarrow$ nguyên (Scaling $2^n$):** Để khử mẫu số chung $2^n$ của $n$ bit thập phân, ta nhân số thực $v$ với hệ số phóng đại $2^n$ (tức dịch dấu phẩy ảo sang phải $n$ bước):
  $$V_{\text{int}} = \text{round}(v \times 2^n)$$
  Lý do bắt buộc chọn lũy thừa của 2 ($2^n$) thay vì hệ số thập phân (như $10^4$) là để khi thu nhỏ lại ở ngõ ra, phần cứng chỉ việc **dịch bit sang phải (`>>> n`)**, không tốn mạch chia phần cứng.

### 2.3. Tỷ số Tín hiệu trên Nhiễu lượng tử (SQNR)
Khi làm tròn một số thực liên tục về lưới rời rạc $N$-bit (bước nhảy $\Delta = 2^{-(N-1)}$), sai số làm tròn tạo ra nhiễu lượng tử phân bố đều trong $[-\Delta/2, +\Delta/2]$. Đối với tín hiệu hình sin toàn dải (Full-Scale), tỷ số công suất tín hiệu trên nhiễu lượng tử lý thuyết là:
$$\text{SQNR} \approx 6.02 N + 1.76\text{ (dB)}$$
Công thức này cho thấy **cứ tăng thêm 1 bit dữ liệu thì chất lượng tín hiệu cải thiện khoảng $6\text{ dB}$**:
- Với $N = 8\text{ bit}$: $\text{SQNR} \approx 49.9\text{ dB}$.
- Với $N = 16\text{ bit}$: $\text{SQNR} \approx 98.1\text{ dB}$.

### 2.4. Bộ lọc số FIR & Đáp ứng xung $h[k]$
- **Đáp ứng xung $h[n]$ và hệ số $h[k]$:** Dãy đáp ứng xung $h[0], h[1], \dots, h[N-1]$ chính là $N$ hệ số nhân trong phương trình tích chập (đổi tên biến chạy thành $k$ để tránh trùng biến thời gian $n$ của $y[n]$).
- **Thiết kế bằng phương pháp Cửa sổ (Window Method):** Với tần số góc cắt chuẩn hóa $\omega_c = 2\pi \frac{f_c}{f_s}$ và tâm đối xứng $M = \frac{N-1}{2}$, đáp ứng xung lý tưởng (hàm $\text{sinc}$) được nhân với hàm cửa sổ Hamming $w[k]$ để giảm gợn sóng dải chắn:
  $$h[k] = \frac{\sin\big(\omega_c (k - M)\big)}{\pi (k - M)} \cdot w[k]$$
- **Chuẩn hóa độ lợi DC ($\sum h[k] = 1$):** Với tín hiệu một chiều $x[n] = 1$ ($0\text{ Hz}$), ngõ ra là $y[n] = \sum h[k]$. Để tín hiệu trong dải thông không bị thay đổi biên độ (độ lợi $= 1 \Leftrightarrow 20\log_{10}(1) = 0\text{ dB}$), tổng đại số các hệ số được chuẩn hóa bằng $1$. *(Lưu ý: do hàm $\text{sinc}$ có các thùy phụ mang giá trị âm, tổng trị tuyệt đối $\sum |h[k]|$ có thể lớn hơn $1$ một chút).*
- **Phân biệt tác động của Số bit vs Số taps:**
  - **Số bit ($W$):** Quyết định độ mịn biểu diễn từng con số (giảm nhiễu lượng tử SQNR).
  - **Số taps ($N$):** Quyết định độ dốc dải chuyển tiếp (Transition Band) và độ suy giảm dải chắn. Tăng số taps giúp lọc nhiễu sát tần số cắt tốt hơn nhưng làm tăng **độ trễ nhóm** $\frac{N-1}{2}$ mẫu và tăng số bộ nhân/cộng phần cứng (không làm thay đổi tần số lấy mẫu $f_s$).

### 2.5. Kiến trúc Đường ống (Pipelining) & Cây cộng nhị phân
- **Critical Path (Đường trễ dài nhất):** Trong mạch đồng bộ, tần số clock tối đa $F_{max}$ bị giới hạn bởi đường truyền tín hiệu tổ hợp dài nhất nằm giữa hai thanh ghi Flip-Flop.
- **Độ trễ (Latency) vs Thông lượng (Throughput):**
  - **Latency (Độ trễ):** Thời gian chờ để **1 mẫu đầu tiên** đi xuyên qua toàn bộ đường ống từ đầu vào đến đầu ra (tính bằng số chu kỳ clock, ví dụ: 5 chu kỳ).
  - **Throughput (Thông lượng):** Tốc độ xuất kết quả trung bình trên một đơn vị thời gian (số mẫu đầu ra thu được mỗi chu kỳ clock hoặc mỗi giây, tính bằng Samples/second).
- **Pipelining (Đường ống hóa):** Chèn các tầng thanh ghi trung gian để cắt một đường trễ dài thành nhiều đoạn ngắn. Nhờ đó $F_{max}$ tăng cao; hệ thống chịu một **Latency** ban đầu bằng số tầng thanh ghi, nhưng khi đường ống đã đầy, các tầng xử lý gối đầu song song giúp đạt **Throughput** tối đa **1 mẫu kết quả / chu kỳ clock** (ví dụ ở clock $100\text{ MHz}$, thông lượng đạt $100\text{ triệu mẫu/giây}$).
- **Cây cộng nhị phân (Binary Adder Tree):** Thay vì cộng $N$ số nối đuôi nhau theo hàng ngang (tín hiệu đi qua $N-1$ bộ cộng nối tiếp), ta ghép đôi thành cây nhị phân có độ sâu **$\lceil \log_2 N \rceil$ tầng** — giữ nguyên tổng số bộ cộng là $N-1$ nhưng giảm độ sâu logic từ $O(N)$ xuống $O(\log_2 N)$.

---

## 3. Lựa chọn Thông số Thiết kế (Specifications & Rationale)

| Thông số | Giá trị chọn | Cơ sở lựa chọn (liên kết với Mục 2) |
| :--- | :--- | :--- |
| **Nền tảng mục tiêu** | Intel Cyclone V (Kit DE10) | *(Sẽ bổ sung thông số chi tiết ALMs, DSP blocks từ Datasheet ở Giai đoạn 3)*. |
| **Độ rộng dữ liệu ($W$)** | **16-bit Signed** | Đạt $\text{SQNR} \approx 98\text{ dB}$ (cao hơn hẳn 8-bit $\sim 50\text{ dB}$), đồng thời vừa khít khối nhân cứng **18×18-bit DSP Block** trên FPGA Cyclone V (không phải ghép nhiều DSP block như 32-bit). |
| **Định dạng số** | **$Q_{1.15}$** | Tín hiệu thu được chuẩn hóa Full-Scale về $[-1, +1)$ và hệ số lọc Low-pass có giá trị tuyệt đối $< 1$. Chỉ cần $m = 1$ bit dấu/nguyên (dải $[-1.0, +0.99997]$), dành tối đa $n = 15$ bit thập phân (hệ số phóng đại $2^{15} = 32,768$) để cực tiểu hóa sai số lượng tử. |
| **Số taps ($N$)** | **16 taps** (bậc 15) | $N = 16 = 2^4$ tạo Cây cộng nhị phân cân đối hoàn hảo qua đúng **4 tầng** ($16 \to 8 \to 4 \to 2 \to 1$), không bị dư nhánh lẻ phải chèn thanh ghi đệm, đồng thời đủ độ dốc tách nhiễu $15\text{ kHz}$ khỏi tín hiệu $1\text{ kHz}$. |
| **Tần số chuẩn hóa** | $f_c / f_s = 1/12$<br>*(Quy ước $f_s = 48\text{ kHz}, f_c = 4\text{ kHz}$)* | Phần cứng Verilog làm việc theo tỷ lệ tần số chuẩn hóa $f_c / f_s$. Chọn $f_s = 48\text{ kHz}$ để gắn với chuẩn Audio Codec thực tế và thỏa mãn định lý Nyquist ($f_{max} < f_s/2 = 24\text{ kHz}$). |
| **Kịch bản kiểm thử** | 1. Sin $1\text{ kHz}$ + Sin $15\text{ kHz}$<br>2. BPSK + Nhiễu AWGN | Case 1: Tín hiệu đơn giản, dễ soi lỗi trực tiếp bằng mắt trên Waveform ModelSim.<br>Case 2: Đánh giá độ cải thiện SNR/BER trong môi trường truyền thông thực tế. |

---

## 4. Phân tích Đường đi Dữ liệu & Bit-Growth (Fixed-Point Data Path)

Đường đi của dữ liệu qua các tầng phần cứng:
$$Q_{1.15} \xrightarrow{\times Q_{1.15}} Q_{2.30} \xrightarrow{+\text{ 16 số (4 tầng)}} Q_{6.30} \xrightarrow{\text{Đặt thước } Q_{1.15} \text{ + Saturation}} Q_{1.15}$$

### 4.1. Tầng Nhân: $Q_{1.15} \times Q_{1.15} \longrightarrow Q_{2.30}$ (32-bit)
- Theo quy tắc nhân hai số Fixed-Point $Q_{a.b} \times Q_{c.d} \to Q_{(a+c).(b+d)}$:
  - $x[n]$ mang mức phóng đại $2^{15}$, $h[k]$ mang mức phóng đại $2^{15}$.
  - Khi nhân nhau, mức phóng đại thành $2^{15} \times 2^{15} = 2^{30}$ $\implies$ có đúng **30 bit sau dấu phẩy**.
  - Độ rộng tổng là $16 + 16 = 32\text{ bit}$, nên phần nguyên còn $32 - 30 = 2\text{ bit}$ $\implies$ **$Q_{2.30}$**.

### 4.2. Tầng Cộng: Cộng 16 số $Q_{2.30} \longrightarrow Q_{6.30}$ (36-bit)
- **Tại sao 30 bit thập phân không đổi khi cộng?** Khi cộng nhiều số có cùng bước lượng tử nhỏ nhất $2^{-30}$, tổng của các bội số $2^{-30}$ vẫn chỉ có độ mịn nhỏ nhất là $2^{-30}$, không thể sinh thêm bit ở phía bên phải dấu phẩy. Phần giá trị tăng thêm chỉ làm nở phần nguyên bên trái dấu phẩy.
- Qua 4 tầng cây cộng, mỗi lần cộng cặp 2 số, thanh ghi nở thêm 1 bit chống tràn:
  - Đầu vào (16 số): 32-bit ($Q_{2.30}$)
  - Tầng 1 (8 bộ cộng): 33-bit ($Q_{3.30}$)
  - Tầng 2 (4 bộ cộng): 34-bit ($Q_{4.30}$)
  - Tầng 3 (2 bộ cộng): 35-bit ($Q_{5.30}$)
  - Tầng 4 (1 bộ cộng): **36-bit ($Q_{6.30}$)** — tổng cộng nở $\log_2(16) = 4\text{ bit}$ (đảm bảo 0% tràn số ở trường hợp xấu nhất).

### 4.3. Tầng Chuẩn hóa Ngõ ra: Phép đặt thước $Q_{1.15}$ lên thanh ghi tổng
Khối xử lý phía sau yêu cầu ngõ ra rộng 16-bit theo chuẩn **$Q_{1.15}$**. Ta đặt cái thước 16-bit $Q_{1.15}$ lên thanh ghi tổng `acc[35:0]` ($Q_{6.30}$) sao cho hai dấu phẩy ảo trùng nhau (nằm giữa `bit 30` và `bit 29`):

```text
Thanh ghi acc[35:0] (36 bit):  [ 35 34 33 32 31 ] [ 30 ] . [ 29 28 ... 15 ] [ 14 13 ... 0 ]
Thước chuẩn Q1.15 (16 bit):                       [  1 ] . [      15      ]
                               └─── Khúc 1 ─────┘ └──── Khúc 2 (16 bit) ──┘ └─── Khúc 3 ──┘
```

Thanh ghi tổng tự nhiên tách làm **3 khúc**:
1. **Khúc 2 (`acc[30:15]` — Phần giữ lại):** Đúng 16 bit chuẩn $Q_{1.15}$ (1 bit dấu/nguyên ngay trước dấu phẩy + 15 bit thập phân ngay sau dấu phẩy).
2. **Khúc 3 (`acc[14:0]` — Phần lẻ bị bỏ):** 15 bit nằm tuốt bên phải, trọng số $< 2^{-15} \approx 0.00003$. Vứt bỏ khúc này tương đương phép dịch phải 15 bit (chia $2^{15}$ để đưa mức phóng đại từ $2^{30}$ về lại $2^{15}$).
   - *Lưu ý quan trọng:* Dù tăng bậc lọc làm thanh ghi tổng phình lên 37 bit hay 40 bit, các bit mới chỉ mọc ở bên trái (Khúc 1), phần đuôi bỏ đi luôn cố định là `[14:0]`, nên **sai số cắt đuôi không bao giờ tăng khi tăng số taps**.
3. **Khúc 1 (`acc[35:31]` — Bit dự phòng chống tràn / Guard bits):** Do tổng hệ số được chuẩn hóa $\sum h[k] = 1$ và $|x[n]| < 1.0$, giá trị ngõ ra $y[n]$ thực tế vẫn nằm quanh $[-1, +1)$, nên hầu hết thời gian Khúc 1 chỉ lặp lại bit dấu của `acc[30]`. Tuy nhiên, vì $\sum |h[k]|$ có thể nhỉnh hơn $1.0$, để phòng trường hợp $y[n]$ vượt nhẹ ngưỡng $[-1.0, +0.99997]$ gây lật dấu khi cắt, ta kiểm tra các bit `acc[35:30]`:
   - Nếu không đồng nhất toàn `0` hoặc toàn `1` $\implies$ **Xảy ra tràn $Q_{1.15}$**:
     - Số dương (`acc[35] == 0`): Bão hòa (kẹp trần) về `16'h7FFF` ($+0.99997$).
     - Số âm (`acc[35] == 1`): Bão hòa (kẹp sàn) về `16'h8000` ($-1.0$).

---

## 5. Nhật ký Kiểm chứng (Cập nhật ở các Giai đoạn sau)
- **[Giai đoạn 2 - Python Golden Model]:** Bảng hệ số, $\max|h[k]|$, $\sum h[k]$, $\sum |h[k]|$, so sánh SQNR thực tế ($Q_{1.15}$ vs $Q_{1.7}$), đáp ứng tần số (16 taps vs 32 taps), đồ thị FFT & SNR kênh AWGN. *(Chờ cập nhật)*
- **[Giai đoạn 3 - FPGA Synthesis (Quartus)]:** Thông số kit DE10 Cyclone V, báo cáo tài nguyên (ALMs, Registers, DSP Blocks) và tần số $F_{max}$ (Pipeline vs Non-Pipeline). *(Chờ cập nhật)*
- **[Giai đoạn 4 - Simulation (ModelSim)]:** Ảnh Waveform chứng minh Latency & Throughput, đối chiếu sai số bit-by-bit với Golden Model. *(Chờ cập nhật)*
