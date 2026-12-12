# Mission Track

A serverless mission-tracking web app built with **Vue 3** and **AWS Amplify**. The project sets up the full AWS backend for the app (authentication, a REST API, a Lambda function and a DynamoDB table) and a Vue front end with sign-in.

> **Status:** prototype. The AWS infrastructure and authentication flow are in place; the mission-tracking UI is still to be built on top of them.

## Architecture

```
Vue 3 client ──► Amazon Cognito (sign-up / sign-in)
      │
      └──► API Gateway  /items  ──►  Lambda "missionLambda" (Express)  ──►  DynamoDB "trackingTable"
```

| Component | Details |
|-----------|---------|
| **Auth** | Amazon Cognito user pool + identity pool, email required at sign-up; Amplify UI Authenticator in the client |
| **API** | API Gateway REST API `missionAppApi` with path `/items`; signed-in users can create, read, update and delete, guests can only read |
| **Function** | Node.js Lambda running Express through `aws-serverless-express` |
| **Storage** | DynamoDB table `trackingTable`, partition key `id` (string) |

### REST endpoints (Lambda)

| Method | Path                 | Description |
|--------|----------------------|-------------|
| GET    | `/items/:id`         | Query items by partition key |
| GET    | `/items/object/:id`  | Get a single item |
| POST   | `/items`             | Create an item |
| PUT    | `/items`             | Create or update an item |
| DELETE | `/items/object/:id`  | Delete an item |

## Tech Stack

- Vue 3, Vue CLI
- AWS Amplify (JS library v5, UI components for Vue)
- Amazon Cognito, API Gateway, AWS Lambda (Node.js, Express), Amazon DynamoDB
- AWS SDK v3 (`@aws-sdk/lib-dynamodb`)

## Project Structure

```
missonTrack/
├── src/                         # Vue client (App.vue, main.js)
└── amplify/
    └── backend/
        ├── auth/missiontrack/           # Cognito configuration
        ├── api/missionAppApi/           # API Gateway configuration
        ├── function/missionLambda/src/  # Lambda (Express app)
        └── storage/trackingTable/       # DynamoDB table
```

## Getting Started

### Prerequisites

- Node.js 16+
- An AWS account and the Amplify CLI (`npm install -g @aws-amplify/cli`), configured with `amplify configure`

### Setup

```bash
npm install

# connect to the Amplify backend (or create your own environment)
amplify pull        # or: amplify init && amplify push

npm run serve
```

## Roadmap

- Mission list, creation and status tracking UI connected to the `/items` API
- Per-user data using the Cognito identity

## Author

**Noam Lavi** · [GitHub](https://github.com/nlnl03)
