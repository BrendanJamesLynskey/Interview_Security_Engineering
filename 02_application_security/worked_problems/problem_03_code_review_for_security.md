# Problem 03: Code Review for Security

## Problem Statement

You are performing a security-focused code review of a Node.js Express API for a fintech application. Review the following code and identify all security issues. For each issue, explain the risk and provide the corrected code.

```javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const mysql = require('mysql');
const app = express();

app.use(express.json());

const JWT_SECRET = "super-secret-key-2026";
const db = mysql.createConnection({
  host: 'localhost', user: 'root', password: 'root', database: 'fintech'
});

app.post('/api/transfer', (req, res) => {
  const token = req.headers.authorization;
  const decoded = jwt.decode(token);

  const { to_account, amount, currency } = req.body;

  const query = `INSERT INTO transfers (from_account, to_account, amount, currency)
                 VALUES ('${decoded.account}', '${to_account}', ${amount}, '${currency}')`;

  db.query(query, (err, result) => {
    if (err) {
      return res.status(500).json({ error: err.message });
    }
    res.json({ success: true, transfer_id: result.insertId });
  });
});

app.get('/api/account/:id', (req, res) => {
  db.query(`SELECT * FROM accounts WHERE id = ${req.params.id}`, (err, result) => {
    if (err) return res.status(500).send(err.stack);
    res.json(result[0]);
  });
});

app.get('/api/statement', (req, res) => {
  const token = req.headers.authorization;
  const decoded = jwt.decode(token);
  const format = req.query.format || 'json';

  if (format === 'pdf') {
    const { execSync } = require('child_process');
    const output = execSync(`wkhtmltopdf https://app.internal/statement/${decoded.account} /tmp/${decoded.account}.pdf`);
    res.sendFile(`/tmp/${decoded.account}.pdf`);
  } else {
    db.query(`SELECT * FROM transactions WHERE account = '${decoded.account}'`,
      (err, result) => {
        res.json(result);
      });
  }
});

app.listen(3000);
```

---

## Worked Solution

### Issue 1: Hardcoded JWT Secret

**Risk:** The JWT signing secret is hardcoded in source code. Anyone with repository access can forge tokens. The secret is also weak (dictionary words).

**Location:** `const JWT_SECRET = "super-secret-key-2026";`

**Fix:**
```javascript
// Load from environment or secrets manager
const JWT_SECRET = process.env.JWT_SECRET;
if (!JWT_SECRET || JWT_SECRET.length < 32) {
  console.error('JWT_SECRET must be set and at least 32 characters');
  process.exit(1);
}
```

### Issue 2: JWT Decoded Without Verification

**Risk:** `jwt.decode()` does NOT verify the signature. It simply parses the payload. An attacker can craft a token with any claims (e.g., `account: "admin_account"`) and the application will trust it. This completely bypasses authentication.

**Location:** `const decoded = jwt.decode(token);` (appears three times)

**Fix:**
```javascript
function authenticateToken(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Authentication required' });
  }
  const token = authHeader.split(' ')[1];
  try {
    req.user = jwt.verify(token, JWT_SECRET, { algorithms: ['HS256'] });
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Invalid or expired token' });
  }
}

// Apply to all protected routes
app.use('/api', authenticateToken);
```

### Issue 3: SQL Injection (Multiple Locations)

**Risk:** All database queries use string interpolation with user-controlled values, making them vulnerable to SQL injection. In a fintech application, this could allow an attacker to transfer funds, access other users' accounts, or exfiltrate the entire database.

**Location:** All three `db.query()` calls.

**Fix:**
```javascript
// Transfer endpoint - parameterized query
const query = 'INSERT INTO transfers (from_account, to_account, amount, currency) VALUES (?, ?, ?, ?)';
db.query(query, [req.user.account, to_account, amount, currency], (err, result) => {
  // ...
});

// Account endpoint - parameterized query
db.query('SELECT * FROM accounts WHERE id = ?', [req.params.id], (err, result) => {
  // ...
});
```

### Issue 4: OS Command Injection

**Risk:** The statement PDF generation uses `execSync` with user-controlled data (from the JWT, which as noted above is not verified). Even with JWT verification, the account value is incorporated into a shell command. An attacker with account name `"; rm -rf / #` could execute arbitrary OS commands.

**Location:** `execSync(\`wkhtmltopdf ... ${decoded.account} /tmp/${decoded.account}.pdf\`)`

**Fix:**
```javascript
const { execFileSync } = require('child_process');

// Use execFileSync with argument array (no shell interpretation)
// Also validate the account ID format
const accountId = req.user.account;
if (!/^[a-zA-Z0-9-]+$/.test(accountId)) {
  return res.status(400).json({ error: 'Invalid account format' });
}

const outputPath = path.join('/tmp', `${accountId}.pdf`);
execFileSync('wkhtmltopdf', [
  `https://app.internal/statement/${accountId}`,
  outputPath
]);
```

### Issue 5: Detailed Error Messages Exposed

**Risk:** Error responses include internal database error messages (`err.message`) and full stack traces (`err.stack`). This reveals database schema, query structure, and technology stack to attackers.

**Location:** `res.status(500).json({ error: err.message })` and `res.status(500).send(err.stack)`

**Fix:**
```javascript
const { v4: uuidv4 } = require('uuid');

function handleError(err, req, res) {
  const errorId = uuidv4();
  console.error(`Error ${errorId}:`, err);  // Log full details server-side
  res.status(500).json({
    error: 'An internal error occurred',
    error_id: errorId
  });
}
```

### Issue 6: Database Root Credentials

**Risk:** The application connects to MySQL as `root` with the password `root`. This violates least privilege -- the application has full database administrative access. A SQL injection would compromise the entire database server.

**Fix:**
```javascript
const db = mysql.createConnection({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,      // Least-privilege application user
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  ssl: { rejectUnauthorized: true }  // Encrypt in transit
});
```

Create a dedicated database user with only the permissions needed:
```sql
CREATE USER 'fintech_app'@'%' IDENTIFIED BY '<strong_password>';
GRANT SELECT, INSERT ON fintech.transfers TO 'fintech_app'@'%';
GRANT SELECT ON fintech.accounts TO 'fintech_app'@'%';
GRANT SELECT ON fintech.transactions TO 'fintech_app'@'%';
```

### Issue 7: No Input Validation on Transfer

**Risk:** The transfer endpoint does not validate the amount (could be negative, zero, or extremely large), currency (could be any string), or account format. A negative amount could reverse the direction of a transfer.

**Fix:**
```javascript
const Joi = require('joi');

const transferSchema = Joi.object({
  to_account: Joi.string().pattern(/^[A-Z0-9]{10,20}$/).required(),
  amount: Joi.number().positive().precision(2).max(1000000).required(),
  currency: Joi.string().valid('USD', 'EUR', 'GBP').required()
});

app.post('/api/transfer', authenticateToken, (req, res) => {
  const { error, value } = transferSchema.validate(req.body);
  if (error) {
    return res.status(400).json({ error: 'Invalid request parameters' });
  }
  // Use validated values...
});
```

### Issue 8: No Authorization Check on Account Endpoint

**Risk:** The account endpoint returns data for any account ID passed in the URL. An authenticated user can access any other user's account details by changing the ID parameter (IDOR/BOLA).

**Fix:**
```javascript
app.get('/api/account/:id', authenticateToken, (req, res) => {
  // Verify the user is requesting their own account
  if (req.params.id !== req.user.account_id) {
    return res.status(403).json({ error: 'Access denied' });
  }
  db.query('SELECT id, name, balance, currency FROM accounts WHERE id = ?',
    [req.params.id], (err, result) => {
      if (err) return handleError(err, req, res);
      if (!result[0]) return res.status(404).json({ error: 'Not found' });
      res.json(result[0]);
    });
});
```

### Issue 9: Missing Security Headers, CORS, Rate Limiting

**Fix:**
```javascript
const helmet = require('helmet');
const cors = require('cors');
const rateLimit = require('express-rate-limit');

app.use(helmet());
app.use(cors({ origin: 'https://app.fintech.example.com' }));

const transferLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 20,
  message: { error: 'Too many transfer requests' }
});
app.use('/api/transfer', transferLimiter);
```

### Issue 10: SSRF in PDF Generation

**Risk:** The PDF generation makes an HTTP request to an internal URL. While the account ID is from the token, this pattern can be exploited if any part of the URL is user-controllable. The internal endpoint `app.internal` may also lack authentication.

**Fix:** The internal statement endpoint should require authentication (pass the user's token). The URL should be constructed safely without user input in the hostname or path structure.

### Summary

| Issue | Severity | Category |
|---|---|---|
| JWT decode without verification | Critical | Broken Authentication |
| SQL Injection (3 locations) | Critical | Injection |
| OS Command Injection | Critical | Injection |
| No authorization on account endpoint | High | Broken Access Control |
| No input validation on transfers | High | Input Validation |
| Hardcoded JWT secret | High | Sensitive Data Exposure |
| Database root credentials | High | Security Misconfiguration |
| Detailed error messages | Medium | Information Disclosure |
| SSRF in PDF generation | Medium | SSRF |
| Missing security headers/CORS/rate limiting | Medium | Security Misconfiguration |
