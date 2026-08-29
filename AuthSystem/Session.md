# Session Based Authentication — Step-by-Step Notes

---

## STEP 1: What is Session Based Authentication?

Session-based authentication is a **stateful** authentication method — meaning the server **remembers** who is logged in by storing session data on the server side.

- Unlike JWT (which is self-contained and stateless), here the server keeps a record of every logged-in user.
- The client only holds a small reference (Session ID) — not the actual user data.

👉 Now let's see what "session" actually means and where it lives.

---

## STEP 2: What is a "Session"?

A session is basically a **temporary record on the server** that stores info about a logged-in user, such as:

```
{
  "sessionId": "sess_abc123xyz",
  "userId": "u_5541",
  "role": "user",
  "createdAt": "...",
  "expiresAt": "..."
}
```

- This data is stored in server memory, a database, or a fast in-memory store (like Redis).
- Each session is tied to one **unique Session ID**.

👉 Now let's understand how this Session ID travels between client and server.

---

## STEP 3: What is a Cookie (and why it matters here)?

- A **Cookie** is a small piece of data the server asks the browser to store.
- In session auth, the server sends the **Session ID** to the client via a cookie (usually named something like `connect.sid` or `session_id`).
- The browser **automatically** attaches this cookie on every future request to that domain — so the client doesn't need to manually attach anything.

**Important cookie settings for security:**
| Flag | Purpose |
|------|---------|
| `HttpOnly` | JavaScript cannot access the cookie → protects against XSS |
| `Secure` | Cookie only sent over HTTPS |
| `SameSite` | Controls whether cookie is sent on cross-site requests → protects against CSRF |

👉 Now that we know Session + Cookie basics, let's walk through the full login flow.

---

## STEP 4: Session Based Authentication Flow (Full Process)

1. **User Login**
   - User submits credentials (username/password) to the server.

2. **Server Verifies Credentials**
   - Server checks credentials against the database.

3. **Server Creates a Session**
   - If valid, server generates a unique **Session ID** and stores session data (userId, role, expiry, etc.) in server-side storage (memory / DB / Redis).

4. **Session ID Sent to Client**
   - Server sends the Session ID back to the browser inside a **Set-Cookie** header.
   - Browser stores this cookie automatically.

5. **Client Sends Cookie on Each Request**
   - For every subsequent request, the browser **automatically** attaches the cookie (containing Session ID) — no manual work needed on client side.

6. **Server Looks Up the Session**
   - On each request, server reads the Session ID from the cookie.
   - Server looks up that Session ID in its storage (DB/Redis/memory) to find the matching session data.

7. **Access Granted/Denied**
   - If session found & not expired → request is processed, user treated as authenticated.
   - If session not found / expired → server responds with 401 Unauthorized (user needs to log in again).

8. **Logout**
   - Server **deletes the session** from storage.
   - Cookie becomes useless (session no longer exists) even if it's still in the browser.

👉 Now let's compare this with JWT to see the core structural difference.

---

## STEP 5: Where is Data Stored? (Core Concept)

This is the single biggest difference from JWT:

| | Session Based Auth | JWT Based Auth |
|---|---|---|
| Where is user data stored? | **Server side** (DB/Redis/memory) | **Inside the token itself** (client side) |
| What does client hold? | Just a Session ID (random string) | The entire encoded token (Header+Payload+Signature) |
| Server needs to look up data? | ✅ Yes, every request | ❌ No, just verifies signature |
| Stateful or Stateless? | **Stateful** | **Stateless** |

👉 Now let's understand how the server actually looks up and validates sessions.

---

## STEP 6: Session Storage Options

The server needs somewhere to keep session data. Common options:

| Storage Type | Description |
|---|---|
| **In-Memory** (e.g., default Express session store) | Fast, but lost on server restart. Not good for multiple server instances. |
| **Database** (SQL/NoSQL) | Persistent, survives restarts, but slower lookup. |
| **Redis / Memcached** | Fast in-memory key-value store, persists across restarts, works well with multiple server instances (shared session store) — most commonly used in production. |

👉 Since sessions are stateful, this creates a challenge in multi-server setups — let's look at that next.

---

## STEP 7: Scaling Problem — Multiple Servers

If you have **multiple servers** (load-balanced) behind a load balancer:

- **Problem:** If User logs in via Server A (session stored in Server A's memory), but next request goes to Server B — Server B won't have that session → user gets logged out unexpectedly.

**Solutions:**
1. **Sticky Sessions** — Load balancer always routes the same user to the same server. (Simple but reduces load balancing efficiency.)
2. **Centralized Session Store** — Use Redis/DB shared by all servers, so any server can look up any session. (Most common, scalable solution.)

👉 Now let's look at session expiry and renewal.

---

## STEP 8: Session Expiry & Renewal

- Sessions have an **expiry time** set when created (e.g., 30 minutes of inactivity, or a fixed duration).
- **Sliding expiration:** Expiry time resets every time the user makes a request (keeps active users logged in).
- **Absolute expiration:** Session expires after a fixed time no matter what (e.g., must re-login after 24 hours).
- Expired sessions are usually cleaned up (deleted) from storage — either lazily (on lookup) or via a scheduled cleanup job.

👉 Now let's cover the security considerations specific to session-based auth.

---

## STEP 9: Security Considerations

- Use `HttpOnly` + `Secure` + `SameSite` cookie flags (protects against XSS & CSRF as covered in Step 3).
- Use HTTPS always — session cookies can be stolen over plain HTTP (session hijacking).
- Regenerate Session ID after login (**session fixation** protection) — prevents attacker from pre-setting a known session ID before login.
- Set reasonable expiry — don't let sessions live forever.
- Implement proper logout — actually delete session from server storage, not just clear cookie on client.
- Use CSRF tokens for state-changing requests (since cookies are sent automatically by browser, CSRF is a real risk with session auth).
- Limit concurrent sessions per user if needed (e.g., only 1 active session at a time).

👉 Finally, let's do a side-by-side comparison summary with JWT.

---

## STEP 10: Session Auth vs JWT Auth — Final Comparison

| Feature | Session Based Auth | JWT Based Auth |
|---|---|---|
| State | Stateful (server remembers) | Stateless (server doesn't store anything) |
| Data storage | Server (DB/Redis/memory) | Client (inside token) |
| Client sends | Session ID (via cookie) | Full token (via header/cookie) |
| Scalability | Needs shared store or sticky sessions | Easily scalable (no server-side lookup needed) |
| Revocation | Easy (just delete session from server) | Hard (token valid until expiry unless blacklist maintained) |
| Best for | Traditional web apps, single domain apps | APIs, microservices, mobile apps, cross-domain auth |
| Risk | CSRF (mitigated via SameSite/CSRF tokens) | XSS if stored in localStorage; token theft valid till expiry |

---

## STEP 11: Final Summary

**Key takeaway:**
- Session Auth = Server remembers everything, client just holds a reference (Session ID) → easy to revoke, but needs server storage & scaling strategy.
- JWT Auth = Client holds everything (self-contained token), server just verifies signature → scales easily, but harder to revoke before expiry.

Neither is "better" — the choice depends on your app's architecture (monolith vs microservices, single domain vs multi-domain/mobile clients, revocation needs, etc.)