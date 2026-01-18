# TOTP Demo (Frontend Only)

This project is a **pure HTML, CSS (Tailwind), and JavaScript** implementation of **Time-based One-Time Passwords (TOTP)**.  
It demonstrates how OTPs are generated and verified using **industry standards (RFC 6238)**, entirely in the browser.

⚠ **Note:** This is for **learning and demonstration purposes only**. Do not use this frontend-only implementation in production.

---

## 📌 What This Project Does

This demo provides two pages:

1. **OTP Generator (`generate.html`)**  
   Displays the current TOTP based on a shared secret and the current time.

2. **OTP Verifier (`verify.html`)**  
   Accepts a user-entered OTP and verifies it by regenerating the expected OTP(s).

Both pages:

- Use the same shared secret
- Follow the standard TOTP algorithm
- Update every 30 seconds

---

## 🔐 What is TOTP?

**TOTP (Time-based One-Time Password)** is a two-factor authentication method defined in:

- **RFC 6238** – TOTP: Time-Based One-Time Password Algorithm
- Based on **RFC 4226** – HOTP (HMAC-Based One-Time Password)

TOTP generates short numeric codes (usually 6 digits) using:

- A **shared secret**
- The **current time**
- A **cryptographic HMAC function**

The OTP changes every fixed time window (typically **30 seconds**).

---

## ⚙️ How Our Implementation Works

### 1. Shared Secret

Each user has a **secret key** that is known to both:

- The OTP generator
- The OTP verifier

In this demo, the secret is manually entered in both pages for simplicity.

---

### 2. Time Step (Window)

We divide time into fixed windows:

```
TIME_STEP = 30 seconds
```

We compute a time counter:

```js
counter = Math.floor(current_unix_time / 30);
```

This means:

- A new OTP is generated every 30 seconds
- All devices using the same time and secret will compute the same OTP

---

### 3. HMAC Computation

We generate a cryptographic hash using:

```
HMAC-SHA1(secret, counter)
```

This follows the TOTP standard exactly.

---

### 4. Dynamic Truncation

From the HMAC output:

- We extract 31 bits using **dynamic truncation**
- This avoids bias and ensures uniform distribution

---

### 5. OTP Reduction

We convert the extracted value into a 6-digit number:

```
OTP = value % 1_000_000
```

If needed, we pad with leading zeros.

---

### 6. Verification

The verifier:

- Recomputes the OTP using the same secret and time
- Allows for small clock drift by checking:
  - Previous time window
  - Current window
  - Next window

This ensures reliability even if device clocks are slightly out of sync.

---

## 🌍 Time Zones & Global Compatibility

This implementation uses **Unix epoch time (UTC)**:

```js
Math.floor(Date.now() / 1000);
```

Because epoch time is global:

- Germany, India, USA, or any country → **same epoch at the same moment**
- Time zones and daylight savings **do not affect** OTP generation

✔ Fully timezone-safe  
✔ Matches how real-world authenticator apps work

---

## 📜 Standards Followed

This project is aligned with global standards:

### 🔹 RFC 6238 – TOTP

Defines:

- Time-based OTP generation
- Default time step: **30 seconds**
- Default digits: **6**
- Default algorithm: **HMAC-SHA1**

### 🔹 RFC 4226 – HOTP

Defines:

- HMAC-based OTP generation
- Dynamic truncation method

### 🔹 Industry Practices

Used by:

- Google Authenticator
- Microsoft Authenticator
- Authy
- FreeOTP
- Most online banking and enterprise systems

Our implementation matches these standards in:

- Time calculation
- HMAC usage
- Truncation method
- OTP formatting

---

## 🔑 How Secrets Are Normally Shared (Real Systems)

In real applications:

1. Server generates a random secret.
2. Server shows it once as:
   - A **QR code** (`otpauth://` format), or
   - A **manual Base32 key**
3. User scans it with an authenticator app.
4. Both sides store the secret securely.
5. During login:
   - Only the **OTP** is sent
   - The secret is **never transmitted again**

This demo simplifies that by allowing manual entry of the secret.

---

## 🚫 Security Limitations of This Demo

This is **not production-ready**:

- Secrets are visible in the browser
- No encryption at rest
- No rate limiting
- No replay protection
- No backend validation

👉 In real systems:

- OTP verification must happen on the **server**
- Secrets must be **securely stored and encrypted**
- Requests must be protected against brute-force attacks

---

## 🧪 How to Run

1. Save both files in the same folder:
   - `generate.html`
   - `verify.html`
2. Open `generate.html` in a browser.
3. Copy the displayed OTP.
4. Open `verify.html`.
5. Enter the same secret and OTP.
6. Click **Verify** → You should see “OTP is valid”.

---

## 📖 Summary

✔ Implements standard TOTP (RFC 6238)  
✔ Uses HMAC-SHA1, 30-second windows, dynamic truncation  
✔ Timezone-independent and globally compatible  
✔ Demonstrates both generation and verification  
⚠ Frontend-only and for educational use only

---

## 🚀 Possible Enhancements

- Add **QR code enrollment (`otpauth://`)**
- Make it compatible with **Google Authenticator**
- Add a **Node.js / Python / Java backend**
- Store secrets securely in a database
- Add logging, auditing, and rate limiting

---

## 📚 References

- RFC 6238 – Time-Based One-Time Password Algorithm
- RFC 4226 – HMAC-Based One-Time Password Algorithm
- Google Authenticator documentation
- NIST Digital Identity Guidelines (SP 800-63)

---

**Author:** Demo project for learning how TOTP works using web technologies.  
**License:** Educational use only.
