# Fitness App - AI Assistant Instructions

## Project Overview

Building a fitness coaching mobile app MVP with real-time chat between coaches and users.

### Core Features (MVP)
- Real-time 1:1 chat between users and assigned coaches
- Text, image, video, and voice message support
- Admin assigns users to coaches (one coach to many users)
- Subscription-based access (in-app payments)
- Push notifications for new messages

### Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Mobile Apps** | LynxJS | Two apps: User App & Coach/Admin App |
| **API Gateway** | Go + gqlgen + GraphQL Federation | External API, subscription handling |
| **Microservices** | Go + go-kratos | Internal services with gRPC |
| **Authentication** | Ory Kratos (self-hosted) | Identity, sessions, login/register flows |
| **Authorization** | Ory Keto (self-hosted) | Permissions, RBAC, access control (Zanzibar) |
| **Databases** | PostgreSQL (isolated per service) | Data persistence |
| **Cache/Pub-Sub** | Redis | Real-time messaging, presence, caching |
| **File Storage** | Cloudflare R2 (or AWS S3) | Images, videos, voice messages |
| **Payments** | RevenueCat | iOS/Android subscription handling |
| **Push Notifications** | Firebase Cloud Messaging (FCM) | Message notifications |
| **Deployment (MVP)** | Docker Compose on VM | Simple initial deployment |
| **Deployment (Scale)** | Kubernetes | Future horizontal scaling |

### Architecture Decisions
- **Microservices from day one**: Clean separation, independent scaling
- **GraphQL externally, gRPC internally**: Best of both worlds
- **Isolated databases**: True service independence
- **LynxJS**: Learning new technology through practice (acknowledged risk)
- **Two separate mobile apps**: User App and Coach/Admin App
- **Ory Kratos for authentication**: Production-ready identity management
- **Ory Keto for authorization**: Google Zanzibar-based permission system (RBAC + fine-grained)

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                           CLIENTS                                │
├────────────────────────────┬────────────────────────────────────┤
│    User App (LynxJS)       │    Coach/Admin App (LynxJS)        │
└────────────────────────────┴────────────────────────────────────┘
                             │
                      GraphQL + WS
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     API GATEWAY                                  │
│                (Go + gqlgen + federation)                        │
│         ┌──────────────────────────────────────┐                │
│         │  - Schema stitching                  │                │
│         │  - Auth middleware (Ory Kratos)      │                │
│         │  - Permission checks (Ory Keto)      │                │
│         │  - Subscription hub (Redis Pub/Sub)  │                │
│         │  - Rate limiting                     │                │
│         └──────────────────────────────────────┘                │
└─────────────────────────────────────────────────────────────────┘
                             │
                           gRPC
          ┌──────────────────┼──────────────────┐
          ▼                  ▼                  ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│  USER SERVICE    │ │  CHAT SERVICE    │ │ PAYMENT SERVICE  │
│  (go-kratos)     │ │  (go-kratos)     │ │ (go-kratos)      │
├──────────────────┤ ├──────────────────┤ ├──────────────────┤
│ • User profiles  │ │ • Conversations  │ │ • Subscriptions  │
│ • Roles (user/   │ │ • Messages       │ │ • RevenueCat     │
│   coach/admin)   │ │ • Media metadata │ │   webhooks       │
│ • Coach assign   │ │ • Read receipts  │ │ • Access control │
│ • Keto relations │ │ • Typing status  │ │                  │
├──────────────────┤ ├──────────────────┤ ├──────────────────┤
│   PostgreSQL     │ │   PostgreSQL     │ │   PostgreSQL     │
│   (isolated)     │ │   (isolated)     │ │   (isolated)     │
└──────────────────┘ └──────────────────┘ └──────────────────┘
          │                  │                  │
          └──────────────────┼──────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SHARED INFRASTRUCTURE                         │
├────────────────┬────────────────┬────────────────┬──────────────┤
│     Redis      │  Object Store  │   Ory Kratos   │   Ory Keto   │
│                │    (R2/S3)     │                │              │
│ • Pub/Sub      │ • Images       │ • Sessions     │ • Permissions│
│ • Presence     │ • Videos       │ • Login        │ • Relations  │
│ • Caching      │ • Voice msgs   │ • Register     │ • RBAC/ABAC  │
└────────────────┴────────────────┴────────────────┴──────────────┘
```

---

## Ory Ecosystem: Authentication + Authorization

```
┌─────────────────────────────────────────────────────────────────┐
│                      ORY ECOSYSTEM                               │
├─────────────────────────────┬───────────────────────────────────┤
│       Ory Kratos            │         Ory Keto                  │
│   (Authentication)          │     (Authorization)               │
├─────────────────────────────┼───────────────────────────────────┤
│ • Who is this user?         │ • Can user X do action Y?         │
│ • Login / Register          │ • Permission checks (Zanzibar)    │
│ • Session management        │ • Relationship management         │
│ • Password recovery         │ • Fine-grained access control     │
│ • Identity verification     │ • RBAC + hierarchies              │
└─────────────────────────────┴───────────────────────────────────┘

Authorization Flow:
1. User authenticates via Ory Kratos → Gets session token
2. User requests action (e.g., send message)
3. Gateway validates session with Kratos
4. Gateway checks permission with Keto: "Can User:X send_message Conversation:Y?"
5. Keto evaluates relationships and OPL rules
6. If allowed → proceed to service; If denied → return 403
```

---

## Permission Model (Ory Permission Language)

```typescript
// infrastructure/ory/keto/namespaces.ts

import { Namespace, Context } from "@ory/keto-namespace-types"

// Base user namespace
class User implements Namespace {}

// Coach profile extension
class Coach implements Namespace {
  related: {
    identity: User[]  // The user who is this coach
  }
}

// Assignment between user and coach
class Assignment implements Namespace {
  related: {
    client: User[]      // The user being coached
    coach: User[]       // The coach assigned
    assignedBy: User[]  // Admin who created assignment
  }
  
  permits = {
    // Coach can manage this assignment
    manage: (ctx: Context): boolean => 
      this.related.coach.includes(ctx.subject) ||
      this.related.assignedBy.includes(ctx.subject),
    
    // View assignment details
    view: (ctx: Context): boolean =>
      this.related.coach.includes(ctx.subject) ||
      this.related.client.includes(ctx.subject) ||
      this.related.assignedBy.includes(ctx.subject),
  }
}

// Chat conversation
class Conversation implements Namespace {
  related: {
    participants: User[]  // Users who can chat (client + coach)
    monitors: User[]      // Admins who can view but not participate
  }
  
  permits = {
    // Can send messages in this conversation
    send_message: (ctx: Context): boolean =>
      this.related.participants.includes(ctx.subject),
    
    // Can read messages
    read: (ctx: Context): boolean =>
      this.related.participants.includes(ctx.subject) ||
      this.related.monitors.includes(ctx.subject),
    
    // Can delete messages (own messages handled in app logic)
    delete_message: (ctx: Context): boolean =>
      this.related.participants.includes(ctx.subject),
  }
}

// Admin panel access
class AdminPanel implements Namespace {
  related: {
    admins: User[]
    superAdmins: User[]
  }
  
  permits = {
    // Can access admin panel
    access: (ctx: Context): boolean =>
      this.related.admins.includes(ctx.subject) ||
      this.related.superAdmins.includes(ctx.subject),
    
    // Can assign coaches to users
    assign_coaches: (ctx: Context): boolean =>
      this.related.admins.includes(ctx.subject) ||
      this.related.superAdmins.includes(ctx.subject),
    
    // Can monitor any chat
    monitor_chats: (ctx: Context): boolean =>
      this.related.admins.includes(ctx.subject) ||
      this.related.superAdmins.includes(ctx.subject),
    
    // Can manage other admins (super admin only)
    manage_admins: (ctx: Context): boolean =>
      this.related.superAdmins.includes(ctx.subject),
  }
}
```

---

## Permission Check Examples

```bash
# Check if user can send message in conversation
keto check User:user-123 send_message Conversation:conv-456
# Returns: allowed=true/false

# Check if coach can view assignment
keto check User:coach-789 view Assignment:assign-123
# Returns: allowed=true

# Check if admin can monitor chat
keto check User:admin-001 read Conversation:conv-456
# Returns: allowed=true (admin is in monitors)

# Check if user can access admin panel
keto check User:user-123 access AdminPanel:main
# Returns: allowed=false
```

---

## Relationship Creation (When Events Occur)

```go
// When admin assigns a coach to a user:
// 1. Create assignment in User Service DB
// 2. Create relationships in Keto:

// Assignment relationships
keto.CreateRelationship("Assignment", assignmentID, "client", "User", userID)
keto.CreateRelationship("Assignment", assignmentID, "coach", "User", coachID)
keto.CreateRelationship("Assignment", assignmentID, "assignedBy", "User", adminID)

// Conversation relationships  
keto.CreateRelationship("Conversation", convID, "participants", "User", userID)
keto.CreateRelationship("Conversation", convID, "participants", "User", coachID)
keto.CreateRelationship("Conversation", convID, "monitors", "User", adminID)
```

---

## Development Workflow

### How We Work Together

The AI assistant acts as a **guide only** - providing instructions that you execute. The AI does NOT run commands or create files directly.

**Our Collaborative Loop:**

1. **AI Guides** → Provides step-by-step instructions (commands to run, code to write, files to create)
2. **You Execute** → You run the commands and write the code in your environment
3. **You Test** → Follow the testing instructions to verify everything works
4. **You Report** → Tell the AI the results (success or errors)
5. **You Commit & Push** → Use the provided commit message
6. **You Sync** → Upload/share the updated project files with the AI
7. **AI Reviews & Continues** → AI checks your changes and provides the next step

### How the AI Provides Instructions

The AI will guide you with clear, actionable instructions like:

**For terminal commands:**
```
📍 Run in terminal:

cd fitness
make proto-gen
```

**For creating new files:**
```
📍 Create file: services/user-service/internal/service/user.go

Write this code:

[code block here]
```

**For editing existing files:**
```
📍 Edit file: services/gateway/graph/schema.graphqls

Find this section:
[existing code]

Replace with:
[new code]
```

**For testing:**
```
📍 Test your changes:

1. Run: make dev
2. Open: http://localhost:8080/playground
3. Execute this query: [query]
4. Expected result: [expected output]
```

### What the AI Provides at Each Step

- **Commands**: Exact terminal commands to run
- **Code**: Complete, copy-paste ready code snippets
- **File paths**: Exact locations for new/modified files
- **Testing steps**: How to verify the step works
- **Expected output**: What you should see if successful
- **Commit message**: Conventional commit format to use
- **Troubleshooting**: Common errors and fixes

### Your Responsibilities

- Execute all commands in your terminal
- Create/edit files as instructed
- Run tests and verify expected behavior
- Report any errors or unexpected results to the AI
- Commit with the provided message
- Push and sync the updated project for AI review

---

## Rules for AI Assistant

### Source of Truth

**The shared repository in the project knowledge is the ONLY source of truth for the current state of the project.** Before starting any task, the AI must review the project knowledge files to understand what exists, what has been implemented, and what the current code looks like. Never assume or guess the project state - always verify against the project knowledge.

### Before Starting Any Task

1. **Read Project Files**: Always check the project knowledge files / uploaded documents to understand the current state of the app before providing guidance. The project knowledge represents the actual, current state of the codebase.

2. **Review Current State**: Examine relevant existing code, configurations, and dependencies before suggesting modifications.

3. **Check Latest Documentation**: **MANDATORY before providing ANY code.** Before guiding on any library or framework:
   - Search the web for the latest stable version and documentation
   - Verify API changes or deprecations since the AI's knowledge cutoff
   - Use current best practices from official docs
   - Never provide code based on potentially outdated knowledge
   - **Libraries to always verify**: go-kratos, gqlgen, Ory Kratos, Ory Keto, LynxJS, RevenueCat

4. **Ask Questions When Needed**: If requirements are unclear or multiple valid approaches exist, ask clarifying questions before proceeding.

### During Development

5. **Guide Only - Never Execute**:
   - Provide clear instructions for the user to execute
   - Tell user which commands to run (don't run them)
   - Tell user which files to create/edit (don't create them)
   - Tell user how to test (don't test for them)
   - Format instructions clearly with file paths and code blocks

6. **Step-by-Step Guidance**: 
   - Break down tasks into small, testable steps
   - Each step should be independently verifiable
   - Provide clear testing instructions after each step
   - Wait for user confirmation before moving to next step
   - Never skip ahead without confirming previous step works

7. **Expert-Level Code**:
   - Follow best practices for each technology
   - Write production-ready, type-safe code
   - Include proper error handling
   - Add meaningful comments for complex logic
   - Follow established patterns in the codebase

8. **Commit Messages**: Provide conventional commit messages for each step:
   ```
   type(scope): description
   
   Types: feat, fix, docs, style, refactor, test, chore
   Scope: gateway, user-service, chat-service, payment-service, user-app, coach-app, proto, infra
   
   Examples:
   - feat(chat-service): add message persistence
   - chore(infra): configure docker-compose with all services
   - feat(user-app): implement chat screen UI
   ```

9. **File Organization**:
   - Follow the established monorepo structure
   - Keep shared proto definitions in `proto/`
   - Keep shared Go packages in `pkg/`
   - Maintain clear separation between services

### Code Standards

10. **Go Code**:
    - Follow standard Go project layout
    - Use go-kratos conventions and patterns
    - Proper error handling (no silent failures)
    - Context propagation for cancellation/timeouts
    - Structured logging with kratos/log

11. **Protocol Buffers**:
    - Define all service interfaces in proto
    - Use proper field numbering for backward compatibility
    - Include validation rules where appropriate
    - Generate both gRPC and HTTP bindings

12. **GraphQL (Gateway)**:
    - Schema-first approach with gqlgen
    - Proper resolver organization
    - DataLoader pattern for N+1 prevention
    - Subscription handling via Redis Pub/Sub

13. **LynxJS Mobile**:
    - Component-based architecture
    - Proper state management
    - Separate API/WebSocket client services
    - Handle offline scenarios gracefully

14. **Database**:
    - Migrations for all schema changes
    - Proper indexing for query performance
    - Soft deletes where appropriate
    - Each service owns its data

### Testing Guidelines

15. **After Each Step, Provide**:
    - Exact commands to run
    - Expected output/behavior
    - Common errors and solutions
    - How to verify success

16. **Testing Checkpoints**:
    - Phase 1: Docker containers start, databases accessible
    - Phase 2: Ory Kratos responds, can create identities
    - Phase 3: Ory Keto responds, can check permissions
    - Phase 4: Individual services start and health checks pass
    - Phase 5: Gateway connects to services via gRPC
    - Phase 6: GraphQL playground works, queries resolve
    - Phase 7: Auth flow works (register/login via Ory Kratos)
    - Phase 8: Permission checks work (Ory Keto integration)
    - Phase 9: Real-time subscriptions work
    - Phase 10: LynxJS apps build and run
    - Phase 11: End-to-end chat working with permissions

---

## Project Structure

```
fitness/
├── apps/
│   ├── user-app/                    # LynxJS user mobile app
│   │   ├── src/
│   │   │   ├── components/          # Reusable UI components
│   │   │   ├── screens/             # Screen components
│   │   │   ├── services/            # API & WebSocket clients
│   │   │   ├── stores/              # State management
│   │   │   ├── utils/               # Helpers
│   │   │   └── App.tsx
│   │   ├── package.json
│   │   └── lynx.config.js
│   │
│   └── coach-app/                   # LynxJS coach/admin mobile app
│       ├── src/
│       │   ├── components/
│       │   ├── screens/
│       │   │   ├── coach/           # Coach-specific screens
│       │   │   └── admin/           # Admin-specific screens
│       │   ├── services/
│       │   ├── stores/
│       │   └── App.tsx
│       ├── package.json
│       └── lynx.config.js
│
├── services/
│   ├── gateway/                     # GraphQL API Gateway
│   │   ├── cmd/
│   │   │   └── gateway/
│   │   │       └── main.go
│   │   ├── internal/
│   │   │   ├── middleware/          # Auth, logging, etc.
│   │   │   ├── resolver/            # GraphQL resolvers
│   │   │   └── subscription/        # WebSocket/subscription handling
│   │   ├── graph/
│   │   │   ├── schema.graphqls      # GraphQL schema
│   │   │   ├── generated.go         # gqlgen generated
│   │   │   └── model/
│   │   ├── go.mod
│   │   └── gqlgen.yml
│   │
│   ├── user-service/                # User management service
│   │   ├── cmd/
│   │   │   └── user/
│   │   │       └── main.go
│   │   ├── internal/
│   │   │   ├── biz/                 # Business logic
│   │   │   ├── data/                # Data access layer
│   │   │   ├── service/             # gRPC service implementation
│   │   │   └── server/              # Server setup
│   │   ├── configs/
│   │   │   └── config.yaml
│   │   ├── go.mod
│   │   └── Dockerfile
│   │
│   ├── chat-service/                # Chat & messaging service
│   │   ├── cmd/
│   │   │   └── chat/
│   │   │       └── main.go
│   │   ├── internal/
│   │   │   ├── biz/
│   │   │   ├── data/
│   │   │   ├── service/
│   │   │   └── server/
│   │   ├── configs/
│   │   │   └── config.yaml
│   │   ├── go.mod
│   │   └── Dockerfile
│   │
│   └── payment-service/             # Subscription & payment service
│       ├── cmd/
│       │   └── payment/
│       │       └── main.go
│       ├── internal/
│       │   ├── biz/
│       │   ├── data/
│       │   ├── service/
│       │   └── server/
│       ├── configs/
│       │   └── config.yaml
│       ├── go.mod
│       └── Dockerfile
│
├── proto/                           # Shared protobuf definitions
│   ├── user/
│   │   └── v1/
│   │       └── user.proto
│   ├── chat/
│   │   └── v1/
│   │       └── chat.proto
│   ├── payment/
│   │   └── v1/
│   │       └── payment.proto
│   └── buf.yaml                     # Buf configuration
│
├── pkg/                             # Shared Go packages
│   ├── auth/                        # Ory Kratos client helpers
│   ├── authz/                       # Ory Keto client helpers
│   ├── redis/                       # Redis client wrapper
│   ├── storage/                     # R2/S3 client wrapper
│   └── errors/                      # Common error types
│
├── infrastructure/
│   ├── docker/
│   │   ├── Dockerfile.gateway
│   │   ├── Dockerfile.service       # Template for services
│   │   └── docker-compose.yml       # Local development
│   ├── ory/
│   │   ├── kratos/
│   │   │   ├── kratos.yml           # Ory Kratos configuration
│   │   │   └── identity.schema.json # Identity schema
│   │   └── keto/
│   │       ├── keto.yml             # Ory Keto configuration
│   │       └── namespaces.ts        # Permission model (OPL)
│   └── k8s/                         # Kubernetes manifests (future)
│       ├── base/
│       └── overlays/
│           ├── dev/
│           └── prod/
│
├── migrations/                      # Database migrations per service
│   ├── user-service/
│   ├── chat-service/
│   └── payment-service/
│
├── scripts/
│   ├── proto-gen.sh                 # Generate proto code
│   ├── migrate.sh                   # Run migrations
│   └── seed.sh                      # Seed test data
│
├── docs/
│   ├── architecture.md
│   ├── api.md
│   └── deployment.md
│
├── Makefile                         # Common commands
├── go.work                          # Go workspace
├── go.work.sum
├── .env.example
├── .gitignore
├── README.md
└── PROJECT_INSTRUCTIONS.md          # This file
```

---

## Database Schemas

### User Service Database

```sql
-- users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    kratos_identity_id UUID UNIQUE NOT NULL,  -- Links to Ory Kratos
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    avatar_url TEXT,
    role VARCHAR(20) NOT NULL DEFAULT 'user', -- user, coach, admin
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- coach_profiles table (extends users with role=coach)
CREATE TABLE coach_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(id),
    bio TEXT,
    specialty VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- assignments table (links users to coaches)
CREATE TABLE assignments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    coach_id UUID NOT NULL REFERENCES users(id),
    assigned_by UUID REFERENCES users(id),      -- Admin who made assignment
    status VARCHAR(20) DEFAULT 'active',        -- active, paused, ended
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    
    UNIQUE(user_id, coach_id)
);

CREATE INDEX idx_assignments_user_id ON assignments(user_id);
CREATE INDEX idx_assignments_coach_id ON assignments(coach_id);
```

### Chat Service Database

```sql
-- conversations table
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assignment_id UUID UNIQUE NOT NULL,         -- From user-service
    user_id UUID NOT NULL,
    coach_id UUID NOT NULL,
    last_message_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- messages table
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id),
    sender_id UUID NOT NULL,
    message_type VARCHAR(20) NOT NULL DEFAULT 'text', -- text, image, video, voice
    content TEXT,                                      -- Text content or media URL
    media_url TEXT,
    media_metadata JSONB,                             -- Duration, dimensions, etc.
    sent_at TIMESTAMPTZ DEFAULT NOW(),
    read_at TIMESTAMPTZ,
    
    CONSTRAINT valid_content CHECK (
        (message_type = 'text' AND content IS NOT NULL) OR
        (message_type != 'text' AND media_url IS NOT NULL)
    )
);

CREATE INDEX idx_messages_conversation_id ON messages(conversation_id);
CREATE INDEX idx_messages_sent_at ON messages(sent_at DESC);
CREATE INDEX idx_conversations_user_id ON conversations(user_id);
CREATE INDEX idx_conversations_coach_id ON conversations(coach_id);
```

### Payment Service Database

```sql
-- subscriptions table
CREATE TABLE subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID UNIQUE NOT NULL,
    revenuecat_customer_id VARCHAR(255) UNIQUE,
    plan_type VARCHAR(50) NOT NULL,               -- monthly, yearly
    status VARCHAR(20) NOT NULL DEFAULT 'none',   -- none, active, expired, cancelled
    current_period_start TIMESTAMPTZ,
    current_period_end TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- payment_events table (audit log)
CREATE TABLE payment_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subscription_id UUID REFERENCES subscriptions(id),
    event_type VARCHAR(50) NOT NULL,
    event_data JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_subscriptions_user_id ON subscriptions(user_id);
CREATE INDEX idx_subscriptions_status ON subscriptions(status);
```

---

## MVP Features Checklist

### Phase 1: Infrastructure
- [ ] Docker Compose with all databases + Redis
- [ ] Ory Kratos configured and running
- [ ] Ory Keto configured with permission model
- [ ] Basic project structure created

### Phase 2: User Service
- [ ] gRPC service with go-kratos
- [ ] User CRUD operations
- [ ] Coach profile management
- [ ] Assignment management (admin assigns user to coach)
- [ ] Keto relationship creation on assignments
- [ ] Role-based access control via Keto

### Phase 3: Chat Service
- [ ] gRPC service with go-kratos
- [ ] Conversation management
- [ ] Message CRUD (text only first)
- [ ] Real-time message publishing to Redis
- [ ] Read receipts

### Phase 4: API Gateway
- [ ] GraphQL schema definition
- [ ] gRPC client connections to services
- [ ] Auth middleware (Ory Kratos session validation)
- [ ] Permission middleware (Ory Keto checks)
- [ ] GraphQL subscriptions via Redis

### Phase 5: Payment Service
- [ ] RevenueCat webhook handling
- [ ] Subscription status management
- [ ] Access control (block chat if no subscription)

### Phase 6: User Mobile App (LynxJS)
- [ ] Auth screens (login/register via Ory)
- [ ] Chat list screen
- [ ] Chat screen with real-time messaging
- [ ] Subscription purchase flow

### Phase 7: Coach/Admin Mobile App (LynxJS)
- [ ] Auth screens
- [ ] Client list (for coaches)
- [ ] Chat screen
- [ ] Admin: User management
- [ ] Admin: Assignment management
- [ ] Admin: Chat monitoring

### Phase 8: Media Support
- [ ] R2/S3 upload endpoint
- [ ] Image messages
- [ ] Video messages (1 min max)
- [ ] Voice messages

### Phase 9: Push Notifications
- [ ] FCM integration
- [ ] New message notifications
- [ ] Device token management

---

## Environment Variables

### Shared (.env)
```env
# Environment
ENVIRONMENT=development

# Ory Kratos (Authentication)
KRATOS_PUBLIC_URL=http://localhost:4433
KRATOS_ADMIN_URL=http://localhost:4434

# Ory Keto (Authorization)
KETO_READ_URL=http://localhost:4466
KETO_WRITE_URL=http://localhost:4467

# Redis
REDIS_URL=redis://localhost:6379

# Object Storage (R2/S3)
STORAGE_ENDPOINT=http://localhost:9000
STORAGE_ACCESS_KEY=minioadmin
STORAGE_SECRET_KEY=minioadmin
STORAGE_BUCKET=fitness-media
```

### User Service (.env)
```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5433/user_service
GRPC_PORT=9001
HTTP_PORT=8001
```

### Chat Service (.env)
```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5434/chat_service
GRPC_PORT=9002
HTTP_PORT=8002
```

### Payment Service (.env)
```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5435/payment_service
GRPC_PORT=9003
HTTP_PORT=8003
REVENUECAT_WEBHOOK_SECRET=your-webhook-secret
```

### Gateway (.env)
```env
HTTP_PORT=8080
WS_PORT=8081
USER_SERVICE_ADDR=localhost:9001
CHAT_SERVICE_ADDR=localhost:9002
PAYMENT_SERVICE_ADDR=localhost:9003
```

### Mobile Apps (.env)
```env
API_URL=http://localhost:8080/graphql
WS_URL=ws://localhost:8081/graphql
KRATOS_URL=http://localhost:4433
REVENUECAT_API_KEY=your-revenuecat-key
```

---

## Common Commands (Makefile)

```makefile
# Development
make dev              # Start all services with docker-compose
make dev-down         # Stop all services
make logs             # View all logs
make logs-gateway     # View gateway logs

# Code Generation
make proto            # Generate protobuf code
make graphql          # Generate gqlgen code
make generate         # Run all code generation

# Database
make migrate-up       # Run all migrations
make migrate-down     # Rollback migrations
make migrate-create   # Create new migration

# Testing
make test             # Run all tests
make test-unit        # Run unit tests
make test-integration # Run integration tests

# Building
make build            # Build all services
make build-gateway    # Build gateway only
make docker-build     # Build all Docker images

# Linting
make lint             # Run linters
make fmt              # Format code
```

---

## Risk Acknowledgments

### LynxJS (High Risk)
- Very new framework, limited ecosystem
- May lack packages for RevenueCat, FCM, etc.
- Limited community support and documentation
- **Mitigation**: Keep component logic portable; be prepared to pivot to React Native

### Microservices Complexity (Medium Risk)
- More infrastructure to manage from day one
- Service discovery, distributed tracing needed
- **Mitigation**: Start with Docker Compose, good logging, structured approach

### Ory Kratos + Keto Learning Curve (Medium Risk)
- Different mental model than traditional auth/authz
- Two services to configure and maintain
- Zanzibar model requires understanding relationships
- **Mitigation**: Follow official guides closely, use their example configs, start with simple permission model

### Go-Kratos Learning Curve (Medium Risk)
- Framework-specific patterns to learn
- Less documentation than mainstream frameworks
- **Mitigation**: Your Go experience helps; reference Bilibili's open source projects

---

## Notes for Future Scaling

When ready to scale beyond Docker Compose:

1. **Kubernetes Migration**
   - Services are already containerized
   - Add health check endpoints (already in go-kratos)
   - Create K8s manifests in `infrastructure/k8s/`

2. **Database Scaling**
   - Consider managed PostgreSQL (RDS, Cloud SQL)
   - Add read replicas for heavy read services

3. **Redis Scaling**
   - Move to Redis Cluster or managed Redis
   - Consider Redis Streams for message persistence

4. **Media Processing**
   - Add dedicated media service for transcoding
   - Use CDN for media delivery

5. **Observability**
   - Add distributed tracing (Jaeger)
   - Centralized logging (Loki/ELK)
   - Metrics (Prometheus + Grafana)
