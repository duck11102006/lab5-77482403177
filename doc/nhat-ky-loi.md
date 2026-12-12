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
| 1   |PASS: 206/206 phep nhan dung    |                                          |
| 2   |PASS: 206/206 phep nhan dung    |                                          |
| 3   |FAIL: 93/206 phep nhan sai      |                                          |
| 4   |FAIL: 204/206 phep nhan sai     |                                          |
| 5   |PASS: 206/206 phep nhan dung    |                                          |

Smoke test khong bao gio thu: backpressure (`resp_ready` luon bang 1) va gui yeu cau lien tuc khi `req_ready = 0` hoac thay doi `a, b` ngay sau canh trao doi (`req_valid` chi bat khi bo nhan dang ranh).

## Ban 1

- Dong LOI dau tien:
- Kiem tra nao bat duoc (scoreboard / A1 / A2 / A3 / A4):
- Tren dang song: thoi diem, tin hieu sai, gia tri:
- Gia thuyet (dong RTL nao sai, vi sao):
- Xac nhan:

## Ban 2

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 3

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 4

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

## Ban 5

- Dong LOI dau tien:
- Kiem tra nao bat duoc:
- Tren dang song:
- Gia thuyet:
- Xac nhan:

Do phu: backpressure 104, yeu cau phai cho 5213, b[15]=1 157, co so 0 3, 0xFFFF x 0xFFFF 1
