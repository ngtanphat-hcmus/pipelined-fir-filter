# Phân tích Kiến trúc Phần cứng FIR (Chặng 1 & Chặng 2)

## 1. Đặt vấn đề
Khi chuyển công thức lọc số FIR từ toán học DSP:

$$
y[n] = \sum_{k=0}^{N-1} h[k] \cdot x[n-k]
$$

xuống phần cứng số (FPGA/ASIC), thiết kế gặp 2 nút thắt chính:
1. **Chi phí số học:** Dùng số thực dấu phẩy động (`float` IEEE-754) tốn nhiều tài nguyên logic và năng lượng $\to$ chuyển sang số dấu phẩy tĩnh **Fixed-Point** ($Q_{1.15}$).
2. **Nút thắt tốc độ ($F_{max}$ / Throughput):** Một bộ cộng phần cứng cơ bản chỉ cộng được 2 ngõ vào cùng lúc. Nếu nối 15 bộ cộng nối tiếp nhau cho bộ lọc 16-tap, đường trễ tổ hợp dài nhất (*Critical Path*) tăng tuyến tính theo $N$, kéo tụt tần số hoạt động tối đa.

Để phân tích rõ cơ chế tối ưu đường truyền dữ liệu trước khi viết Verilog cho 16-tap, ta mô hình hóa trên mạch **4-tap** với giả thiết độ trễ minh họa: $T_{mul} = 3\text{ ns}$ (bộ nhân) và $T_{add} = 2\text{ ns}$ (bộ cộng 2 ngõ vào).

---

## 2. Chặng 1 — Adder Chain vs Binary Adder Tree (Chưa Pipeline)

![4-Tap Adder Chain vs Binary Adder Tree](fir_4tap_chain_vs_tree.png)

* File sơ đồ nguồn (`draw.io`): [fir_4tap_chain_vs_tree.drawio](fir_4tap_chain_vs_tree.drawio)

Trong phần cứng song song, toàn bộ $N$ bộ nhân hoạt động đồng thời nên tầng nhân luôn chỉ tốn $\mathbf{1 \times T_{mul} = 3\text{ ns}}$ (không nhân lên $N$ lần như vòng lặp tuần tự trên CPU). Khác biệt nằm ở cách đấu dây các bộ cộng 2 ngõ vào:

* **Adder Chain (Nối tiếp):** Các bộ cộng xếp hàng nối đuôi nhau (`(((p0 + p1) + p2) + p3)`). Kết quả nhánh sau phải đợi tổng nhánh trước hoàn tất.
  * 4-tap: $T_{crit} = 3 + 3 \times 2 = \mathbf{9\text{ ns}}$ ($F_{max} \approx 111.1\text{ MHz}$).
  * 16-tap: $T_{crit} = 3 + 15 \times 2 = \mathbf{33\text{ ns}}$ ($F_{max} \approx 30.3\text{ MHz}$).
* **Binary Adder Tree (Cây nhị phân):** Chia cặp cộng song song theo từng tầng (`(p0 + p1)` chạy cùng lúc với `(p2 + p3)`). Độ sâu giảm từ $N - 1$ xuống $\log_2(N)$ tầng.
  * 4-tap: $T_{crit} = 3 + 2 \times 2 = \mathbf{7\text{ ns}}$ ($F_{max} \approx 142.9\text{ MHz}$).
  * 16-tap: $T_{crit} = 3 + 4 \times 2 = \mathbf{11\text{ ns}}$ ($F_{max} \approx 90.9\text{ MHz}$ — nhanh gấp **3.0×** so với Adder Chain mà không tốn thêm bộ cộng).

---

## 3. Chặng 2 — Pipelined Binary Adder Tree

![4-Tap Pipelined Binary Adder Tree](fir_4tap_pipelined.png)

* File sơ đồ nguồn (`draw.io`): [fir_4tap_pipelined.drawio](fir_4tap_pipelined.drawio)

Ngay cả khi đã dùng cây nhị phân, nếu không có thanh ghi xen giữa thì tín hiệu vẫn phải đi trọn `1 bộ nhân + log2(N) tầng cộng` trong cùng 1 chu kỳ clock (`11 ns` ở 16-tap), và tầng nhân phải chờ tầng cộng xong mới được nhận mẫu mới.

Khi chèn thanh ghi **`D-FF`** cắt ngang sau tầng nhân và sau mỗi tầng cộng (bao gồm thanh ghi chốt ngõ ra):
* Các tầng tính toán bị cách ly theo nhịp clock để nhiều mẫu chạy gối đầu song song.
* Đường trễ dài nhất chỉ còn bằng tầng chậm nhất: $T_{crit} = \max(T_{mul}, T_{add}) = \mathbf{3\text{ ns}}$ ($F_{max} \approx \mathbf{333.3\text{ MHz}}$).
* **Đánh đổi:**
  * **4-tap:** Thêm `4 + 2 + 1 = 7` thanh ghi đa bit; Pipeline Latency = **3 chu kỳ clock**.
  * **16-tap:** Thêm `16 + 8 + 4 + 2 + 1 = 31` thanh ghi đa bit; Pipeline Latency = **5 chu kỳ clock**. Sau 5 nhịp khởi động ban đầu, ngõ ra vẫn duy trì thông lượng tối đa **1 mẫu / chu kỳ clock**.

---

## 4. Bảng tổng kết so sánh 3 kiến trúc

| Kiến trúc mạch cộng | Bộ nhân / Bộ cộng ($N$ tap) | Công thức $T_{crit}$ | $T_{crit}$ (4-tap) | $T_{crit}$ (16-tap) | $F_{max}$ ước tính (16-tap) | Đánh đổi |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1. Adder Chain** (Chưa Pipeline) | $N$ / $N-1$ | $T_{mul} + (N-1)\,T_{add}$ | $9\text{ ns}$ | $33\text{ ns}$ | $\approx 30.3\text{ MHz}$ ($\times 1.0$) | Không thêm thanh ghi; chậm nhất |
| **2. Binary Adder Tree** (Chưa Pipeline) | $N$ / $N-1$ | $T_{mul} + \log_2(N)\,T_{add}$ | $7\text{ ns}$ | $11\text{ ns}$ | $\approx 90.9\text{ MHz}$ ($\times 3.0$) | Cùng số bộ cộng; giảm độ sâu $15 \to 4$ tầng |
| **3. Pipelined Binary Tree** *(5 tầng)* | $N$ / $N-1$ | $\max(T_{mul},\, T_{add})$ | $3\text{ ns}$ | $3\text{ ns}$ | $\approx 333.3\text{ MHz}$ ($\times 11.0$) | Thêm **31 thanh ghi đa bit**; Latency = **5 chu kỳ** |

> **Ghi chú:** Mô hình lý thuyết dùng $T_{mul} = 3\text{ ns}$, $T_{add} = 2\text{ ns}$ và bỏ qua $T_{setup}$, $T_{clk\text{-}q}$ của Flip-Flop. Số đo phần cứng thực tế trên Cyclone V sẽ được cập nhật ở Giai đoạn 4 từ TimeQuest Timing Analyzer (Quartus 18.1).
