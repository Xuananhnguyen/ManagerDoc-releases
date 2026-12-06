# Quản lý hợp đồng — bản phát hành

Repo này **chỉ chứa file cài đặt** của app *Quản lý hợp đồng* (macOS). Không có mã nguồn.

Repo công khai vì app cần đọc được thông tin bản mới để tự cập nhật. Nếu để private thì app sẽ phải mang theo token GitHub — không làm vậy.

## Tải app

Vào mục [**Releases**](../../releases) và tải file `.dmg` mới nhất:

| File | Dùng cho |
|---|---|
| `Quan-ly-hop-dong-<phiên bản>-arm64.dmg` | Mac chip Apple (M1 trở lên) |
| `Quan-ly-hop-dong-<phiên bản>-x64.dmg` | Mac chip Intel |

Không biết máy mình chip gì: menu  → About This Mac, xem dòng Chip.

## Cài

Mở file `.dmg`, kéo app vào thư mục **Applications**, rồi mở từ Launchpad.

## Tự cập nhật

App tự kiểm bản mới và tự tải. Tải xong sẽ hiện nhắc kèm nút **Khởi động lại** — bấm là xong. Không bấm cũng không sao, lần thoát app sau nó tự cài.

Các file `.zip` và `latest-mac.yml` trong mỗi bản phát hành là để phục vụ việc tự cập nhật — **không cần tải thủ công**.
