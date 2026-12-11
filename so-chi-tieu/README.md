# Sổ chi tiêu

Trang web theo dõi chi tiêu hằng ngày, tổng kết cuối tháng và gợi ý tiết kiệm 1–2 triệu/tháng.

- Trang chạy: https://claude.ai/artifact/QBoTyCGJJ7knJJpfMEyVSY (chỉ chủ sở hữu xem được)
- Mã artifact (slug): `bbc4430e-96ef-4597-a2ab-f91f79473ac9`

## Dữ liệu (kho `db` của artifact)
- `expenses/<id>`: `{date: "YYYY-MM-DD", amount: số VND, cat, note, ts, src}`
- `expenses/<id>.receipts`: `[{id, type}]` ảnh hóa đơn (asset), xem tại `/_blob/<id>`
- `config/settings`: `{income, budget, goal, foodDaily}`; một khoản có `lump: true` không tính vào tiền ăn mỗi ngày
- `plans/<YYYY-MM>`: `{text, budget, caps: {<cat>: hạn mức}}`: kế hoạch Claude viết cho tháng đó

Mã danh mục: an, cho, thietyeu, cafe, dilai, hoadon, muasam, giaitri, suckhoe, giadinh, hieuhi, hoctap, giupviec, trano, khac.
