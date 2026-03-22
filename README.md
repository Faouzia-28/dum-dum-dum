# Dummy App - CI/CD Testing

A simple Node.js Express application for testing the DevOps SaaS CI/CD platform.

## Features

- Simple Express server
- Health check endpoint
- Auto-deployment ready
- Perfect for CI/CD testing

## Getting Started

### Prerequisites

- Node.js 14+
- npm

### Installation

```bash
npm install
```

### Running Locally

```bash
npm start
```

The app will be available at `http://localhost:3000`

### API Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check
- `GET /api/info` - Application info

### Development

For development with auto-reload:

```bash
npm run dev
```

## Deployment

This app is configured for automatic deployment via the DevOps SaaS CI/CD platform.

When you push to the configured branch, the platform will:
1. Trigger a Jenkins build
2. Create a Kubernetes deployment
3. Update the deployment status
4. Send webhook notifications

## Environment Variables

- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment (default: development)

## License

ISC

Webhook test ping: 2026-03-22T17:43:17.0824700+05:30
