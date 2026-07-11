# Security Spec for Sada Al-Arab Voice Blueprint

## Data Invariants
1. Users must own their own profiles.
2. Voice rooms have an owner and seats; access to seats depends on room ownership.
3. Only the owner can modify room configuration.
4. Gifts are transactional and immutable once sent.
5. Clans are owned by one user and have an XP balance.

## The "Dirty Dozen" Payloads

### Identity
1. **Spoofing Owner:** `update room { owner_id: "other_user_id" }` (Payload attempts to change owner).
2. **Self-Admin Role:** `create user { role: "admin" }` (Payload attempts to set own role).
3. **Empty ID:** `create voice_rooms { id: "" }` (Payload attempts to create with empty ID).

### Integrity
4. **Invalid Type:** `update room { max_seats: "not_a_number" }` (Payload attempts to set string as number).
5. **Ghost Field:** `create user { is_verified: true }` (Payload includes unauthorized field).
6. **Negative Coin:** `update user { coins_balance: -100 }` (Payload attempts negative coin balance).

### State
7. **Terminal State Shortcut:** `update room { status: "active" }` when status is "finished".
8. **Orphan Write:** `create seat { room_id: "non_existent_room" }` (Payload attempts to reference non-existent room).
9. **Timestamp Manipulation:** `create gift_log { timestamp: "2000-01-01" }` (Payload provides custom timestamp).

### Resource Poisoning
10. **ID Poisoning:** `create voice_rooms { id: "a".repeat(2000) }` (Payload with oversized ID).
11. **Massive Field:** `update user { bio: "a".repeat(2000000) }` (Payload with 2MB bio string).
12. **Array Overflow:** `update user { badges: ["a".repeat(1000)] }` (Payload attempts oversized array element).
