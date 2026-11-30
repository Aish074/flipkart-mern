# Technical notes

Details behind the [README](../README.md).

## 1. Ad engine

```
Browser events -> POST /api/v1/events -> events collection (MongoDB)
                                              |
GET /api/v1/ads  ->  Interest profile  ->  Eligible campaigns  ->  Ranking  ->  Ads + reason
                                                                               |
                            ad_impression / ad_click events  <-----------------+
                                              |
                                  Admin dashboard (CTR, spend)
```

**Event tracking.** The app sends `product_view`, `product_click`, `add_to_cart`, `search`, `category_visit`, `ad_impression` and `ad_click`. Visitors are identified by a random `sessionId` kept in the browser, plus the user ID when logged in. The server looks the product up and fills in category, brand and price itself, so the browser can't fake them. Events expire after 30 days (TTL index).

**Interest profile.** Built per request from the last 7 days (up to 50 events):
- Event weights: view 1, click 2, add to cart 5, search 1, category visit 1.5, ad click 3. The product on screen counts 3.
- Time decay with a 24-hour half-life.
- An affinity map (`backend/config/affinity.json`) spreads interest to related items, for example laptops to mice and keyboards.

**Campaigns.** A campaign promotes one product. Targeting covers category, subcategory, tags, the price band of the product being viewed, and a trigger event. Each campaign has a bid, an optional daily budget and a placement.

**Eligibility.** Active, matching placement, promoted product in stock and not the one on screen, trigger event seen, viewed price inside the band, today's budget not spent.

**Ranking.**
```
relevance = weighted average of category (0.4), subcategory (0.3), tag (0.3) match scores
score     = relevance x bid x 1 / (1 + 0.25 x times shown in last 24h)
```
Matches below 0.2 relevance are dropped. Each ad carries a readable reason.

**Measurement.** An impression is counted once, when at least half the ad is visible (`IntersectionObserver`). Spend = clicks x bid.

### API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/events` | Record an event (works for anonymous visitors) |
| GET | `/api/v1/ads?sessionId=&placement=&productId=` | Get ranked ads |
| GET / POST | `/api/v1/admin/campaigns` | List (with stats) / create campaigns (admin) |
| PUT / DELETE | `/api/v1/admin/campaign/:id` | Pause or activate / delete (admin) |

### Added files

```
backend/
  models/       eventModel.js, campaignModel.js
  controllers/  eventController.js, campaignController.js, adController.js
  routes/       eventRoute.js, campaignRoute.js, adRoute.js
  utils/        interestProfile.js, adEngine.js, reserveStock.js
  config/       affinity.json
  scripts/      stockRace.js
frontend/src/
  utils/tracker.js
  components/   Ads/AdSlot.jsx, Admin/Campaigns.jsx
```

### Trying it out

1. In the admin panel, add products with a **subcategory** and **tags** (for example a gaming laptop and a gaming mouse).
2. Create a campaign promoting the mouse to shoppers viewing gaming laptops in a price band.
3. Open the laptop page: a "Sponsored for you" box appears, with a reason.
4. Check impressions, clicks and CTR in **Admin > Campaigns**.

## 2. Stock race-condition fix

**Problem.** Stock was only reduced when an admin marked an order as shipped, using read-then-write, and never checked at order time. Two orders arriving together could both pass the check.

**Fix.** `backend/utils/reserveStock.js` reserves stock with one atomic MongoDB operation (`findOneAndUpdate` with a `stock >= quantity` condition) when the order is created. If a multi-item order fails partway, the stock already taken is released. Invalid quantities are rejected, since a negative one would otherwise add stock.

**Reproduce and verify:**
```bash
node backend/scripts/stockRace.js <productId>
```
The script resets that product's stock to 1 and races two buyers. The naive version lets both win. The atomic version lets exactly one win.

| Before | After |
|---|---|
| ![Before](stock-race-before.png) | ![After](stock-race-after.png) |

## 3. Setup notes

| Variable | Notes |
|---|---|
| `MONGO_URI` | MongoDB connection string with a database name, e.g. `/flipkart`. The example file lists `MONGO_URL`, but the code reads `MONGO_URI`. If a `mongodb+srv://` string fails with `querySrv ECONNREFUSED`, use the standard `mongodb://` string from Atlas. |
| `JWT_SECRET`, `JWT_EXPIRE`, `COOKIE_EXPIRE` | Any long random secret and expiry values |
| `CLOUDINARY_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Needed for sign-up (profile picture) and product images |
| Paytm / Stripe / SendGrid / SMTP | Optional for local development |

Admin pages: `/admin/dashboard` and `/admin/campaigns`.

## 4. Known limitations and future work

- A browser can send fake events, so click fraud isn't prevented. A real system would add validation, rate limits and fraud detection.
- Interest belongs to a browser session, not a person.
- Ads are shown on the product page only. The `home` placement exists in the data model but isn't wired into the home page.
- Production ad platforms use ML-predicted click rates, auctions, budget pacing and conversion tracking. This project uses transparent, hand-tuned scoring.
- In the Paytm flow, payment happens before the order is created, so an item that sells out in between returns an error after payment. Reserving stock at checkout with a timeout would fix this.
- Admin review routes don't check the admin role (inherited from the original project, not yet fixed).
- No automated tests yet.
- Privacy: events hold an anonymous session ID and product activity, no personal data. A real deployment would need a consent notice.
