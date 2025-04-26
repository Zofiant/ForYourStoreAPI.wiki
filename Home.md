Welcome to the ForYourStoreAPI documentation - a FastAPI-powered e-commerce solution with Docker support.

## Table of Contents
- [Quick Start](#quick-start)
- [API Reference](#api-reference)
- [Authentication](#authentication)
- [Development Setup](#development-setup)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [FAG](#fag)

## Quick Start

### Prerequisites
- Docker 20.10+
- Docker Compose 2.0+
- Python 3.9+

### Run with Docker
```bash
git clone https://github.com/yourusername/ForYourStoreAPI.git
cd ForYourStoreAPI
docker-compose up
```
The API will be available at http://localhost:8000



## API Reference
Base URL
```
http://localhost:8000/api/v1
```

### Endpoints
#### Products
```
GET    /products       - List all products
POST   /products       - Create a product
GET    /products/{id}  - Get product details
PUT    /products/{id}  - Update product
DELETE /products/{id}  - Delete product
```
#### Orders
```
GET    /orders         - List all orders
POST   /orders         - Create an order
GET    /orders/{id}    - Get order details
UPDATE /orders/{id}    - Update status of order
```

## Authentication
### Get Access Token
```http 
POST /api/auth/login
```
### Example:
```bash
curl -X POST "http://localhost:8000/api/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"admin", "password":"secret"}'
```
### Response:
```json
{
  "access_token": "eyJhbGciOi...",
  "token_type": "bearer",
  "expires_in": 1800
}
```

## Development Setup
### Structure Of Project
```
.
├── app/
│   ├── controllers/      # Эндпоинты
│   ├── config/        # Конфигурация
│   ├── models/        # Модели БД
│   ├── schemas/       # Pydantic схемы
│   └── main.py        # Точка входа
├── tests/             # Тесты
└── docker-compose.yml # Docker конфиг
```

## Deployment
### Production Docker
```bash
docker-compose -f docker-compose.prod.yml up --build -d
```


## FAQ
### How to reset the database?
```bash
docker-compose down -v
docker-compose up
```
### Where are the interactive docs?

    Swagger UI: http://localhost:8000/docs

    ReDoc: http://localhost:8000/redoc

### How to check API health?
```bash
curl http://localhost:8000/api/health
```
