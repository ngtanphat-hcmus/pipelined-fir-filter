# Project Plan: High-Throughput Pipelined FIR Filter Accelerator

## 1. Mục tiêu
Thiết kế lõi phần cứng bộ lọc số thông thấp FIR 16-tap bằng Verilog HDL sử dụng số học dấu phẩy tĩnh (Fixed-point $Q_{1.15}$) và kiến trúc đường ống (Pipelined Adder Tree), kiểm chứng bit-exact với mô hình Python trên ModelSim và tổng hợp trên Intel Quartus Prime (Cyclone V).

## 2. Thông số kỹ thuật (Specifications)
- **Kiểu lọc:** Low-pass FIR (Hamming Window)
- **Số bậc / Taps:** $N = 16$ ($h_0 \dots h_{15}$)
- **Tần số lấy mẫu chuẩn hóa:** $f_s = 48\text{ kHz}$, Tần số cắt $f_c = 4\text{ kHz}$ ($f_c / f_s = 1/12$)
- **Định dạng số (Quy ước tổng bit = m + n):**
  - Ngõ vào $x[n]$, Hệ số $h[k]$, Ngõ ra $y[n]$: Signed 16-bit **$Q_{1.15}$** ($[-1.0, +1 - 2^{-15}]$)
  - Ngõ ra bộ nhân: Signed 32-bit **$Q_{2.30}$**
  - Thanh ghi tổng qua 4 tầng Adder Tree ($\log_2 16 = 4$): Signed 36-bit **$Q_{6.30}$**
  - Chuẩn hóa ngõ ra: Lấy đoạn `acc[30:15]` kèm logic bão hòa (Saturation) về `16'h7FFF` / `16'h8000`

## 3. Lộ trình 5 Giai đoạn
- [x] **Giai đoạn 1:** Đặt vấn đề, chốt Spec & phân tích Bit-growth
- [ ] **Giai đoạn 2:** Xây dựng Python Golden Model, chứng minh sai số lượng tử & tạo file test `.hex` (Sin+Sin & BPSK+AWGN)
- [ ] **Giai đoạn 3:** Vẽ sơ đồ Data-path & viết RTL Verilog (Delay Line + Multipliers + 4-stage Pipelined Adder Tree), chạy Synthesis trên Quartus
- [ ] **Giai đoạn 4:** Viết Self-checking Testbench trên ModelSim, đối chiếu bit-by-bit với Golden Model & đo SNR/FFT
- [ ] **Giai đoạn 5:** Hoàn thiện Báo cáo kỹ thuật (`README.md` + xuất PDF) và đẩy lên GitHub

## 4. Cấu trúc thư mục
- `python/` — Golden model, phân tích sai số lượng tử, vẽ phổ FFT/SNR
- `rtl/` — Mã nguồn Verilog tổng hợp được (Synthesizable RTL)
- `sim/` — Testbench và dữ liệu stimulus `.hex`
- `docs/` — Sơ đồ khối, ảnh waveform ModelSim, biểu đồ FFT
