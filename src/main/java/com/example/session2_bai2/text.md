# Phan 1 - Phan tich logic

## 1. Su khac biet giua HTTP POST va HTTP PUT

HTTP POST thuong duoc dung de tao moi tai nguyen hoac gui mot yeu cau xu ly len server. Khi goi POST den `/api/customers`, client dang yeu cau server tao mot khach hang moi. Server se tu sinh `id` va tra ve `201 Created`.

POST khong co tinh chat idempotent. Nghia la neu client gui cung mot request POST nhieu lan, server co the tao ra nhieu tai nguyen khac nhau. Vi du, gui 3 lan yeu cau tao khach hang voi cung `name` va `email` co the tao 3 ban ghi voi 3 `id` khac nhau.

HTTP PUT thuong duoc dung de cap nhat hoac thay the mot tai nguyen cu the da duoc xac dinh boi URL. Vi du, `PUT /api/customers/5` co nghia la cap nhat thong tin cua khach hang co `id = 5`.

PUT co tinh chat idempotent. Neu client gui lap lai cung mot request `PUT /api/customers/5` voi cung du lieu, ket qua cuoi cung tren server van giong nhau: khach hang `id = 5` co cung `name` va `email`, khong phat sinh them ban ghi moi.

## 2. Vi sao dung POST cho ca tao moi va cap nhat de gay trung lap du lieu

Trong ma ban dau, API `POST /api/customers` vua xu ly tao moi, vua xu ly cap nhat dua vao viec body co `id` hay khong. Cach thiet ke nay lam hanh vi cua API khong ro rang:

- Neu body khong co `id`, server tao khach hang moi.
- Neu body co `id` va tim thay khach hang, server cap nhat khach hang do.
- Neu body co `id` nhung khong tim thay khach hang, server lai them customer do vao danh sach va tra ve `201 Created`.

Nhanh lech logic nam o truong hop thu ba. Mot request mang y nghia cap nhat nhung khi khong tim thay ban ghi lai tao ban ghi moi. Vi vay, khi nguoi dung bam cap nhat qua nhanh, client gui lai request, gui sai `id`, hoac request den trong thoi diem du lieu chua dong bo, server co the tao them ban ghi thay vi bao loi.

Ket qua la du lieu bi trung lap va khong nhat quan. API cap nhat dung nghia phai chi sua tai nguyen da ton tai. Neu khach hang can cap nhat khong ton tai, API phai tra ve `404 Not Found`, khong duoc tao moi.

Giai phap phu hop la tach hai API:

- `POST /api/customers`: chi tao moi khach hang.
- `PUT /api/customers/{id}`: chi cap nhat khach hang da ton tai, tra ve `404 Not Found` neu khong tim thay.
