# Notification Microservice

A production-ready notification microservice built with NestJS, Bull Queue, Redis, and PostgreSQL. Supports multi-channel notifications (EMAIL, SMS, PUSH) with template rendering, retry logic, and comprehensive logging.

## Features

- ✅ **Multi-channel Support**: EMAIL, SMS, PUSH notifications
- ✅ **Queue-based Processing**: Asynchronous processing with Bull & Redis
- ✅ **Retry Logic**: Automatic retries with exponential backoff
- ✅ **Template System**: Handlebars-based template rendering
- ✅ **Status Tracking**: PENDING → PROCESSING → SENT/FAILED
- ✅ **Comprehensive Logging**: Email logs, SMS logs, notification events
- ✅ **RESTful API**: Complete CRUD operations
- ✅ **Production Ready**: Error handling, monitoring, scalability

## Quick Start

```bash
# Navigate to the project
cd notification-nest

# Install dependencies
npm install

# Start infrastructure (PostgreSQL & Redis)
docker-compose up -d db redis

# Generate Prisma client
npx prisma generate

# Start the application
npm run start:dev
```

## Send Your First Notification

```bash
curl -X POST http://localhost:3001/notifications \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "appId": "my-app",
    "templateCode": "welcome-email",
    "language": "en",
    "data": {
      "name": "John Doe",
      "email": "john@example.com"
    },
    "channels": ["EMAIL"]
  }'
```

## API Endpoints

- `POST /notifications` - Send notification
- `GET /notifications/:id` - Get notification by ID
- `GET /notifications/user/:userId` - Get user's notifications
- `PATCH /notifications/:id/read` - Mark notification as read

## Architecture

```
API → Validation → Database → Queue (Redis) → Worker → Send (Email/SMS/Push) → Update Status
```

## Tech Stack

- **NestJS** - Backend framework
- **Bull** - Job queue management
- **Redis** - Queue storage
- **PostgreSQL** - Database
- **Prisma** - ORM
- **Handlebars** - Template rendering
- **Nodemailer** - Email sending

## Project Structure

```
notification-nest/
├── src/
│   ├── modules/
│   │   └── notification/
│   │       ├── dto/
│   │       ├── services/
│   │       ├── processors/
│   │       ├── notification.controller.ts
│   │       ├── notification.service.ts
│   │       └── notification.module.ts
│   ├── prisma/
│   ├── app.module.ts
│   └── main.ts
├── prisma/
│   └── schema.prisma
├── docker-compose.yml
└── package.json
```

## Environment Variables

Copy `env.example` to `.env` and configure:

```env
DATABASE_URL="postgresql://notification_user:notification_pass@localhost:5432/notification_db"
REDIS_HOST=localhost
REDIS_PORT=6379
SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=2525
SMTP_USER=your-smtp-user
SMTP_PASS=your-smtp-pass
```

## Development

```bash
# Development mode with hot reload
npm run start:dev

# Build for production
npm run build

# Run production
npm run start:prod

# Run tests
npm test
```

## Docker Services

```bash
# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Documentation

See the `notification-nest/` directory for detailed documentation.

## Production Checklist

- [ ] Configure real SMTP provider (SendGrid, AWS SES)
- [ ] Integrate SMS provider (Twilio, AWS SNS)
- [ ] Set up push notifications (Firebase FCM)
- [ ] Add authentication/authorization
- [ ] Enable Redis authentication
- [ ] Set up monitoring and alerts
- [ ] Configure rate limiting
- [ ] Use environment-specific configs

## License

UNLICENSED

