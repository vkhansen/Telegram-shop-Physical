# Card 43: Production Reliability (Telegram adapter)

## Implementation Status

> **Open** | Consolidated 2026-12-26 from former CARD-43 tests + CARD-44 G7 + audit test gaps.  
> **OAuth is not this card** — see [CARD-39](CARD-39-web-oauth-ticket-portal.md) / [CARD-42](../done/CARD-42-google-oauth-credentials-runbook.md).

**Priority:** **P0 — only engineering card in front of channel polish**  
**Effort:** ~1 week (tests first, then remaining service migrations)  
**Depends on:** CARD-23/24/25 (money + suite) · CARD-32 services · UNIFIED-BACKEND law

---

## Why

M0 raised coverage and locked payment integrity, but the **Telegram adapter** still has thin tests and a few handler→ORM shortcuts. Those paths take money, move kitchen/rider status, notify staff, and consume stock. CI can stay green while they break.

Product audits (`MISSING_FEATURES.md`, `test-coverage-audit.md`) are stale on features (phone validation, bare-except already shipped) and still right on **these** gaps.

---

## Work (one card, two slices)

### Slice A — Tests (ship first)

| Area | What to cover |
|------|----------------|
| Commerce handlers | `order_handler` payment dispatch table + fallback; invalid status; Maps/GPS via `bot.utils.location`; coupon apply/reject |
| Kitchen/rider | `order_management` quick transitions: valid vs invalid; `with_for_update`; notify mocked at Messenger |
| Notifications | `bot/payments/notifications.py` — each `notify_*`: messenger called, failure logged, no crash on missing chat |
| Inventory | Last-unit concurrent reservation; item removed while in cart; reservation TTL (`reservation_cleaner`) |
| Access | `HasPermissionFilter` grant/deny; banned user cannot browse/checkout |

### Slice B — Remaining handler → services (G7)

Cart/checkout/tickets on Telegram already call services. Finish:

1. Cart **modifier** add/update/remove only via `bot.services.cart` (or a modifiers service used by cart).
2. **Delivery chat** persist + fan-out via a service + Messenger port (no handler ORM + `get_shared_bot()`).
3. Capability mask before mutation. Keep `test_abstraction_boundaries` (no aiogram in services).

---

## Out of this card

- Google OAuth / Funnel login (CARD-39, parked to the side)
- LINE/IG go-live credentials and Meta review (CARD-16 / CARD-33)
- Funnel CAPTCHA / Resend / TG opt-in (CARD-36)
- Raising `fail_under` as the goal
- Playwright rewrite of Telegram
- Admin goods CRUD FSM
- Rename `users.telegram_id` (G8)
- Shared multi-channel checkout FSM (G9, accepted)
- Admin/kitchen/driver extracted to services (ops stay Telegram)

---

## Exit criteria

- [ ] pytest: payment dispatch fallback, one invalid kitchen transition, one last-unit race
- [ ] notifications unit tests with Messenger mock (no live Telegram)
- [ ] `HasPermissionFilter` grant and deny
- [ ] Customer commerce mutations in `cart_handler` / `delivery_chat_handler` are DTO + render only
- [ ] PLATFORM-ABSTRACTION G7 checkbox closed
- [ ] This file moved to `docs/done/`; board updated
