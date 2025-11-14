# Telegram Gateway SMS Verification

A FastAPI-based SMS verification service that leverages the Telegram Gateway API to send and verify one-time codes. This service provides both a REST API and a web interface for managing SMS verification workflows.

## Features

- 📱 Send verification codes via Telegram Gateway SMS
- ✅ Verify codes with automatic expiration
- 🌐 Web UI for easy testing and management
- 🔔 Webhook support for delivery status reports
- 🗄️ PostgreSQL database for verification tracking
- 🐳 Docker Compose deployment
- ⚡ Fast and lightweight FastAPI backend

## Prerequisites

- Docker and Docker Compose
- Telegram Gateway account with API token ([Sign up here](https://gateway.telegram.org))
- Funded Telegram Gateway account for sending SMS

## Quick Start

### 1. Setup Environment

Copy the example environment file and configure your settings:

```bash
cp .env.example env.dev
```

Edit `env.dev` and update the following required values:

```env
TELEGRAM_API_TOKEN=your_telegram_gateway_token_here
DATABASE_URL=postgresql+psycopg2://postgres:postgres@db:5432/verification_db
WEBHOOK_HOST=http://localhost:8000
CALLBACK_PATH=/api/v1/webhook/report
CALLBACK_URL=${WEBHOOK_HOST}${CALLBACK_PATH}
SERVICE_PORT=8000
CODE_TTL_SECONDS=60
CODE_LENGTH=6
```

### 2. Start the Service

```bash
docker-compose up --build
```

The service will be available at:
- API: `http://localhost:8000`
- Web UI: `http://localhost:8000/`
- API Documentation: `http://localhost:8000/docs`

The database tables will be created automatically on startup.

### 3. Local Development with Webhooks (Optional)

If you want to receive delivery status webhooks during local development:

1. Install and start ngrok:
   ```bash
   ngrok http 8000
   ```

2. Update `WEBHOOK_HOST` in `env.dev` with your ngrok URL:
   ```env
   WEBHOOK_HOST=https://abcd1234.ngrok.io
   ```

3. Restart the service:
   ```bash
   docker-compose up --build
   ```

## API Endpoints

### Start Verification

Send a verification code to a phone number.

**Request:**
```http
POST /api/v1/verification/start
Content-Type: application/json

{
  "phone_number": "+1234567890"
}
```

**Response:**
```json
{
  "message": "Verification code sent",
  "request_id": "abc123...",
  "phone_number": "+1234567890"
}
```

### Verify Code

Verify a code sent to a phone number.

**Request:**
```http
POST /api/v1/verification/verify
Content-Type: application/json

{
  "phone_number": "+1234567890",
  "code": "123456"
}
```

**Response (Success):**
```json
{
  "verified": true,
  "message": "Code verified successfully"
}
```

**Response (Failure):**
```json
{
  "verified": false,
  "message": "Invalid or expired code"
}
```

### Webhook Endpoint (Optional)

Receives delivery status reports from Telegram Gateway.

**Endpoint:**
```http
POST /api/v1/webhook/report
```

This endpoint is called automatically by Telegram Gateway when the SMS delivery status changes.

## Project Structure

```
telegram_sms_verification/
├── app/
│   ├── routers/
│   │   ├── verification.py    # Verification endpoints
│   │   └── webhook.py         # Webhook endpoint
│   ├── static/
│   │   ├── index.html         # Web UI
│   │   ├── script.js          # Frontend logic
│   │   └── styles.css         # UI styles
│   ├── config.py              # Configuration management
│   ├── crud.py                # Database operations
│   ├── database.py            # Database initialization
│   ├── dependencies.py        # FastAPI dependencies
│   ├── main.py                # Application entry point
│   ├── models.py              # SQLAlchemy models
│   ├── schemas.py             # Pydantic schemas
│   └── teleclient.py          # Telegram Gateway client
├── .env.example               # Environment template
├── docker-compose.yml         # Docker Compose configuration
├── Dockerfile                 # Docker image definition
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## Configuration

All configuration is managed through environment variables in the `env.dev` file:

| Variable | Description | Default |
|----------|-------------|---------|
| `TELEGRAM_API_TOKEN` | Telegram Gateway API token | (required) |
| `DATABASE_URL` | PostgreSQL connection string | `postgresql+psycopg2://postgres:postgres@db:5432/verification_db` |
| `WEBHOOK_HOST` | Public URL for webhooks | `http://localhost:8000` |
| `CALLBACK_PATH` | Webhook endpoint path | `/api/v1/webhook/report` |
| `SERVICE_PORT` | Service port | `8000` |
| `CODE_TTL_SECONDS` | Code expiration time | `60` |
| `CODE_LENGTH` | Verification code length | `6` |

## Testing

### Using the Web UI

1. Open `http://localhost:8000` in your browser
2. Enter a phone number in international format (e.g., +1234567890)
3. Click "Send Code"
4. Enter the code you received
5. Click "Verify Code"

### Using curl

**Start verification:**
```bash
curl -X POST http://localhost:8000/api/v1/verification/start \
  -H "Content-Type: application/json" \
  -d '{"phone_number": "+1234567890"}'
```

**Verify code:**
```bash
curl -X POST http://localhost:8000/api/v1/verification/verify \
  -H "Content-Type: application/json" \
  -d '{"phone_number": "+1234567890", "code": "123456"}'
```

## Troubleshooting

### Code not received

- Verify your Telegram Gateway account is funded
- Check the phone number is in correct international format (+countrycode...)
- Review application logs for error messages

### Webhook not working

- Ensure `WEBHOOK_HOST` is publicly accessible (use ngrok for local testing)
- Verify the URL is HTTPS (required by Telegram Gateway for production)
- Check webhook endpoint logs at `/api/v1/webhook/report`

### Database connection errors

- Verify PostgreSQL is running: `docker-compose ps`
- Check `DATABASE_URL` in `env.dev` is correct
- Review database logs: `docker-compose logs db`

## Development

### Local Setup (without Docker)

1. Install Python 3.11+
2. Create virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set up PostgreSQL and update `DATABASE_URL`
5. Run the application:
   ```bash
   uvicorn app.main:app --reload
   ```

## Security Considerations

- Always use HTTPS in production
- Keep your `TELEGRAM_API_TOKEN` secret
- Set appropriate `CODE_TTL_SECONDS` for your use case
- Implement rate limiting for production deployments
- Use environment variables for sensitive configuration

## License

This project is available for use under standard open source practices.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## Support

For issues related to:
- Telegram Gateway API: Visit [gateway.telegram.org](https://gateway.telegram.org)
- This service: Open an issue in this repository
