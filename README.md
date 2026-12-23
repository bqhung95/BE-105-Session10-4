# Bài tập 4: Cấu hình Firewall UFW

## 1. Mục tiêu hoàn thành
- Bật tường lửa UFW trên Ubuntu 22.04 LTS (`staging-vps`).
- Chặn mặc định toàn bộ kết nối đi vào (`deny incoming`), cho phép kết nối đi ra (`allow outgoing`).
- Chỉ mở cổng `22/tcp` (SSH) và `8080/tcp`.
- Triển khai 2 container Nginx ở cổng `8080` và `8081` để kiểm chứng khả năng lọc cổng của tường lửa.

## 2. Các lệnh đã thực thi
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 8080/tcp
sudo ufw enable
sudo ufw status verbose

# Chạy container Nginx để kiểm thử
docker run -d --name nginx-8080 -p 8080:80 nginx
docker run -d --name nginx-8081 -p 8081:80 nginx