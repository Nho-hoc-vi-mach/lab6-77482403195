# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: TRAN MINH NHO  MSSV: 77482403195

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: ERROR: Latch inferred for signal tong.
- Dong RTL sai va cach sua: Bo if (mplier[0]) trong always_comb, gan tong = acc + mcand.
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: Vi acc chi nhan tong khi mplier[0] = 1, nen latch thua khong lam sai ket qua.
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87/0.

## Buoc 3 - Chay flow

- Ten thu muc run: RUN_2026-12-28_09-41-02
- Thoi gian chay (phut):  1.05 (63 giay).
- Flow ket thuc voi dong nao: INFO Flow complete, 78/78 buoc.

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | 735 |
| Dien tich cell (um^2) |5793.06 |
| Dien tich die (um^2) |14202.6 |
| Setup worst slack (ns) |13.283 |
| Hold worst slack (ns) |0.1033 |
| So vi pham setup / hold |0/0 |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz): 148.88

## Buoc 5 - Layout

- Kich thuoc die (um x um):
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:

## Buoc 6 - DRC va LVS

- So loi DRC Magic:
- So loi DRC KLayout:
- Dong ket luan cua Netgen LVS:
- So vi pham antenna:
