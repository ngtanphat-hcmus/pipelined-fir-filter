# Số học Fixed-Point Q1.15, Bit-Growth và Saturation (Chặng 3)

## 1. Quy ước biểu diễn $Q_{1.15}$
* Độ rộng: **16-bit số nguyên có dấu bù 2** (`signed [15:0]`), gồm **1 bit dấu (MSB)** và **15 bit phần lẻ**.
* Quy đổi:
  * Số thực $\to$ Phần cứng: $\text{int} = \text{round}(x \cdot 2^{15})$
  * Phần cứng $\to$ Số thực (để kiểm tra/vẽ đồ thị): $x = \text{int} / 2^{15}$
* Dải giá trị: từ $-32768 / 32768 = \mathbf{-1.0}$ (`16'h8000`) đến $+32767 / 32768 \approx \mathbf{+0.999969}$ (`16'h7FFF`).
* Bước nhảy nhỏ nhất (`1 LSB`): $2^{-15} \approx 0.0000305$.

---

## 2. Phình bit (Bit-Growth) và Cắt bit đầu ra
1. **Phép nhân ($Q_{1.15} \times Q_{1.15}$):**
   * Bit phần nguyên: $1 + 1 = 2$; bit phần lẻ: $15 + 15 = 30$ $\implies$ $Q_{2.30}$ (**32 bit**), hệ số phóng đại $2^{30}$.
2. **Cộng tích lũy 16 nhánh ($16 = 2^4$, 4 tầng cây cộng):**
   * Mỗi tầng cộng 2 số làm phần nguyên tăng thêm 1 bit, phần lẻ giữ nguyên 30 bit $\implies$ sau 4 tầng ra $Q_{6.30}$ (**36 bit**: `acc[35:0]`).
3. **Đưa về ngõ ra 16-bit $Q_{1.15}$:**
   * Dịch phải 15 bit (`res = acc >> 15`, tương đương bỏ 15 bit lẻ quá nhỏ `acc[14:0]`) để hạ hệ số phóng đại từ $2^{30}$ về lại đúng $2^{15}$.
   * Đoạn cần lấy là `acc[30:15]` (1 bit dấu tại bit 30 + 15 bit phần lẻ `[29:15]`).
   * 5 bit cao `acc[35:31]` dùng để kiểm tra tràn số (*Overflow*).

---

## 3. Ví dụ tính tay 2-tap kiểm chứng
Xét $y = h_0 x_0 + h_1 x_1$ với $x_0 = +0.5,\; h_0 = +0.5,\; x_1 = -0.25,\; h_1 = +0.5$ (kết quả thực lý tưởng: $+0.125$):

1. **Lượng tử hóa $Q_{1.15}$ ($\times 32768$):** `x0 = 16384`, `h0 = 16384`, `x1 = -8192`, `h1 = 16384`.
2. **Nhân ($Q_{2.30}$):** `p0 = 268,435,456`, `p1 = -134,217,728`.
3. **Cộng tích lũy:** `acc = p0 + p1 = 134,217,728`.
4. **Dịch phải 15 bit (`acc >> 15`):** `res = 134,217,728 / 32768 = 4096` (nằm gọn trong `[-32768, +32767]`).
5. **Đối chiếu số thực:** `4096 / 32768 = +0.125` (khớp tuyệt đối mà không cần bộ tính dấu phẩy động).

---

## 4. Quy tắc Bão hòa (Saturation)
Nếu không có khối Saturation, giá trị vượt khung `[-32768, +32767]` khi cắt thô 16 bit cuối sẽ bị **lật dấu (*wrap-around overflow*)** — ví dụ `+36864` (`16'h9000`) bị biến thành `-28672`, hoặc `-40000` bị lật thành `+25536`, gây méo tín hiệu đột biến.

Khối Saturation kẹp cứng đầu ra theo quy tắc:
* Nếu `res > +32767`: kẹp về **`+32767` (`16'h7FFF`, nhị phân `0111_1111_1111_1111`)** *(lưu ý: không phải `16'hFFFF`, vì `16'hFFFF` trong bù 2 là `-1`)*.
* Nếu `res < -32768`: kẹp về **`-32768` (`16'h8000`, nhị phân `1000_0000_0000_0000`)**.
* Ngược lại: xuất thẳng `res[15:0]` (tức `acc[30:15]`).
