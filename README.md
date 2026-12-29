# phimond-infra

ArgoCD theo dõi nhánh `main` của repo này: **đẩy vào `main` là đổi trên cụm ngay.** Tag image do workflow `rollout` của repo
[`phimond`](https://github.com/fissama/phimond) sửa, đừng sửa tay.

| Thư mục | Là gì |
|---|---|
| `deploy/phimond` | Live, `play.philand.io.vn` |
| `deploy/phimond/jobs` | Job migration, ArgoCD không đụng tới; chạy bằng `tools/ops/migrate.sh` của repo `phimond` |
| `deploy/phimond-staging` | Bản thử, `thu.philand.io.vn` |
| `deploy/argocd` | Khai báo Application, áp dụng tay một lần |

ConfigMap `phimond-status` (mở/đóng cửa bảo trì) cố ý không nằm ở đây.

## Dựng bản thử (làm một lần)

1. **MySQL.** Tạo user riêng, chỉ có quyền trên `phimond_staging`. **Đừng tạo sẵn database**: bước migration tự tạo và đánh dấu
   là của Phimond, database trống tạo tay sẽ bị từ chối.

   ```sql
   CREATE USER 'phimond_staging'@'%' IDENTIFIED BY '<mật khẩu mới>';
   GRANT ALL ON `phimond\_staging`.* TO 'phimond_staging'@'%';
   ```
2. **Secret.** Niêm phong lại cho namespace `phimond-staging` (secret của live không dùng chung được), commit vào
   `deploy/phimond-staging/`:
   - `phimond-env`: như live nhưng `MYSQL_USER`, `MYSQL_PASSWORD` mới, `MYSQL_DATABASE` và `GAME_DB_NAME` là `phimond_staging`.
   - `harbor-pull`: cùng nội dung với live.
3. **Cloudflare.** Khoá `thu.philand.io.vn` bằng Access (chỉ email của bạn) **trước**, rồi mới trỏ tên miền vào tunnel.
4. **ArgoCD.** `sudo k3s kubectl apply -f deploy/argocd/phimond-staging.yaml`
5. **GitHub.** Repo `phimond` → Settings → Variables → thêm `STAGING` = `true`. Từ đó mỗi lần gộp vào `main` là lên bản thử.
   Trước lần đó pod sẽ báo không tải được image `main-chua-co`, là bình thường.
6. **Harbor.** Đặt luật dọn cho tag `main-*`, giữ khoảng 5 bản gần nhất; mỗi image web gần 600 MB.
