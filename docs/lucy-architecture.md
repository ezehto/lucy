# Lucy API Gateway - Comprehensive Architecture Design Document

## Table of Contents

- [Executive Summary](#executive-summary)
- [1. System Architecture](#1-system-architecture)
  - [1.1 High-Level Architecture](#11-high-level-architecture)
  - [1.2 Component Interaction Flow](#12-component-interaction-flow)
    - [1.2.1 Outbound Message Flow (Client → Platform)](#121-outbound-message-flow-client--platform)
    - [1.2.2 Inbound Message Flow (Platform → Client)](#122-inbound-message-flow-platform--client)
  - [1.3 Scalability Considerations](#13-scalability-considerations)
- [2. Database Schema Design](#2-database-schema-design)
  - [2.1 Core Tables](#21-core-tables)
    - [2.1.1 Users Table](#211-users-table)
    - [2.1.2 Apps Table (Multi-tenant API Clients)](#212-apps-table-multi-tenant-api-clients)
    - [2.1.3 OAuth2 Access Tokens Table](#213-oauth2-access-tokens-table)
    - [2.1.4 OAuth2 Refresh Tokens Table](#214-oauth2-refresh-tokens-table)
    - [2.1.5 Providers Table (Platform Configurations)](#215-providers-table-platform-configurations)
    - [2.1.6 Messages Table (Unified Message Storage)](#216-messages-table-unified-message-storage)
    - [2.1.7 Message Templates Table](#217-message-templates-table)
    - [2.1.8 Delivery Events Table](#218-delivery-events-table)
    - [2.1.9 Webhooks Table (Client Callback Configuration)](#219-webhooks-table-client-callback-configuration)
  - [2.2 Database Relationships Diagram](#22-database-relationships-diagram)
- [3. API Endpoint Specification](#3-api-endpoint-specification)
  - [3.1 API Versioning Strategy](#31-api-versioning-strategy)
  - [3.2 Authentication](#32-authentication)
    - [3.2.1 User Authentication (JWT)](#321-user-authentication-jwt)
    - [3.2.2 OAuth2 Token Endpoint (Client Credentials Grant)](#322-oauth2-token-endpoint-client-credentials-grant)
  - [3.3 App Management Endpoints](#33-app-management-endpoints)
  - [3.4 Message Sending Endpoints](#34-message-sending-endpoints)
  - [3.5 Message Retrieval Endpoints](#35-message-retrieval-endpoints)
  - [3.6 Webhook Configuration Endpoints](#36-webhook-configuration-endpoints)
  - [3.7 Provider Management Endpoints](#37-provider-management-endpoints)
  - [3.8 Health Check Endpoints](#38-health-check-endpoints)
- [4. Message Queue Architecture](#4-message-queue-architecture)
  - [4.1 Queue Technology: Redis Streams](#41-queue-technology-redis-streams)
  - [4.2 Queue Topology](#42-queue-topology)
  - [4.3 Message Format Specification](#43-message-format-specification)
  - [4.4 Dead Letter Queue Handling](#44-dead-letter-queue-handling)
  - [4.5 Retry Strategy](#45-retry-strategy)
- [5. Adapter Pattern Design](#5-adapter-pattern-design)
  - [5.1 BaseAdapter Interface](#51-baseadapter-interface)
  - [5.2 TelegramAdapter Implementation Example](#52-telegramadapter-implementation-example)
  - [5.3 Adapter Registry Pattern](#53-adapter-registry-pattern)
- [6. Authentication & Authorization](#6-authentication--authorization)
  - [6.1 User Authentication (JWT)](#61-user-authentication-jwt)
  - [6.2 OAuth2 Client Credentials Authentication](#62-oauth2-client-credentials-authentication)
  - [6.3 OAuth2 Client Credentials Generation and Rotation](#63-oauth2-client-credentials-generation-and-rotation)
  - [6.4 Multi-tenancy Isolation](#64-multi-tenancy-isolation)
  - [6.5 OAuth2 Scope-based Permissions](#65-oauth2-scope-based-permissions)
- [7. Message Processing Pipeline](#7-message-processing-pipeline)
  - [7.1 Outbound Message Flow (Detailed)](#71-outbound-message-flow-detailed)
  - [7.2 Inbound Message Flow (Detailed)](#72-inbound-message-flow-detailed)
  - [7.3 Idempotency Handling](#73-idempotency-handling)
  - [7.4 Deduplication Strategy](#74-deduplication-strategy)
- [8. Observability & Monitoring](#8-observability--monitoring)
  - [8.1 Structured Logging Strategy](#81-structured-logging-strategy)
  - [8.2 Metrics to Track](#82-metrics-to-track)
  - [8.3 Distributed Tracing Setup](#83-distributed-tracing-setup)
  - [8.4 Alerting Rules](#84-alerting-rules)
  - [8.5 Health Check Endpoints](#85-health-check-endpoints)
- [9. Implementation Phases](#9-implementation-phases)
  - [Phase 1: Foundation (Weeks 1-2)](#phase-1-foundation-weeks-1-2)
  - [Phase 2: First Adapter - Telegram (Weeks 3-4)](#phase-2-first-adapter---telegram-weeks-3-4)
  - [Phase 3: Queue + Workers (Weeks 5-6)](#phase-3-queue--workers-weeks-5-6)
  - [Phase 4: Inbound Webhooks (Week 7)](#phase-4-inbound-webhooks-week-7)
  - [Phase 5: Additional Adapters (Weeks 8-10)](#phase-5-additional-adapters-weeks-8-10)
  - [Phase 6: Admin UI (Weeks 11-12)](#phase-6-admin-ui-weeks-11-12)
  - [Phase 7: Production Hardening (Weeks 13-14)](#phase-7-production-hardening-weeks-13-14)
- [10. Technology Recommendations](#10-technology-recommendations)
  - [10.1 Message Queue: Redis Streams vs Alternatives](#101-message-queue-redis-streams-vs-alternatives)
  - [10.2 Celery Configuration for Workers](#102-celery-configuration-for-workers)
  - [10.3 Django App Organization](#103-django-app-organization)
  - [10.4 Third-party Packages](#104-third-party-packages)
  - [10.5 Infrastructure Recommendations](#105-infrastructure-recommendations)
- [Security Considerations](#security-considerations)
- [Scalability Strategy](#scalability-strategy)
- [Deployment Architecture](#deployment-architecture)
- [11. Python Coding Standards](#11-python-coding-standards)
  - [11.1 Code Formatting & Linting](#111-code-formatting--linting)
  - [11.2 Code Design Principles](#112-code-design-principles)
  - [11.3 Naming Conventions](#113-naming-conventions)
  - [11.4 Docstrings & Comments](#114-docstrings--comments)
  - [11.5 Testing Standards](#115-testing-standards)
  - [11.6 Error Handling & Logging](#116-error-handling--logging)
  - [11.7 Configuration & Secrets](#117-configuration--secrets)
  - [11.8 Pre-commit Hooks](#118-pre-commit-hooks)
  - [11.9 Django Best Practices](#119-django-best-practices)
  - [11.10 MCP Server Integration](#1110-mcp-server-integration)
  - [11.11 Quality Checklist](#1111-quality-checklist)
  - [11.12 Development Environment (Docker Compose)](#1112-development-environment-docker-compose)
- [Conclusion](#conclusion)

---

## Executive Summary

Lucy is a multi-tenant API gateway that abstracts multiple messaging platforms (Telegram, Viber, Facebook Messenger) into a unified RESTful API. It enables developers to build cross-platform messaging applications without managing platform-specific integration complexities.

**Key Features:**
- Single API for multiple messaging platforms
- Bidirectional message processing (send and receive)
- Real-time webhook handling with signature verification
- Multi-tenant architecture with app-based authentication
- Async message processing with retry logic
- Comprehensive delivery tracking and message history

**Performance Targets:**
- API Response Time: < 200ms (p95)
- Message Processing: 10K+ messages/minute at scale
- Uptime: 99.9%
- End-to-end message delivery: < 2s

---

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                         Client Applications                       │
│        (Chatbots, Customer Service Tools, Marketing Apps)        │
└───────────────────────────────┬──────────────────────────────────┘
                                │
                                │ HTTPS (API Key Auth)
                                │
┌───────────────────────────────▼──────────────────────────────────┐
│                        NGINX (Reverse Proxy)                      │
│                      SSL Termination, Rate Limiting               │
└───────────────────────────────┬──────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   Django     │      │   Django     │      │   Django     │
│  API Server  │      │  API Server  │      │  API Server  │
│   (Gunicorn) │      │   (Gunicorn) │      │   (Gunicorn) │
└──────┬───────┘      └──────┬───────┘      └──────┬───────┘
       │                     │                     │
       └──────────────┬──────┴──────────────┬──────┘
                      │                     │
                      ▼                     ▼
            ┌─────────────────┐   ┌─────────────────┐
            │   PostgreSQL    │   │      Redis      │
            │   (Database)    │   │  (Cache/Queue)  │
            └─────────────────┘   └─────────────────┘
                      │                     │
                      │                     │
        ┌─────────────┴─────────────────────┴─────────────┐
        │                                                  │
        ▼                                                  ▼
┌──────────────┐                              ┌──────────────────┐
│   Celery     │                              │   Celery Beat    │
│   Workers    │                              │  (Scheduler)     │
│  (Message    │                              │  (Periodic       │
│  Processing) │                              │   Tasks)         │
└──────┬───────┘                              └──────────────────┘
       │
       │ HTTP Calls
       │
       ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Platform Adapters Layer                      │
├──────────────────┬──────────────────┬──────────────────┬─────────┤
│  TelegramAdapter │   ViberAdapter   │ MessengerAdapter │  ...    │
└──────┬───────────┴──────┬───────────┴──────┬───────────┴─────────┘
       │                  │                  │
       │ HTTPS            │ HTTPS            │ HTTPS
       │                  │                  │
       ▼                  ▼                  ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Telegram    │  │    Viber     │  │  Messenger   │
│   Bot API    │  │   REST API   │  │   Send API   │
└──────────────┘  └──────────────┘  └──────────────┘
       │                  │                  │
       │ Webhooks         │ Webhooks         │ Webhooks
       │                  │                  │
       ▼                  ▼                  ▼
┌──────────────────────────────────────────────────────────────────┐
│                    Webhook Receiver Endpoints                     │
│         /webhooks/telegram/ | /viber/ | /messenger/              │
└──────────────────────────────────────────────────────────────────┘
```

### 1.2 Component Interaction Flow

#### 1.2.1 Outbound Message Flow (Client → Platform)

```
Client Application
    │
    │ POST /api/v1/messages
    │ Headers: Authorization: Bearer <oauth2_access_token>
    │ Body: {
    │   "platform": "telegram",
    │   "recipient": "123456789",
    │   "message": {...}
    │ }
    ▼
Django API Gateway
    │
    ├─► Authenticate OAuth2 Token (check oauth2_access_tokens table)
    ├─► Validate Request (schema validation)
    ├─► Check Rate Limits (Redis)
    ├─► Check Idempotency Key (Redis/DB)
    │
    ├─► Create Message Record (DB, status=queued)
    │
    └─► Enqueue Message (Redis Queue)
            │
            ▼
    Celery Worker (process_outbound_message task)
            │
            ├─► Load Message from DB
            ├─► Load Platform Config
            ├─► Select Adapter (TelegramAdapter)
            │
            ▼
    Platform Adapter
            │
            ├─► Transform message to platform format
            ├─► Call platform API (HTTP)
            │
            ▼
    Platform Response
            │
            ├─► Update message status (sent/failed)
            ├─► Store platform message ID
            ├─► Trigger delivery callback (if configured)
            │
            └─► Update DB and cache
```

#### 1.2.2 Inbound Message Flow (Platform → Client)

```
Messaging Platform (Telegram/Viber/Messenger)
    │
    │ POST /webhooks/telegram/
    │ Headers: X-Telegram-Bot-Api-Secret-Token: <token>
    │ Body: { platform-specific webhook payload }
    │
    ▼
Webhook Receiver (Django View)
    │
    ├─► Verify Signature/Token (platform-specific)
    ├─► Validate Payload Structure
    │
    ├─► Normalize Webhook Event (BaseAdapter.normalize_inbound)
    │   Output: UnifiedMessage object
    │
    ├─► Enqueue Normalized Message (Redis Queue)
    │
    └─► Return 200 OK (acknowledge webhook)
            │
            ▼
    Celery Worker (process_inbound_message task)
            │
            ├─► Store message in DB
            ├─► Find associated app/user
            ├─► Trigger client webhook (if configured)
            │
            └─► Update message status (delivered/callback_sent)
```

### 1.3 Scalability Considerations

**Horizontal Scaling:**
- Stateless Django API servers (scale behind load balancer)
- Multiple Celery workers (independent message processing)
- Redis clustering for cache/queue (master-replica setup)
- PostgreSQL read replicas for read-heavy operations

**Vertical Scaling:**
- PostgreSQL connection pooling (pgbouncer)
- Celery worker concurrency (gevent/eventlet for I/O-bound tasks)
- Redis memory optimization (eviction policies)

**Performance Optimization:**
- Database indexing on frequently queried fields (uid, created_at, status)
- Query optimization (select_related, prefetch_related)
- API response caching (Redis)
- Rate limiting per app/user
- Message batching for bulk operations

---

## 2. Database Schema Design

### 2.1 Core Tables

#### 2.1.1 Users Table
```sql
CREATE TABLE users (
    -- Dual ID System
    id BIGSERIAL PRIMARY KEY,  -- Internal database relationships
    uid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),  -- Public API references

    -- Authentication
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,  -- Hashed with Django's PBKDF2
    username VARCHAR(150) UNIQUE,

    -- Profile
    first_name VARCHAR(150),
    last_name VARCHAR(150),
    is_verified BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    is_staff BOOLEAN DEFAULT FALSE,

    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    modified_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    last_login TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_users_uid ON users(uid);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at DESC);
```

#### 2.1.2 Apps Table (Multi-tenant API Clients)
```sql
CREATE TABLE apps (
    -- Dual ID System
    id BIGSERIAL PRIMARY KEY,
    uid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),

    -- Ownership
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,

    -- App Details
    name VARCHAR(255) NOT NULL,
    description TEXT,

    -- OAuth2 Client Credentials
    client_id VARCHAR(255) UNIQUE NOT NULL,  -- Public client identifier
    client_secret VARCHAR(255) NOT NULL,  -- Hashed secret (bcrypt/argon2)
    client_type VARCHAR(50) DEFAULT 'confidential',  -- 'confidential' or 'public'

    -- OAuth2 Configuration
    allowed_grant_types JSONB DEFAULT '["client_credentials"]',  -- OAuth2 grant types
    redirect_uris JSONB DEFAULT '[]',  -- For future authorization_code grant
    allowed_scopes VARCHAR(255) DEFAULT 'messages:send messages:read',

    -- Configuration
    is_active BOOLEAN DEFAULT TRUE,
    rate_limit_per_minute INTEGER DEFAULT 60,
    rate_limit_per_hour INTEGER DEFAULT 1000,

    -- Webhook Configuration
    webhook_url VARCHAR(2048),
    webhook_secret VARCHAR(128),
    webhook_events JSONB DEFAULT '[]',  -- ['message.received', 'message.delivered']

    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    modified_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    client_secret_expires_at TIMESTAMP WITH TIME ZONE  -- Optional: for secret rotation
);

CREATE INDEX idx_apps_uid ON apps(uid);
CREATE INDEX idx_apps_user_id ON apps(user_id);
CREATE INDEX idx_apps_client_id ON apps(client_id);
CREATE INDEX idx_apps_is_active ON apps(is_active);
```

#### 2.1.3 OAuth2 Access Tokens Table
```sql
CREATE TABLE oauth2_access_tokens (
    -- Dual ID System
    id BIGSERIAL PRIMARY KEY,
    uid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),

    -- Relationships
    app_id BIGINT NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,  -- NULL for client_credentials

    -- Token Details
    token VARCHAR(255) UNIQUE NOT NULL,  -- The actual access token (hashed)
    token_type VARCHAR(50) DEFAULT 'Bearer',

    -- Scopes and expiration
    scopes VARCHAR(255),  -- Space-separated scopes: "messages:send messages:read"
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,

    -- Token metadata
    is_revoked BOOLEAN DEFAULT FALSE,
    revoked_at TIMESTAMP WITH TIME ZONE,

    -- Request context
    ip_address INET,
    user_agent TEXT,

    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_access_tokens_token ON oauth2_access_tokens(token);
CREATE INDEX idx_access_tokens_app_id ON oauth2_access_tokens(app_id);
CREATE INDEX idx_access_tokens_expires_at ON oauth2_access_tokens(expires_at);
CREATE INDEX idx_access_tokens_is_revoked ON oauth2_access_tokens(is_revoked);
```

#### 2.1.4 OAuth2 Refresh Tokens Table
```sql
CREATE TABLE oauth2_refresh_tokens (
    -- Dual ID System
    id BIGSERIAL PRIMARY KEY,
    uid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),

    -- Relationships
    access_token_id BIGINT NOT NULL REFERENCES oauth2_access_tokens(id) ON DELETE CASCADE,
    app_id BIGINT NOT NULL REFERENCES apps(id) ON DELETE CASCADE,

    -- Token Details
    token VARCHAR(255) UNIQUE NOT NULL,  -- The refresh token (hashed)

    -- Expiration
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,  -- Longer TTL than access token

    -- Token metadata
    is_revoked BOOLEAN DEFAULT FALSE,
    revoked_at TIMESTAMP WITH TIME ZONE,

    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_refresh_tokens_token ON oauth2_refresh_tokens(token);
CREATE INDEX idx_refresh_tokens_access_token_id ON oauth2_refresh_tokens(access_token_id);
CREATE INDEX idx_refresh_tokens_app_id ON oauth2_refresh_tokens(app_id);
CREATE INDEX idx_refresh_tokens_is_revoked ON oauth2_refresh_tokens(is_revoked);
```

#### 2.1.5 Providers Table (Platform Configurations)
```sql
CREATE TABLE providers (
    -- Dual ID System
    id BIGSERIAL PRIMARY KEY,
    uid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),

    -- Platform Details
    platform VARCHAR(50) NOT NULL,  -- 'telegram', 'viber', 'messenger'
    name VARCHAR(255) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,

    -- Configuration (platform-specific)
    config JSONB NOT NULL,  -- {
                            --   "bot_token": "...",
                            --   "webhook_secret": "...",
                            --   "api_endpoint": "https://api.telegram.org/bot",
                            --   "rate_limits": {"messages_per_second": 30}
                            -- }

    -- Capabilities
    supports_text BOOLEAN DEFAULT TRUE,
    supports_images BOOLEAN DEFAULT TRUE,
    supports_videos BOOLEAN DEFAULT TRUE,
    supports_files BOOLEAN DEFAULT TRUE,
    supports_buttons BOOLEAN DEFAULT TRUE,
    supports_templates BOOLEAN DEFAULT FALSE,

    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    modified_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    CONSTRAINT unique_platform_name UNIQUE(platform, name)
);

CREATE INDEX idx_providers_uid ON providers(uid);
CREATE INDEX idx_providers_platform ON providers(platform);
CREATE INDEX idx_providers_is_active ON providers(is_active);
```

#### 2.1.6 Messages Table (Unified Message Storage)
```sql
CREATE TABLE messages (
    -- Dual ID System
    id BIGSERIAL PRIMARY KEY,
    uid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),

    -- Relationships
    app_id BIGINT NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    provider_id BIGINT NOT NULL REFERENCES providers(id),

    -- Direction
    direction VARCHAR(20) NOT NULL,  -- 'outbound', 'inbound'

    -- Message Details
    recipient VARCHAR(255),  -- Phone, chat_id, user_id (platform-specific)
    sender VARCHAR(255),     -- For inbound messages

    -- Content (normalized structure)
    content JSONB NOT NULL,  -- {
                             --   "type": "text|image|video|file|template",
                             --   "text": "Hello world",
                             --   "media_url": "https://...",
                             --   "buttons": [...],
                             --   "template_id": "..."
                             -- }

    -- Platform-specific data
    platform_data JSONB,  -- Original platform payload
    platform_message_id VARCHAR(255),  -- External message ID from platform

    -- Status Tracking
    status VARCHAR(50) NOT NULL,  -- 'queued', 'sent', 'delivered', 'read', 'failed'
    error_message TEXT,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,

    -- Idempotency
    idempotency_key VARCHAR(255) UNIQUE,

    -- Delivery Tracking
    queued_at TIMESTAMP WITH TIME ZONE,
    sent_at TIMESTAMP WITH TIME ZONE,
    delivered_at TIMESTAMP WITH TIME ZONE,
    read_at TIMESTAMP WITH TIME ZONE,
    failed_at TIMESTAMP WITH TIME ZONE,

    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    modified_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_messages_uid ON messages(uid);
CREATE INDEX idx_messages_app_id ON messages(app_id);
CREATE INDEX idx_messages_provider_id ON messages(provider_id);
CREATE INDEX idx_messages_direction ON messages(direction);
CREATE INDEX idx_messages_status ON messages(status);
CREATE INDEX idx_messages_recipient ON messages(recipient);
CREATE INDEX idx_messages_sender ON messages(sender);
CREATE INDEX idx_messages_platform_message_id ON messages(platform_message_id);
CREATE INDEX idx_messages_idempotency_key ON messages(idempotency_key);
CREATE INDEX idx_messages_created_at ON messages(created_at DESC);
CREATE INDEX idx_messages_app_created ON messages(app_id, created_at DESC);
```

#### 2.1.7 Message Templates Table
```sql
CREATE TABLE message_templates (
    -- Dual ID System
    id BIGSERIAL PRIMARY KEY,
    uid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),

    -- Relationships
    app_id BIGINT NOT NULL REFERENCES apps(id) ON DELETE CASCADE,
    provider_id BIGINT REFERENCES providers(id),  -- NULL = works for all

    -- Template Details
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(100),  -- 'marketing', 'transactional', 'notification'

    -- Template Content
    template JSONB NOT NULL,  -- {
                             --   "text": "Hello {{name}}, your order {{order_id}} is ready",
                             --   "buttons": [...],
                             --   "variables": ["name", "order_id"]
                             -- }

    -- Platform-specific templates
    platform_template_id VARCHAR(255),  -- For Messenger templates

    -- Status
    is_active BOOLEAN DEFAULT TRUE,

    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    modified_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    CONSTRAINT unique_app_template_name UNIQUE(app_id, name)
);

CREATE INDEX idx_message_templates_uid ON message_templates(uid);
CREATE INDEX idx_message_templates_app_id ON message_templates(app_id);
CREATE INDEX idx_message_templates_provider_id ON message_templates(provider_id);
CREATE INDEX idx_message_templates_is_active ON message_templates(is_active);
```

#### 2.1.8 Delivery Events Table
```sql
CREATE TABLE delivery_events (
    -- Dual ID System
    id BIGSERIAL PRIMARY KEY,
    uid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),

    -- Relationships
    message_id BIGINT NOT NULL REFERENCES messages(id) ON DELETE CASCADE,

    -- Event Details
    event_type VARCHAR(50) NOT NULL,  -- 'sent', 'delivered', 'read', 'failed', 'clicked'
    event_data JSONB,  -- Platform-specific event data

    -- Timestamps
    event_timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_delivery_events_uid ON delivery_events(uid);
CREATE INDEX idx_delivery_events_message_id ON delivery_events(message_id);
CREATE INDEX idx_delivery_events_type ON delivery_events(event_type);
CREATE INDEX idx_delivery_events_timestamp ON delivery_events(event_timestamp DESC);
```

#### 2.1.9 Webhooks Table (Client Callback Configuration)
```sql
CREATE TABLE webhooks (
    -- Dual ID System
    id BIGSERIAL PRIMARY KEY,
    uid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),

    -- Relationships
    app_id BIGINT NOT NULL REFERENCES apps(id) ON DELETE CASCADE,

    -- Webhook Configuration
    url VARCHAR(2048) NOT NULL,
    secret VARCHAR(128) NOT NULL,  -- For HMAC signature
    events JSONB NOT NULL,  -- ['message.received', 'message.delivered', 'message.read']

    -- Retry Configuration
    max_retries INTEGER DEFAULT 3,
    retry_delay_seconds INTEGER DEFAULT 60,

    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    last_success_at TIMESTAMP WITH TIME ZONE,
    last_failure_at TIMESTAMP WITH TIME ZONE,
    consecutive_failures INTEGER DEFAULT 0,

    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    modified_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_webhooks_uid ON webhooks(uid);
CREATE INDEX idx_webhooks_app_id ON webhooks(app_id);
CREATE INDEX idx_webhooks_is_active ON webhooks(is_active);
```

### 2.2 Database Relationships Diagram

```mermaid
erDiagram
    users {
        BIGSERIAL id PK
        UUID uid UK "Public API ID"
        VARCHAR email UK "Unique email"
        VARCHAR password "Hashed password"
        VARCHAR username UK "Optional username"
        VARCHAR first_name
        VARCHAR last_name
        BOOLEAN is_verified
        BOOLEAN is_active
        BOOLEAN is_staff
        TIMESTAMP created_at
        TIMESTAMP modified_at
        TIMESTAMP last_login
    }

    apps {
        BIGSERIAL id PK
        UUID uid UK "Public API ID"
        BIGINT user_id FK
        VARCHAR name "App name"
        TEXT description
        VARCHAR client_id UK "OAuth2 client ID"
        VARCHAR client_secret "Hashed OAuth2 secret"
        VARCHAR client_type "confidential|public"
        JSONB allowed_grant_types
        JSONB redirect_uris
        VARCHAR allowed_scopes "Space-separated scopes"
        BOOLEAN is_active
        INTEGER rate_limit_per_minute
        INTEGER rate_limit_per_hour
        VARCHAR webhook_url "Client callback URL"
        VARCHAR webhook_secret "HMAC secret"
        JSONB webhook_events "Events to send"
        TIMESTAMP created_at
        TIMESTAMP modified_at
        TIMESTAMP client_secret_expires_at
    }

    oauth2_access_tokens {
        BIGSERIAL id PK
        UUID uid UK "Public API ID"
        BIGINT app_id FK
        BIGINT user_id FK "NULL for client_credentials"
        VARCHAR token UK "Hashed access token"
        VARCHAR token_type "Bearer"
        VARCHAR scopes "Space-separated"
        TIMESTAMP expires_at
        BOOLEAN is_revoked
        TIMESTAMP revoked_at
        INET ip_address "Request IP"
        TEXT user_agent "Request UA"
        TIMESTAMP created_at
    }

    oauth2_refresh_tokens {
        BIGSERIAL id PK
        UUID uid UK "Public API ID"
        BIGINT access_token_id FK
        BIGINT app_id FK
        VARCHAR token UK "Hashed refresh token"
        TIMESTAMP expires_at
        BOOLEAN is_revoked
        TIMESTAMP revoked_at
        TIMESTAMP created_at
    }

    providers {
        BIGSERIAL id PK
        UUID uid UK "Public API ID"
        VARCHAR platform "telegram|viber|messenger"
        VARCHAR name "Provider instance name"
        BOOLEAN is_active
        JSONB config "Platform-specific config"
        BOOLEAN supports_text
        BOOLEAN supports_images
        BOOLEAN supports_videos
        BOOLEAN supports_files
        BOOLEAN supports_buttons
        BOOLEAN supports_templates
        TIMESTAMP created_at
        TIMESTAMP modified_at
    }

    messages {
        BIGSERIAL id PK
        UUID uid UK "Public API ID"
        BIGINT app_id FK
        BIGINT provider_id FK
        VARCHAR direction "outbound|inbound"
        VARCHAR recipient "Platform-specific ID"
        VARCHAR sender "For inbound messages"
        JSONB content "Normalized message content"
        JSONB platform_data "Original platform payload"
        VARCHAR platform_message_id "External message ID"
        VARCHAR status "queued|sent|delivered|read|failed"
        TEXT error_message
        INTEGER retry_count
        INTEGER max_retries
        VARCHAR idempotency_key UK "Prevents duplicates"
        TIMESTAMP queued_at
        TIMESTAMP sent_at
        TIMESTAMP delivered_at
        TIMESTAMP read_at
        TIMESTAMP failed_at
        TIMESTAMP created_at
        TIMESTAMP modified_at
    }

    message_templates {
        BIGSERIAL id PK
        UUID uid UK "Public API ID"
        BIGINT app_id FK
        BIGINT provider_id FK "NULL for all platforms"
        VARCHAR name "Template name"
        TEXT description
        VARCHAR category "marketing|transactional|notification"
        JSONB template "Template content with variables"
        VARCHAR platform_template_id "For platform templates"
        BOOLEAN is_active
        TIMESTAMP created_at
        TIMESTAMP modified_at
    }

    delivery_events {
        BIGSERIAL id PK
        UUID uid UK "Public API ID"
        BIGINT message_id FK
        VARCHAR event_type "sent|delivered|read|failed|clicked"
        JSONB event_data "Platform-specific data"
        TIMESTAMP event_timestamp
        TIMESTAMP created_at
    }

    webhooks {
        BIGSERIAL id PK
        UUID uid UK "Public API ID"
        BIGINT app_id FK
        VARCHAR url "Client callback URL"
        VARCHAR secret "HMAC signature secret"
        JSONB events "Event types to send"
        INTEGER max_retries
        INTEGER retry_delay_seconds
        BOOLEAN is_active
        TIMESTAMP last_success_at
        TIMESTAMP last_failure_at
        INTEGER consecutive_failures
        TIMESTAMP created_at
        TIMESTAMP modified_at
    }

    %% Relationships
    users ||--o{ apps : owns
    apps ||--o{ oauth2_access_tokens : "has tokens"
    apps ||--o{ messages : "sends/receives"
    apps ||--o{ message_templates : "has templates"
    apps ||--o{ webhooks : "has webhooks"

    users ||--o{ oauth2_access_tokens : "user tokens (optional)"

    oauth2_access_tokens ||--o{ oauth2_refresh_tokens : "has refresh tokens"
    apps ||--o{ oauth2_refresh_tokens : "app refresh tokens"

    providers ||--o{ messages : "handles messages"
    providers ||--o{ message_templates : "supports templates (optional)"

    messages ||--o{ delivery_events : "has events"
```

**Key Relationships Explained:**

1. **Multi-tenancy Core:** `users` → `apps` → `messages` (tenant isolation)
2. **OAuth2 Authentication:** `apps` → `oauth2_access_tokens` → `oauth2_refresh_tokens`
3. **Message Flow:** `apps` + `providers` → `messages` → `delivery_events`
4. **Template System:** `apps` + `providers` → `message_templates` (reusable content)
5. **Webhook Callbacks:** `apps` → `webhooks` (client notifications)

**Database Design Features:**
- **Dual ID System:** Each table has internal `id` (BIGSERIAL) and public `uid` (UUID)
- **Soft Deletion:** Uses `is_active` flags instead of hard deletes
- **Audit Trail:** All tables have `created_at` and `modified_at` timestamps
- **Tenant Isolation:** All data scoped by `app_id` for multi-tenancy
- **Platform Abstraction:** `providers` table allows multiple platform instances
- **Message Tracking:** Complete delivery lifecycle from `queued` to `delivered`

---

## 3. API Endpoint Specification

### 3.1 API Versioning Strategy
- **URL Path Versioning:** `/api/v1/`
- **Current Version:** v1 (MVP)
- **Content Negotiation:** `application/json` (default)

### 3.2 Authentication

#### 3.2.1 User Authentication (JWT)
```
POST /api/v1/auth/register
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "username": "john_doe"
}

Response: 201 Created
{
  "user": {
    "uid": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "username": "john_doe"
  },
  "tokens": {
    "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
  }
}
```

```
POST /api/v1/auth/login
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}

Response: 200 OK
{
  "tokens": {
    "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
  },
  "user": {
    "uid": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com"
  }
}
```

```
POST /api/v1/auth/refresh
Request:
{
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}

Response: 200 OK
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGc..."
}
```

#### 3.2.2 OAuth2 Token Endpoint (Client Credentials Grant)

Apps use OAuth2 Client Credentials flow to obtain access tokens for API requests.

**Obtain Access Token:**
```
POST /api/v1/oauth/token
Content-Type: application/x-www-form-urlencoded

Request Body (form-encoded):
grant_type=client_credentials
&client_id=<app_client_id>
&client_secret=<app_client_secret>
&scope=messages:send messages:read

Response: 200 OK
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "messages:send messages:read"
}
```

**Use Access Token:**
```
Headers:
  Authorization: Bearer <access_token>
  X-Idempotency-Key: <optional_unique_key>  // For idempotent message sending
```

**Token Introspection (Optional):**
```
POST /api/v1/oauth/introspect
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer <access_token>

Request Body:
token=<access_token>

Response: 200 OK
{
  "active": true,
  "scope": "messages:send messages:read",
  "client_id": "app_550e8400-e29b-41d4-a716-446655440000",
  "exp": 1700000000,
  "iat": 1699996400
}
```

**Token Revocation:**
```
POST /api/v1/oauth/revoke
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer <access_token>

Request Body:
token=<access_token>
&token_type_hint=access_token

Response: 200 OK
{
  "revoked": true
}
```

**OAuth2 Scopes:**
- `messages:send` - Send messages via any platform
- `messages:read` - Read message history
- `messages:*` - Full message access
- `apps:manage` - Manage app settings
- `webhooks:manage` - Configure webhooks

### 3.3 App Management Endpoints

```
POST /api/v1/apps
Headers: Authorization: Bearer <jwt_access_token>
Request:
{
  "name": "My Chatbot",
  "description": "Customer service bot",
  "webhook_url": "https://myapp.com/webhooks/lucy",
  "webhook_events": ["message.received", "message.delivered"]
}

Response: 201 Created
{
  "uid": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "name": "My Chatbot",
  "description": "Customer service bot",
  "client_id": "app_7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "client_secret": "sk_live_51H4Abc...",  // Only returned on creation - store securely!
  "allowed_scopes": "messages:send messages:read",
  "rate_limit_per_minute": 60,
  "rate_limit_per_hour": 1000,
  "webhook_url": "https://myapp.com/webhooks/lucy",
  "webhook_events": ["message.received", "message.delivered"],
  "is_active": true,
  "created_at": "2025-11-19T10:00:00Z"
}
```

```
GET /api/v1/apps
Headers: Authorization: Bearer <jwt_access_token>

Response: 200 OK
{
  "count": 3,
  "next": null,
  "previous": null,
  "results": [
    {
      "uid": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "name": "My Chatbot",
      "is_active": true,
      "created_at": "2025-11-19T10:00:00Z"
    }
  ]
}
```

```
GET /api/v1/apps/{uid}
PATCH /api/v1/apps/{uid}
DELETE /api/v1/apps/{uid}
```

```
POST /api/v1/apps/{uid}/rotate-credentials
Response: 200 OK
{
  "client_id": "app_7c9e6679-7425-40de-944b-e07fc1f90ae7",  // Unchanged
  "client_secret": "sk_live_NEW_SECRET...",  // New secret - store securely!
  "rotated_at": "2025-11-19T11:00:00Z",
  "warning": "Old client_secret will be invalidated in 24 hours"
}
```

### 3.4 Message Sending Endpoints

```
POST /api/v1/messages
Headers:
  Authorization: Bearer <oauth2_access_token>
  X-Idempotency-Key: <optional_unique_key>

Request:
{
  "platform": "telegram",
  "recipient": "123456789",
  "message": {
    "type": "text",
    "text": "Hello! Your order #1234 is ready for pickup."
  }
}

Response: 201 Created
{
  "uid": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "platform": "telegram",
  "recipient": "123456789",
  "message": {
    "type": "text",
    "text": "Hello! Your order #1234 is ready for pickup."
  },
  "status": "queued",
  "created_at": "2025-11-19T12:00:00Z"
}
```

**Message Types:**

**Text Message:**
```json
{
  "platform": "telegram",
  "recipient": "123456789",
  "message": {
    "type": "text",
    "text": "Hello world!"
  }
}
```

**Image Message:**
```json
{
  "platform": "viber",
  "recipient": "+1234567890",
  "message": {
    "type": "image",
    "text": "Check out this image",
    "media_url": "https://example.com/image.jpg"
  }
}
```

**Message with Buttons:**
```json
{
  "platform": "telegram",
  "recipient": "123456789",
  "message": {
    "type": "text",
    "text": "Choose an option:",
    "buttons": [
      {
        "type": "url",
        "text": "Visit Website",
        "url": "https://example.com"
      },
      {
        "type": "callback",
        "text": "Get Help",
        "callback_data": "help_requested"
      }
    ]
  }
}
```

**Template Message:**
```json
{
  "platform": "messenger",
  "recipient": "2345678901",
  "message": {
    "type": "template",
    "template_id": "order_confirmation",
    "variables": {
      "customer_name": "John Doe",
      "order_id": "1234",
      "total": "$49.99"
    }
  }
}
```

### 3.5 Message Retrieval Endpoints

```
GET /api/v1/messages
Headers: Authorization: Bearer <oauth2_access_token>
Query Parameters:
  - direction: outbound|inbound
  - platform: telegram|viber|messenger
  - status: queued|sent|delivered|read|failed
  - recipient: <recipient_id>
  - created_after: <ISO8601_timestamp>
  - created_before: <ISO8601_timestamp>
  - page: <page_number>
  - page_size: <results_per_page>

Response: 200 OK
{
  "count": 150,
  "next": "/api/v1/messages?page=2",
  "previous": null,
  "results": [
    {
      "uid": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "platform": "telegram",
      "direction": "outbound",
      "recipient": "123456789",
      "message": {...},
      "status": "delivered",
      "created_at": "2025-11-19T12:00:00Z",
      "delivered_at": "2025-11-19T12:00:02Z"
    }
  ]
}
```

```
GET /api/v1/messages/{uid}
Authorization: Bearer <oauth2_access_token>

Response: 200 OK
{
  "uid": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "platform": "telegram",
  "direction": "outbound",
  "recipient": "123456789",
  "message": {...},
  "status": "delivered",
  "platform_message_id": "ext_msg_12345",
  "delivery_events": [
    {
      "event_type": "sent",
      "event_timestamp": "2025-11-19T12:00:01Z"
    },
    {
      "event_type": "delivered",
      "event_timestamp": "2025-11-19T12:00:02Z"
    }
  ],
  "created_at": "2025-11-19T12:00:00Z"
}
```

### 3.6 Webhook Configuration Endpoints

```
POST /api/v1/webhooks
Headers: Authorization: Bearer <jwt_access_token>
Request:
{
  "app_uid": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "url": "https://myapp.com/webhooks/lucy",
  "events": ["message.received", "message.delivered", "message.read"],
  "secret": "webhook_secret_123"
}

Response: 201 Created
{
  "uid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "app_uid": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "url": "https://myapp.com/webhooks/lucy",
  "events": ["message.received", "message.delivered", "message.read"],
  "is_active": true,
  "created_at": "2025-11-19T13:00:00Z"
}
```

```
GET /api/v1/webhooks
GET /api/v1/webhooks/{uid}
PATCH /api/v1/webhooks/{uid}
DELETE /api/v1/webhooks/{uid}
```

### 3.7 Provider Management Endpoints

```
GET /api/v1/providers
Authorization: Bearer <oauth2_access_token>

Response: 200 OK
{
  "count": 3,
  "results": [
    {
      "uid": "provider-telegram-001",
      "platform": "telegram",
      "name": "Telegram Bot API",
      "is_active": true,
      "capabilities": {
        "supports_text": true,
        "supports_images": true,
        "supports_videos": true,
        "supports_files": true,
        "supports_buttons": true,
        "supports_templates": false
      }
    }
  ]
}
```

### 3.8 Health Check Endpoints

```
GET /health
Response: 200 OK
{
  "status": "healthy",
  "timestamp": "2025-11-19T14:00:00Z",
  "services": {
    "database": "healthy",
    "redis": "healthy",
    "celery": "healthy"
  }
}
```

```
GET /health/ready
Response: 200 OK (if ready) or 503 Service Unavailable
```

---

## 4. Message Queue Architecture

### 4.1 Queue Technology: Redis Streams

**Rationale for Redis Streams:**
- Native integration with Celery (already using Redis)
- Lower operational complexity than Kafka/RabbitMQ
- Sufficient for 10K+ messages/minute throughput
- Consumer groups for parallel processing
- Built-in message acknowledgment
- Persistent message storage with AOF
- Horizontal scaling with Redis Cluster

**When to migrate to Kafka:**
- Message volume exceeds 50K+ messages/minute
- Need for long-term message retention (weeks/months)
- Complex event streaming requirements
- Multi-datacenter replication needed

### 4.2 Queue Topology

```
Redis Streams Structure:

Stream: lucy:messages:outbound
Consumer Group: outbound-workers
├─ Consumer: worker-1
├─ Consumer: worker-2
└─ Consumer: worker-N

Stream: lucy:messages:inbound
Consumer Group: inbound-workers
├─ Consumer: worker-1
├─ Consumer: worker-2
└─ Consumer: worker-N

Stream: lucy:webhooks:callbacks
Consumer Group: webhook-workers
├─ Consumer: worker-1
└─ Consumer: worker-N

Stream: lucy:messages:dlq  (Dead Letter Queue)
```

### 4.3 Message Format Specification

**Outbound Message Format:**
```json
{
  "message_uid": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "app_id": 123,
  "provider_id": 45,
  "platform": "telegram",
  "recipient": "123456789",
  "content": {
    "type": "text",
    "text": "Hello world",
    "buttons": []
  },
  "idempotency_key": "unique_key_123",
  "retry_count": 0,
  "max_retries": 3,
  "queued_at": "2025-11-19T12:00:00Z"
}
```

**Inbound Message Format:**
```json
{
  "webhook_id": "webhook_event_12345",
  "provider_id": 45,
  "platform": "telegram",
  "sender": "123456789",
  "normalized_content": {
    "type": "text",
    "text": "Hello bot",
    "timestamp": "2025-11-19T12:05:00Z"
  },
  "platform_data": {
    "update_id": 567890,
    "message": {
      "message_id": 12345,
      "from": {...},
      "chat": {...},
      "text": "Hello bot"
    }
  },
  "received_at": "2025-11-19T12:05:00Z"
}
```

### 4.4 Dead Letter Queue Handling

**DLQ Strategy:**
1. Message fails after max_retries (default: 3)
2. Move to DLQ stream: `lucy:messages:dlq`
3. Store failure reason and metadata
4. Alert monitoring system (Sentry)
5. Manual review required for DLQ messages

**DLQ Message Format:**
```json
{
  "original_message": {...},
  "failure_reason": "Platform API returned 500",
  "retry_history": [
    {
      "attempt": 1,
      "timestamp": "2025-11-19T12:00:00Z",
      "error": "Connection timeout"
    }
  ],
  "moved_to_dlq_at": "2025-11-19T12:05:00Z"
}
```

### 4.5 Retry Strategy

**Exponential Backoff:**
```python
retry_delays = [30, 60, 300]  # seconds (30s, 1min, 5min)

# Celery task configuration
@shared_task(
    bind=True,
    max_retries=3,
    default_retry_delay=30,
    autoretry_for=(PlatformAPIError,),
    retry_backoff=True,
    retry_backoff_max=300,
    retry_jitter=True
)
def process_outbound_message(self, message_uid):
    ...
```

**Retry Conditions:**
- Network errors (timeouts, connection failures)
- Platform API 5xx errors
- Rate limit exceeded (429)

**No Retry Conditions:**
- Invalid recipient (404)
- Invalid message format (400)
- Authentication failure (401)

---

## 5. Adapter Pattern Design

### 5.1 BaseAdapter Interface

```python
"""Base adapter interface for messaging platforms."""
from abc import ABC, abstractmethod
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from typing import Any


class MessageType(Enum):
    """Supported message types."""
    TEXT = "text"
    IMAGE = "image"
    VIDEO = "video"
    FILE = "file"
    TEMPLATE = "template"


class MessageStatus(Enum):
    """Message status values."""
    QUEUED = "queued"
    SENT = "sent"
    DELIVERED = "delivered"
    READ = "read"
    FAILED = "failed"


@dataclass
class UnifiedMessage:
    """Normalized message format across all platforms."""

    # Content
    message_type: MessageType
    text: str | None = None
    media_url: str | None = None
    buttons: list[dict[str, Any]] | None = None

    # Metadata
    sender: str | None = None
    recipient: str | None = None
    timestamp: datetime | None = None

    # Platform-specific
    platform_data: dict[str, Any] | None = None


@dataclass
class SendMessageResult:
    """Result of sending a message."""

    success: bool
    platform_message_id: str | None = None
    status: MessageStatus = MessageStatus.SENT
    error_message: str | None = None
    raw_response: dict[str, Any] | None = None


class BaseAdapter(ABC):
    """
    Base adapter interface for messaging platforms.

    All platform adapters must implement this interface.
    """

    def __init__(self, config: dict[str, Any]):
        """
        Initialize adapter with platform configuration.

        Args:
            config: Platform-specific configuration (API tokens, endpoints, etc.)
        """
        self.config = config
        self.platform_name = self.get_platform_name()

    @abstractmethod
    def get_platform_name(self) -> str:
        """Return the platform name (e.g., 'telegram', 'viber', 'messenger')."""
        pass

    @abstractmethod
    def send_message(self, message: UnifiedMessage) -> SendMessageResult:
        """
        Send a message to the platform.

        Args:
            message: Unified message object

        Returns:
            SendMessageResult with platform message ID and status

        Raises:
            PlatformAPIError: If platform API call fails
            ValidationError: If message format is invalid
        """
        pass

    @abstractmethod
    def normalize_inbound(self, webhook_payload: dict[str, Any]) -> UnifiedMessage:
        """
        Normalize platform webhook payload to unified format.

        Args:
            webhook_payload: Raw webhook data from platform

        Returns:
            UnifiedMessage object

        Raises:
            ValidationError: If payload format is invalid
        """
        pass

    @abstractmethod
    def verify_webhook_signature(
        self,
        payload: bytes,
        signature: str,
        secret: str
    ) -> bool:
        """
        Verify webhook signature from platform.

        Args:
            payload: Raw request body
            signature: Signature from webhook headers
            secret: Webhook secret for verification

        Returns:
            True if signature is valid, False otherwise
        """
        pass

    @abstractmethod
    def get_rate_limits(self) -> dict[str, int]:
        """
        Get platform rate limits.

        Returns:
            Dictionary with rate limit configuration
            Example: {
                "messages_per_second": 30,
                "messages_per_minute": 1000
            }
        """
        pass

    def validate_recipient(self, recipient: str) -> bool:
        """
        Validate recipient format for the platform.

        Args:
            recipient: Recipient identifier

        Returns:
            True if valid, False otherwise
        """
        # Default implementation - override for platform-specific validation
        return bool(recipient)

    def supports_message_type(self, message_type: MessageType) -> bool:
        """
        Check if platform supports a message type.

        Args:
            message_type: Message type to check

        Returns:
            True if supported, False otherwise
        """
        # Default: support text only - override in subclasses
        return message_type == MessageType.TEXT
```

### 5.2 TelegramAdapter Implementation Example

```python
"""Telegram platform adapter."""
import hashlib
import hmac
from datetime import datetime
from typing import Any

import httpx

from apps.platforms.adapters.base import (
    BaseAdapter,
    MessageStatus,
    MessageType,
    SendMessageResult,
    UnifiedMessage,
)
from apps.platforms.exceptions import PlatformAPIError, ValidationError


class TelegramAdapter(BaseAdapter):
    """Adapter for Telegram Bot API."""

    API_BASE_URL = "https://api.telegram.org/bot"

    def get_platform_name(self) -> str:
        """Return platform name."""
        return "telegram"

    def send_message(self, message: UnifiedMessage) -> SendMessageResult:
        """
        Send message via Telegram Bot API.

        Telegram API endpoint: POST /sendMessage
        """
        bot_token = self.config.get("bot_token")
        if not bot_token:
            raise ValidationError("Telegram bot_token not configured")

        url = f"{self.API_BASE_URL}{bot_token}/sendMessage"

        # Transform unified message to Telegram format
        payload = {
            "chat_id": message.recipient,
        }

        if message.message_type == MessageType.TEXT:
            payload["text"] = message.text
        elif message.message_type == MessageType.IMAGE:
            # Use sendPhoto endpoint for images
            url = f"{self.API_BASE_URL}{bot_token}/sendPhoto"
            payload["photo"] = message.media_url
            if message.text:
                payload["caption"] = message.text

        # Add inline keyboard if buttons provided
        if message.buttons:
            payload["reply_markup"] = self._build_inline_keyboard(message.buttons)

        try:
            with httpx.Client(timeout=10.0) as client:
                response = client.post(url, json=payload)
                response.raise_for_status()
                data = response.json()

            if not data.get("ok"):
                return SendMessageResult(
                    success=False,
                    status=MessageStatus.FAILED,
                    error_message=data.get("description", "Unknown error"),
                    raw_response=data,
                )

            message_id = str(data["result"]["message_id"])

            return SendMessageResult(
                success=True,
                platform_message_id=message_id,
                status=MessageStatus.SENT,
                raw_response=data,
            )

        except httpx.HTTPStatusError as e:
            raise PlatformAPIError(
                f"Telegram API error: {e.response.status_code}"
            ) from e
        except httpx.RequestError as e:
            raise PlatformAPIError(f"Network error: {str(e)}") from e

    def normalize_inbound(self, webhook_payload: dict[str, Any]) -> UnifiedMessage:
        """
        Normalize Telegram webhook update to unified format.

        Telegram webhook structure:
        {
          "update_id": 123456,
          "message": {
            "message_id": 1,
            "from": {"id": 123, "first_name": "John"},
            "chat": {"id": 123, "type": "private"},
            "text": "Hello",
            "date": 1638360000
          }
        }
        """
        if "message" not in webhook_payload:
            raise ValidationError("Invalid Telegram webhook: missing 'message'")

        msg = webhook_payload["message"]

        # Determine message type
        message_type = MessageType.TEXT
        text = msg.get("text")
        media_url = None

        if "photo" in msg:
            message_type = MessageType.IMAGE
            # Get largest photo
            photos = msg["photo"]
            largest = max(photos, key=lambda p: p["file_size"])
            media_url = self._get_file_url(largest["file_id"])
            text = msg.get("caption")
        elif "video" in msg:
            message_type = MessageType.VIDEO
            media_url = self._get_file_url(msg["video"]["file_id"])
            text = msg.get("caption")
        elif "document" in msg:
            message_type = MessageType.FILE
            media_url = self._get_file_url(msg["document"]["file_id"])
            text = msg.get("caption")

        return UnifiedMessage(
            message_type=message_type,
            text=text,
            media_url=media_url,
            sender=str(msg["from"]["id"]),
            recipient=str(msg["chat"]["id"]),
            timestamp=datetime.fromtimestamp(msg["date"]),
            platform_data=webhook_payload,
        )

    def verify_webhook_signature(
        self,
        payload: bytes,
        signature: str,
        secret: str
    ) -> bool:
        """
        Verify Telegram webhook signature.

        Telegram uses X-Telegram-Bot-Api-Secret-Token header.
        """
        # Telegram uses simple token comparison (not HMAC)
        expected_token = self.config.get("webhook_secret", secret)
        return hmac.compare_digest(signature, expected_token)

    def get_rate_limits(self) -> dict[str, int]:
        """
        Get Telegram rate limits.

        Telegram limits:
        - 30 messages per second to different chats
        - 1 message per second to the same chat
        """
        return {
            "messages_per_second": 30,
            "messages_per_minute": 1800,
        }

    def supports_message_type(self, message_type: MessageType) -> bool:
        """Check if Telegram supports message type."""
        return message_type in {
            MessageType.TEXT,
            MessageType.IMAGE,
            MessageType.VIDEO,
            MessageType.FILE,
        }

    def _build_inline_keyboard(self, buttons: list[dict[str, Any]]) -> dict:
        """Build Telegram inline keyboard markup."""
        keyboard = []
        row = []

        for button in buttons:
            btn = {"text": button["text"]}

            if button["type"] == "url":
                btn["url"] = button["url"]
            elif button["type"] == "callback":
                btn["callback_data"] = button["callback_data"]

            row.append(btn)

            # Max 3 buttons per row
            if len(row) >= 3:
                keyboard.append(row)
                row = []

        if row:
            keyboard.append(row)

        return {"inline_keyboard": keyboard}

    def _get_file_url(self, file_id: str) -> str:
        """Get file download URL from Telegram."""
        bot_token = self.config["bot_token"]
        url = f"{self.API_BASE_URL}{bot_token}/getFile"

        with httpx.Client(timeout=10.0) as client:
            response = client.get(url, params={"file_id": file_id})
            response.raise_for_status()
            data = response.json()

        if data.get("ok"):
            file_path = data["result"]["file_path"]
            return f"https://api.telegram.org/file/bot{bot_token}/{file_path}"

        raise PlatformAPIError("Failed to get file URL from Telegram")
```

### 5.3 Adapter Registry Pattern

```python
"""Registry for platform adapters."""
from typing import Type

from apps.platforms.adapters.base import BaseAdapter
from apps.platforms.adapters.telegram import TelegramAdapter


class AdapterRegistry:
    """Registry for managing platform adapters."""

    _adapters: dict[str, Type[BaseAdapter]] = {}

    @classmethod
    def register(cls, platform: str, adapter_class: Type[BaseAdapter]) -> None:
        """Register an adapter for a platform."""
        cls._adapters[platform] = adapter_class

    @classmethod
    def get_adapter(cls, platform: str, config: dict) -> BaseAdapter:
        """Get adapter instance for a platform."""
        adapter_class = cls._adapters.get(platform)
        if not adapter_class:
            raise ValueError(f"No adapter registered for platform: {platform}")
        return adapter_class(config)

    @classmethod
    def get_supported_platforms(cls) -> list[str]:
        """Get list of supported platforms."""
        return list(cls._adapters.keys())


# Register adapters
AdapterRegistry.register("telegram", TelegramAdapter)
# AdapterRegistry.register("viber", ViberAdapter)
# AdapterRegistry.register("messenger", MessengerAdapter)
```

---

## 6. Authentication & Authorization

### 6.1 User Authentication (JWT)

**JWT Configuration:**
```python
# config/settings/base.py
from datetime import timedelta

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(hours=1),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
    "ALGORITHM": "HS256",
    "SIGNING_KEY": env("SECRET_KEY"),
    "AUTH_HEADER_TYPES": ("Bearer",),
    "AUTH_HEADER_NAME": "HTTP_AUTHORIZATION",
    "USER_ID_FIELD": "id",
    "USER_ID_CLAIM": "user_id",
    "TOKEN_TYPE_CLAIM": "token_type",
}
```

**Implementation:**
```python
# apps/users/views.py
from rest_framework_simplejwt.views import (
    TokenObtainPairView,
    TokenRefreshView,
)
from rest_framework.generics import CreateAPIView
from apps.users.serializers import UserRegistrationSerializer


class UserRegistrationView(CreateAPIView):
    """User registration endpoint."""
    serializer_class = UserRegistrationSerializer
    permission_classes = []  # Public endpoint


class LoginView(TokenObtainPairView):
    """User login - returns JWT tokens."""
    pass


class RefreshTokenView(TokenRefreshView):
    """Refresh access token."""
    pass
```

### 6.2 OAuth2 Client Credentials Authentication

**Django OAuth2 Configuration:**
```python
# config/settings/base.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    # Third-party
    'rest_framework',
    'oauth2_provider',  # django-oauth-toolkit
    'corsheaders',

    # Local apps
    'apps.users',
    'apps.apps',
    'apps.messages',
    'apps.platforms',
    'apps.webhooks',
]

# OAuth2 Provider Settings
OAUTH2_PROVIDER = {
    'SCOPES': {
        'messages:send': 'Send messages via platform adapters',
        'messages:read': 'Read message history and status',
        'messages:*': 'Full message access (send + read)',
        'apps:manage': 'Manage app settings and credentials',
        'webhooks:manage': 'Configure webhook endpoints and events',
    },
    'ACCESS_TOKEN_EXPIRE_SECONDS': 3600,  # 1 hour
    'REFRESH_TOKEN_EXPIRE_SECONDS': 86400 * 30,  # 30 days
    'ROTATE_REFRESH_TOKEN': True,
    'AUTHORIZATION_CODE_EXPIRE_SECONDS': 600,
    'PKCE_REQUIRED': False,  # Not needed for client_credentials
    'ALLOWED_REDIRECT_URI_SCHEMES': ['https'],
}

# REST Framework Authentication
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework_simplejwt.authentication.JWTAuthentication',  # For user auth
        'oauth2_provider.contrib.rest_framework.OAuth2Authentication',  # For app auth
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
}
```

**OAuth2 Token Endpoint Views:**
```python
# apps/api/views/oauth.py
from oauth2_provider.views import TokenView, RevokeTokenView, IntrospectTokenView
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from oauth2_provider.contrib.rest_framework import OAuth2Authentication
from apps.apps.models import App


class OAuth2TokenView(TokenView):
    """
    OAuth2 token endpoint for Client Credentials Grant.

    POST /api/v1/oauth/token
    Content-Type: application/x-www-form-urlencoded

    grant_type=client_credentials
    &client_id=app_7c9e6679-7425-40de-944b-e07fc1f90ae7
    &client_secret=sk_live_51H4Abc...
    &scope=messages:send messages:read
    """
    pass


class OAuth2IntrospectView(IntrospectTokenView):
    """
    Token introspection endpoint.

    POST /api/v1/oauth/introspect
    Authorization: Bearer <access_token>
    """
    pass


class OAuth2RevokeView(RevokeTokenView):
    """
    Token revocation endpoint.

    POST /api/v1/oauth/revoke
    Content-Type: application/x-www-form-urlencoded

    token=<access_token>
    &token_type_hint=access_token
    &client_id=app_xxx
    &client_secret=sk_live_xxx
    """
    pass
```

**Usage in Message Views:**
```python
# apps/messages/views.py
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from oauth2_provider.contrib.rest_framework import OAuth2Authentication, TokenHasScope
from apps.messages.serializers import SendMessageSerializer, MessageSerializer
from apps.messages.tasks import process_outbound_message
from apps.messages.models import Message


class SendMessageView(APIView):
    """Send a message to a messaging platform."""

    authentication_classes = [OAuth2Authentication]
    permission_classes = [TokenHasScope]
    required_scopes = ['messages:send']

    def post(self, request):
        """
        Handle message send request.

        POST /api/v1/messages
        Authorization: Bearer <oauth2_access_token>
        X-Idempotency-Key: <optional_unique_key>

        {
          "platform": "telegram",
          "recipient": "123456789",
          "message": {
            "type": "text",
            "text": "Hello!"
          }
        }
        """
        # Get app from OAuth2 token
        access_token = request.auth
        app = access_token.application

        # Check app is active
        if not app.is_active:
            return Response(
                {"error": "App is inactive"},
                status=status.HTTP_403_FORBIDDEN
            )

        # Validate request
        serializer = SendMessageSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        # Check for idempotency key
        idempotency_key = request.META.get('HTTP_X_IDEMPOTENCY_KEY')

        if idempotency_key:
            # Check if message already exists
            existing = Message.objects.filter(
                app=app,
                idempotency_key=idempotency_key
            ).first()

            if existing:
                return Response(
                    MessageSerializer(existing).data,
                    status=status.HTTP_200_OK
                )

        # Create message record
        message = Message.objects.create(
            app=app,
            direction="outbound",
            status="queued",
            idempotency_key=idempotency_key,
            **serializer.validated_data
        )

        # Enqueue for processing
        process_outbound_message.delay(str(message.uid))

        return Response(
            MessageSerializer(message).data,
            status=status.HTTP_201_CREATED
        )


class MessageListView(APIView):
    """List messages for the authenticated app."""

    authentication_classes = [OAuth2Authentication]
    permission_classes = [TokenHasScope]
    required_scopes = ['messages:read']

    def get(self, request):
        """
        Get messages filtered by authenticated app.

        GET /api/v1/messages?platform=telegram&status=sent&limit=50
        Authorization: Bearer <oauth2_access_token>
        """
        # Get app from OAuth2 token
        access_token = request.auth
        app = access_token.application

        # Filter messages by app (multi-tenancy isolation)
        messages = Message.objects.filter(
            app=app
        ).order_by("-created_at")

        # Apply query filters
        platform = request.query_params.get('platform')
        if platform:
            messages = messages.filter(platform=platform)

        status_filter = request.query_params.get('status')
        if status_filter:
            messages = messages.filter(status=status_filter)

        # Pagination
        limit = int(request.query_params.get('limit', 50))
        messages = messages[:limit]

        serializer = MessageSerializer(messages, many=True)
        return Response(serializer.data)
```

**URL Configuration:**
```python
# config/urls.py
from django.urls import path, include
from apps.api.views.oauth import OAuth2TokenView, OAuth2IntrospectView, OAuth2RevokeView

urlpatterns = [
    # OAuth2 endpoints
    path('api/v1/oauth/token', OAuth2TokenView.as_view(), name='oauth2_token'),
    path('api/v1/oauth/introspect', OAuth2IntrospectView.as_view(), name='oauth2_introspect'),
    path('api/v1/oauth/revoke', OAuth2RevokeView.as_view(), name='oauth2_revoke'),

    # Message endpoints
    path('api/v1/messages', include('apps.messages.urls')),
]
```

### 6.3 OAuth2 Client Credentials Generation and Rotation

**App Model with OAuth2 Integration:**
```python
# apps/apps/models.py
import secrets
import hashlib
from django.db import models
from oauth2_provider.models import AbstractApplication
from django.contrib.auth import get_user_model

User = get_user_model()


class App(AbstractApplication):
    """
    Application/API client model with OAuth2 support.

    Extends django-oauth-toolkit's AbstractApplication to integrate
    with OAuth2 provider while maintaining our custom fields.
    """

    # Custom fields (in addition to AbstractApplication fields)
    uid = models.UUIDField(
        unique=True,
        default=uuid.uuid4,
        editable=False,
        db_index=True
    )

    name = models.CharField(max_length=255)

    user = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name="apps"
    )

    # OAuth2 fields are inherited from AbstractApplication:
    # - client_id (unique identifier for OAuth2 client)
    # - client_secret (hashed secret for authentication)
    # - client_type (confidential/public)
    # - authorization_grant_type (client-credentials, authorization-code, etc.)
    # - redirect_uris (not used for client_credentials)

    # Additional fields
    allowed_scopes = models.CharField(
        max_length=255,
        default='messages:send messages:read',
        help_text='Space-separated list of allowed scopes'
    )

    rate_limit_per_minute = models.IntegerField(default=60)
    rate_limit_per_hour = models.IntegerField(default=1000)

    webhook_url = models.URLField(blank=True, null=True)
    webhook_secret = models.CharField(max_length=64, blank=True)
    webhook_events = models.JSONField(
        default=list,
        help_text='List of events to send to webhook'
    )

    is_active = models.BooleanField(default=True)

    created_at = models.DateTimeField(auto_now_add=True)
    modified_at = models.DateTimeField(auto_now=True)

    class Meta:
        db_table = 'apps'
        verbose_name = 'Application'
        verbose_name_plural = 'Applications'

    def __str__(self):
        return f"{self.name} ({self.client_id})"

    @classmethod
    def create_oauth2_app(cls, user, name, allowed_scopes='messages:send messages:read'):
        """
        Create a new OAuth2 application with client credentials.

        Returns:
            (app, client_secret) tuple
            Note: client_secret is only available here, stored hashed in DB
        """
        # Generate client_id with readable prefix
        client_id = f"app_{uuid.uuid4()}"

        # Generate client_secret (will be hashed by django-oauth-toolkit)
        client_secret = secrets.token_urlsafe(32)

        # Create app
        app = cls.objects.create(
            user=user,
            name=name,
            client_id=client_id,
            client_secret=client_secret,  # Will be auto-hashed
            client_type=AbstractApplication.CLIENT_CONFIDENTIAL,
            authorization_grant_type=AbstractApplication.GRANT_CLIENT_CREDENTIALS,
            allowed_scopes=allowed_scopes,
        )

        # Return app and plain-text secret (only shown once)
        return (app, client_secret)

    def rotate_credentials(self):
        """
        Rotate OAuth2 client credentials.

        Generates new client_id and client_secret.
        Old tokens will be revoked.

        Returns:
            (new_client_id, new_client_secret) tuple
        """
        from oauth2_provider.models import AccessToken, RefreshToken

        # Revoke all existing tokens for this app
        AccessToken.objects.filter(application=self).update(
            is_revoked=True,
            revoked_at=timezone.now()
        )
        RefreshToken.objects.filter(application=self).update(
            is_revoked=True,
            revoked_at=timezone.now()
        )

        # Generate new credentials
        new_client_id = f"app_{uuid.uuid4()}"
        new_client_secret = secrets.token_urlsafe(32)

        # Update app
        self.client_id = new_client_id
        self.client_secret = new_client_secret  # Will be auto-hashed
        self.save(update_fields=['client_id', 'client_secret', 'modified_at'])

        return (new_client_id, new_client_secret)

    def get_scopes_list(self):
        """Get list of allowed scopes for this app."""
        return self.allowed_scopes.split()

    def has_scope(self, scope):
        """Check if app has a specific scope."""
        return scope in self.get_scopes_list()
```

**App Creation View:**
```python
# apps/apps/views.py
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from rest_framework.permissions import IsAuthenticated
from rest_framework_simplejwt.authentication import JWTAuthentication
from apps.apps.models import App
from apps.apps.serializers import AppCreateSerializer, AppSerializer


class AppCreateView(APIView):
    """Create a new OAuth2 application."""

    authentication_classes = [JWTAuthentication]
    permission_classes = [IsAuthenticated]

    def post(self, request):
        """
        Create new app with OAuth2 client credentials.

        POST /api/v1/apps
        Authorization: Bearer <user_jwt_token>

        {
          "name": "My Chatbot",
          "allowed_scopes": "messages:send messages:read",
          "webhook_url": "https://myapp.com/webhooks/lucy",
          "webhook_events": ["message.received", "message.sent"]
        }
        """
        serializer = AppCreateSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        # Create OAuth2 app
        app, client_secret = App.create_oauth2_app(
            user=request.user,
            name=serializer.validated_data['name'],
            allowed_scopes=serializer.validated_data.get(
                'allowed_scopes',
                'messages:send messages:read'
            )
        )

        # Update optional fields
        if 'webhook_url' in serializer.validated_data:
            app.webhook_url = serializer.validated_data['webhook_url']
        if 'webhook_events' in serializer.validated_data:
            app.webhook_events = serializer.validated_data['webhook_events']
        app.save()

        # Return response with client_secret (only shown once)
        return Response({
            'uid': str(app.uid),
            'name': app.name,
            'client_id': app.client_id,
            'client_secret': client_secret,  # ⚠️ Only shown once
            'allowed_scopes': app.allowed_scopes,
            'rate_limit_per_minute': app.rate_limit_per_minute,
            'webhook_url': app.webhook_url,
            'is_active': app.is_active,
            'created_at': app.created_at.isoformat(),
        }, status=status.HTTP_201_CREATED)


class AppRotateCredentialsView(APIView):
    """Rotate OAuth2 client credentials for an app."""

    authentication_classes = [JWTAuthentication]
    permission_classes = [IsAuthenticated]

    def post(self, request, uid):
        """
        Rotate client_id and client_secret for an app.

        POST /api/v1/apps/{uid}/rotate-credentials
        Authorization: Bearer <user_jwt_token>
        """
        try:
            app = App.objects.get(uid=uid, user=request.user)
        except App.DoesNotExist:
            return Response(
                {"error": "App not found"},
                status=status.HTTP_404_NOT_FOUND
            )

        # Rotate credentials
        new_client_id, new_client_secret = app.rotate_credentials()

        return Response({
            'client_id': new_client_id,
            'client_secret': new_client_secret,  # ⚠️ Only shown once
            'message': 'Credentials rotated successfully. All existing tokens have been revoked.',
        }, status=status.HTTP_200_OK)
```

### 6.4 Multi-tenancy Isolation

**Row-level Security with OAuth2:**
```python
# apps/messages/views.py
from oauth2_provider.contrib.rest_framework import OAuth2Authentication, TokenHasScope


class MessageDetailView(APIView):
    """Get a specific message by UID."""

    authentication_classes = [OAuth2Authentication]
    permission_classes = [TokenHasScope]
    required_scopes = ['messages:read']

    def get(self, request, uid):
        """
        Get message by UID with tenant isolation.

        GET /api/v1/messages/{uid}
        Authorization: Bearer <oauth2_access_token>
        """
        # Get app from OAuth2 token
        access_token = request.auth
        app = access_token.application

        try:
            # Automatically filter by app - no cross-tenant data leakage
            message = Message.objects.get(
                uid=uid,
                app=app  # Tenant isolation enforced
            )
        except Message.DoesNotExist:
            return Response(
                {"error": "Message not found"},
                status=status.HTTP_404_NOT_FOUND
            )

        serializer = MessageSerializer(message)
        return Response(serializer.data)


class MessageStatsView(APIView):
    """Get message statistics for the authenticated app."""

    authentication_classes = [OAuth2Authentication]
    permission_classes = [TokenHasScope]
    required_scopes = ['messages:read']

    def get(self, request):
        """
        Get message stats with tenant isolation.

        GET /api/v1/messages/stats?period=7d
        Authorization: Bearer <oauth2_access_token>
        """
        # Get app from OAuth2 token
        access_token = request.auth
        app = access_token.application

        # All queries automatically scoped to this app
        stats = {
            'total_messages': Message.objects.filter(app=app).count(),
            'sent': Message.objects.filter(app=app, status='sent').count(),
            'failed': Message.objects.filter(app=app, status='failed').count(),
            'queued': Message.objects.filter(app=app, status='queued').count(),
        }

        return Response(stats)
```

**Django Middleware for Additional Tenant Isolation:**
```python
# apps/api/middleware.py
from django.utils.deprecation import MiddlewareMixin
from oauth2_provider.models import AccessToken


class TenantIsolationMiddleware(MiddlewareMixin):
    """
    Middleware to enforce tenant isolation at request level.

    Sets request.tenant to the authenticated app for easy access.
    """

    def process_request(self, request):
        """Extract app from OAuth2 token and set as request.tenant."""
        request.tenant = None

        # Check if OAuth2 authenticated
        auth_header = request.META.get('HTTP_AUTHORIZATION', '')
        if not auth_header.startswith('Bearer '):
            return None

        token = auth_header.split(' ')[1]

        try:
            access_token = AccessToken.objects.select_related('application').get(
                token=token,
                is_revoked=False,
                expires__gt=timezone.now()
            )
            request.tenant = access_token.application
        except AccessToken.DoesNotExist:
            pass

        return None
```

**Database Indexes for Multi-tenancy:**
```sql
-- Composite index for tenant isolation queries
CREATE INDEX idx_messages_app_created ON messages(app_id, created_at DESC);
CREATE INDEX idx_messages_app_status ON messages(app_id, status);
CREATE INDEX idx_messages_app_platform ON messages(app_id, platform);

-- OAuth2 token lookups
CREATE INDEX idx_oauth2_tokens_app ON oauth2_access_tokens(app_id);
CREATE INDEX idx_oauth2_tokens_expires ON oauth2_access_tokens(expires_at) WHERE is_revoked = FALSE;
```

### 6.5 OAuth2 Scope-based Permissions

**Built-in OAuth2 Scope Validation:**
```python
# apps/messages/views.py
from oauth2_provider.contrib.rest_framework import OAuth2Authentication, TokenHasScope


class SendMessageView(APIView):
    """
    Send message endpoint with scope validation.

    Requires 'messages:send' scope on OAuth2 token.
    """
    authentication_classes = [OAuth2Authentication]
    permission_classes = [TokenHasScope]
    required_scopes = ['messages:send']

    def post(self, request):
        # Token must have messages:send scope to reach here
        access_token = request.auth
        app = access_token.application
        # ... implementation


class MessageListView(APIView):
    """
    List messages endpoint with scope validation.

    Requires 'messages:read' scope on OAuth2 token.
    """
    authentication_classes = [OAuth2Authentication]
    permission_classes = [TokenHasScope]
    required_scopes = ['messages:read']

    def get(self, request):
        # Token must have messages:read scope to reach here
        # ... implementation


class AppUpdateView(APIView):
    """
    Update app settings endpoint with scope validation.

    Requires 'apps:manage' scope on OAuth2 token.
    """
    authentication_classes = [OAuth2Authentication]
    permission_classes = [TokenHasScope]
    required_scopes = ['apps:manage']

    def patch(self, request, uid):
        # Token must have apps:manage scope to reach here
        # ... implementation
```

**Custom Permission for Multiple Scopes:**
```python
# apps/api/permissions.py
from rest_framework.permissions import BasePermission
from oauth2_provider.models import AccessToken


class HasAnyScope(BasePermission):
    """
    Check if token has ANY of the required scopes (OR logic).

    Usage:
        permission_classes = [HasAnyScope]
        required_scopes = ['messages:send', 'messages:*']
    """

    def has_permission(self, request, view):
        """Check if token has any of the required scopes."""
        required_scopes = getattr(view, 'required_scopes', [])

        if not required_scopes:
            return True

        if not isinstance(request.auth, AccessToken):
            return False

        token_scopes = request.auth.scope.split()

        # Check if token has any of the required scopes
        return any(scope in token_scopes for scope in required_scopes)


class HasAllScopes(BasePermission):
    """
    Check if token has ALL of the required scopes (AND logic).

    Usage:
        permission_classes = [HasAllScopes]
        required_scopes = ['messages:send', 'messages:read']
    """

    def has_permission(self, request, view):
        """Check if token has all required scopes."""
        required_scopes = getattr(view, 'required_scopes', [])

        if not required_scopes:
            return True

        if not isinstance(request.auth, AccessToken):
            return False

        token_scopes = request.auth.scope.split()

        # Check if token has all required scopes
        return all(scope in token_scopes for scope in required_scopes)
```

**Scope Hierarchy Implementation:**
```python
# apps/api/permissions.py
class HasScopeWithWildcard(BasePermission):
    """
    Check scopes with wildcard support.

    'messages:*' grants access to 'messages:send' and 'messages:read'
    'admin' grants access to everything

    Usage:
        permission_classes = [HasScopeWithWildcard]
        required_scopes = ['messages:send']
    """

    def has_permission(self, request, view):
        """Check if token has required scope or wildcard."""
        required_scopes = getattr(view, 'required_scopes', [])

        if not required_scopes:
            return True

        if not isinstance(request.auth, AccessToken):
            return False

        token_scopes = request.auth.scope.split()

        # Admin scope grants everything
        if 'admin' in token_scopes:
            return True

        for required in required_scopes:
            # Check exact match
            if required in token_scopes:
                continue

            # Check wildcard (e.g., messages:* matches messages:send)
            resource = required.split(':')[0]
            wildcard = f"{resource}:*"

            if wildcard not in token_scopes:
                return False

        return True
```

**Scope Definitions:**
| Scope | Description | Use Case |
|-------|-------------|----------|
| `messages:send` | Send messages via any platform | Required for POST /api/v1/messages |
| `messages:read` | Read message history and status | Required for GET /api/v1/messages |
| `messages:*` | Full message access (send + read) | Power users, internal services |
| `apps:manage` | Manage app settings and credentials | Required for PATCH /api/v1/apps/{uid} |
| `webhooks:manage` | Configure webhook endpoints | Required for POST /api/v1/apps/{uid}/webhooks |
| `admin` | Full access to all resources | System administrators only |

---

## 7. Message Processing Pipeline

### 7.1 Outbound Message Flow (Detailed)

```
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: API Request Reception                                  │
│ POST /api/v1/messages                                          │
│ Headers: Authorization: Bearer <token>, X-Idempotency-Key     │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: OAuth2 Authentication & Scope Validation               │
│ - Verify OAuth2 access token is valid and not expired          │
│ - Check token is not revoked                                   │
│ - Validate token has 'messages:send' scope                     │
│ - Load associated App from token                               │
│ - Check app is active and rate limits (Redis)                  │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: Request Validation                                      │
│ - Validate JSON schema (DRF serializer)                        │
│ - Verify platform is supported                                 │
│ - Validate recipient format                                    │
│ - Check message content (text, media_url, etc.)                │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 4: Idempotency Check                                       │
│ - Check if idempotency_key exists (Redis/DB)                   │
│ - If exists: Return existing message (200 OK)                  │
│ - If new: Continue processing                                  │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 5: Database Transaction                                    │
│ - Create Message record (status=queued)                        │
│ - Store idempotency key mapping                                │
│ - Commit transaction                                            │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 6: Enqueue Message                                         │
│ - Publish to Redis stream: lucy:messages:outbound            │
│ - Include message_uid, app_id, provider_id, content           │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 7: Return Response                                         │
│ - 201 Created                                                   │
│ - Body: {uid, platform, recipient, status: "queued", ...}      │
└─────────────────────────────────────────────────────────────────┘
                     │
                     │ (Async Processing Begins)
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 8: Celery Worker Consumes Message                         │
│ Task: process_outbound_message(message_uid)                    │
│ - Read from Redis stream                                       │
│ - Load Message from database                                   │
│ - Load Provider configuration                                  │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 9: Adapter Selection & Message Transformation             │
│ - Get adapter from registry (TelegramAdapter)                  │
│ - Transform UnifiedMessage to platform format                  │
│ - Apply rate limiting (per-platform)                           │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 10: Platform API Call                                     │
│ - HTTP POST to platform API                                    │
│ - Include authentication (bot token)                           │
│ - Handle timeouts (10s default)                                │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ├─► Success
                     │   │
                     │   ▼
                     │   ┌──────────────────────────────────────┐
                     │   │ Step 11a: Success Handling           │
                     │   │ - Update message status (sent)       │
                     │   │ - Store platform_message_id          │
                     │   │ - Create DeliveryEvent (sent)        │
                     │   │ - Trigger webhook callback (if config)│
                     │   └──────────────────────────────────────┘
                     │
                     └─► Failure (Recoverable)
                         │
                         ▼
                         ┌──────────────────────────────────────┐
                         │ Step 11b: Retry Logic                │
                         │ - Increment retry_count              │
                         │ - If retry_count < max_retries:      │
                         │   - Exponential backoff              │
                         │   - Re-queue message                 │
                         │ - Else:                              │
                         │   - Move to DLQ                      │
                         │   - Update status (failed)           │
                         │   - Alert monitoring                 │
                         └──────────────────────────────────────┘
```

### 7.2 Inbound Message Flow (Detailed)

```
┌─────────────────────────────────────────────────────────────────┐
│ Platform Webhook Trigger                                        │
│ POST /webhooks/telegram/                                        │
│ Headers: X-Telegram-Bot-Api-Secret-Token                       │
│ Body: {Telegram-specific webhook payload}                      │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: Webhook Receiver (Django View)                         │
│ - Log incoming webhook (request ID for tracing)                │
│ - Extract platform from URL path                               │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: Signature Verification                                 │
│ - Load provider config from database                           │
│ - Get adapter for platform (TelegramAdapter)                   │
│ - Call adapter.verify_webhook_signature()                      │
│ - If invalid: Return 403 Forbidden + log alert                 │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: Payload Validation                                      │
│ - Verify payload structure (platform-specific)                 │
│ - Check for required fields                                    │
│ - If invalid: Return 400 Bad Request                           │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 4: Message Normalization                                   │
│ - Call adapter.normalize_inbound(webhook_payload)              │
│ - Convert to UnifiedMessage object                             │
│ - Extract: sender, text, media_url, timestamp                  │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 5: Enqueue Normalized Message                              │
│ - Publish to Redis stream: lucy:messages:inbound             │
│ - Include: normalized_content, platform_data, received_at      │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 6: Acknowledge Webhook                                     │
│ - Return 200 OK immediately (< 3s response time)               │
│ - Platform expects quick acknowledgment                        │
└─────────────────────────────────────────────────────────────────┘
                     │
                     │ (Async Processing Begins)
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 7: Celery Worker Processes Inbound Message                │
│ Task: process_inbound_message(webhook_data)                    │
│ - Read from Redis stream                                       │
│ - Extract normalized message                                   │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 8: Find Associated App                                     │
│ - Query apps table by sender/recipient mapping                 │
│ - If no app found: Log + store as unmatched                    │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 9: Store Message in Database                               │
│ - Create Message record (direction=inbound, status=delivered)  │
│ - Store normalized content + platform_data                     │
│ - Create DeliveryEvent (received)                              │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 10: Trigger Client Webhook (If Configured)                │
│ - Check if app has webhook_url configured                      │
│ - Check if 'message.received' in webhook_events                │
│ - Enqueue webhook callback task                                │
│ - Send POST to client's webhook URL                            │
│ - Include: message_uid, sender, content, timestamp             │
│ - Sign request with webhook_secret (HMAC-SHA256)              │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 11: Update Message Status                                  │
│ - Update status to callback_sent (if webhook succeeded)        │
│ - Or callback_failed (if webhook failed)                       │
└─────────────────────────────────────────────────────────────────┘
```

### 7.3 Idempotency Handling

**Implementation:**
```python
# apps/messages/services.py
from django.core.cache import cache
from django.db import transaction


class MessageService:
    """Service layer for message operations."""

    @staticmethod
    def create_message_idempotent(app, data, idempotency_key=None):
        """
        Create message with idempotency support.

        If idempotency_key is provided:
        - Check Redis cache first (fast path)
        - Check database (slow path)
        - If exists: Return existing message
        - If new: Create message and cache key
        """
        if not idempotency_key:
            # No idempotency key - create new message
            return Message.objects.create(app=app, **data)

        # Fast path: Check Redis cache
        cache_key = f"lucy:idempotency:{app.id}:{idempotency_key}"
        cached_message_uid = cache.get(cache_key)

        if cached_message_uid:
            # Return existing message
            return Message.objects.get(uid=cached_message_uid)

        # Slow path: Check database
        try:
            existing_message = Message.objects.get(
                app=app,
                idempotency_key=idempotency_key
            )
            # Cache for future requests
            cache.set(cache_key, str(existing_message.uid), timeout=3600)
            return existing_message
        except Message.DoesNotExist:
            pass

        # Create new message with idempotency key
        with transaction.atomic():
            message = Message.objects.create(
                app=app,
                idempotency_key=idempotency_key,
                **data
            )
            # Cache the message UID
            cache.set(cache_key, str(message.uid), timeout=3600)
            return message
```

### 7.4 Deduplication Strategy

**Prevent Duplicate Webhooks:**
```python
# apps/webhooks/services.py
from django.core.cache import cache
import hashlib
import json


def is_duplicate_webhook(platform, webhook_payload):
    """
    Check if webhook event was already processed.

    Strategy:
    - Hash the webhook payload
    - Check Redis cache for hash
    - If exists: Duplicate (return True)
    - If new: Cache hash for 24h (return False)
    """
    payload_hash = hashlib.sha256(
        json.dumps(webhook_payload, sort_keys=True).encode()
    ).hexdigest()

    cache_key = f"lucy:webhook_dedup:{platform}:{payload_hash}"

    if cache.get(cache_key):
        return True  # Duplicate

    # Mark as processed (TTL: 24 hours)
    cache.set(cache_key, 1, timeout=86400)
    return False  # New event
```

---

## 8. Observability & Monitoring

### 8.1 Structured Logging Strategy

**Logging Configuration:**
```python
# config/settings/base.py
import logging.config

LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "json": {
            "()": "pythonjsonlogger.jsonlogger.JsonFormatter",
            "format": "%(asctime)s %(name)s %(levelname)s %(message)s",
        },
        "verbose": {
            "format": "{levelname} {asctime} {module} {message}",
            "style": "{",
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": "json" if not DEBUG else "verbose",
        },
        "file": {
            "class": "logging.handlers.RotatingFileHandler",
            "filename": "logs/lucy.log",
            "maxBytes": 10485760,  # 10MB
            "backupCount": 5,
            "formatter": "json",
        },
    },
    "root": {
        "handlers": ["console", "file"],
        "level": "INFO",
    },
    "loggers": {
        "django": {
            "handlers": ["console", "file"],
            "level": "INFO",
            "propagate": False,
        },
        "apps": {
            "handlers": ["console", "file"],
            "level": "DEBUG" if DEBUG else "INFO",
            "propagate": False,
        },
        "celery": {
            "handlers": ["console", "file"],
            "level": "INFO",
            "propagate": False,
        },
    },
}
```

**Structured Log Example:**
```python
# apps/messages/tasks.py
import logging
import structlog

logger = structlog.get_logger(__name__)

@shared_task
def process_outbound_message(message_uid):
    """Process outbound message with structured logging."""
    logger.info(
        "message_processing_started",
        message_uid=message_uid,
        direction="outbound"
    )

    try:
        message = Message.objects.get(uid=message_uid)

        logger.info(
            "message_loaded",
            message_uid=message_uid,
            platform=message.provider.platform,
            recipient=message.recipient
        )

        # Process message...

        logger.info(
            "message_sent_successfully",
            message_uid=message_uid,
            platform_message_id=result.platform_message_id,
            duration_ms=duration
        )

    except Exception as e:
        logger.error(
            "message_processing_failed",
            message_uid=message_uid,
            error=str(e),
            exc_info=True
        )
        raise
```

### 8.2 Metrics to Track

**Application Metrics:**
```python
# Prometheus metrics with django-prometheus
from prometheus_client import Counter, Histogram, Gauge

# Message metrics
messages_sent_total = Counter(
    "lucy_messages_sent_total",
    "Total messages sent",
    ["platform", "status"]
)

message_processing_duration = Histogram(
    "lucy_message_processing_duration_seconds",
    "Message processing duration",
    ["platform", "direction"]
)

messages_in_queue = Gauge(
    "lucy_messages_in_queue",
    "Messages currently in queue",
    ["queue_name"]
)

# API metrics
api_requests_total = Counter(
    "lucy_api_requests_total",
    "Total API requests",
    ["method", "endpoint", "status"]
)

api_request_duration = Histogram(
    "lucy_api_request_duration_seconds",
    "API request duration",
    ["method", "endpoint"]
)

# Platform API metrics
platform_api_calls_total = Counter(
    "lucy_platform_api_calls_total",
    "Total platform API calls",
    ["platform", "status"]
)

platform_api_errors_total = Counter(
    "lucy_platform_api_errors_total",
    "Total platform API errors",
    ["platform", "error_type"]
)
```

**Key Metrics Dashboard:**
```
1. Message Throughput
   - Messages sent per minute (by platform)
   - Messages received per minute (by platform)
   - Total message volume (24h)

2. Performance Metrics
   - API response time (p50, p95, p99)
   - Message processing latency
   - End-to-end delivery time

3. Error Rates
   - Failed messages (by platform)
   - Platform API errors (by error type)
   - Webhook delivery failures

4. Queue Health
   - Queue depth (messages waiting)
   - Dead letter queue size
   - Processing rate (messages/sec)

5. System Health
   - Database connection pool usage
   - Redis memory usage
   - Celery worker status
```

### 8.3 Distributed Tracing Setup

**OpenTelemetry Integration:**
```python
# config/settings/base.py
from opentelemetry import trace
from opentelemetry.exporter.jaeger.thrift import JaegerExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.instrumentation.django import DjangoInstrumentor
from opentelemetry.instrumentation.requests import RequestsInstrumentor


# Initialize tracer
trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer(__name__)

# Configure Jaeger exporter
jaeger_exporter = JaegerExporter(
    agent_host_name="localhost",
    agent_port=6831,
)

span_processor = BatchSpanProcessor(jaeger_exporter)
trace.get_tracer_provider().add_span_processor(span_processor)

# Auto-instrument Django and requests
DjangoInstrumentor().instrument()
RequestsInstrumentor().instrument()
```

**Trace Message Flow:**
```python
# apps/messages/tasks.py
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

@shared_task
def process_outbound_message(message_uid):
    """Process outbound message with distributed tracing."""

    with tracer.start_as_current_span("process_outbound_message") as span:
        span.set_attribute("message.uid", message_uid)

        message = Message.objects.get(uid=message_uid)
        span.set_attribute("message.platform", message.provider.platform)

        with tracer.start_as_current_span("platform_api_call") as api_span:
            api_span.set_attribute("platform", message.provider.platform)
            result = adapter.send_message(unified_message)
            api_span.set_attribute("platform_message_id", result.platform_message_id)
```

### 8.4 Alerting Rules

**Critical Alerts:**
```yaml
# Prometheus alerting rules
groups:
  - name: lucy_critical
    interval: 30s
    rules:
      - alert: HighMessageFailureRate
        expr: |
          rate(lucy_messages_sent_total{status="failed"}[5m]) /
          rate(lucy_messages_sent_total[5m]) > 0.10
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High message failure rate detected"
          description: "{{ $value | humanizePercentage }} of messages failing"

      - alert: PlatformAPIDown
        expr: |
          rate(lucy_platform_api_errors_total[2m]) > 10
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Platform API errors spike"
          description: "{{ $labels.platform }} API experiencing high error rate"

      - alert: DeadLetterQueueGrowing
        expr: |
          lucy_messages_in_queue{queue_name="dlq"} > 100
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Dead letter queue accumulating messages"
          description: "{{ $value }} messages in DLQ"

      - alert: SlowAPIResponse
        expr: |
          histogram_quantile(0.95, rate(lucy_api_request_duration_seconds_bucket[5m])) > 0.2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "API response time degraded"
          description: "p95 response time: {{ $value }}s"
```

### 8.5 Health Check Endpoints

```python
# apps/health/views.py
from django.http import JsonResponse
from django.db import connection
from django.core.cache import cache
from celery import current_app as celery_app
from datetime import datetime


def health_check(request):
    """
    Basic health check endpoint.

    Returns 200 OK if service is healthy.
    """
    status = {
        "status": "healthy",
        "timestamp": datetime.utcnow().isoformat(),
    }
    return JsonResponse(status)


def health_ready(request):
    """
    Readiness check - are all dependencies ready?

    Returns 200 if ready, 503 if not ready.
    """
    checks = {
        "database": check_database(),
        "redis": check_redis(),
        "celery": check_celery(),
    }

    all_healthy = all(checks.values())

    response_data = {
        "status": "ready" if all_healthy else "not_ready",
        "timestamp": datetime.utcnow().isoformat(),
        "services": checks,
    }

    status_code = 200 if all_healthy else 503
    return JsonResponse(response_data, status=status_code)


def check_database():
    """Check database connectivity."""
    try:
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1")
        return True
    except Exception:
        return False


def check_redis():
    """Check Redis connectivity."""
    try:
        cache.set("health_check", "ok", timeout=10)
        return cache.get("health_check") == "ok"
    except Exception:
        return False


def check_celery():
    """Check Celery worker status."""
    try:
        stats = celery_app.control.inspect().stats()
        return bool(stats)  # True if workers are running
    except Exception:
        return False
```

---

## 9. Implementation Phases

### Phase 1: Foundation (Weeks 1-2)

**Goal:** Set up project structure, authentication, and database

**Tasks:**
1. Initialize Django project with uv
2. Configure PostgreSQL + Redis
3. Create database models (Users, Apps, Providers, Messages)
4. Implement user authentication (JWT)
5. Implement app-based API key authentication
6. Create basic API endpoints (register, login, app management)
7. Write tests for authentication flows
8. Set up Docker Compose for local development

**Deliverables:**
- Working authentication system
- App management API
- Database schema implemented
- Test coverage: 80%+

**Success Criteria:**
- Can create user accounts
- Can create apps with API keys
- Can authenticate API requests
- All tests passing

---

### Phase 2: First Adapter - Telegram (Weeks 3-4)

**Goal:** Implement Telegram adapter with basic message sending

**Tasks:**
1. Create BaseAdapter interface
2. Implement TelegramAdapter
   - send_message() method
   - normalize_inbound() method
   - verify_webhook_signature() method
3. Create message sending endpoint (POST /api/v1/messages)
4. Implement message storage in database
5. Create Telegram webhook receiver endpoint
6. Test Telegram integration with test bot
7. Write adapter tests with mocked API responses

**Deliverables:**
- Working Telegram adapter
- Can send text messages via Telegram
- Can receive Telegram webhooks
- Adapter tests with 90%+ coverage

**Success Criteria:**
- Send text message to Telegram successfully
- Receive webhook from Telegram
- Messages stored in database correctly
- Signature verification works

---

### Phase 3: Queue + Workers (Weeks 5-6)

**Goal:** Add async message processing with Celery and Redis

**Tasks:**
1. Configure Celery with Redis backend
2. Create Celery tasks:
   - process_outbound_message
   - process_inbound_message
   - send_webhook_callback
3. Implement message queuing (Redis Streams)
4. Add retry logic with exponential backoff
5. Implement dead letter queue
6. Add idempotency handling
7. Create monitoring for queue depth
8. Test message processing pipeline end-to-end

**Deliverables:**
- Async message processing
- Retry logic working
- DLQ handling
- Celery worker tests

**Success Criteria:**
- Messages processed asynchronously
- Failed messages retry correctly
- DLQ captures failed messages after max retries
- Queue monitoring in place

---

### Phase 4: Inbound Webhooks (Week 7)

**Goal:** Complete inbound message flow with client callbacks

**Tasks:**
1. Implement webhook normalization for Telegram
2. Create webhook configuration API endpoints
3. Implement client webhook callback mechanism
4. Add HMAC signature for outgoing webhooks
5. Implement webhook retry logic
6. Add webhook delivery status tracking
7. Test inbound flow end-to-end

**Deliverables:**
- Full inbound message processing
- Client webhook callbacks working
- Webhook management API

**Success Criteria:**
- Receive Telegram message
- Normalize and store in database
- Trigger client webhook successfully
- Webhook signatures verified

---

### Phase 5: Additional Adapters (Weeks 8-10)

**Goal:** Add Viber and Messenger adapters

**Tasks:**
1. Implement ViberAdapter
   - Send messages (text, images)
   - Normalize webhooks
   - Signature verification
2. Implement MessengerAdapter
   - Send messages (text, templates)
   - Normalize webhooks
   - Signature verification
3. Add platform-specific features
   - Telegram: Inline keyboards
   - Viber: Rich media
   - Messenger: Templates
4. Test all adapters with real platform APIs
5. Document platform-specific quirks

**Deliverables:**
- Working Viber adapter
- Working Messenger adapter
- Multi-platform support verified
- Adapter comparison documentation

**Success Criteria:**
- Can send/receive messages on all 3 platforms
- Platform-specific features working
- All adapters pass tests

---

### Phase 6: Admin UI (Weeks 11-12)

**Goal:** Build admin dashboard for monitoring and management

**Tasks:**
1. Set up Django Admin customization
2. Create admin views for:
   - Users and Apps
   - Messages (with filters)
   - Providers
   - Delivery Events
3. Add message search and filtering
4. Create dashboard with metrics
5. Add real-time message monitoring
6. Implement bulk operations

**Deliverables:**
- Admin dashboard
- Message monitoring interface
- Metrics visualization

**Success Criteria:**
- Can view all messages
- Can search/filter messages
- Can monitor delivery status
- Can manage apps and providers

---

### Phase 7: Production Hardening (Weeks 13-14)

**Goal:** Prepare for production deployment

**Tasks:**
1. Performance optimization
   - Database query optimization
   - Index tuning
   - Caching strategy
2. Security hardening
   - Rate limiting per app
   - API abuse prevention
   - Secret rotation procedures
3. Monitoring and alerting
   - Set up Prometheus + Grafana
   - Configure alerts
   - Error tracking (Sentry)
4. Load testing
   - Simulate 10K messages/minute
   - Identify bottlenecks
   - Optimize worker concurrency
5. Documentation
   - API documentation (Swagger)
   - Deployment guide
   - Runbook for common issues
6. CI/CD pipeline
   - GitHub Actions workflow
   - Automated testing
   - Docker image building

**Deliverables:**
- Production-ready deployment
- Complete monitoring setup
- Load testing results
- Full documentation

**Success Criteria:**
- Pass load tests (10K messages/min)
- API response time < 200ms (p95)
- 99.9% uptime demonstrated in staging
- Zero critical vulnerabilities
- Complete documentation published

---

## 10. Technology Recommendations

### 10.1 Message Queue: Redis Streams vs Alternatives

**Recommendation: Start with Redis Streams, migrate to Kafka if needed**

**Redis Streams Advantages:**
- Already using Redis for caching
- Lower operational complexity
- Native Celery integration
- Sufficient for 10K+ messages/minute
- Consumer groups for parallel processing
- Good for MVP and early growth

**When to consider Kafka:**
- Message volume > 50K/minute sustained
- Need multi-datacenter replication
- Require long-term message retention (weeks/months)
- Complex event streaming pipelines

**When to consider RabbitMQ:**
- Need complex routing (topic exchanges, headers)
- Require guaranteed message delivery with transactions
- Python-heavy ecosystem (pika library)

**Decision Matrix:**
```
Redis Streams: MVP → 50K messages/min
RabbitMQ: Complex routing, guaranteed delivery
Kafka: High throughput (50K+), event streaming, multi-DC
```

### 10.2 Celery Configuration for Workers

**Recommended Configuration:**
```python
# config/celery.py
from celery import Celery
import os

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.production")

app = Celery("lucy")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()

# Celery Configuration
app.conf.update(
    # Broker
    broker_url=os.getenv("REDIS_URL", "redis://localhost:6379/0"),
    result_backend=os.getenv("REDIS_URL", "redis://localhost:6379/0"),

    # Task serialization
    task_serializer="json",
    result_serializer="json",
    accept_content=["json"],

    # Timezone
    timezone="UTC",
    enable_utc=True,

    # Worker configuration
    worker_prefetch_multiplier=4,  # Prefetch 4 tasks per worker
    worker_max_tasks_per_child=1000,  # Restart worker after 1000 tasks

    # Task routing
    task_routes={
        "apps.messages.tasks.process_outbound_message": {"queue": "outbound"},
        "apps.messages.tasks.process_inbound_message": {"queue": "inbound"},
        "apps.webhooks.tasks.send_webhook_callback": {"queue": "webhooks"},
    },

    # Task time limits
    task_time_limit=300,  # Hard limit: 5 minutes
    task_soft_time_limit=240,  # Soft limit: 4 minutes

    # Retry configuration
    task_acks_late=True,  # Acknowledge after task completes
    task_reject_on_worker_lost=True,  # Re-queue if worker crashes

    # Result backend
    result_expires=3600,  # Task results expire after 1 hour
)
```

**Worker Deployment:**
```bash
# Multiple queues with priority
celery -A config worker -Q outbound,inbound,webhooks -l info --concurrency=4
celery -A config worker -Q outbound -l info --concurrency=8  # High-priority queue
celery -A config beat -l info  # Scheduler for periodic tasks
```

### 10.3 Django App Organization

**Recommended App Structure:**
```
apps/
├── users/              # User authentication and management
│   ├── models.py       # User model
│   ├── serializers.py  # User serializers
│   ├── views.py        # Auth endpoints (register, login)
│   └── tests/
│
├── apps/               # App management (API clients)
│   ├── models.py       # App model
│   ├── serializers.py
│   ├── views.py        # App CRUD endpoints
│   ├── services.py     # API key generation
│   └── tests/
│
├── messages/           # Message handling
│   ├── models.py       # Message, DeliveryEvent models
│   ├── serializers.py
│   ├── views.py        # Send/retrieve message endpoints
│   ├── tasks.py        # Celery tasks
│   ├── services.py     # Message service layer
│   └── tests/
│
├── platforms/          # Platform adapters
│   ├── models.py       # Provider model
│   ├── adapters/
│   │   ├── base.py     # BaseAdapter
│   │   ├── telegram.py # TelegramAdapter
│   │   ├── viber.py
│   │   └── messenger.py
│   ├── exceptions.py   # Platform-specific exceptions
│   └── tests/
│
├── webhooks/           # Webhook handling
│   ├── models.py       # Webhook configuration
│   ├── views.py        # Webhook receiver endpoints
│   ├── tasks.py        # Client callback tasks
│   ├── services.py     # Signature verification
│   └── tests/
│
├── api/                # Shared API utilities
│   ├── authentication.py  # OAuth2Authentication
│   ├── permissions.py     # Custom permissions
│   ├── throttling.py      # Rate limiting
│   ├── pagination.py      # Custom pagination
│   └── exceptions.py      # API exception handlers
│
└── core/               # Shared utilities
    ├── models.py       # TimeStampedModel base class
    ├── utils.py        # Helper functions
    └── middleware.py   # Custom middleware
```

### 10.4 Third-party Packages

**Essential Packages:**
```toml
[project.dependencies]
# Core
django = ">=5.0"
djangorestframework = ">=3.14"
python-decouple = ">=3.8"

# Database
psycopg = {version = ">=3.1", extras = ["binary"]}
django-extensions = ">=3.2"

# Authentication
djangorestframework-simplejwt = ">=5.3"  # JWT for user authentication
django-oauth-toolkit = ">=2.3"  # OAuth2 provider for app authentication

# API Documentation
drf-spectacular = ">=0.27"

# Async Tasks
celery = {version = ">=5.3", extras = ["redis"]}
redis = ">=5.0"
django-redis = ">=5.4"

# HTTP Client
httpx = ">=0.25"

# Security
cryptography = ">=41.0"
django-cors-headers = ">=4.3"
django-ratelimit = ">=4.1"

# Monitoring
python-json-logger = ">=2.0"
structlog = ">=23.2"
sentry-sdk = ">=1.39"
django-prometheus = ">=2.3"

# Production
gunicorn = ">=21.2"
whitenoise = ">=6.6"
```

**Development Packages:**
```toml
[project.optional-dependencies]
dev = [
    "django-debug-toolbar>=4.2",
    "ipython>=8.17",
    "werkzeug>=3.0",
]

test = [
    "pytest>=7.4",
    "pytest-django>=4.7",
    "pytest-cov>=4.1",
    "pytest-xdist>=3.5",
    "factory-boy>=3.3",
    "faker>=20.1",
    "responses>=0.24",  # Mock HTTP responses
]
```

### 10.5 Infrastructure Recommendations

**Development Environment:**
```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: lucy
      POSTGRES_USER: lucy
      POSTGRES_PASSWORD: lucy
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  api:
    build: .
    command: uv run python manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/app
    ports:
      - "8000:8000"
    depends_on:
      - postgres
      - redis
    env_file:
      - .env

  celery_worker:
    build: .
    command: uv run celery -A config worker -l info
    volumes:
      - .:/app
    depends_on:
      - postgres
      - redis
    env_file:
      - .env

  celery_beat:
    build: .
    command: uv run celery -A config beat -l info
    volumes:
      - .:/app
    depends_on:
      - postgres
      - redis
    env_file:
      - .env

volumes:
  postgres_data:
  redis_data:
```

**Production Deployment (Kubernetes):**
```yaml
# k8s/deployment.yaml (simplified)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lucy-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: lucy-api
  template:
    metadata:
      labels:
        app: lucy-api
    spec:
      containers:
      - name: api
        image: lucy:latest
        command: ["gunicorn", "config.wsgi:application", "-w", "4", "-b", "0.0.0.0:8000"]
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: lucy-secrets
              key: database-url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: lucy-secrets
              key: redis-url
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lucy-celery-worker
spec:
  replicas: 5
  selector:
    matchLabels:
      app: lucy-celery-worker
  template:
    metadata:
      labels:
        app: lucy-celery-worker
    spec:
      containers:
      - name: worker
        image: lucy:latest
        command: ["celery", "-A", "config", "worker", "-l", "info", "-Q", "outbound,inbound,webhooks"]
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: lucy-secrets
              key: database-url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: lucy-secrets
              key: redis-url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

**Cloud Services Recommendation:**
- **Hosting:** AWS EKS, GCP GKE, or DigitalOcean Kubernetes
- **Database:** AWS RDS PostgreSQL or managed PostgreSQL
- **Cache/Queue:** AWS ElastiCache Redis or Redis Cloud
- **Load Balancer:** Cloud provider's managed LB (ALB, GCP LB)
- **Monitoring:** Prometheus + Grafana (self-hosted or managed)
- **Error Tracking:** Sentry (cloud)
- **Secrets:** AWS Secrets Manager, GCP Secret Manager, or Vault

---

## Security Considerations

### 1. API Key Security
- Store API keys as SHA-256 hashes
- Rotate API keys on compromise
- Rate limit per API key
- Audit log all API key usage

### 2. Webhook Signature Verification
- Verify all incoming platform webhooks
- Use HMAC-SHA256 for client webhooks
- Reject unsigned webhooks
- Log signature verification failures

### 3. Data Protection
- Encrypt sensitive data at rest (secrets, tokens)
- Use HTTPS for all API communication
- Implement PostgreSQL row-level security
- Sanitize message content before storage

### 4. Authentication Best Practices
- Use secure JWT configuration (short expiration)
- Implement refresh token rotation
- Blacklist compromised tokens
- Enforce strong password policies

### 5. Rate Limiting
- Per-app rate limits (configurable)
- Global rate limits per endpoint
- Platform-specific rate limiting
- DDoS protection at load balancer level

---

## Scalability Strategy

### Horizontal Scaling
1. **API Servers:** Stateless, scale behind load balancer
2. **Celery Workers:** Independent, scale based on queue depth
3. **Database:** Read replicas for read-heavy operations
4. **Redis:** Cluster mode for high availability

### Vertical Scaling
1. **Database:** Increase instance size for complex queries
2. **Redis:** More memory for larger caches
3. **Workers:** More CPU for concurrent processing

### Performance Optimization
1. **Database Indexes:** Optimize query performance
2. **Connection Pooling:** pgbouncer for PostgreSQL
3. **Caching:** Redis for frequent queries
4. **Query Optimization:** Use select_related, prefetch_related
5. **Message Batching:** Batch operations where possible

### Capacity Planning
- **10K messages/min:** 3 API servers, 5 workers, single DB
- **50K messages/min:** 10 API servers, 20 workers, DB read replicas
- **100K+ messages/min:** Migrate to Kafka, microservices architecture

---

## Deployment Architecture

```
                          ┌──────────────┐
                          │   Internet   │
                          └──────┬───────┘
                                 │
                          ┌──────▼───────┐
                          │ Load Balancer│
                          │   (NGINX)    │
                          └──────┬───────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│  API Server 1 │       │  API Server 2 │       │  API Server 3 │
│   (Gunicorn)  │       │   (Gunicorn)  │       │   (Gunicorn)  │
└───────┬───────┘       └───────┬───────┘       └───────┬───────┘
        │                       │                       │
        └───────────────────────┼───────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│  PostgreSQL  │       │    Redis     │       │    Redis     │
│   (Primary)  │       │   (Cache)    │       │   (Queue)    │
└──────┬───────┘       └──────────────┘       └──────────────┘
       │                       │                       │
       │                       │                       │
       │                       └───────────┬───────────┘
       │                                   │
       ▼                                   ▼
┌──────────────┐               ┌──────────────────────┐
│  PostgreSQL  │               │  Celery Workers      │
│  (Replica)   │               │  - Worker 1 (outbound)│
└──────────────┘               │  - Worker 2 (inbound)│
                               │  - Worker 3 (webhooks)│
                               └──────────────────────┘
```

---

## 11. Python Coding Standards

### 11.1 Code Formatting & Linting

**Formatting Tools:**
```bash
# Use Black for code formatting (line length: 88)
black .

# Use isort for import ordering (compatible with Black)
isort . --profile black
```

**Linting:**
```bash
# Use Ruff as the primary linter (preferred over flake8)
ruff check .
ruff check --fix .  # Auto-fix issues
```

**Type Safety:**
```bash
# Use mypy for static type checking
mypy apps/ --strict
```

### 11.2 Code Design Principles

**Function Design:**
- Small, single-responsibility functions
- Avoid deep nesting; prefer early returns
- Explicit, readable code over clever logic

```python
# Bad: Deep nesting
def process_message(message):
    if message:
        if message.is_valid():
            if message.recipient:
                return send_message(message)
    return None

# Good: Early returns
def process_message(message: Message | None) -> SendResult | None:
    if not message:
        return None
    if not message.is_valid():
        return None
    if not message.recipient:
        return None
    return send_message(message)
```

### 11.3 Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Functions | Verbs | `create_user()`, `send_message()`, `validate_token()` |
| Variables | Descriptive nouns | `user_payload`, `message_content`, `access_token` |
| Booleans | `is_`, `has_`, `can_` | `is_active`, `has_permission`, `can_send` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT` |
| Classes | PascalCase | `MessageService`, `TelegramAdapter` |
| Private | Leading underscore | `_internal_method()`, `_cached_value` |

### 11.4 Docstrings & Comments

**Docstrings for Public Functions:**
```python
def send_message(
    recipient: str,
    content: MessageContent,
    *,
    idempotency_key: str | None = None,
) -> SendResult:
    """
    Send a message to a recipient via the configured platform.

    Args:
        recipient: Platform-specific recipient identifier.
        content: Message content (text, media, buttons).
        idempotency_key: Optional key to prevent duplicate sends.

    Returns:
        SendResult with platform message ID and status.

    Raises:
        ValidationError: If recipient or content is invalid.
        PlatformAPIError: If platform API call fails.
    """
```

**Comments - Why, Not What:**
```python
# Bad: Comments what the code does
# Loop through messages and send them
for message in messages:
    send_message(message)

# Good: Comments why
# Process messages sequentially to respect platform rate limits
for message in messages:
    send_message(message)
```

### 11.5 Testing Standards

**Use pytest (and pytest-django):**
```python
# tests/test_messages.py
import pytest
from apps.messages.services import MessageService

class TestMessageService:
    """Tests for MessageService."""

    @pytest.fixture
    def message_service(self, db):
        """Provide a MessageService instance."""
        return MessageService()

    def test_create_message_with_valid_data(self, message_service, app_factory):
        """Should create message when data is valid."""
        app = app_factory()
        result = message_service.create_message(
            app=app,
            recipient="123456789",
            content={"type": "text", "text": "Hello"},
        )
        assert result.status == "queued"
        assert result.recipient == "123456789"

    def test_create_message_rejects_invalid_recipient(self, message_service, app_factory):
        """Should raise ValidationError for invalid recipient."""
        app = app_factory()
        with pytest.raises(ValidationError, match="Invalid recipient"):
            message_service.create_message(
                app=app,
                recipient="",
                content={"type": "text", "text": "Hello"},
            )
```

### 11.6 Error Handling & Logging

**Raise Specific Exceptions:**
```python
# Bad: Generic exception
raise Exception("Something went wrong")

# Good: Specific exception with context
raise PlatformAPIError(
    f"Telegram API returned {response.status_code}: {response.text}",
    platform="telegram",
    status_code=response.status_code,
)
```

**Avoid Bare Except:**
```python
# Bad: Bare except catches everything
try:
    send_message(message)
except:
    logger.error("Failed")

# Good: Catch specific exceptions
try:
    send_message(message)
except PlatformAPIError as e:
    logger.error("Platform API failed", platform=e.platform, status=e.status_code)
    raise
except ValidationError as e:
    logger.warning("Invalid message", errors=e.errors)
    raise
```

**Log with Context:**
```python
import structlog

logger = structlog.get_logger(__name__)

def process_message(message_uid: str) -> None:
    logger.info(
        "Processing message",
        message_uid=message_uid,
        direction="outbound",
    )
    try:
        # ... processing logic
        logger.info(
            "Message sent successfully",
            message_uid=message_uid,
            platform_message_id=result.platform_message_id,
            duration_ms=duration,
        )
    except PlatformAPIError as e:
        logger.error(
            "Message processing failed",
            message_uid=message_uid,
            error=str(e),
            exc_info=True,
        )
        raise
```

### 11.7 Configuration & Secrets

**No Hardcoded Values:**
```python
# Bad: Hardcoded values
TELEGRAM_BOT_TOKEN = "123456:ABC-DEF"
DATABASE_URL = "postgresql://user:pass@localhost/db"

# Good: Environment variables
from decouple import config

TELEGRAM_BOT_TOKEN = config("TELEGRAM_BOT_TOKEN")
DATABASE_URL = config("DATABASE_URL")
DEBUG = config("DEBUG", default=False, cast=bool)
```

**Example .env File:**
```bash
# .env (never commit to git)
DEBUG=True
SECRET_KEY=your-secret-key-here
DATABASE_URL=postgresql://lucy:lucy@localhost:5432/lucy
REDIS_URL=redis://localhost:6379/0
TELEGRAM_BOT_TOKEN=your-bot-token
```

### 11.8 Pre-commit Hooks

**Pre-commit Configuration:**
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: check-merge-conflict

  - repo: https://github.com/psf/black
    rev: 24.1.0
    hooks:
      - id: black

  - repo: https://github.com/pycqa/isort
    rev: 5.13.2
    hooks:
      - id: isort
        args: ["--profile", "black"]

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.1.14
    hooks:
      - id: ruff
        args: ["--fix"]

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.8.0
    hooks:
      - id: mypy
        additional_dependencies:
          - django-stubs
          - djangorestframework-stubs
```

**Install Pre-commit:**
```bash
uv add --dev pre-commit
pre-commit install
pre-commit run --all-files  # Run on all files
```

### 11.9 Django Best Practices

**Thin Views, Fat Models/Services:**
```python
# Bad: Business logic in view
class SendMessageView(APIView):
    def post(self, request):
        # Too much logic in the view
        message = Message.objects.create(...)
        if message.platform == "telegram":
            # platform-specific logic...
        cache.set(...)
        process_task.delay(...)
        return Response(...)

# Good: Delegate to service layer
class SendMessageView(APIView):
    def post(self, request):
        serializer = SendMessageSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)

        message = MessageService.create_and_queue(
            app=request.auth.application,
            data=serializer.validated_data,
            idempotency_key=request.headers.get("X-Idempotency-Key"),
        )

        return Response(MessageSerializer(message).data, status=201)
```

**Avoid Business Logic in Serializers:**
```python
# Bad: Business logic in serializer
class MessageSerializer(serializers.ModelSerializer):
    def create(self, validated_data):
        # Don't put business logic here
        message = Message.objects.create(**validated_data)
        send_to_platform(message)  # Side effect!
        return message

# Good: Serializer only handles data transformation
class MessageSerializer(serializers.ModelSerializer):
    class Meta:
        model = Message
        fields = ["uid", "platform", "recipient", "content", "status"]
        read_only_fields = ["uid", "status"]
```

**Use select_related / prefetch_related:**
```python
# Bad: N+1 queries
messages = Message.objects.filter(app=app)
for message in messages:
    print(message.provider.platform)  # Extra query per message!

# Good: Eager loading
messages = Message.objects.filter(app=app).select_related("provider")
for message in messages:
    print(message.provider.platform)  # No extra queries

# For many-to-many or reverse FK
apps = App.objects.prefetch_related("messages", "webhooks")
```

### 11.10 MCP Server Integration

**Model Context Protocol (MCP) Configuration:**

Lucy uses MCP servers for enhanced AI-assisted development and tooling integration.

**MCP Server Setup:**
```json
// .mcp.json or claude_desktop_config.json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@context7/mcp-server"],
      "description": "Documentation and code examples lookup"
    },
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"],
      "description": "Complex problem-solving through structured thinking"
    },
    "memory-bank": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-memory-bank"],
      "description": "Project context and memory persistence"
    }
  }
}
```

**Available MCP Tools:**
- **context7**: Query up-to-date documentation for Django, DRF, Celery, and other libraries
- **sequential-thinking**: Break down complex architectural decisions
- **memory-bank**: Store and retrieve project-specific context across sessions

### 11.11 Quality Checklist

**Before Committing Code:**
- [ ] Code is readable by a junior developer
- [ ] Intent is obvious without comments
- [ ] All public functions have docstrings
- [ ] Type hints are present
- [ ] Tests cover happy path and edge cases
- [ ] No hardcoded secrets or configuration
- [ ] `black`, `isort`, `ruff`, `mypy` pass
- [ ] Pre-commit hooks run successfully

**Minimal Required Tooling:**
```bash
# Install all development tools
uv add --dev black isort ruff mypy pytest pytest-django pre-commit

# Verify installation
black --version
isort --version
ruff --version
mypy --version
pytest --version
```

### 11.12 Development Environment (Docker Compose)

**Docker Compose is Required for Local Development**

All developers must run the application using Docker Compose to ensure consistent environments across the team.

**Starting the Development Environment:**
```bash
# Build and start all services
docker-compose up --build

# Run in background
docker-compose up -d

# View logs
docker-compose logs -f api
docker-compose logs -f celery_worker

# Stop all services
docker-compose down
```

**Running Commands Inside Containers:**
```bash
# Run Django management commands
docker-compose exec api uv run python manage.py migrate
docker-compose exec api uv run python manage.py createsuperuser
docker-compose exec api uv run python manage.py shell

# Run tests
docker-compose exec api uv run pytest

# Run linting/formatting
docker-compose exec api uv run black .
docker-compose exec api uv run ruff check .
docker-compose exec api uv run mypy apps/
```

**Why Docker Compose:**
- **Consistency:** Same environment for all developers (Python version, dependencies, services)
- **Isolation:** No conflicts with local PostgreSQL, Redis, or Python installations
- **Reproducibility:** New developers can start immediately with `docker-compose up`
- **Parity:** Development environment mirrors production (same base images)
- **Service Dependencies:** PostgreSQL, Redis, Celery workers all start together

**Development Workflow:**
1. Clone repository
2. Copy `.env.example` to `.env` and configure
3. Run `docker-compose up --build`
4. Access API at `http://localhost:8000`
5. Make code changes (hot-reload enabled via volume mounts)
6. Run tests with `docker-compose exec api uv run pytest`
7. Commit with pre-commit hooks (run locally or in container)

**docker-compose.yml Services:**
| Service | Purpose | Port |
|---------|---------|------|
| `api` | Django API server (Gunicorn/runserver) | 8000 |
| `postgres` | PostgreSQL database | 5432 |
| `redis` | Cache and message queue | 6379 |
| `celery_worker` | Async task processing | - |
| `celery_beat` | Periodic task scheduler | - |

**Note:** Never run the application directly on your host machine for development. Always use Docker Compose to ensure environment consistency.

---

## Conclusion

This architectural design provides a comprehensive blueprint for implementing the Lucy API Gateway. The design prioritizes:

1. **Scalability:** Horizontal scaling, async processing, queue-based architecture
2. **Reliability:** Retry logic, DLQ, idempotency, monitoring
3. **Security:** API key auth, webhook signatures, multi-tenancy isolation
4. **Maintainability:** Clean adapter pattern, modular Django apps, comprehensive testing
5. **Observability:** Structured logging, metrics, distributed tracing

The phased implementation approach allows for iterative development with early validation of core functionality (Telegram adapter) before expanding to additional platforms.

**Next Steps:**
1. Review and approve this architecture
2. Begin Phase 1 implementation (Foundation)
3. Set up development environment
4. Create initial database migrations
5. Implement authentication layer

---

**Document Version:** 1.0
**Created:** 2025-11-19
**Author:** Systems Architect Agent
**Status:** Ready for Review
