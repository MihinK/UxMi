# UxMi

Cross-platform personal assistant (Web + iOS + Android) with:
- daily planning
- Google Calendar sync
- a default free-tier model, plus BYO API keys

## Requirements
- Node.js

## Local development

Install dependencies:

```bash
npm install
```

Run both API and app:

```bash
npm run dev
```

Or run individually:

```bash
npm run dev:api
npm run dev:mobile
```

## Endpoints
- `GET /api/health`
- `POST /api/chat`

