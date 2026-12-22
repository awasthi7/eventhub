# EventHub API

EventHub is a Django REST Framework backend API for a simplified event ticketing platform. Users can browse and filter events, reserve seats with capacity validation, and cancel reservations with automatic seat restoration.

## Tech Stack
- Python 3
- Django & Django ORM
- Django REST Framework (Serializers, `ModelViewSet`, `DefaultRouter`)
- SQLite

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
├── screenshots/
├── requirements.txt
└── README.md
#How to run:
1. Clone the repo
git clone https://github.com/awasthi7/eventhub.git
cd eventhub
2. Create and activaet a virtual environment
python3 -m venv venv
source venv/bin/activate