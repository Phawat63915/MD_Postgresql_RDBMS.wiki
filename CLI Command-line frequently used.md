# Database Server Command

> **Note:** เครื่องที่เป็น Database Server คือเครื่องที่ติดตั้ง Postgres Database เครื่องที่เราติดตั้งฐานข้อมูล โดยในหัวข้อนี้จะครอบคลุมการใช้งานทั้งหมดที่เกี่ยวข้องกับ Database Server ทั้งหมด

### Connection psql terminal Database

เข้าไป psql terminal โดยไม่ต้องใช้รหัส หรือ superuser ใน Database Server โดยใช้คำสั่งต่อไปนี้
```bash
sudo -u postgres psql
```

### Set Superuser password

ทำตามหัวข้อ [Connection psql terminal Database](#connection-psql-terminal-database) แล้วใช้คำสั่งต่อไปนี้

ตั้งรหัสผ่าน postgres ใหม่ `ALTER USER postgres WITH PASSWORD '<new_password>'`
```psql
ALTER USER postgres WITH PASSWORD 'phawatsorratat';
```
ออกจาก psql terminal
```psql
\q
```


# Client
> **Note:** Cliet คือเครื่องที่จะเชื่อมต่อไปยัง Database หรือ เป็นเครื่องที่ไม่ได้ติดตั้งฐานข้อมูล หรือไม่ได้เป็น Database Server

### Remote Connection

เชื่อมต่อไปยัง Database Server ที่อยู่ที่เครื่องอื่น โดยใช้คำสั่งต่อไปนี้

`psql -h <host> -p <port> -U <username> -W <password>`

- `-h` &lt;host&gt; คือ IP หรือ Hostname ของ Database Server
- `-p` &lt;port&gt; คือ Port ที่ใช้ในการเชื่อมต่อ โดยค่าเริ่มต้น 5432
- `-U` &lt;username&gt; คือ Username ที่ใช้ในการเชื่อมต่อ โดยค่าเริ่มต้น postgres
- `-W` &lt;password&gt; คือ Password ที่ใช้ในการเชื่อมต่อ โดยค่าเริ่มต้น postgres
- `-d` &lt;database&gt; คือ Database ที่ต้องการเชื่อมต่อ โดยค่าเริ่มต้น postgres

```bash
`psql -h 192.168.56.52 -p 5432 -U postgres -W 23`
```