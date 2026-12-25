# High-Throughput Pipelined 16-Tap FIR Filter (Fixed-Point Q1.15)

Thiết kế và kiểm chứng phần cứng mạch lọc thông thấp **FIR 16-tap** dùng số học dấu phẩy tĩnh $Q_{1.15}$ và kiến trúc **cây bộ cộng nhị phân đường ống (Pipelined Binary Adder Tree)** nhằm tối ưu $F_{max}$ và thông lượng (*Throughput*) trên FPGA (Intel Cyclone V / DE10).

## Thông số thiết kế
* **Loại bộ lọc:** Low-pass FIR, 16 taps, cửa sổ Hamming
* **Tần số lấy mẫu / Tần số cắt:** $f_s = 48\text{ kHz}$, $f_c = 4\text{ kHz}$ ($f_c / f_s = 1/12$)
* **Định dạng dữ liệu & hệ số:** Signed 16-bit Fixed-Point $Q_{1.15}$
* **Độ rộng nội bộ:** Tích $Q_{2.30}$ (32-bit) $\to$ Tích lũy $Q_{6.30}$ (36-bit) $\to$ Cắt `acc[30:15]` + Saturation (`16'h7FFF` / `16'h8000`)
* **Công cụ:** Python (`NumPy`, `SciPy`, `Matplotlib`), Verilog HDL, Intel Quartus Prime 18.1, ModelSim-Altera

---

## Tiến độ thực hiện (Progress Tracker)

* **Giai đoạn 0 — Đặt vấn đề & Phân tích kiến trúc gốc**
  * [x] Chặng 1: Sơ đồ phần cứng 4-tap, Adder Chain vs Binary Adder Tree & tính Critical Path ([docs/01_architecture_analysis.md](docs/01_architecture_analysis.md))
  * [x] Chặng 2: Thiết kế Pipelining (chèn `D-FF`, tính $F_{max}$, Latency & số thanh ghi) ([docs/01_architecture_analysis.md](docs/01_architecture_analysis.md))
  * [x] Chặng 3: Tính tay số học Fixed-Point $Q_{1.15}$ (nhân $\to$ cộng $\to$ phình bit $\to$ cắt `[30:15]` & bão hòa) ([docs/02_fixed_point_q15.md](docs/02_fixed_point_q15.md))
* **Giai đoạn 1 — Python Golden Model (`Python/golden_model.ipynb`)**
  * [x] Stage 2.1: Sinh 16 hệ số Hamming, lượng tử hóa & so sánh sai số $Q_{1.7}$ / $Q_{1.15}$ / $Q_{1.31}$
  * [x] Stage 2.2: Mô phỏng bit-exact `fir_hardware_sim` cho Test Case 1 (`SQNR = 85.13 dB`, `0` saturation, max error `~1.25 LSB`)
  * [ ] Stage 2.3: Vẽ đáp ứng tần số, phổ FFT, kiểm thử Test Case 2 (BPSK + AWGN) & xuất `sim/input_x.hex`, `sim/golden_y.hex`
* **Giai đoạn 2 — Bản vẽ Kiến trúc 16-Tap Datapath (Micro-Architecture)**
  * [x] Sơ đồ khối 16-tap đầy đủ độ rộng bit (`16 → 32 → 36 → 16`) & đường tín hiệu `valid_in` / `valid_out` ([docs/fir_16tap_datapath.png](docs/fir_16tap_datapath.png))
* **Giai đoạn 3 — Thiết kế RTL bằng Verilog**
  * [ ] Bản A (Baseline — Không Pipeline, Latency = 2 clk)
  * [ ] Bản B (Optimized — Pipelined Binary Adder Tree + Saturation, Latency = 6 clk)
* **Giai đoạn 4 — Kiểm chứng Bit-Exact & Đo đạc trên FPGA**
  * [ ] Testbench tự kiểm tra trên ModelSim (`0` mismatch so với `golden_y.hex`)
  * [ ] Tổng hợp & đo TimeQuest trên Quartus 18.1 (so sánh `Fmax`, `Throughput`, `Latency`, `ALM`, `Register`, `DSP`)
* **Giai đoạn 5 — Báo cáo kỹ thuật hoàn chỉnh**
  * [ ] Tổng hợp báo cáo `.docx` / PDF từ toàn bộ số liệu và đồ thị đã kiểm chứng

---

## Cấu trúc thư mục
* [PROJECT_PLAN.md](PROJECT_PLAN.md) — Kế hoạch tổng thể của dự án
* [docs/01_architecture_analysis.md](docs/01_architecture_analysis.md) — Phân tích Adder Chain, Binary Adder Tree và Pipelining (Chặng 1–2)
* [docs/02_fixed_point_q15.md](docs/02_fixed_point_q15.md) — Số học Fixed-Point $Q_{1.15}$, Bit-Growth, ví dụ tính tay & quy tắc Saturation (Chặng 3)
* [docs/fir_16tap_datapath.png](docs/fir_16tap_datapath.png) — Bản vẽ kiến trúc 16-Tap Pipelined FIR Datapath (kèm file nguồn `.drawio`)
* [docs/01_stage1_spec_and_rationale.md](docs/01_stage1_spec_and_rationale.md) — Tài liệu tra cứu lý thuyết & đặc tả ban đầu
* [Python/golden_model.ipynb](Python/golden_model.ipynb) — Mô hình tham chiếu bit-exact bằng Python
