# EventHub API

EventHub is a Django REST Framework backend API for a simplified event ticketing platform. Users can browse and filter events, reserve seats with capacity validation, and cancel reservations with automatic seat restoration.

---

## Tech Stack

- **Language:** Python 3
- **Framework:** Django & Django REST Framework (Serializers, `ModelViewSet`, `DefaultRouter`)
- **Database:** SQLite (`db.sqlite3`)
- **Middleware:** Custom `RequestLoggingMiddleware` for request/response timing logs

---

## Project Structure

```text
eventhub/
├── manage.py
├── eventhub/
│   ├── settings.py
│   └── urls.py
├── events/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   ├── middleware.py
│   └── migrations/
│       └── 0001_initial.py
├── screenshots/
│   ├── reservation_created.png
│   ├── overbooking_error.png
│   └── reservation_cancelled.png
├── requirements.txt
└── README.md
```

---

## Setup & How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/awasthi7/](https://github.com/awasthi7/)<your-repo-name>.git
   cd eventhub
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate        # macOS / Linux
   # venv\Scripts\activate         # Windows
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply database migrations:**
   ```bash
   python manage.py migrate
   ```

5. **Start the development server:**
   ```bash
   python manage.py runserver
   ```

The API will be available at `http://127.0.0.1:8000/api/`.

### Request Logging Middleware
Every incoming HTTP request is logged to the terminal via `events.middleware.RequestLoggingMiddleware` in the following format:
```text
POST /api/reservations/ - 201 - 0.02s
POST /api/reservations/ - 400 - 0.01s
POST /api/reservations/1/cancel/ - 200 - 0.01s
```

---

## API Specification

- **Base URL:** `http://127.0.0.1:8000/api/`
- **Content-Type:** `application/json`
- **Authentication:** None (Open API)

### Data Schemas

#### Event
| Field | Type | Constraints / Notes |
| :--- | :--- | :--- |
| `id` | integer | Read-only, auto-generated |
| `title` | string | Required, max 200 chars |
| `venue` | string | Required, max 200 chars |
| `date` | string | Required, `YYYY-MM-DD` (default ordering: ascending) |
| `total_seats` | integer | Required, `>= 0` |
| `available_seats` | integer | Required, `>= 0`, must be `<= total_seats` |
| `status` | string | Default: `"upcoming"`. Choices: `"upcoming"`, `"ongoing"`, `"completed"`, `"cancelled"` |
| `created_at` | string | Read-only, ISO 8601 datetime |
| `reservations_count` | integer | Read-only, computed count of `"confirmed"` reservations |

#### Reservation
| Field | Type | Constraints / Notes |
| :--- | :--- | :--- |
| `id` | integer | Read-only, auto-generated |
| `event` | integer | Required, ForeignKey referencing `Event.id` |
| `attendee_name` | string | Required, max 200 chars |
| `attendee_email` | string | Required, valid email format |
| `seats_reserved` | integer | Required, `>= 1` |
| `status` | string | Read-only, default: `"confirmed"`. Choices: `"confirmed"`, `"cancelled"` |
| `created_at` | string | Read-only, ISO 8601 datetime (default ordering: descending) |

---

### Event Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/events/` | List all events. Supports `?status=` (exact match) and `?venue=` (case-insensitive substring). |
| `POST` | `/api/events/` | Create a new event. Validates `available_seats <= total_seats`. |
| `GET` | `/api/events/{id}/` | Retrieve a single event with `reservations_count`. |
| `PUT` / `PATCH` | `/api/events/{id}/` | Full or partial update of an event. |
| `DELETE` | `/api/events/{id}/` | Delete an event and cascade-delete its reservations (`204 No Content`). |

#### Example: Create Event — `POST /api/events/`
**Request:**
```json
{
  "title": "PyCon India 2025",
  "venue": "NIMHANS Convention Centre, Bangalore",
  "date": "2025-09-20",
  "total_seats": 500,
  "available_seats": 500,
  "status": "upcoming"
}
```
**Response (`201 Created`):**
```json
{
  "id": 1,
  "title": "PyCon India 2025",
  "venue": "NIMHANS Convention Centre, Bangalore",
  "date": "2025-09-20",
  "total_seats": 500,
  "available_seats": 500,
  "status": "upcoming",
  "created_at": "2025-03-30T10:00:00Z",
  "reservations_count": 0
}
```
**Validation Error (`400 Bad Request`):**
```json
{
  "non_field_errors": ["available_seats cannot exceed total_seats."]
}
```

---

### Reservation Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/reservations/` | List all reservations. Supports `?event_id=` filter. |
| `POST` | `/api/reservations/` | Reserve seats for an `upcoming` or `ongoing` event and deduct from `available_seats`. |
| `GET` | `/api/reservations/{id}/` | Retrieve a single reservation. |
| `POST` | `/api/reservations/{id}/cancel/` | Cancel a reservation, mark `status` as `"cancelled"`, and restore seats to the event. |
| `DELETE` | `/api/reservations/{id}/` | Delete a reservation record (`204 No Content`). |

#### Example: Reserve Seats — `POST /api/reservations/`
**Request:**
```json
{
  "event": 1,
  "attendee_name": "Priya Sharma",
  "attendee_email": "priya@example.com",
  "seats_reserved": 2
}
```
**Response (`201 Created`):**
```json
{
  "id": 1,
  "event": 1,
  "attendee_name": "Priya Sharma",
  "attendee_email": "priya@example.com",
  "seats_reserved": 2,
  "status": "confirmed",
  "created_at": "2025-03-30T10:00:00Z"
}
```
**Error Responses (`400 Bad Request`):**
- **Overbooking:**
  ```json
  { "non_field_errors": ["Only 1 seat(s) available."] }
  ```
- **Closed event (`completed` or `cancelled`):**
  ```json
  { "non_field_errors": ["Cannot reserve seats for a completed event."] }
  ```
- **Invalid seat count (`< 1`):**
  ```json
  { "seats_reserved": ["Must reserve at least 1 seat."] }
  ```

#### Example: Cancel Reservation — `POST /api/reservations/{id}/cancel/`
**Request:** No body required.

**Response (`200 OK`):**
```json
{
  "id": 1,
  "event": 1,
  "attendee_name": "Priya Sharma",
  "attendee_email": "priya@example.com",
  "seats_reserved": 2,
  "status": "cancelled",
  "created_at": "2025-03-30T10:00:00Z"
}
```
**Error (`400 Bad Request` — if already cancelled):**
```json
{
  "error": "Already cancelled."
}
```

---

## Design Decision

**Dedicated `cancel` action and serializer-level seat deduction:**
`Reservation.status` is marked read-only in `ReservationSerializer`, and cancellations are exposed exclusively through a custom `POST /api/reservations/{id}/cancel/` action rather than generic `PATCH` updates. This prevents clients from tampering with booking state directly and guarantees that seats cannot be restored twice if a cancellation request is repeated. Similarly, validating capacity and deducting `available_seats` inside `ReservationSerializer.create()` ensures seat inventory stays coupled with reservation creation in a single code path.

In a high-concurrency production deployment, both `create()` and `cancel()` would be wrapped in `transaction.atomic()` with `Event.objects.select_for_update()` row-level locking to eliminate race conditions when multiple users book the final seat simultaneously.

---

## Postman Verification

### 1. Successful Reservation (`201 Created`)
![Successful Reservation](screenshots/reservation_created.png)

### 2. Overbooking Failure (`400 Bad Request`)
![Overbooking Error](screenshots/overbooking_error.png)

### 3. Successful Cancellation (`200 OK`)
![Successful Cancellation](screenshots/reservation_cancelled.png)
