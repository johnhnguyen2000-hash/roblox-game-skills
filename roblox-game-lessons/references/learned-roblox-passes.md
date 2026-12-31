# Learned: Roblox passes (2026-12-24)

Full plan: `~/Downloads/Roblox Game HQ/DEAD LINE Game Pass Plan.md`

- Real prices are public: `apis.roblox.com/game-passes/v1/universes/<id>/game-passes?passView=Full&pageSize=100` and `apis.roblox.com/developer-products/v2/universes/<id>/developerproducts?limit=100`. Use these, not guide sites (which conflict).
- Horror norm: revive 30–70, skin packs 149–200, single looks 29–99, gift versions of items. Revives remove fear, so we don't sell them.
- Never sell what isn't playable yet. Sell nothing that changes survival; make paid trails cast no light.
- Passes are one-time, developer products repeat. Never hard-code prices: [regional pricing](https://create.roblox.com/docs/production/monetization/managed-pricing) is on by default.
- [Pass rules](https://create.roblox.com/docs/production/monetization/passes): promoted passes 50–800; free trials exist since Dec 2026 (off by default), so don't cache ownership.
- [Refunds](https://devforum.roblox.com/t/new-transaction-refunded-webhook-notifies-when-a-purchase-is-cancelled/4890339): passes are revoked for you; products you must remove yourself.
- [Creators keep 70%](https://create.roblox.com/docs/production/earn-on-roblox).
- [Paid random items](https://create.roblox.com/docs/production/monetization/randomized-virtual-items-policy) need odds and restrictions: avoid.
- Claim, not proof: start cheap, no join popups ([2021](https://devforum.roblox.com/t/roblox-game-monetization-guide/1235207)); under 1% spend ([2025](https://devforum.roblox.com/t/what-is-a-good-price-threshold-for-game-passes/3598052)).
- Tried yet: no.
