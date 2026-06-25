# Twitter-X Project Handbook: Beginner to Advanced Microservices Guide

Welcome to the **Twitter-X Project Handbook**. This comprehensive, self-contained guide is designed to take you from a complete beginner to an advanced architect. It covers the end-to-end design, implementation, and operations of the Twitter-X platform—a high-performance, real-time social networking system built using a Spring Boot microservice architecture and a React-TypeScript frontend.

---

## 1. Project Overview & Business Purpose
**Twitter-X** is a modern, high-scale social media platform designed to replicate core features of Twitter/X:
*   **Real-time microblogging**: Creating, updating, deleting, and searching tweets with embedded media.
*   **Social Interactions**: Following/unfollowing users, liking/unliking tweets, replying to posts, and retweeting.
*   **Real-time ephemerals**: Global notification delivery and live chat direct messages (DMs).
*   **Trending Feed & Search**: Algorithmic hot-tweet rankings based on engagement velocity and time decay, and near-instant text search.

### Why Microservices?
A social network is characterized by highly asymmetric read/write ratios (e.g., users read feeds 100x more than they post) and traffic spikes (e.g., viral tweets, live events). Monolithic architectures cannot scale parts of the system independently. Under the microservices design:
1.  **Fault Isolation**: A crash in the chat websocket does not impact user authentication.
2.  **Scalability**: The `tweet-service` and `social-service` can be scaled horizontally independently.
3.  **Technology Heterogeneity**: Different microservices can use optimal databases (PostgreSQL for relational models, Redis for fast caching/ranking, and Elasticsearch for search suggestions).

---

## 2. Microservice System Architecture

The following diagram illustrates the complete logical architecture of the Twitter-X system:

```mermaid
graph TD
    %% Clients
    Client[React Frontend] -->|HTTP / WebSockets| Gateway[Spring Cloud API Gateway: Port 8089]
    
    %% Gateway & Registry
    Gateway -->|Service Discovery| Eureka[Netflix Eureka Server: Port 8761]
    
    %% Downstream Microservices
    Gateway -->|Route & Inject Headers| AuthSvc[Authentication Service: Port 8760]
    Gateway -->|Route| TweetSvc[Tweet Service: Port 8085]
    Gateway -->|Route| SocialSvc[Social Service: Port 8086/Dynamic]
    Gateway -->|Route| MediaSvc[Media Service: Port 8082/Dynamic]
    Gateway -->|Route| NotificationSvc[Notification Service: Port 8083/Dynamic]
    Gateway -->|Route & Upgrade WS| ChatSvc[Chat Service: Port 8084/Dynamic]
    
    %% Inter-service calls
    SocialSvc -->|Feign Client| TweetSvc
    SocialSvc -->|Feign Client| AuthSvc
    SocialSvc -->|Feign Client| MediaSvc
    TweetSvc -->|Feign Client| AuthSvc
    
    %% Shared Broker (Kafka)
    SocialSvc -->|Publish Event| Kafka[Apache Kafka Broker: Port 9092]
    Kafka -->|Consume Event| TweetSvc
    Kafka -->|Consume Event| NotificationSvc
    
    %% Cache & Storage
    TweetSvc <-->|Cache & ZSet Ranking| Redis[(Redis Caching & ZSets: Port 6379)]
    SocialSvc <-->|Cache Feed| Redis
    AuthSvc <-->|Token Blacklist| Redis
    
    MediaSvc <-->|Store Files| MinIO[(MinIO Object Storage: Port 9000)]
    
    %% Databases
    AuthSvc -->|Read/Write| DB1[(PostgreSQL: auth-service)]
    TweetSvc -->|Read/Write| DB2[(PostgreSQL: tweet-service)]
    SocialSvc -->|Read/Write| DB3[(PostgreSQL: social-service)]
    MediaSvc -->|Read/Write| DB4[(PostgreSQL: media-service)]
    NotificationSvc -->|Read/Write| DB5[(PostgreSQL: notification-service)]
    ChatSvc -->|Read/Write| DB6[(PostgreSQL: chat-service)]
    
    %% Search
    TweetSvc -->|Index/Query| ES[(Elasticsearch: Port 9200)]
```

### Infrastructure Stack Components
1.  **API Gateway ([ApiGateway](file:///home/pradeep/MajorProject/Twitter-X/ApiGateway))**: Built using **Spring Cloud Gateway (WebFlux)**. Serves as the single entry point. It handles path routing, load balancing via Eureka, and JWT authentication. It decodes JWTs and propagates user identity as request headers (`X-User-Id`, `X-Role`, `X-User-Email`) to downstream microservices.
2.  **Service Registry ([eureka-server](file:///home/pradeep/MajorProject/Twitter-X/eureka-server))**: Built using **Netflix Eureka**. Allows microservices to register themselves dynamically, enabling client-side load balancing and removing hardcoded host IPs.
3.  **Event Broker (Kafka)**: Handles async communication between microservices, ensuring loose coupling.
    *   *Examples*: When a user replies or retweets in `social-service`, a Kafka event is published. `tweet-service` consumes it to update counts, and `notification-service` consumes it to alert the receiver.
4.  **In-Memory Cache (Redis)**: Handles:
    *   Caching user timelines (feeds).
    *   Maintaining JWT blacklists (token revocation).
    *   Tracking and sorting trending tweet IDs using **Redis Sorted Sets (ZSets)**.
5.  **Object Storage (MinIO)**: S3-compatible local storage that acts as the media bucket for user profile pictures, banners, and tweet images/videos.
6.  **Search Engine (Elasticsearch)**: Provides near real-time full-text indexing, fuzzy searching, and wildcard autocomplete suggestions.
7.  **Relational Database (PostgreSQL)**: Serves as the persistent store. Separate databases are set up for each microservice to enforce **Database-per-Service** isolation.

---

## 3. Database Schemas & Logical Entity-Relationship (ER) Model

Each service owns its own database, preventing tight coupling at the database layer. Below are the PostgreSQL table designs and relationships:

### 3.1 Authentication Service Database (`auth-service`)
*   **`users`**:
    *   `user_id` (PK - `BIGINT`): Unique user identifier.
    *   `username` (`VARCHAR`): Unique handle (e.g., `@john_doe`).
    *   `email` (`VARCHAR`): Unique email address.
    *   `password` (`VARCHAR`): BCrypt hashed password.
    *   `role` (`VARCHAR`): Role (`USER`, `ADMIN`).
    *   `enabled` (`BOOLEAN`): Account active status.
    *   `failed_attempts` (`INT`): Count of failed logins (for brute force lockout).
    *   `account_locked` (`BOOLEAN`): Lockout status.
    *   `lock_time` (`TIMESTAMP`): Time when account was locked.
    *   `banned` (`BOOLEAN`): Admin-imposed ban.
    *   `created_at` (`TIMESTAMP`): Creation time.
*   **`device_sessions`**: Tracks active login locations.
    *   `id` (PK - `BIGINT`)
    *   `user_id` (FK to `users`)
    *   `device_name` (`VARCHAR`)
    *   `ip_address` (`VARCHAR`)
    *   `login_time` (`TIMESTAMP`)
    *   `active` (`BOOLEAN`)
    *   `refresh_token` (`VARCHAR`)
*   **`refresh_tokens`** / **`password_reset_tokens`** / **`email_verification_tokens`**:
    *   `id` (PK)
    *   `token` (`VARCHAR`)
    *   `expiry_date` (`TIMESTAMP`)
    *   `user_id` (FK to `users`)
*   **`audit_logs`**:
    *   `id` (PK)
    *   `email` (`VARCHAR`)
    *   `action` (`VARCHAR` - e.g., `REGISTER`, `LOGIN_FAILED`, `LOGOUT`)
    *   `timestamp` (`TIMESTAMP`)

### 3.2 Tweet Service Database (`tweet-service`)
*   **`tweets`**:
    *   `tweet_id` (PK - `BIGINT`): Unique tweet identifier.
    *   `user_id` (`BIGINT`): Reference to owner user ID (no foreign key constraint due to service isolation).
    *   `content` (`TEXT`): Post body.
    *   `like_count` (`BIGINT`), `reply_count` (`BIGINT`), `retweet_count` (`BIGINT`), `view_count` (`BIGINT`): Statistics.
    *   `created_at` (`TIMESTAMP`)
*   **`tweet_media`**: Maps files uploaded via media-service.
    *   `media_id` (PK - `BIGINT`)
    *   `tweet_id` (FK to `tweets`)
    *   `media_url` (`VARCHAR`): MinIO URL.
    *   `media_type` (`VARCHAR` - `IMAGE`, `VIDEO`, `GIF`)
*   **`hashtags`**:
    *   `hashtag_id` (PK)
    *   `name` (`VARCHAR` - unique)
*   **`tweet_hashtags`**: Many-to-Many join table.
    *   `id` (PK)
    *   `tweet_id` (FK to `tweets`)
    *   `hashtag_id` (FK to `hashtags`)

### 3.3 Social Service Database (`social-service`)
*   **`profiles`**:
    *   `id` (PK)
    *   `user_id` (`BIGINT` - unique): Logical reference to `auth-service` user.
    *   `bio` (`VARCHAR`), `location` (`VARCHAR`), `website` (`VARCHAR`)
    *   `avatar_url` / `banner_url` (`VARCHAR`): Media URLs.
    *   `avatar_media_id` / `banner_media_id` (`BIGINT`): Media IDs.
    *   `date_of_birth` (`DATE`)
    *   `is_verified` (`BOOLEAN`), `is_private` (`BOOLEAN`)
*   **`follows`**: Represents follower-following graph.
    *   `follow_id` (PK)
    *   `follower_id` (`BIGINT`), `following_id` (`BIGINT`)
    *   `followed_at` (`TIMESTAMP`)
    *   *Constraint*: Unique index on `(follower_id, following_id)`.
*   **`likes`**:
    *   `like_id` (PK)
    *   `user_id` (`BIGINT`), `tweet_id` (`BIGINT`)
    *   `liked_at` (`TIMESTAMP`)
*   **`retweets`**:
    *   `retweet_id` (PK)
    *   `user_id` (`BIGINT`), `tweet_id` (`BIGINT`)
    *   `retweeted_at` (`TIMESTAMP`)

### 3.4 Chat Service Database (`chat-service`)
*   **`conversations`**:
    *   `id` (PK)
    *   `type` (`VARCHAR` - `ONE_TO_ONE`, `GROUP`)
    *   `name` (`VARCHAR` - nullable)
    *   `created_by` (`BIGINT`)
    *   `created_at` (`TIMESTAMP`), `updated_at` (`TIMESTAMP`)
    *   `direct_key` (`VARCHAR` - unique, format: `"{minUserId}_{maxUserId}"`): Enforces exactly one DM thread between any two users.
*   **`conversation_participants`**:
    *   `id` (PK)
    *   `conversation_id` (FK to `conversations`)
    *   `user_id` (`BIGINT`)
    *   `joined_at` (`TIMESTAMP`), `left_at` (`TIMESTAMP` - nullable)
    *   `last_read_message_id` (`BIGINT`)
    *   `is_admin` (`BOOLEAN`)
*   **`messages`**:
    *   `id` (PK)
    *   `conversation_id` (FK to `conversations`)
    *   `sender_id` (`BIGINT`)
    *   `content` (`TEXT`)
    *   `message_type` (`VARCHAR` - `TEXT`, `IMAGE`)
    *   `status` (`VARCHAR` - `SENT`, `DELIVERED`, `READ`)
    *   `created_at` (`TIMESTAMP`)

### 3.5 Media & Notification Databases
*   **`media_files` (`media-service`)**: Tracks file metadata mapped to MinIO object names.
    *   `media_id` (PK), `user_id` (`BIGINT`), `file_name` (`VARCHAR`), `url` (`VARCHAR`), `size` (`BIGINT`), `media_type` (`VARCHAR`), `uploaded_at` (`TIMESTAMP`)
*   **`notifications` (`notification-service`)**:
    *   `notification_id` (PK), `sender_user_id` (`BIGINT`), `receiver_user_id` (`BIGINT`), `tweet_id` (`BIGINT` - nullable), `message` (`VARCHAR`), `is_read` (`BOOLEAN`), `type` (`VARCHAR` - `LIKE`, `REPLY`, `RETWEET`, `FOLLOW`, `MESSAGE`), `created_at` (`TIMESTAMP`)

### Logical ER Model Diagram
The microservices do not share database tables. Logical cross-database references are maintained using ID variables.

```mermaid
erDiagram
    %% Auth Database
    USERS {
        Long user_id PK
        String username
        String email
        String password
        Role role
        Boolean enabled
        Int failed_attempts
        Boolean account_locked
    }
    
    DEVICE_SESSIONS {
        Long id PK
        Long user_id FK
        String device_name
        String ip_address
        Boolean active
    }
    USERS ||--o{ DEVICE_SESSIONS : owns

    %% Social Database
    PROFILES {
        Long id PK
        Long user_id UK "Logical FK to USERS.user_id"
        String bio
        String location
        String avatar_url
        String banner_url
    }
    
    FOLLOWS {
        Long follow_id PK
        Long follower_id "Logical FK to USERS.user_id"
        Long following_id "Logical FK to USERS.user_id"
    }

    LIKES {
        Long like_id PK
        Long user_id "Logical FK to USERS.user_id"
        Long tweet_id "Logical FK to TWEETS.tweet_id"
    }

    %% Tweet Database
    TWEETS {
        Long tweet_id PK
        Long user_id "Logical FK to USERS.user_id"
        String content
        Long like_count
        Long reply_count
        Long retweet_count
    }

    TWEET_MEDIA {
        Long id PK
        Long tweet_id FK
        String media_url
        String media_type
    }
    TWEETS ||--o{ TWEET_MEDIA : attaches

    TWEET_HASHTAGS {
        Long id PK
        Long tweet_id FK
        Long hashtag_id FK
    }
    HASHTAGS {
        Long hashtag_id PK
        String name
    }
    TWEETS ||--o{ TWEET_HASHTAGS : matches
    HASHTAGS ||--o{ TWEET_HASHTAGS : contains

    %% Chat Database
    CONVERSATIONS {
        Long id PK
        String type "DIRECT or GROUP"
        String direct_key UK "minId_maxId"
    }
    
    CONVERSATION_PARTICIPANTS {
        Long id PK
        Long conversation_id FK
        Long user_id "Logical FK to USERS.user_id"
        Long last_read_message_id
    }
    
    MESSAGES {
        Long id PK
        Long conversation_id FK
        Long sender_id "Logical FK to USERS.user_id"
        String content
        String status "SENT, READ"
    }
    CONVERSATIONS ||--o{ CONVERSATION_PARTICIPANTS : details
    CONVERSATIONS ||--o{ MESSAGES : groups
```

---

## 4. API Routing & Downstream Header Propagation

The API Gateway is configured using `Spring Cloud Gateway` on port **`8089`**. It matches URL path prefixes and routes requests to the correct microservice registered in Netflix Eureka:

### 4.1 Routing Configurations ([application.yml](file:///home/pradeep/MajorProject/Twitter-X/ApiGateway/src/main/resources/application.yml))
*   **`/api/auth/**`**, **`/api/admin/**`**, **`/api/internal/**`** $\rightarrow$ `lb://AUTH-SERVICE`
*   **`/api/tweets/**`** $\rightarrow$ `lb://TWEET-SERVICE`
*   **`/api/bookmarks/**`**, **`/api/feed/**`**, **`/api/follows/**`**, **`/api/likes/**`**, **`/api/replies/**`**, **`/api/retweets/**`** $\rightarrow$ `lb://SOCIAL-SERVICE`
*   **`/api/notification/**`** $\rightarrow$ `lb://NOTIFICATION-SERVICE`
*   **`/ws/notifications**`** $\rightarrow$ `lb:ws://NOTIFICATION-SERVICE` *(Websocket Notification)*
*   **`/media/**`** $\rightarrow$ `lb://MEDIA-SERVICE`
*   **`/chat-service/ws/**`** $\rightarrow$ `lb:ws://CHAT-SERVICE` *(STOMP Websocket chat)* with `StripPrefix=1`
*   **`/chat-service/api/**`** $\rightarrow$ `lb://CHAT-SERVICE` with `StripPrefix=1`

### 4.2 Security Gateway Flow & Header Propagation
The class [`AuthenticationFilter`](file:///home/pradeep/MajorProject/Twitter-X/ApiGateway/src/main/java/com/twitter/ApiGateway/filter/AuthenticationFilter.java) processes all non-public incoming requests:
1.  It checks the `RouteValidator` to determine if the target route is public (e.g., `/api/auth/login`, `/api/auth/register`, or `/ws/notifications`).
2.  If the route is secured, it reads the `Authorization` header (`Bearer <token>`). If the header is missing, it falls back to parsing the query parameter `token` (useful for WebSocket connection upgrades, which cannot easily include request headers in the initial browser handshake).
3.  It validates the JWT using [`JwtUtil`](file:///home/pradeep/MajorProject/Twitter-X/ApiGateway/src/main/java/com/twitter/ApiGateway/util/JwtUtil.java). If invalid, it immediately returns `401 Unauthorized` without calling downstream services.
4.  If valid, it extracts key metadata claims from the token payload (`userId`, `email`, `role`).
5.  It modifies the request on the fly, injecting these claims as downstream headers:
    *   `X-User-Id`: The user ID.
    *   `X-User-Email`: The user's email.
    *   `X-Role`: The user's access role (e.g., `ROLE_USER`, `ROLE_ADMIN`).
6.  It forwards the mutated request. Downstream services read these headers (e.g., using `@RequestHeader("X-User-Id")` or through a custom filter like [`GatewayUserHeaderFilter`](file:///home/pradeep/MajorProject/Twitter-X/chat-service/src/main/java/com/twitterx/chatservice/security/GatewayUserHeaderFilter.java)) to instantly establish the Spring Security context, avoiding duplicate token validation overhead.

---

## 5. Feature Workflows & Sequence Diagrams

### 5.1 User Registration & Lazy Profile Generation
When a user registers, their profile is initialized so they can customize their bio and upload pictures immediately.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client Browser
    participant Gateway as API Gateway
    participant Auth as Auth Service (PostgreSQL)
    participant Social as Social Service (PostgreSQL)
    
    Client->>Gateway: POST /api/auth/register (payload)
    Gateway->>Auth: Forward to register()
    Note over Auth: Hash password using BCrypt<br/>Set user enabled = true
    Auth->>Auth: Save User in users table
    Auth->>Client: Return RegisterResponse (userId, username, email)
    
    %% Lazy creation fallback
    Note over Client: User visits profile page first time
    Client->>Gateway: GET /api/bookmarks/feed/profile/{userId}
    Gateway->>Social: Forward to getProfile(userId)
    Social->>Social: Query profile in profiles table
    alt Profile does not exist
        Note over Social: Self-Healing Trigger
        Social->>Social: Create new Profile (userId, default values)
        Social->>Social: Save Profile in DB
    end
    Social->>Client: Return ProfileResponse
```

### 5.2 User Login & Gateway Authentication Routing
This diagram explains how the JWT is issued and used to authorize requests dynamically through the API Gateway.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client Browser
    participant Gateway as API Gateway
    participant Auth as Auth Service
    participant Downstream as Downstream Service (Tweet/Social/Chat)

    Client->>Gateway: POST /api/auth/login (credentials)
    Gateway->>Auth: Route to login()
    Auth->>Auth: Validate password & Rate limits
    Auth->>Auth: Generate JWT Access & Refresh Token
    Auth->>Client: Return Tokens + User Info
    
    %% Authenticated REST request
    Note over Client: Client requests to create a Tweet
    Client->>Gateway: POST /api/tweets (Body, Auth Header: Bearer JWT)
    Note over Gateway: Run AuthenticationFilter
    Gateway->>Gateway: Validate JWT & Extract Claims
    Gateway->>Gateway: Inject headers (X-User-Id, X-Role, X-User-Email)
    Gateway->>Downstream: Forward POST /api/tweets with injected headers
    Note over Downstream: Read X-User-Id header & execute
    Downstream->>Client: Return success status
```

### 5.3 Tweet Creation & Near Real-Time Elasticsearch Indexing
To support full-text wildcard search suggestions, tweets are synced to Elasticsearch. This is handled asynchronously via Kafka so that database insertion is not blocked by search engine latency.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client Browser
    participant TweetSvc as Tweet Service (PostgreSQL)
    participant Kafka as Kafka Broker
    participant ES_Consumer as Tweet Service ElasticConsumer
    participant ES as Elasticsearch Engine

    Client->>TweetSvc: POST /api/tweets (content, media)
    TweetSvc->>TweetSvc: Save Tweet entity in database
    TweetSvc->>Kafka: Publish TweetCreatedEvent to "tweet-created-topic"
    TweetSvc->>Client: Return TweetResponse (created)
    
    %% Async Sync
    Note over ES_Consumer: Listens to "tweet-created-topic"
    Kafka-->>ES_Consumer: Deliver TweetCreatedEvent
    ES_Consumer->>ES: Index TweetDocument (id, content, hashtags, username)
    Note over ES: Document indexed and available for search suggestion APIs
```

### 5.4 Social Interaction & Asymmetric Tweet Updates
When a user likes or retweets a tweet, the event is processed asynchronously. The social relationship is recorded in the social database, and a Kafka message updates the counters in the tweet database.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client Browser
    participant SocialSvc as Social Service (PostgreSQL)
    participant Kafka as Kafka Broker
    participant TweetConsumer as Tweet Service InteractionConsumer
    participant TweetDB as Tweet Service (PostgreSQL & Elasticsearch)

    Client->>SocialSvc: POST /api/likes {tweetId, userId}
    SocialSvc->>SocialSvc: Insert row in likes table
    SocialSvc->>Kafka: Publish TweetLikedEvent to "tweet-liked-topic"
    SocialSvc->>Client: Return success response
    
    %% Async consumer updates
    Note over TweetConsumer: Listens to "tweet-liked-topic"
    Kafka-->>TweetConsumer: Deliver TweetLikedEvent
    TweetConsumer->>TweetDB: Query Tweet, increment like_count by 1 & save
    TweetConsumer->>TweetDB: Query Elasticsearch Document, update likeCount & save
```

### 5.5 Real-Time WebSocket Notification Delivery
Notifications are triggered by user actions, stored in the database, and pushed immediately to online users using WebSockets.

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Client Alice
    actor Bob as Client Bob (Online)
    participant Social as Social Service
    participant Kafka as Kafka Broker
    participant NotifSvc as Notification Service (PostgreSQL)
    participant NotifWS as Notification WebSocket Handler

    Bob->>NotifWS: Connect ws://gateway:8089/ws/notifications?userId=2
    Note over NotifWS: Map userId=2 to WebSocketSession in ConcurrentHashMap
    
    Alice->>Social: Follow Bob (userId=2)
    Social->>Social: Save follow relationship
    Social->>Kafka: Publish NotificationEventDto to "notification-topic"
    
    %% Notification consumption
    Note over NotifSvc: Consumer listens to "notification-topic"
    Kafka-->>NotifSvc: Deliver NotificationEventDto
    NotifSvc->>NotifSvc: Save Notification entity (unread) in DB
    NotifSvc->>NotifWS: Push saved Notification details
    NotifWS->>Bob: Send TextMessage (Real-time alert via WebSocket)
```

### 5.6 Real-Time Direct Messaging (STOMP WebSockets)
Direct messaging is built using STOMP over WebSockets. Connections are upgraded, messages are validated server-side, saved to PostgreSQL, and pushed to the recipient.

```mermaid
sequenceDiagram
    autonumber
    actor UserA as Client User A
    actor UserB as Client User B (Online)
    participant Gateway as API Gateway
    participant ChatSvc as Chat Service (PostgreSQL)
    participant Broker as SimpSimpleBroker

    UserA->>Gateway: Upgrade Connection ws://localhost:8089/chat-service/ws?token=JWT
    Gateway->>Gateway: Authenticate query parameter
    Gateway->>ChatSvc: HTTP Handshake upgrade (inject headers)
    Note over ChatSvc: ChatHandshakeInterceptor extracts X-User-Id<br/>Stashes in WebSocket session attributes
    ChatSvc->>UserA: Handshake Accepted (WebSocket Connection open)
    
    %% Send message
    UserA->>ChatSvc: STOMP SEND /app/chat.sendMessage {conversationId, content}
    Note over ChatSvc: StompAuthChannelInterceptor attaches UserPrincipal
    ChatSvc->>ChatSvc: Assert sender is participant of conversation
    ChatSvc->>ChatSvc: Save Message in database (messages table)
    ChatSvc->>Broker: Broadcast Message to /topic/conversations.{conversationId}
    Broker->>UserA: Deliver message (echo/receipt)
    Broker->>UserB: Deliver message (real-time push)
```

---

## 6. Advanced Redis Caching & Algorithms

Redis is used for caching, circuit breaker fallback, and trending calculations.

### 6.1 Trending Hashtags & Hot Tweets Algorithm
Twitter-X uses **Redis Sorted Sets (ZSets)** to calculate trending metrics across three sliding windows: `6h` (6 hours), `24h` (24 hours), and `48h` (48 hours).
*   **Operation**: When a user interacts with a tweet, the event is published to Kafka. The `tweet-service` consumes the event and increments the tweet's score in the respective ZSets:
    ```java
    redisTemplate.opsForZSet().incrementScore(TrendingConstants.TRENDING_24H, tweetId, weight);
    ```
*   **Interaction Weights**:
    *   **Like**: $+1$ (Score increase on like, $-1$ on unlike)
    *   **Reply**: $+2$ (Score increase on reply, $-2$ on reply deletion)
    *   **Retweet**: $+3$ (Score increase on retweet, $-3$ on retweet removal)
*   **HackerNews-Style Gravity Time Decay Formula**:
    When a client requests trending tweets, the raw engagement score in Redis is penalized by the age of the tweet using the following decay function:
    $$\text{Trending Score} = \frac{\text{Engagement}}{\text{AgeHours} + 2^{1.5}}$$
    *   $\text{Engagement} = (\text{likes} \times 1) + (\text{replies} \times 2) + (\text{retweets} \times 3)$
    *   The age penalty $(\text{AgeHours} + 2)^{1.5}$ ensures that older tweets drop in rank quickly, keeping the trending section fresh.
    *   *Implementation*: Found in [`TrendingServiceImpl.java`](file:///home/pradeep/MajorProject/Twitter-X/tweet-service/src/main/java/com/twitter/tweet/service/service/Impl/TrendingServiceImpl.java#L97-L111).

### 6.2 Resilience4j Circuit Breaker & Caching Fallback
To prevent cascading failures when the `tweet-service` is down or slow, the `social-service` feed generation uses a circuit breaker with a cache fallback:
*   *Implementation Location*: [`FeedServiceImpl.java`](file:///home/pradeep/MajorProject/Twitter-X/social-service/src/main/java/com/twitter/social/service/service/impl/FeedServiceImpl.java#L25-L87).
*   *Code Annotation*:
    ```java
    @CircuitBreaker(name = "tweetService", fallbackMethod = "fallbackFeed")
    public List<FeedTweetDto> getFeed(Long userId, int page, int size) { ... }
    ```
*   *How it works*:
    1.  Normally, `getFeed` queries the user's following list and calls `TweetServiceClient` to fetch tweets. The results are formatted, sorted, cached in Redis for 10 seconds, and returned.
    2.  If the `tweet-service` fails, the error rate exceeds the threshold, and the Resilience4j Circuit Breaker opens.
    3.  Subsequent requests bypass the `tweet-service` and call `fallbackFeed`. This method attempts to read the cached feed from Redis:
        ```java
        String cachedJson = (String) redisService.get("feed::" + userId);
        ```
    4.  If the cache is empty, it returns an empty list. This pattern ensures the home feed remains functional (serving cached content) even during backend service outages.

### 6.3 JWT Token Revocation (Blacklisting)
When a user logs out, the system invalidates their token before it expires:
*   The token is submitted to `/api/auth/logout`.
*   The `auth-service` parses the token's remaining time-to-live (TTL).
*   It caches the token in Redis with the key `blacklist:<token>` and sets the expiration to the token's remaining TTL:
    ```java
    redisTemplate.opsForValue().set(blacklistKey, "revoked", duration, TimeUnit.MILLISECONDS);
    ```
*   During request routing, the API Gateway checks Redis. If the token exists in the blacklist, the request is rejected with a `401 Unauthorized` status.

---

## 7. Object Storage Integration: MinIO Media Upload Flow

Media uploads are handled by the [`media-service`](file:///home/pradeep/MajorProject/Twitter-X/media-service), which stores files in MinIO.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant MediaSvc as Media Service (Java)
    participant Minio as MinIO Storage
    participant DB as PostgreSQL (media_files)

    Client->>MediaSvc: POST /media/upload (MultipartFile, userId)
    Note over MediaSvc: Generate UUID filename<br/>Determine MediaType (IMAGE, VIDEO, GIF)
    MediaSvc->>Minio: putObject() stream file data
    Minio-->>MediaSvc: Save confirmation
    MediaSvc->>MediaSvc: Build URL: minioUrl + bucket + filename
    MediaSvc->>DB: Insert record into media_files
    DB-->>MediaSvc: Return media_id
    MediaSvc-->>Client: Return JSON: {mediaId, url}
```

*   **Bucket Initialization**: On startup, a helper service ([`minio-init` in docker-compose](file:///home/pradeep/MajorProject/Twitter-X/docker-compose.yml#L39-L51)) runs a script to create a public bucket named `twitter-media` if it does not exist, and configures read access for anonymous users:
    ```bash
    mc alias set localminio http://minio:9000 minioadmin minioadmin
    mc mb -p localminio/twitter-media
    mc anonymous set public localminio/twitter-media
    ```
*   **Upload Processing**: [`MediaService.java`](file:///home/pradeep/MajorProject/Twitter-X/media-service/src/main/java/com/twitter/media/service/service/MediaService.java) accepts a file stream, generates a unique name using a UUID, uploads it to MinIO, and records the file metadata in PostgreSQL.

---

## 8. Frontend Architecture & State Management

The frontend is built using **React 19, TypeScript, and Vite**, styled with **Tailwind CSS and Radix UI**.

### 8.1 State Management (Zustand)
Global states, such as user authentication and sessions, are managed using **Zustand** inside [`authStore.ts`](file:///home/pradeep/MajorProject/Twitter-X/twitter-frontend/src/store/authStore.ts). This store tracks user metadata, checks token expiration, and manages logins and logouts.

### 8.2 Client-Side Authentication Interceptors
The file [`api.ts`](file:///home/pradeep/MajorProject/Twitter-X/twitter-frontend/src/services/api.ts) configures Axios interceptors to handle authentication:
*   **Request Interceptor**: Automatically attaches the stored `accessToken` in the `Authorization: Bearer <JWT>` header of outgoing requests.
*   **Response Interceptor (Silent Refresh)**: If a request fails with `401 Unauthorized` (indicating the access token has expired), the interceptor:
    1.  Queues subsequent requests.
    2.  Sends a POST request to `/api/auth/refresh` with the `refreshToken` to request a new access token.
    3.  On success, updates the tokens in local storage, updates the default Axios authorization headers, and retries the queued requests.
    4.  If the refresh fails, it clears local storage and logs the user out.

```mermaid
graph TD
    Request[Client Request] --> Interceptor{Has Access Token?}
    Interceptor -->|Yes| AttachHeader[Attach Bearer JWT] --> Send[Send Request]
    Interceptor -->|No| Send
    Send --> Response{Response Status?}
    Response -->|2xx Success| Return[Return Data]
    Response -->|401 Unauthorized| Refresh{Has Refresh Token?}
    Refresh -->|Yes| PostRefresh[POST /api/auth/refresh]
    PostRefresh -->|Success| SaveNewTokens[Update Access Token] --> Retry[Retry Original Request]
    PostRefresh -->|Fail| ClearAuth[Clear Local Storage & Logout]
    Refresh -->|No| ClearAuth
```

---

## 9. Folder Structure & Key Code Entry Points

```
Twitter-X/
├── ApiGateway/
│   └── src/main/java/com/twitter/ApiGateway/
│       ├── config/RouteValidator.java               <-- Defines secured and unsecured endpoints
│       ├── filter/AuthenticationFilter.java         <-- Gateway JWT filter; injects downstream headers
│       └── util/JwtUtil.java                        <-- Decodes and validates JWT tokens
├── auth-service/
│   └── src/main/java/com/twitter/auth/service/
│       ├── security/SecurityConfig.java             <-- Web security configurations
│       ├── controller/AuthController.java           <-- Login, registration, token refresh APIs
│       └── service/impl/AuthServiceImpl.java        <-- Authentication, password logic, rate limits
├── tweet-service/
│   └── src/main/java/com/twitter/tweet/service/
│       ├── controller/TweetController.java          <-- Create, delete, search and trending APIs
│       ├── service/Impl/TrendingServiceImpl.java    <-- Redis-based time-decay trending ranking
│       └── events/consumer/                         
│           ├── TweetInteractionConsumer.java        <-- Receives Kafka likes/retweets to update counts
│           └── ElasticConsumer.java                 <-- Listens to Kafka to sync tweets to Elasticsearch
├── social-service/
│   └── src/main/java/com/twitter/social/service/
│       ├── controller/FollowController.java         <-- Handles follow and suggestion API endpoints
│       ├── service/impl/FeedServiceImpl.java        <-- Computes feed with Resilience4j circuit breakers
│       └── events/ProfileEventListener.java         <-- Receives registration event to create Profile
├── notification-service/
│   └── src/main/java/com/twitter/notification/service/
│       ├── consumer/NotificationConsumer.java       <-- Processes Kafka events for alerts
│       └── websocket/                               
│           └── NotificationWebSocketHandler.java    <-- Injects raw WebSockets to push alerts
├── chat-service/
│   └── src/main/java/com/twitterx/chatservice/
│       ├── config/                                  
│       │   ├── ChatHandshakeInterceptor.java        <-- Extracts user details during WS handshake
│       │   └── StompAuthChannelInterceptor.java     <-- Injects UserPrincipal on STOMP commands
│       └── controller/ChatWebSocketController.java  <-- Handles live STOMP chat actions
└── twitter-frontend/                                <-- React-TypeScript frontend root
    └── src/
        ├── services/api.ts                          <-- Axios request & response refresh interceptors
        └── services/chatSocket.ts                   <-- Sets up STOMP/SockJS client configurations
```

---

## 10. Key Spring Boot Concepts Used in the Project

### 10.1 Spring Cloud Gateway (Reactive WebFlux)
Unlike standard Spring Web MVC, which uses one thread per request, Spring Cloud Gateway is built on project Reactor and Netty (non-blocking I/O). The `GatewayFilters` execute asynchronously:
*   *Key API*: `chain.filter(exchange)` returns a reactive `Mono<Void>` type, allowing multiple filters to execute in a pipeline.

### 10.2 OpenFeign Client (Declarative REST Client)
Spring Cloud OpenFeign simplifies inter-service communication by generating interface implementations at runtime:
*   *Annotation*: `@FeignClient(name = "auth-service")`
*   Under the hood, Feign integrates with Eureka to resolve logical names (e.g., `auth-service`) to physical host addresses and load balances requests.

### 10.3 Spring Kafka (`@KafkaListener`)
Spring Kafka provides template-based message publishing (`KafkaTemplate`) and annotation-driven consumers:
*   **Serialization**: Uses JSON serializers to transmit complex Java objects (like `TweetCreatedEvent`) as payload strings.
*   **Consumer Groups**: Configured with `groupId = "elastic-group"`. Kafka uses consumer groups to distribute partitions across multiple active service instances.

### 10.4 WebSockets (STOMP vs. Raw Text WebSockets)
*   **STOMP (Simple Text Oriented Messaging Protocol)**: Configured in `chat-service` using `@EnableWebSocketMessageBroker`. It defines structured frame commands (`CONNECT`, `SUBSCRIBE`, `SEND`) and routes requests to `@MessageMapping` handlers.
*   **Raw Text WebSockets**: Configured in `notification-service` using `TextWebSocketHandler`. This lightweight approach is ideal for server-to-client notifications without the overhead of STOMP frame parsing.

---

## 11. Docker & Docker Compose Setup

The [`docker-compose.yml`](file:///home/pradeep/MajorProject/Twitter-X/docker-compose.yml) file configures the infrastructure services.

*   **Services**:
    1.  `postgres` (PostgreSQL 17 database, port `5433`).
    2.  `kafka` (Apache Kafka messaging broker, port `9092`).
    3.  `redis` (Redis cache, port `6379`).
    4.  `minio` (MinIO Object storage, console port `9001`, API port `9000`).
    5.  `minio-init` (Utility script runner container).
*   **Network Config**: All containers run on the same Docker host network and communicate using their container names (e.g., `http://minio:9000` or `jdbc:postgresql://postgres:5432/...`).

---

## 12. Interview & Viva Questions and Answers

### Q1: What is the Database-per-Service pattern, and why is it used?
**Answer**: It is a microservice pattern where each service owns its own database schema. It prevents services from bypassing API contracts and directly querying other databases. This ensures services can be developed, schema-updated, and scaled independently.

### Q2: How does the API Gateway propagate authenticated user identities?
**Answer**: The gateway validates the incoming JWT. Once verified, it extracts claims such as `userId` and `role` and injects them as custom headers (`X-User-Id`, `X-Role`) into the request sent downstream. Downstream microservices trust these headers and do not re-verify the token.

### Q3: What is the Circuit Breaker Pattern, and how is it implemented?
**Answer**: It is a fault-tolerance pattern that prevents service failures from cascading. If a downstream service (like `tweet-service`) fails repeatedly, the circuit breaker opens, and subsequent requests bypass the call and trigger a fallback method (like loading the feed from Redis). It is implemented using Resilience4j annotations: `@CircuitBreaker(name = "tweetService", fallbackMethod = "fallbackFeed")`.

### Q4: Explain the time-decay trending formula used for hot tweets.
**Answer**: The formula is:
$$\text{Trending Score} = \frac{\text{Engagement}}{\text{AgeHours} + 2^{1.5}}$$
Where engagement is a weighted sum: $(\text{likes} \times 1) + (\text{replies} \times 2) + (\text{retweets} \times 3)$. The age variable decays the score over time, ensuring older content drops off the trending list.

### Q5: What is the difference between WebSockets with STOMP and Raw WebSockets?
**Answer**: Raw WebSockets provide a direct, frame-less text channel. STOMP is a sub-protocol that runs on top of WebSockets, providing messaging semantics like destinations (`/app`, `/topic`, `/queue`), subscriptions, and connection management.

### Q6: How does the system handle real-time notifications?
**Answer**: When a user performs an action (like following a user or posting a reply), an event is published to Kafka. The `notification-service` consumes this event, saves the notification in PostgreSQL, and pushes it to the recipient's active WebSocket connection.

### Q7: Why is a `direct_key` used in the conversations table?
**Answer**: It is a unique database constraint formatted as `"{minUserId}_{maxUserId}"` (e.g., `"12_45"`). This prevents duplicate chat rooms from being created between the same two users.

### Q8: What are Axios interceptors, and how are they used in the frontend?
**Answer**: They are callback functions that intercept outgoing requests or incoming responses. The request interceptor attaches the JWT token to each request, and the response interceptor refreshes the access token if a `401 Unauthorized` status is received.

### Q9: How are media files stored and secured in MinIO?
**Answer**: Media files are sent to the `media-service`, which generates a unique UUID name and streams them to a MinIO bucket. The bucket policy is set to public read access, allowing clients to load files directly via URL.

### Q10: What is Netflix Eureka's role in the architecture?
**Answer**: It acts as the Service Registry. Microservices register their IP addresses and ports on startup. The API Gateway and Feign clients query Eureka to resolve logical names to active hosts, enabling load balancing.

---

## 13. Beginner to Advanced Learning Roadmap

To master the Twitter-X codebase, follow this structured learning path:

### Step 1: Core Spring Boot & MVC
*   Learn about Dependency Injection (`@Autowired`, `@RequiredArgsConstructor`).
*   Understand Spring Data JPA, entities, repositories, and relationship mappings (`@OneToMany`, `@ManyToOne`).
*   Build simple REST Controllers to handle CRUD requests.

### Step 2: Caching with Redis
*   Learn how to configure Redis in Spring Boot and use `RedisTemplate`.
*   Explore Redis data structures: Strings, Hashes, and Sorted Sets (ZSets).
*   Implement caching for database queries using `@Cacheable` and `@CacheEvict`.

### Step 3: Event-Driven Systems with Kafka
*   Understand Kafka concepts: Topics, Producers, Consumers, and Consumer Groups.
*   Implement event publishing and consumption in Spring Boot.
*   Handle message serialization and deserialization.

### Step 4: Microservices Architecture
*   Set up a Netflix Eureka server and register client applications.
*   Build a Spring Cloud API Gateway and configure path-based routing.
*   Implement declarative REST clients using Spring Cloud OpenFeign.

### Step 5: Web Security & Gateway Authentication
*   Understand JWT architecture, including Access Tokens, Refresh Tokens, and signature validation.
*   Implement state-free request filtering using Spring Security's `OncePerRequestFilter`.
*   Propagate user context downstream using custom HTTP headers.

### Step 6: Real-time Communication
*   Understand the WebSocket handshake protocol.
*   Implement raw WebSockets using Spring's `TextWebSocketHandler`.
*   Configure STOMP brokers to handle pub/sub messaging patterns.

### Step 7: Fault Tolerance & Advanced Search
*   Understand Circuit Breakers, Rate Limiters, and Fallbacks.
*   Implement Resilience4j annotations to handle service failures.
*   Set up Elasticsearch to index databases and support wildcard text queries.
