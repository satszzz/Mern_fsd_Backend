# Mern_fsd_Backend — Content Publishing Workflow System (PublishFlow)

Backend API for the **Content Publishing Workflow System (PublishFlow)**, built with Node.js, Express.js, MongoDB/Mongoose, and JWT authentication.

## Live Deployment Links

- **Live Backend URL (Render):** https://content-publishing-workflow-system.onrender.com
- **Backend Health Check:** https://content-publishing-workflow-system.onrender.com/api/health
- **Live Frontend URL (Vercel):** https://content-publishing-workflow-system.vercel.app

## Tech Stack

- **Runtime & Framework:** Node.js, Express.js
- **Database:** MongoDB / MongoDB Atlas with Mongoose
- **Authentication:** JSON Web Token (`jsonwebtoken`), `bcryptjs`
- **Testing:** Jest, Supertest, `mongodb-memory-server`

## API Endpoints

Base URL: `/api`

### Health Check
- `GET /api/health` — Returns service and MongoDB connection status (`200 OK`).

### Authentication
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register `AUTHOR` (default) or `EDITOR` (requires `editorInviteCode`) |
| `POST` | `/api/auth/login` | Public | Authenticate user and return JWT + user profile |
| `POST` | `/api/auth/logout` | Authenticated | Revoke current JWT `jti` in `revoked_tokens` |
| `GET` | `/api/auth/me` | Authenticated | Return current user profile from MongoDB |

### Author Content APIs
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/content` | `AUTHOR` | Create new content as `DRAFT` |
| `GET` | `/api/content/my` | `AUTHOR` | List own content (`?status=`) + dynamic status counts |
| `GET` | `/api/content/:id` | Owner `AUTHOR` / `EDITOR` (non-draft) | Retrieve single content document |
| `PUT` | `/api/content/:id` | Owner `AUTHOR` | Edit `DRAFT` or `REJECTED` content (`403` if `PUBLISHED`) |
| `DELETE` | `/api/content/:id` | Owner `AUTHOR` | Delete `DRAFT` or `REJECTED` content (`403` if `PUBLISHED`) |
| `PATCH` | `/api/content/:id/submit` | Owner `AUTHOR` | Submit `DRAFT` or `REJECTED` content (`403` if `PUBLISHED`) |

### Editor APIs
| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/api/editor/submissions` | `EDITOR` | List all `SUBMITTED` items + summary counts |
| `GET` | `/api/editor/content` | `EDITOR` | List all `SUBMITTED`, `PUBLISHED`, `REJECTED` items (`?status=`) |
| `PATCH` | `/api/editor/content/:id/publish` | `EDITOR` | Publish `SUBMITTED` content & lock permanently (`403` if already `PUBLISHED`) |
| `PATCH` | `/api/editor/content/:id/reject` | `EDITOR` | Reject `SUBMITTED` content with `rejectionReason` (`403` if `PUBLISHED`) |
| `GET` | `/api/editor/audit-logs` | `EDITOR` | Retrieve append-only audit trail (`?entityType=`) |
| `GET` | `/api/editor/config` | `EDITOR` | Retrieve `workflow_config` rules |
| `PUT` | `/api/editor/config` | `EDITOR` | Update `workflow_config` rules (`maxDraftsPerAuthor`, `minRejectionReasonLength`) |

## Environment Variables

Copy `.env.example` to `.env` and configure:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/fsd28_content_workflow
JWT_SECRET=replace_with_a_strong_random_secret_at_least_32_chars
JWT_EXPIRES_IN=7d
EDITOR_INVITE_CODE=replace_with_secure_editor_invite_code
FRONTEND_URL=http://localhost:5173
```

## Local Setup & Scripts

```bash
npm install
cp .env.example .env
npm run dev      # Start development server with nodemon
npm start        # Start production server
npm test         # Run Jest + Supertest test suite
```
