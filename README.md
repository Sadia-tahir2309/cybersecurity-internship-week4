## Cybersecurity Internship – Week 4
## DEVELOPERSHUB CORPORATION

**Intern:** Sadia Tahir  
**Date:** 25 March 2026  
**Deadline:** 14 April 2026  

---

## Project
**Hardening Node.js API Against Common Web Vulnerabilities**

**Focus Areas:** Rate Limiting | Security Headers | Middleware Protection

---

## Introduction
Week 4 focused on **Defense-in-Depth** security, securing the `InternTasks` backend against:  
- Brute-force attacks  
- Browser-based exploits (XSS, Clickjacking)  

---

## Key Implementations

### Rate Limiting
- **Middleware:** express-rate-limit  
- **Limit:** 5 requests per 10 min (/api/login)  
- **Response:** HTTP 429 + custom message  

### Security Headers (Helmet.js)
| Header | Purpose |
|--------|---------|
| Content Security Policy | Prevent XSS |
| X-Frame-Options | Prevent Clickjacking |
| Strict-Transport-Security | Enforce HTTPS |
| X-Content-Type-Options | Prevent MIME-sniffing |

### Middleware Protections
- **CORS** enabled  
- **HPP** (HTTP Parameter Pollution) prevention  

---

## Sample Code Snippet
```js
const express = require('express');
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');
const cors = require('cors');
const hpp = require('hpp');

const app = express();

app.use(helmet());
app.use(cors());
app.use(hpp());

const loginLimiter = rateLimit({
  windowMs: 10*60*1000,
  max: 5,
  message: "Too many login attempts.",
  statusCode: 429
});

app.use('/api/login', loginLimiter);

app.get('/api/login', (req,res) => res.send("Login endpoint secured!"));

app.listen(3000, () => console.log("Server running on port 3000"));
Testing & Verification
Manual stress test: 6 rapid requests → 6th blocked with 429
Header audit: Verified 11+ security headers in Chrome DevTools
Challenges & Solutions
Challenge	Solution
GET requests failing on login	Updated router to handle GET for testing
Syntax errors from code paste	Debugged & cleaned index.js
Conclusion & Next Steps
Week 4 establishes a secure baseline
API no longer vulnerable by default
Next: Input validation, JWT hardening, logging & monitoring
