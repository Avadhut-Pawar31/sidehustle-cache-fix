# Changes Made

## Issues Found

- stale cache after DELETE
- stale cache after UPDATE
- Promise objects cached instead of resolved data
- shared cache keys
- missing TTL
- improper async handling
- invalid cache entries

---

# Improvements Implemented

## Added Namespaced Cache Keys

Used:
- task:ID
- tasks:list

to avoid cache collisions.

---

## Added TTL

Implemented expiration for all cache entries.

---

## Added Cache Invalidation

Cleared cache after UPDATE and DELETE operations.

---

## Fixed Async Issues

Added missing await statements.

---

## Prevented Invalid Caching

Avoided caching null responses.

---

## Improved Reliability

System now behaves consistently and predictably.

Caching reliability improvements completed.