# TOPIC 2: HTTP — THE LANGUAGE APIs SPEAK

## 1. What HTTP is (precise)

**HTTP (HyperText Transfer Protocol)** is a **communication protocol** that defines:

* how requests are sent
* how responses are returned
* how clients and servers talk

APIs don’t invent a new language.
They use **HTTP**.

If you understand HTTP, APIs stop being mysterious.

---

## 2. Why APIs use HTTP

HTTP is used because it is:

* universal (works everywhere)
* stateless (scales well)
* simple (request → response)
* already supported by browsers, servers, tools

APIs are just **structured HTTP usage**.

---

## 3. HTTP request structure (memorize this)

An HTTP request has **four parts**:

### 1. URL (where)

Example:

```
https://api.example.com/users/42
```

Meaning:

* protocol: `https`
* domain: `api.example.com`
* resource path: `/users/42`

The URL identifies **what resource you are talking to**.

---

### 2. Method (what action)

The method defines **intent**.

Main ones used in APIs:

* `GET` → read data
* `POST` → create / submit data
* `PUT` → replace data
* `PATCH` → partially update data
* `DELETE` → remove data

Wrong method = wrong request, even if the URL is correct.

---

### 3. Headers (metadata)

Headers carry **instructions and context**.

Common headers:

* `Authorization` → who you are
* `Content-Type` → data format you’re sending
* `Accept` → format you want back

Headers do not contain the main data.
They describe **how to treat the request**.

---

### 4. Body (data)

Optional. Used when sending data.

Usually in **JSON** format.

Example:

```json
{
  "name": "Alex",
  "email": "alex@example.com"
}
```

* `GET` → usually no body
* `POST / PUT / PATCH` → body required

---

## 4. HTTP response structure

A server response has **three parts**:

### 1. Status code (truth indicator)

This tells you what happened.

Key ones:

* `200` → success
* `201` → created successfully
* `400` → invalid request
* `401` → not authenticated
* `403` → not allowed
* `404` → resource not found
* `500` → server error

Never ignore status codes.
They matter more than the data.

---

### 2. Headers (metadata)

Describe:

* response format
* caching rules
* server info

Usually not touched at beginner level, but important later.

---

### 3. Body (data or error)

Usually JSON.

Success example:

```json
{
  "id": 42,
  "name": "Alex"
}
```

Error example:

```json
{
  "error": "Unauthorized access"
}
```

---

## 5. Statelessness (critical concept)

HTTP is **stateless**:

* each request is independent
* server does not remember previous requests

If memory is needed:

* tokens
* sessions
* cookies

Statelessness = scalability.

---

## 6. Why this matters for APIs

APIs rely on HTTP to:

* standardize communication
* separate intent from implementation
* allow any language to talk to any server

Python, Java, JS — doesn’t matter.
HTTP is the common layer.

---

## Summary (lock this in)

* APIs speak HTTP
* Requests = URL + Method + Headers + Body
* Responses = Status code + Headers + Body
* Status codes tell the real story
* HTTP is stateless by design

---
