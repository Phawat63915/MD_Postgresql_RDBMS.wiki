# Configuration
### ตั้งรหัสผ่าน postgres ใหม่ หรือ สำหรับติกตั้งครั้งแรก

เข้า psql terminal โดยใช้ user postgres หรือ superuser
```bash
sudo -u postgres psql
```
ตั้งรหัสผ่าน postgres ใหม่
```bash
ALTER USER postgres WITH PASSWORD 'new_password';
```

# Psql commands
