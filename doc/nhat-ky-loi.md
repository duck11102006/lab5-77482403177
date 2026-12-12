# Nhat ky loi Lab 5

## Loi trong rtl/mul16.sv (buoc 2)

- Smoke test (make sim): PASS: 206/206 phep nhan dung
- tb_mul16 (make sim TB_TOP=tb_mul16), dong LOI dau tien: LOI t=205000: ket qua thu 1 p=0x00000000, mong doi 0x0000008f
- Tren dang song: phep nhan nao, thoi diem, tin hieu nao khac voi dac ta: Phep nhan 13 x 11 (t=35-205 ns). Ngay chu ky CALC dau tien (cnt=0), driver da doi a, b sang du lieu rac sau canh trao doi, nen b[cnt] khac mplier[0] trong mo hinh (make trace A=13 B=11 W=16), khien acc cong sai theo gia tri rac cua b thay vi mplier[0].
- Vi sao smoke test khong thay: Smoke test giu nguyen a, b trong suot qua trinh tinh (chi doi khi goi nhan() lan sau), nen b[cnt] vo tinh khop mplier[0].
- Dong RTL sai va cach sua: rtl/mul16.sv dong 57: sua `if (b[cnt]) acc <= acc + mcand;` thanh `if (mplier[0]) acc <= acc + mcand;` theo bang Datapath (muc 6 dac ta).

## 5 ban RTL cua giang vien

| Ban | Smoke test (make bug N=..) | tb_mul16 (make bug N=.. TB_TOP=tb_mul16) |
|-----|--------------------------------|------------------------------------------|
| 1   |PASS: 206/206 phep nhan dung    |FAIL: tb_mul16 co 291 loi (LOI A1)        |
| 2   |PASS: 206/206 phep nhan dung    |FAIL: tb_mul16 co 348 loi (LOI A2)        |
| 3   |FAIL: 93/206 phep nhan sai      |FAIL: tb_mul16 co 459 loi (LOI A3)        |
| 4   |FAIL: 204/206 phep nhan sai     |FAIL: tb_mul16 co 307 loi (scoreboard)    |
| 5   |PASS: 206/206 phep nhan dung    |FAIL: tb_mul16 co 148 loi (LOI A1)        |

Smoke test khong bao gio thu: backpressure (`resp_ready` luon bang 1) va gui yeu cau lien tuc khi `req_ready = 0` hoac thay doi `a, b` ngay sau canh trao doi (`req_valid` chi bat khi bo nhan dang ranh).

## Ban 1

- Dong LOI dau tien: LOI A1 t=1475000: dang bi giu ma resp_valid=0, p=0x00000000 (canh truoc p=0x00000000)
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4): A1 (va scoreboard)
- Tren dang song: thoi diem, tin hieu sai, gia tri: Tai t=1465 ns, state=DONE, resp_valid=1, resp_ready=0; den canh t=1475 ns state nhay ve IDLE va resp_valid=0 du resp_ready=0.
- Gia thuyet (dong RTL nao sai, vi sao): Nhanh DONE trong FSM thieu dieu kien `if (resp_ready)` nen luon roi DONE sau 1 chu ky.
- Xac nhan: rtl_loi/mul16_l1.sv dong 44: `DONE: state_next = IDLE;` (thieu `if (resp_ready)`).

## Ban 2

- Dong LOI dau tien: LOI A2 t=205000: req_ready va resp_valid cung bang 1
- Kiem tra nao bat duoc: A2 (va scoreboard)
- Tren dang song: Tai t=205 ns, state=DONE, resp_valid=1 nhung req_ready cung bang 1; driver gui yeu cau moi khi dang o DONE nhung datapath chi nap o IDLE nen mat yeu cau.
- Gia thuyet: Dong `assign req_ready` sai dieu kien, cho bang 1 ca o DONE (`state != CALC`) thay vi chi `state == IDLE`.
- Xac nhan: rtl_loi/mul16_l2.sv dong 65: `assign req_ready = (state != CALC);` thay vi `(state == IDLE)`.

## Ban 3

- Dong LOI dau tien: LOI A3 t=195000: do tre 15 chu ky, dac ta la 16
- Kiem tra nao bat duoc: A3 (va scoreboard)
- Tren dang song: Phep nhan 13 x 11 bat dau CALC sau t=35 ns nhung den t=195 ns (moi 15 chu ky, cnt=0..14) thi resp_valid da len 1 va state sang DONE.
- Gia thuyet: Dieu kien roi CALC bi som 1 chu ky (`LAST = W - 2`), bo sot bit thu 15 cua so nhan.
- Xac nhan: rtl_loi/mul16_l3.sv dong 23: `localparam int LAST = W - 2;` thay vi `W - 1`.

## Ban 4

- Dong LOI dau tien: LOI t=385000: ket qua thu 2 p=0x0000008f, mong doi 0x00000000
- Kiem tra nao bat duoc: scoreboard
- Tren dang song: O phep nhan thu 2 (0 x 0, t=215-385 ns), tai canh nap yeu cau (state=IDLE, req_valid=1), mcand=0, mplier=0, cnt=0 nhung acc van giu gia tri 0x0000008f cua phep nhan truoc.
- Gia thuyet: Nhanh nap yeu cau trong datapath quen xoa `acc <= '0`.
- Xac nhan: rtl_loi/mul16_l4.sv dong 51: trong `if (state == IDLE && req_valid)` thieu dong `acc <= '0;`.

## Ban 5

- Dong LOI dau tien: LOI A1 t=3845000: dang bi giu ma resp_valid=1, p=0x00000000 (canh truoc p=0x599f047b)
- Kiem tra nao bat duoc: A1 (va scoreboard)
- Tren dang song: Tai t=3835 ns, state=DONE, resp_valid=1, resp_ready=0, p=0x599f047b va req_valid=1. Sang canh t=3845 ns, state van o DONE nhung p bi xoa ve 0x00000000.
- Gia thuyet: Datapath nap lai thanh ghi (`acc <= '0`) ca khi dang o DONE neu `req_valid = 1` (dung `state != CALC` thay vi `state == IDLE`).
- Xac nhan: rtl_loi/mul16_l5.sv dong 51: `if (state != CALC && req_valid)` thay vi `if (state == IDLE && req_valid)`.

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
