# Velvet Brew — REST Auth API

Pure PHP · MySQL (PDO) · Postman-ready

---

## Project Structure

```
/velvet-brew
  /api
    signup.php      ← POST /api/signup.php
    login.php       ← POST /api/login.php
  /config
    db.php          ← PDO connection (edit credentials here)
  README.md
```

---

## Setup

1. Copy the `/velvet-brew` folder into your `htdocs` (XAMPP) or `www` (WAMP) directory.
2. Open `config/db.php` and set your credentials:
   ```php
   define('DB_USER', 'root');   // your phpMyAdmin username
   define('DB_PASS', '');       // your phpMyAdmin password
   ```
3. Make sure the `velvet_brew` database and `customers` table already exist.

---

## Known Schema Note

The `customers` table in the provided SQL has a **leading-space typo** on the primary key column:

```sql
` customer_id`  -- note the space before the name
```

The API works around this automatically — **you do not need to alter the table**.  
However, if you want to fix it cleanly in phpMyAdmin, run:

```sql
ALTER TABLE `customers`
  CHANGE ` customer_id` `customer_id` INT NOT NULL AUTO_INCREMENT;
```

---

## API Reference

### 1 · Sign Up

```
POST http://localhost/velvet-brew/api/signup.php
Content-Type: application/json
```

**Body** (all fields that exist in the `customers` table):
```json
{
  "first_name": "Mohamed",
  "last_name":  "Ali",
  "email":      "mohamed@test.com",
  "password":   "123456",
  "phone":      "01000000000",
  "birth_date": "1995-06-15"
}
```

**Success — 201:**
```json
{
  "status":  "success",
  "message": "Customer registered successfully."
}
```

**Errors:**
| HTTP | message |
|------|---------|
| 400  | Missing required fields: … |
| 400  | Invalid email format. |
| 400  | Password must be at least 6 characters. |
| 409  | Email already exists. |

---

### 2 · Sign In

```
POST http://localhost/velvet-brew/api/login.php
Content-Type: application/json
```

**Body:**
```json
{
  "email":    "mohamed@test.com",
  "password": "123456"
}
```

**Success — 200:**
```json
{
  "status": "success",
  "user": {
    "customer_id": 1,
    "first_name":  "Mohamed",
    "last_name":   "Ali",
    "email":       "mohamed@test.com"
  }
}
```

**Error — 401:**
```json
{
  "status":  "error",
  "message": "Invalid credentials."
}
```

---

## Security Highlights

| Feature | Implementation |
|---------|----------------|
| SQL injection prevention | PDO prepared statements throughout |
| Password storage | `password_hash(..., PASSWORD_BCRYPT)` |
| Password verification | `password_verify()` |
| Timing-attack prevention | Dummy hash checked even when user not found |
| Error hiding | DB exceptions caught, generic message returned |
| Dynamic columns | Schema read via `DESCRIBE` — no hardcoded column names |

---

## Postman Quick Setup

1. Create a new **Collection** called `Velvet Brew Auth`.
2. Add two requests:
   - `POST` → `http://localhost/velvet-brew/api/signup.php`
   - `POST` → `http://localhost/velvet-brew/api/login.php`
3. For each request:
   - **Headers** tab → add `Content-Type: application/json`
   - **Body** tab → select **raw** → **JSON** → paste the example body above.
