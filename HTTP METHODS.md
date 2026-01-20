# TOPIC 3: HTTP METHODS — HOW ACTIONS ARE EXPRESSED

## 1. What an HTTP method is

An **HTTP method** tells the server **what you intend to do** with a resource.

Same URL + different method = **different meaning**.

The server uses the method to decide:

* whether the action is allowed
* how to process the request
* what response to return

---

## 2. The core methods you must know

We focus on **five**. Everything else is noise.

---

### GET — read data

Purpose:

* retrieve data
* make no changes on the server

Key rules:

* no request body (by convention)
* safe and repeatable
* should not modify data

Example use:

* fetch user info
* pull analytics data
* retrieve records

Mental model:

> “Give me data.”

---

### POST — create or submit data

Purpose:

* create a new resource
* submit data for processing

Key rules:

* request body required
* not idempotent (same request ≠ same result)

Example use:

* create a new user
* submit a form
* trigger a job

Mental model:

> “Here is new data. Do something with it.”

---

### PUT — replace data

Purpose:

* fully replace an existing resource

Key rules:

* request body required
* idempotent (same request = same result)
* overwrites entire resource

Example use:

* update all user fields
* replace configuration

Mental model:

> “Replace this resource completely.”

---

### PATCH — partially update data

Purpose:

* modify specific fields only

Key rules:

* request body required
* only specified fields are changed

Example use:

* update email only
* change status flag

Mental model:

> “Change only these fields.”

---

### DELETE — remove data

Purpose:

* delete a resource

Key rules:

* usually no body
* idempotent
* resource is removed or marked inactive

Example use:

* delete user
* remove record

Mental model:

> “Remove this.”

---

## 3. Idempotency (important exam + real-world concept)

A method is **idempotent** if:

* calling it multiple times gives the same result

| Method | Idempotent |
| ------ | ---------- |
| GET    | Yes        |
| PUT    | Yes        |
| PATCH  | Usually    |
| DELETE | Yes        |
| POST   | No         |

Why this matters:

* retries
* network failures
* safe automation

---

## 4. Why method choice matters

Using the wrong method:

* breaks API contracts
* causes security issues
* leads to unexpected bugs
* fails in production systems

Good APIs rely on **method semantics**, not just URLs.

---

## 5. Methods + URLs together (important)

Think in pairs:

```
GET    /users        → get users
POST   /users        → create user
GET    /users/42     → get user 42
PUT    /users/42     → replace user 42
PATCH  /users/42     → update part of user 42
DELETE /users/42     → delete user 42
```

Method + path = meaning.

---

## Summary (lock this in)

* HTTP methods express intent
* Same endpoint ≠ same action
* GET reads, POST creates
* PUT replaces, PATCH modifies
* DELETE removes
* Idempotency matters

---
