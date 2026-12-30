# VoiceBite API Reference

Base URL (development): `http://localhost:8000`. All responses are JSON. Interactive
OpenAPI docs: `http://localhost:8000/docs`.

Authentication uses JWT bearer tokens issued by `/api/auth/login` and
`/api/auth/register`; send them as `Authorization: Bearer <token>`. Guest carts live in
the browser (localStorage) and guest checkout remains possible; authenticated carts and
orders are scoped server-side to the token's user.

## Health and configuration

### `GET /api/health`

```json
{ "status": "ok", "database": "connected" }
```

`database` is `unavailable` when MongoDB cannot be reached; the API still serves other
routes that do not require storage.

### `GET /api/config`

```json
{ "deliveryFee": 30.0, "taxRatePercent": 5.0, "currency": "INR" }
```

## Catalogue

### `GET /api/foods`

Query parameters (all optional): `q` (free text), `category` (exact, case-insensitive),
`isVeg` (true/false), `minPrice`, `maxPrice`, `restaurant` (substring, case-insensitive),
`onlyAvailable` (true/false), `limit` (1-200, default 100). Results are sorted by rating.

```json
{
  "foods": [
    {
      "id": "6b34b5860155bb65ca051254",
      "name": "Chicken Biryani",
      "description": "Fragrant basmati rice slow-cooked with tender chicken, saffron and spices.",
      "category": "Biryani",
      "price": 180.0,
      "image": "https://images.unsplash.com/...",
      "emoji": "🍛",
      "isVeg": false,
      "rating": 4.7,
      "available": true,
      "restaurant": "Hyderabad Biryani House"
    }
  ],
  "count": 1
}
```

### `GET /api/foods/search?q=biryani`

Same response shape; matches names, descriptions, categories and restaurant names.

### `GET /api/foods/{id}`

Returns one food object or `404` with `{"detail": "Food item not found"}`. Malformed ids
return `400`.

### `GET /api/categories`

```json
{
  "categories": [
    { "id": "...", "name": "Biryani", "emoji": "🍛", "itemCount": 3 },
    { "id": "...", "name": "Vegetarian", "emoji": "🥗", "itemCount": 18 }
  ]
}
```

`Vegetarian` and `Non-Vegetarian` are dietary slices over the whole menu; other counts
are per-category.

### `GET /api/restaurants` · `GET /api/restaurants/{id}/foods`

Restaurant objects contain `name`, `cuisine`, `rating` and `deliveryTimeMinutes`. The
second endpoint returns `{ "restaurant": {...}, "foods": [...], "count": n }`.

## Authentication

### `POST /api/auth/register`

```json
{ "name": "Aarav Sharma", "email": "aarav@example.com", "phone": "9876543210", "password": "secret123" }
```

Returns `201` with `{ "accessToken": "...", "tokenType": "bearer", "user": {...} }`.
Passwords are stored as bcrypt hashes. Validation errors return `422`; an existing email
returns `409`.

### `POST /api/auth/login`

```json
{ "email": "demo@voicebite.local", "password": "Demo@123" }
```

Returns the same token payload. Wrong credentials return `401`.

### `GET /api/auth/profile` (bearer)

Returns the current user's public profile including `role`.

## Cart (bearer required)

| Endpoint | Body | Effect |
|---|---|---|
| `GET /api/cart` | – | Current cart; prices/availability re-derived from the foods collection |
| `POST /api/cart/add` | `{"foodId": "...", "quantity": 2}` | Add/increment an item |
| `PUT /api/cart/update` | `{"foodId": "...", "quantity": 3}` | Set an absolute quantity (0 removes) |
| `DELETE /api/cart/remove/{foodId}` | – | Remove an item |
| `DELETE /api/cart/clear` | – | Empty the cart |

Every response returns the recomputed cart: `{ "id": "...", "items": [...], "subtotal": 410 }`.
Unauthenticated calls return `401`; unknown foods return `404`; unavailable foods return
`409`.

## Orders

### `POST /api/orders`

```json
{
  "items": [{ "foodId": "...", "quantity": 2 }, { "foodId": "...", "quantity": 1 }],
  "deliveryAddress": {
    "name": "Aarav Sharma", "phone": "9876543210", "address": "12 MG Road",
    "city": "Bengaluru", "state": "Karnataka", "pincode": "560001"
  },
  "paymentMethod": "cash_on_delivery"
}
```

`paymentMethod` is one of `cash_on_delivery`, `upi_demo`, `online_payment_placeholder`.
The backend prices every line from the database, validates availability, computes
`subtotal`, `deliveryFee`, `tax` and `total`, stores the order in MongoDB, and — for
authenticated callers — clears the server cart only after the insert succeeds. The
response is the full order document with `orderStatus: "Order Placed"`, a UTC `createdAt`
and `estimatedDeliveryMinutes`.

### `GET /api/orders`

Authenticated callers receive their own orders; admins receive all orders; anonymous
callers receive guest orders only.

### `GET /api/orders/{id}`

Order detail. Orders owned by a user are readable only by that user or an admin (`403`
otherwise); guest orders are readable anonymously for confirmation screens.

### `POST /api/orders/{id}/simulate-status`

Demo tracking: advances the order one step along Order Placed → Order Confirmed → Food
Preparing → Out for Delivery → Delivered. Restricted to the order's owner or an admin.

### `GET /api/orders/{id}/events`

Server-sent events stream for live tracking. It sends the current order snapshot
immediately as an `order` event, then one `event: order` frame with the full updated
order document after every status change (admin status update or simulated advance),
with periodic `: keep-alive` comments so proxies keep the connection open. Access
rules match `GET /api/orders/{id}`. Clients subscribe with `EventSource` and update
their tracking timeline from each frame; the publish/subscribe layer lives in
`app/services/orderEvents.py` and can be swapped for Redis or a broker without changing
the routes.

### `PUT /api/orders/{id}/status?status=Delivered` (admin)

Sets an explicit status. Allowed values: the five pipeline steps plus `Cancelled`;
anything else returns `422`, and non-admin tokens return `403`.

## Voice

### `POST /api/voice/process`

```json
{
  "text": "Add two chicken biryanis",
  "sessionId": "browser-generated-stable-id",
  "cart": [{ "foodId": "...", "name": "Coke", "price": 50, "quantity": 1 }]
}
```

`cart` is only used for guest sessions so the backend can speak accurate totals; it is
never trusted for pricing an order. Response:

```json
{
  "intent": "ADD_TO_CART",
  "response": "Sure! Chicken Biryani is available for ₹180 each. I have added 2 Chicken Biryanis to your cart. Your subtotal is ₹360.",
  "actions": [{ "type": "localAdd", "foodId": "...", "quantity": 2 }],
  "matches": [ /* full food cards */ ],
  "navigateTo": null,
  "requiresClarification": false
}
```

For authenticated callers, action types are `add` / `setQuantity` / `remove` and are
already applied to the server cart; for guests they are `localAdd` / `localSetQuantity` /
`localRemove` / `localClear`, which the browser applies to its own cart. Ambiguous dish
requests set `requiresClarification: true` and store the candidates in the voice session;
a following reply like "1" or the exact dish name resolves them. Recognised intents:
GREETING, HELP, SEARCH_FOOD, ADD_TO_CART, REMOVE_FROM_CART, UPDATE_QUANTITY, VIEW_CART,
CART_COUNT, GET_TOTAL, CLEAR_CART, CHECKOUT, TRACK_ORDER, UNKNOWN.

## Admin (admin bearer required)

| Endpoint | Purpose |
|---|---|
| `GET /api/admin/stats` | Users/foods/categories/restaurants/orders counts, revenue and per-status order counts |
| `GET /api/admin/users` | Registered users with roles (no password material) |
| `POST /api/admin/foods` | Create a food item |
| `PUT /api/admin/foods/{id}` | Replace a food item's fields |
| `DELETE /api/admin/foods/{id}` | Delete a food item |
| `POST /api/admin/categories` | Create a category (duplicate names return 409) |
| `DELETE /api/admin/categories/{id}` | Delete a category |
| `POST /api/admin/restaurants` | Create a restaurant |
| `PUT /api/admin/restaurants/{id}` | Update cuisine/rating/delivery time |
| `DELETE /api/admin/restaurants/{id}` | Delete a restaurant |

Food payloads require `name`, `description`, `category`, `price > 0`, and accept
`image`, `emoji`, `isVeg`, `rating` (0-5) and `available`. Non-admin tokens receive
`403` on every `/api/admin/*` route.

## Optional LLM voice fallback

When `VOICE_LLM_API_KEY` is set, unrecognised commands (intent `UNKNOWN`) are retried
once through the configured model before the standard fallback message is returned. The
model receives the original command plus the live menu and category names. Its JSON
reply is sanitised:

- `intent` must be in the allowed set (mutating intents only: ADD_TO_CART,
  REMOVE_FROM_CART, UPDATE_QUANTITY and read-only ones through TRACK_ORDER).
- `quantity` is clamped to 1–20.
- `category` is matched case-insensitively against the live catalogue; unknown values
  are cleared rather than passed through.
- `maxPrice` outside 0–10 000 is cleared.
- `direction` accepts only `"up"` or `"down"`.

The sanitised entities are then compiled into a canonical natural-language command
("add 2 Chicken Biryani", "show vegetarian Biryani below 200 rupees") and re-dispatched
through the full deterministic pipeline — including menu matching, availability
validation and cart authorisation — so the model never accesses the database or carts
directly.

Configure in `backend/.env`:

```
VOICE_LLM_API_KEY=sk-...
VOICE_LLM_BASE_URL=https://api.openai.com/v1   # any OpenAI-compatible endpoint
VOICE_LLM_MODEL=gpt-4o-mini
```

Leave `VOICE_LLM_API_KEY` empty (the default) to keep the assistant fully deterministic.
