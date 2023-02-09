# Database Server Command

> **Note:** เครื่องที่เป็น Database Server คือเครื่องที่ติดตั้ง Postgres Database เครื่องที่เราติดตั้งฐานข้อมูล โดยในหัวข้อนี้จะครอบคลุมการใช้งานทั้งหมดที่เกี่ยวข้องกับ Database Server ทั้งหมด

### Connection psql terminal Database

เข้าไป psql terminal โดยไม่ต้องใช้รหัส
```bash
sudo -u postgres psql
```

### Set Superuser password

ทำตามหัว [Connection psql terminal Database](#connection-psql-terminal-database) แล้วใช้คำสั่งต่อไปนี้

ตั้งรหัสผ่าน postgres ใหม่ `ALTER USER postgres WITH PASSWORD '<new_password>'`
```psql
ALTER USER postgres WITH PASSWORD '23';
```
ออกจาก psql terminal
```psql
\q
```


# Client

