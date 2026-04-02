# SQL CRUD Cheat Sheet

## 🟢 CREATE (Insert Data)

```sql
INSERT INTO users (username, password)
VALUES ('bilu', '123');
```

### 📸 Screenshot:
![Alt text](screenshot/create.png)


---

## 🔵 READ (View Data)

```sql
SELECT * FROM users;
```

```sql
SELECT * FROM users WHERE username = 'bilu';
```

### 📸 Screenshot:
![Alt text](screenshot/read.png)


---

## 🟡 UPDATE (Modify Data)

```sql
UPDATE users
SET password = 'new123'
WHERE username = 'bilu';
```

```sql
UPDATE users
SET password = 'secure123'
WHERE id IN (2,3,4);
```

### 📸 Screenshot:
![Alt text](screenshot/update.png)


---

## 🔴 DELETE (Remove Data)

```sql
DELETE FROM users
WHERE username = 'bilu';
```

```sql
DELETE FROM users
WHERE id IN (2,3,4);
```

### 📸 Screenshot:
![Alt text](screenshot/delete.png)


---

## ⚠️ Important Notes

- Always use `WHERE` in UPDATE and DELETE
- Without WHERE → affects all rows
- Use `SELECT` before UPDATE/DELETE to verify
