# Security Specification & Payload-First TDD

## 1. Data Invariants

1. **Identity Isolation**: Every `LostItem` document in `/lost_items/{itemId}` belongs strictly to a single verified user (`ownerId == request.auth.uid`, `email_verified == true`). No user may read, list, create, update, or delete another user's lost items.
2. **Initial Status Lock**: Newly created items must start with `status == "보관중"` and use server timestamps (`request.time`) for `createdAt` and `updatedAt`.
3. **Terminal State Transition**: Only items currently in `"보관중"` status may be updated, and only via the return-completion action changing `status` to `"반환 완료"` and `updatedAt` to `request.time`. Once `"반환 완료"`, the document is terminally locked against further updates.
4. **Strict Schema & Bounds**: All strings enforce explicit `.size()` bounds (`itemName` 1..100, `category` 1..50, `foundLocation` 1..120, `ownerId` 1..128 alphanumeric/dash/underscore). Shadow fields are rejected via `hasOnly`.

## 2. Dirty Dozen Adversarial Payloads

1. **Unauthenticated Create**: `request.auth == null` -> `PERMISSION_DENIED`.
2. **Unverified Email Create**: `request.auth.token.email_verified == false` -> `PERMISSION_DENIED`.
3. **Identity Spoofing on Create**: `ownerId: "victim-uid"` != `request.auth.uid` -> `PERMISSION_DENIED`.
4. **Initial Status Bypass**: Creating item with `status: "반환 완료"` -> `PERMISSION_DENIED`.
5. **Shadow Field Injection**: Creating item with extra field `isAdmin: true` -> `PERMISSION_DENIED`.
6. **Client Timestamp Forgery**: `createdAt` != `request.time` -> `PERMISSION_DENIED`.
7. **Oversized String Poisoning**: `itemName` of length 101+ or `foundLocation` of length 121+ -> `PERMISSION_DENIED`.
8. **Invalid Document ID Poisoning**: Creating `/lost_items/bad$id` or 200-char ID -> `PERMISSION_DENIED`.
9. **Cross-User Read/List**: User B listing `/lost_items` without `where("ownerId", "==", userB.uid)` or reading User A's doc -> `PERMISSION_DENIED`.
10. **Immutable Field Tampering on Update**: Attempting to alter `itemName`, `ownerId`, or `createdAt` during update -> `PERMISSION_DENIED`.
11. **Terminal State Reversal**: Attempting to revert `status` from `"반환 완료"` back to `"보관중"` -> `PERMISSION_DENIED`.
12. **Type Poisoning on Update**: Sending `status: 123` or `status: "기타"` during update -> `PERMISSION_DENIED`.
