# JWT (JSON Web Token) Based Authentication — Step-by-Step Notes

---

## STEP 1: What is JWT?

JWT (JSON Web Token) is an open standard (RFC 7519) for securely transmitting information between two parties as a **compact, URL-safe, self-contained token**.

- "Self-contained" means the token itself carries all the info needed to verify the user — server doesn't need to store session data.
- Mainly used for **Authentication** and **Information Exchange**.

👉 Once you understand *what it is*, next question is: *what does it look like?*

---

## STEP 2: Structure of a JWT

A JWT looks like this:

```
xxxxx.yyyyy.zzzzz
```

It has **3 parts**, separated by dots (`.`):

| Part | Name | Purpose |
|------|------|---------|
| 1 | **Header** | Metadata — algorithm & token type |
| 2 | **Payload** | Data / Claims about the user |
| 3 | **Signature** | Verifies token wasn't tampered with |

Format = `Base64Url(Header).Base64Url(Payload).Base64Url(Signature)`

👉 Now let's understand each of these 3 parts one by one, in the order they're built.

---

## STEP 3: Header (Part 1)

Contains metadata about the token:

```
{
  "alg": "HS256",   // signing algorithm used
  "typ": "JWT"      // token type
}
```

- `alg` → which algorithm is used to sign the token (HS256, RS256, etc.)
- `typ` → always "JWT"

This JSON is then **Base64Url encoded** to form the first part of the token.

---

## STEP 4: Payload / Claims (Part 2)

The payload contains **claims** — statements about an entity (usually the user) plus additional data.

### Types of Claims:

1. **Registered Claims** (predefined, recommended but not mandatory)
   - `iss` (issuer) — who issued the token
   - `sub` (subject) — the user/entity the token is about
   - `aud` (audience) — who the token is intended for
   - `exp` (expiration time) — when token becomes invalid
   - `nbf` (not before) — token not valid before this time
   - `iat` (issued at) — when the token was created
   - `jti` (JWT ID) — unique identifier for the token

2. **Public Claims**
   - Custom claims, but should be defined in the IANA JWT registry or be collision-resistant (namespaced) to avoid conflicts.

3. **Private Claims**
   - Custom claims agreed between parties (e.g., `userId`, `role`, `email`) — app-specific, not registered or public.

⚠️ **Important:** Payload is only **encoded**, NOT encrypted. Anyone can decode and read it. Never put sensitive data (passwords, secrets) inside it.

This JSON is also **Base64Url encoded** → becomes the second part of the token.

👉 Now that Header and Payload are ready, the next step is to lock them together with a Signature.

---

## STEP 5: Signature (Part 3)

This is what makes the JWT **trustworthy and tamper-proof**.

### How it's created:

```
Signature = HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secretKey
)
```

(or using a private key, if using an asymmetric algorithm like RS256)

**Visual breakdown:**

```
Signing Algorithm (data, secret key)
        │
        ▼
   data to sign  ────────► Only known to server
```

```
HS256( encodedHeader.encodedPayload , secretKey )  ───►  signed output
        └──────────── inputs ────────────┘
```

- The server takes the encoded header + encoded payload, combines them, and signs them using a **secret key** (symmetric) or **private key** (asymmetric).
- This signature is appended as the 3rd part of the token.
- Signature = a function of **all 3 inputs**: header, payload, and secret key.

### What changes when something changes?

| What changes | Header part | Payload part | Signature part |
|---|---|---|---|
| **Payload** changes | ❌ same | ✅ changes | ✅ changes |
| **Header** changes | ✅ changes | ❌ same | ✅ changes |
| **Secret Key** changes | ❌ same | ❌ same | ✅ changes |

**Why this happens (logic):**
- Signature = `HS256(encodedHeader + "." + encodedPayload, secretKey)`
- Since payload, header, and secret key are all inputs to this function — changing ANY one of them changes the output (signature).
- But changing the secret key doesn't touch header/payload text — it only changes what the signature computes to.

**Why this matters (security angle):**
This is exactly why JWT is *tamper-evident*. If an attacker modifies the payload (e.g., `role: "user"` → `role: "admin"`) without knowing the secret key, they cannot regenerate a matching signature. When the server recalculates the signature and compares it with the token's signature, it won't match → token is rejected.

👉 Now that you know how a token is built (Header + Payload + Signature), let's understand the encoding technique used to build it.

---

## STEP 6: Encoding — How JWT is Built

Encoding uses **Base64Url encoding** (not plain Base64):

- Base64Url is a URL-safe variant of Base64.
- Differences from standard Base64:
  - `+` → replaced with `-`
  - `/` → replaced with `_`
  - Padding `=` is removed

**Why Base64Url and not Base64?**
Because JWTs are often sent in URLs, headers, or cookies — and standard Base64 characters (`+`, `/`, `=`) can cause issues there.

### Encoding Steps (full build process):
1. Convert Header JSON → Base64Url string
2. Convert Payload JSON → Base64Url string
3. Combine: `Base64Url(header) + "." + Base64Url(payload)`
4. Sign this combined string using algorithm + secret/private key → get Signature
5. Base64Url encode the signature
6. Final Token = `Header.Payload.Signature`

👉 Now that we know how a token is *encoded*, let's see how it's *read back* (decoded) on the server side.

---

## STEP 7: Decoding — How JWT is Read

Decoding is the reverse process:

1. Split the token by `.` into 3 parts: Header, Payload, Signature
2. Base64Url **decode** the Header → get algorithm info (JSON)
3. Base64Url **decode** the Payload → get claims/data (JSON)
4. To verify (NOT just decode), the server:
   - Recomputes the signature using Header + Payload + secret/private key
   - Compares it with the Signature part of the token
   - If they match → token is valid & untampered
   - If they don't match → token is rejected (invalid/tampered)

⚠️ Decoding ≠ Verifying. Decoding just reads the data; verifying checks authenticity using the signature.

👉 Now let's look at what algorithm options exist for STEP 5's signing process.

---

## STEP 8: Signing Algorithms

| Algorithm | Type | Description |
|-----------|------|-------------|
| **HS256** (HMAC + SHA256) | Symmetric | Same secret key used to sign & verify. Simple, fast. |
| **HS384 / HS512** | Symmetric | Same as HS256 but stronger hash variants. |
| **RS256** (RSA + SHA256) | Asymmetric | Private key signs, Public key verifies. Good for distributed systems (microservices) since public key can be shared freely. |
| **RS384 / RS512** | Asymmetric | Stronger RSA variants. |
| **ES256** (ECDSA + SHA256) | Asymmetric | Elliptic curve — smaller keys, faster than RSA, same security level. |
| **PS256** | Asymmetric | RSA-PSS variant, more secure padding than RS256. |
| **none** | — | No signature (NEVER use in production — major security risk). |

### Symmetric vs Asymmetric (quick note):
- **Symmetric (HS256):** One secret key for both signing & verifying → must stay private on server only.
- **Asymmetric (RS256/ES256):** Private key signs (server keeps secret), Public key verifies (can be shared with anyone, e.g., other microservices).

👉 Now that we understand the building blocks (Header, Payload, Signature, Encoding, Algorithms) — let's put it all together in a real authentication flow.

---

## STEP 9: JWT Authentication Flow (Full Process)

1. **User Login**
   - User submits credentials (username/password) to the server.

2. **Server Verifies Credentials**
   - Server checks credentials against the database.

3. **Server Generates JWT**
   - If valid, server creates a JWT (Header + Payload with user info/claims + Signature) using a secret/private key.

4. **Token Sent to Client**
   - Server sends the JWT back to client (response body or HttpOnly cookie).

5. **Client Stores Token**
   - Client stores it (localStorage, sessionStorage, or cookie) depending on app's security approach.

6. **Client Sends Token on Each Request**
   - For subsequent requests, client sends token in the `Authorization` header:
     ```
     Authorization: Bearer <token>
     ```

7. **Server Verifies Token**
   - On each request, server decodes token, verifies signature, checks expiration (`exp`), and other claims.

8. **Access Granted/Denied**
   - If valid → request is processed, user is treated as authenticated.
   - If invalid/expired → server responds with 401 Unauthorized.

9. **Token Expiry & Refresh (optional flow)**
   - Access tokens are usually short-lived (e.g., 15 min).
   - A separate **Refresh Token** (long-lived, stored securely) is used to request a new Access Token without re-login.

👉 Since Step 9 mentioned Refresh Tokens, let's understand the difference clearly.

---

## STEP 10: Access Token vs Refresh Token

| Feature | Access Token | Refresh Token |
|---------|--------------|----------------|
| Purpose | Used to access protected resources | Used to get a new access token |
| Lifespan | Short (minutes) | Long (days/weeks) |
| Sent with every request | Yes | No (only when refreshing) |
| Storage | Memory / short-term storage | Secure storage (HttpOnly cookie preferred) |

👉 Finally, let's cover the security rules to follow when implementing all of the above in a real app.

---

## STEP 11: Security Considerations

- Always use **HTTPS** — tokens can be intercepted over plain HTTP.
- Set proper **expiration (`exp`)** — don't create tokens that live forever.
- Never store sensitive data in payload (it's only encoded, not encrypted).
- Prefer **HttpOnly, Secure cookies** over localStorage for storing tokens (protects against XSS).
- Validate **`alg`** on server side — prevent "algorithm confusion" attacks (e.g., attacker changing `alg` to `none`).
- Use a strong, sufficiently long **secret key** for HMAC-based algorithms.
- Implement **token revocation/blacklisting** strategy if needed (JWTs are stateless by default, so revoking before expiry needs extra handling).
- Rotate signing keys periodically for asymmetric algorithms.

---

## STEP 12: Final Summary

| Part | Encoded? | Encrypted? | Purpose |
|------|----------|------------|---------|
| Header | Yes (Base64Url) | No | Algorithm & type info |
| Payload | Yes (Base64Url) | No | Claims/user data |
| Signature | Yes (Base64Url) | N/A (it's a hash/signature) | Integrity & authenticity check |

**Key takeaway:** JWT = **Encoded**, not **Encrypted**. It's tamper-*evident* (via signature), not tamper-*proof from reading* (anyone can decode header/payload).