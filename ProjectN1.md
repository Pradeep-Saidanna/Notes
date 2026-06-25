# Project Notes: Twitter-X Microservices Architecture

Welcome to the Twitter-X learning notes! This document is designed to be **beginner-friendly, interview-friendly, and viva-friendly**. It explains the entire Twitter-X project from scratch in simple English, with definitions of technical terms, step-by-step explanations, ASCII diagrams, and real-world scenarios.

---

## 1. Project Overview & Business Goal

### What is Twitter-X?
Twitter-X is a clone of the popular social media platform Twitter (now X). It is built using a **Microservices Architecture**, which means instead of writing one single massive application (a monolith), the project is broken down into small, independent services (microservices) that talk to each other.

### Business Goal
In the real world, social networks must handle millions of users writing tweets, liking posts, sending direct messages, and viewing trending topics at the same time. If a social network is built as a single application, a bug in the chat system could crash the entire website, and scaling the system to handle millions of search queries would be extremely difficult.

By building Twitter-X as a microservice system, we achieve:
1. **High Availability**: If the Chat Service crashes, users can still log in, view tweets, and write new posts.
2. **Independent Scaling**: If a major event occurs and tweet search queries spike, we can scale up only the Search (Tweet) Service without wasting resources on the Email or Chat services.
3. **Optimized Performance**: We use specialized tools for different tasks: PostgreSQL for structured databases, Redis for fast caching, Elasticsearch for quick text searches, and MinIO for storing images and videos.

---

## 2. High-Level Architecture & Request Flow

Below is a visual map of how the components of Twitter-X interact.

### ASCII Architecture Diagram

```
                                  [ React Frontend ]
                                          │
                                          ▼ (Vite Proxy: Port 3000)
                                  [ API Gateway: Port 8089 ]
                                     (Validates JWT)
                                          │
                  ┌───────────────────────┼───────────────────────┐
                  │ (Load Balanced Routes via Eureka)             │
                  ▼                                               ▼
         [ Auth Service: 8760 ]                          [ Tweet Service: 8085 ]
          - Postgres (Auth DB)                            - Postgres (Tweet DB)
          - Redis (Blacklist/Rate limit)                  - Redis (Trending/Views)
                  │                                       - Elasticsearch (Search)
                  │                                               ▲
                  │ (Async Kafka Events)                          │ (Syncs ES)
                  ▼                                               │
           [ Kafka Broker ] ──(Tweet Interactions)────────────────┘
                  │
                  ▼ (Async Notifications)
      [ Notification Service: 8083 ] <─── WebSocket ─── [ Connected Users ]
          - Postgres (Notif DB)
```

### The Complete Request Flow (Step-by-Step)
Let's trace what happens when a logged-in user **likes a tweet** on the frontend:

1. **Frontend Trigger**: The user clicks the "Like" button on a tweet. The React frontend sends an HTTP POST request to `/api/likes` with the `tweetId` in the body.
2. **Vite Dev Proxy**: The request starts on port `3000`. Vite's proxy rules redirect `/api/...` requests to the API Gateway running on `http://localhost:8089`.
3. **API Gateway (Authentication)**: 
   - The Gateway's `AuthenticationFilter` intercepts the request.
   - It extracts the JSON Web Token (JWT) from the HTTP `Authorization` header (`Bearer <token>`).
   - It decodes the token and validates it. If valid, it extracts the user's ID, Email, and Role.
   - It injects these details into new headers: `X-User-Id`, `X-User-Email`, and `X-Role`.
   - It forwards the request to the `SOCIAL-SERVICE` using **Eureka** to resolve its address.
4. **Social Service (Write/Command)**:
   - The `LikeController` in `social-service` receives the request.
   - It creates a new `Like` record in the `social-service` PostgreSQL database.
   - It builds a `TweetLikedEvent` and publishes it to the **Kafka** topic `tweet-liked-topic`.
   - It builds a `NotificationEventDto` and publishes it to the Kafka topic `notification-topic` (to notify the tweet owner).
   - It returns a success response back to the user.
5. **Tweet Service (Async Counter Sync)**:
   - The `TweetInteractionConsumer` in `tweet-service` is listening to `tweet-liked-topic`.
   - When it receives the `TweetLikedEvent`, it increments the `likeCount` of the tweet in the `tweet-service` PostgreSQL database.
   - It increments the tweet's score in the **Redis** trending sorted sets (`trending:6h`, `trending:24h`, etc.).
   - It updates the tweet's document in **Elasticsearch** so search queries show the updated like count immediately.
6. **Notification Service (Real-time Push)**:
   - The `NotificationConsumer` in `notification-service` is listening to `notification-topic`.
   - It saves a notification record ("User A liked your tweet") in the `notification-service` PostgreSQL database.
   - It checks if the tweet owner is currently connected via WebSockets.
   - If they are, it pushes the notification instantly to their screen.

---

## 3. Technology Stack & Infrastructure Components

For every tool we use in this project, we must understand: **What is it? Why are we using it? How does it work? How is it used here?**

### A. Spring Boot
* **What is it?**
  Spring Boot is a Java framework used to build backend applications (REST APIs) quickly. Think of it like a pre-built house where the plumbing and wiring are already done, and you just have to paint the rooms.
* **Why are we using it?**
  It is the industry standard for enterprise Java development. It makes it extremely easy to run web servers, connect to databases, and integrate with external tools like Kafka and Redis.
* **How does it work?**
  It uses annotations (special tags starting with `@`) to configure the application. For example, `@RestController` tells Spring Boot that this class will handle web requests, and `@Autowired` tells it to automatically plug in helper classes.
* **How is it used in this project?**
  Every single microservice in this project is a standalone Spring Boot application.
* **Real-world example**:
  When you open the Netflix app, your requests are routed to thousands of Spring Boot services that determine what movies to recommend to you.
* **Interview questions**:
  * *Q: What is Spring Boot?*
    A: It is an opinionated framework built on top of the Spring framework that simplifies Java backend configuration and provides embedded servers (like Tomcat) to run standalone services.

### B. Spring Cloud Eureka (Discovery Server)
* **What is it?**
  Eureka is a phonebook for microservices.
* **Why are we using it?**
  In a microservices system, services run on different ports (e.g., Auth on 8760, Tweet on 8085). In production, these addresses change constantly as containers start and stop. Instead of hardcoding URLs, services look up their peers in Eureka.
* **How does it work?**
  - **Registering**: When a microservice starts, it calls Eureka and says "Hey, I am `TWEET-SERVICE` running at `localhost:8085`."
  - **Heartbeats**: Every 30 seconds, the service sends a ping to Eureka to say "I am still alive."
  - **Discovery**: When `social-service` needs to talk to `tweet-service`, it asks Eureka: "Give me the address of `TWEET-SERVICE`."
* **How is it used in this project?**
  The `eureka-server` module runs the discovery registry. All other services have `eureka-client` dependencies and automatically register themselves on startup.
* **Real-world example**:
  Imagine calling an Uber. You don't call the driver's phone number directly; you request a driver through the Uber server, which keeps track of all active drivers and connects you.
* **Interview questions**:
  * *Q: What is Service Discovery and why do we need Eureka?*
    A: Service Discovery dynamically tracks the network locations (IP and port) of all running microservice instances. Eureka eliminates the need to hardcode service URLs, enabling load balancing and auto-scaling.

### C. Spring Cloud Gateway (API Gateway)
* **What is it?**
  An API Gateway is a security guard standing at the front door of your system.
* **Why are we using it?**
  It is unsafe to expose all microservices directly to the internet. We only expose the API Gateway. The Gateway handles request routing, load balancing, and authenticates JWT tokens so that downstream microservices don't have to repeat the security code.
* **How does it work?**
  It reads incoming request paths (e.g., `/api/tweets/**`) and forwards them to the correct service registered in Eureka (e.g., `lb://TWEET-SERVICE` where `lb` stands for load balancer).
* **How is it used in this project?**
  The `ApiGateway` module runs on port `8089`. It intercepts REST and WebSocket traffic, validates JWTs, and injects user header fields (`X-User-Id`, etc.).
* **Real-world example**:
  At an airport, you go through security check once. After that, you are allowed to walk to any gate without showing your passport at every step. The API Gateway is that security checkpoint.
* **Interview questions**:
  * *Q: How does security work in our API Gateway?*
    A: We use a global `AuthenticationFilter`. It checks if the path is secure. If secure, it extracts the JWT from the `Authorization` header, validates it using `JwtUtil`, extracts user claims (ID, email, role), and attaches them as headers for downstream services to consume.

### D. Apache Kafka
* **What is it?**
  Kafka is a messaging broker. Think of it like a post office or a bulletin board where services can pin messages (events) for other services to read asynchronously.
* **Why are we using it?**
  It allows services to communicate without waiting for each other (loose coupling). For example, when you post a tweet, `tweet-service` writes it to PostgreSQL and returns a success response instantly. It sends a message to Kafka, and Kafka notifies the search engine and notification engine in the background. If the notification engine is down, the tweet is still posted safely!
* **How does it work?**
  - **Producers**: Services that publish messages to a "Topic" (a specific channel).
  - **Consumers**: Services that subscribe to a "Topic" and process incoming messages.
* **How is it used in this project?**
  - When a tweet is created, `tweet-service` publishes a `TweetCreatedEvent` to `tweet-created-topic`.
  - `social-service` publishes liked/retweeted/followed events to respective topics.
  - `tweet-service` and `notification-service` consume these events to sync search indexes and trigger push notifications.
* **Real-world example**:
  When you buy something on Amazon, you get a "Success" page immediately. Behind the scenes, Amazon's payment service publishes an event to Kafka. The inventory service, shipping service, and email confirmation service all read this event and start their work in parallel.
* **Interview questions**:
  * *Q: What is the difference between synchronous communication (Feign) and asynchronous communication (Kafka)?*
    A: Synchronous communication (Feign) is blocking; the caller waits for a response (e.g., fetching profile details). Asynchronous communication (Kafka) is non-blocking; the sender publishes an event and continues its work, making the system highly resilient and performant.

### E. Redis
* **What is it?**
  Redis is an in-memory database. Because RAM is thousands of times faster than hard disks, Redis is used as a caching layer to store frequently accessed data.
* **Why are we using it?**
  - **Caching**: Looking up a tweet by its ID in PostgreSQL takes time. We cache the tweet in Redis on first request so subsequent requests are instant.
  - **Rate Limiting**: To prevent hackers from brute-forcing logins, we store login attempt counters in Redis.
  - **Trending Topics**: We use Redis Sorted Sets (`ZSET`) to store and sort tweets by engagement scores in real-time.
* **How does it work?**
  It stores data as key-value pairs (like a dictionary). It also supports advanced structures like lists, sets, and sorted sets.
* **How is it used in this project?**
  - `tweet-service` uses Redis to cache tweets (`tweet:id`), hashtag lookups (`hashtag:name`), and view counts (`tweet:view:id`).
  - `auth-service` uses Redis to blacklist logged-out JWT tokens and track login attempts.
  - `social-service` uses Redis to cache profile information.
* **Real-world example**:
  A restaurant menu has popular dishes listed on a blackboard (Redis cache) so customers don't have to read through the entire paper book menu (PostgreSQL database) every time.
* **Interview questions**:
  * *Q: How is Redis used for trending tweets in this project?*
    A: We use Redis Sorted Sets (`ZSET`). Members are tweet IDs, and scores represent engagement levels. When a tweet is liked, retweeted, or replied to, we increment the score in Redis. We then query the top tweet IDs in reverse order.

### F. Elasticsearch
* **What is it?**
  Elasticsearch is a specialized search engine designed for fast text search and auto-completion.
* **Why are we using it?**
  Searching for words in PostgreSQL using queries like `LIKE %keyword%` is extremely slow when you have millions of rows. Elasticsearch indexes text using an "inverted index" (similar to the index at the back of a textbook) which returns search results in milliseconds.
* **How does it work?**
  It stores JSON documents representing tweets. It matches words, synonyms, and handles typos (fuzzy search) automatically.
* **How is it used in this project?**
  The `tweet-service` integrates with Elasticsearch. When a tweet is created, it is indexed in Elasticsearch. The `/api/tweets/search` endpoint queries Elasticsearch to find matching tweets.
* **Real-world example**:
  When you search for products on Amazon or look up a topic on Wikipedia, the search box uses Elasticsearch (or a similar tool) to suggest autocomplete results as you type.
* **Interview questions**:
  * *Q: Why do we use Elasticsearch instead of SQL queries for tweet search?*
    A: Relational databases are not optimized for full-text searches. Elasticsearch uses an inverted index, supports text scoring, wildcard search, and autocomplete, and retrieves search results extremely fast.

### G. MinIO
* **What is it?**
  MinIO is a self-hosted cloud storage server. It works exactly like Amazon S3.
* **Why are we using it?**
  Microservice applications run inside containerized environments where files are deleted when a container restarts. We cannot store avatar images or tweet media on the server's local disk. MinIO acts as our centralized object storage.
* **How does it work?**
  You upload files via API calls. MinIO stores them in "Buckets" and generates a unique, shareable web URL for each file.
* **How is it used in this project?**
  The `media-service` connects to MinIO. When a user uploads an avatar image, banner image, or tweet image, the service uploads the binary file to the `twitter-media` bucket in MinIO and returns the URL.
* **Real-world example**:
  When you change your profile photo on Facebook, the image is uploaded to a cloud storage bucket (like S3), and only the image URL is saved in the database.
* **Interview questions**:
  * *Q: Why do we use MinIO instead of saving files locally in the microservice container?*
    A: Microservice containers are stateless and ephemeral (they destroy local data when restarted). Centralized object storage like MinIO ensures persistent, highly available media storage.

---

## 4. Database Design & Initialization

Each microservice has its own isolated database schema inside PostgreSQL. This is critical for microservices to prevent database-level coupling.

### SQL Init Scripts (`init.sql`)
On startup, PostgreSQL creates these 6 databases:
1. `auth-service`
2. `tweet-service`
3. `social-service`
4. `media-service`
5. `notification-service`
6. `chat-service`

### Microservice Entity Maps

```
┌────────────────────────────────────────────────────────────────────────┐
│                          DATABASE RELATIONSHIPS                        │
├───────────────────────┬────────────────────────────────────────────────┤
│ Service Database      │ Primary Tables & Columns                       │
├───────────────────────┼────────────────────────────────────────────────┤
│ auth-service          │ users (user_id, username, email, password,     │
│                       │        role, enabled, failed_attempts,         │
│                       │        account_locked, lock_time)              │
│                       │ refresh_tokens (token_id, token, expiry, user) │
│                       │ device_sessions (session_id, email, token,     │
│                       │                  ip_address, device_name)      │
├───────────────────────┼────────────────────────────────────────────────┤
│ tweet-service         │ tweets (tweet_id, user_id, content,            │
│                       │         like_count, reply_count,               │
│                       │         retweet_count, view_count, created_at) │
│                       │ hashtags (hashtag_id, name)                    │
│                       │ tweet_hashtags (id, tweet_id, hashtag_id)      │
│                       │ tweet_media (media_id, media_url, media_type)  │
├───────────────────────┼────────────────────────────────────────────────┤
│ social-service        │ profiles (profile_id, user_id, bio, website,   │
│                       │           location, avatar_url, banner_url)    │
│                       │ follows (follow_id, follower_id, following_id) │
│                       │ likes (like_id, user_id, tweet_id)             │
│                       │ bookmarks (bookmark_id, user_id, tweet_id)     │
│                       │ replies (reply_id, user_id, tweet_id, content) │
│                       │ retweets (retweet_id, user_id, tweet_id)       │
├───────────────────────┼────────────────────────────────────────────────┤
│ media-service         │ media_files (media_id, user_id, file_name,     │
│                       │              url, size, media_type)            │
├───────────────────────┼────────────────────────────────────────────────┤
│ notification-service  │ notifications (id, receiver_id, sender_id,     │
│                       │                type, reference_id, is_read)    │
├───────────────────────┼────────────────────────────────────────────────┤
│ chat-service          │ conversations (conversation_id, created_at)    │
│                       │ conversation_participants (id, conv_id,        │
│                       │                           user_id, last_read)  │
│                       │ messages (message_id, conv_id, sender_id,      │
│                       │           content, sent_at)                    │
└───────────────────────┴────────────────────────────────────────────────┘
```

---

## 5. Deep Dive into Microservices

Here we explain the details of each microservice.

### 1. Eureka Server (`eureka-server`)
* **Purpose**: Discovery registry for microservices.
* **Responsibilities**: Tracks all running instances.
* **Port**: `8761`.

### 2. API Gateway (`ApiGateway`)
* **Purpose**: Gateway router and JWT filter.
* **Port**: `8089`.
* **Important Class**: `AuthenticationFilter.java` validates tokens and forwards user headers.

### 3. Authentication Service (`auth-service`)
* **Purpose**: Account management, security logging, and session checks.
* **Port**: `8760`.
* **Responsibilities**: User signup, login verification, token generation, rate-limiting, and audit logging.
* **Security Checks**: 
  - If a user fails to log in 5 times (`failedAttempts`), the account is locked for 15 minutes.
  - Generates an Access Token (lasts 15 mins) and a Refresh Token (lasts 30 days).
  - Silent Refresh: When the access token expires, the React frontend calls `/api/auth/refresh` using the refresh token to get a new access token without making the user re-type their password.
  - Token Blacklisting: When a user logs out, their active access token is stored in Redis until it expires, preventing stolen tokens from being reused.

### 4. Tweet Service (`tweet-service`)
* **Purpose**: Manages tweets, views, hashtags, and indexing.
* **Port**: `8085`.
* **Database**: PostgreSQL (writes) + Elasticsearch (reads).
* **Communication**:
  - Injects `X-User-Id` from API Gateway to identify the author.
  - Calls `auth-service` via OpenFeign synchronously to get the user's username when indexing to Elasticsearch.
  - Publishes events (`TweetCreatedEvent`, etc.) asynchronously via Kafka.
* **Trending Tweets Logic**:
  Trending score is calculated dynamically using this formula:
  $$\text{Score} = \frac{\text{Engagement}}{(\text{Age in Hours} + 2)^{1.5}}$$
  Where $\text{Engagement} = \text{likes} + (\text{replies} \times 2) + (\text{retweets} \times 3)$.
  This formula guarantees that new active tweets rank higher than old, inactive tweets (decay factor).
* **View Count Buffering**:
  Incrementing a database column every time someone views a tweet causes heavy write locks in PostgreSQL. Instead:
  - Views are incremented in Redis: `redis.increment("tweet:view:" + id)`.
  - A scheduler (`ViewCountScheduler`) runs every 5 minutes, reads all view counts, writes them in bulk to PostgreSQL/Elasticsearch, and clears the Redis keys.

### 5. Social Service (`social-service`)
* **Purpose**: Manages connections (Follows, Likes, Bookmarks, Retweets, Replies) and user profiles.
* **Port**: `8084`.
* **Database**: PostgreSQL.
* **Cache**: Caches user profiles in Redis. On updates, `@CacheEvict` removes the cache.
* **Fallback Design (Profile creation)**:
  Normally, when a user registers, `auth-service` publishes a `user-registered` event to Kafka. The `ProfileEventListener` in `social-service` consumes this and creates a blank profile. If this event is missed (e.g., Kafka is temporarily down), `ProfileServiceImpl` contains a fallback: `getOrCreateProfile()` creates the profile lazily on their first profile fetch request.

### 6. Media Service (`media-service`)
* **Purpose**: Direct attachment storage wrapper for MinIO.
* **Port**: `8082`.
* **Responsibilities**: Processes multipart file uploads, updates, and deletions. Validates file types (`IMAGE`, `GIF`, `VIDEO`).

### 7. Notification Service (`notification-service`)
* **Purpose**: Push notification server.
* **Port**: `8083`.
* **Communication**: Consumes events from Kafka, persists notifications in PostgreSQL, and pushes real-time text packets over raw WebSockets to connected user sessions.

### 8. Chat Service (`chat-service`)
* **Purpose**: User-to-user direct messages.
* **Port**: `8086`.
* **STOMP & WebSockets**: 
  Unlike the notification service (which uses raw WebSocket connections), the Chat Service uses the **STOMP** protocol (Simple Text Oriented Messaging Protocol) on top of WebSockets. STOMP provides clean message frames with headers and destinations (like a mail envelope).
* **Handshake Security**:
  During connection, the gateway forwards the request to `/chat-service/ws?token=...`.
  - `ChatHandshakeInterceptor` checks the token, extracts the user ID, and puts it in the WebSocket session attributes.
  - `StompAuthChannelInterceptor` wraps it as a `UserPrincipal`.
  - Inside the `@MessageMapping` methods, Spring Security automatically provides the `Principal` argument.

---

## 6. Comprehensive API Directory

Here are the details of the primary APIs exposed through the Gateway (`port 8089`).

```
┌────────────────────────────────────────────────────────────────────────┐
│                              API ENDPOINTS                             │
├───────────────────────┬────────┬───────────────────┬───────────────────┤
│ API Endpoint          │ Method │ Auth Required     │ Service Handling  │
├───────────────────────┼────────┼───────────────────┼───────────────────┤
│ /api/auth/register    │ POST   │ No                │ AUTH-SERVICE      │
│ /api/auth/login       │ POST   │ No                │ AUTH-SERVICE      │
│ /api/auth/refresh     │ POST   │ No                │ AUTH-SERVICE      │
│ /api/auth/logout      │ POST   │ Yes               │ AUTH-SERVICE      │
│ /api/tweets           │ POST   │ Yes               │ TWEET-SERVICE     │
│ /api/tweets/{id}      │ GET    │ Yes               │ TWEET-SERVICE     │
│ /api/tweets/search    │ GET    │ Yes               │ TWEET-SERVICE     │
│ /api/tweets/trending  │ GET    │ Yes               │ TWEET-SERVICE     │
│ /api/follows          │ POST   │ Yes               │ SOCIAL-SERVICE    │
│ /api/likes            │ POST   │ Yes               │ SOCIAL-SERVICE    │
│ /api/feed             │ GET    │ Yes               │ SOCIAL-SERVICE    │
│ /media/upload         │ POST   │ Yes               │ MEDIA-SERVICE     │
│ /ws/notifications     │ GET    │ No (Websocket)    │ NOTIF-SERVICE     │
│ /chat-service/ws      │ GET    │ Yes (Websocket)   │ CHAT-SERVICE      │
└───────────────────────┴────────┴───────────────────┴───────────────────┘
```

### Detailed API Mappings

#### 1. User Login
* **Path**: `/api/auth/login` (POST)
* **Request**:
  ```json
  {
    "email": "user@example.com",
    "password": "Password@2026"
  }
  ```
* **Response**:
  ```json
  {
    "success": true,
    "message": "Login successful",
    "data": {
      "accessToken": "eyJhbGciOi...",
      "refreshToken": "7c98f92b...",
      "tokenType": "Bearer"
    },
    "timestamp": 1719280000000
  }
  ```
* **Internal Flow**: Gateway bypasses auth checks -> Auth Service verifies credentials -> resets rate limit counters -> registers active device session -> returns Access Token and Refresh Token.

#### 2. Create Tweet
* **Path**: `/api/tweets` (POST)
* **Request Headers**: `Authorization: Bearer <token>`
* **Request Body**:
  ```json
  {
    "content": "Building Twitter-X! #microservices",
    "hashtags": ["microservices"],
    "mediaUrls": []
  }
  ```
* **Response**:
  ```json
  {
    "tweetId": 12,
    "userId": 1,
    "content": "Building Twitter-X! #microservices",
    "likeCount": 0,
    "replyCount": 0,
    "retweetCount": 0,
    "viewCount": 0,
    "createdAt": "2026-06-25T10:45:00"
  }
  ```
* **Internal Flow**: API Gateway extracts user ID from token and sets header `X-User-Id: 1` -> Tweet Service saves the tweet, resolves hashtags, publishes `TweetCreatedEvent` to Kafka -> `ElasticConsumer` reads the event and indexes the tweet in Elasticsearch.

#### 3. Search Tweets
* **Path**: `/api/tweets/search?keyword=microservices` (GET)
* **Response**: A list of tweet responses matching the keyword.
* **Internal Flow**: API Gateway checks auth -> Tweet Service receives the request -> queries Elasticsearch repository (`tweetSearchRepository.searchAll("*microservices*")`) -> returns results. (PostgreSQL is NOT queried, reducing database load).

---

## 7. Key Classes & Code Components

Here are explanations of the most important classes in the project.

### 1. `AuthenticationFilter.java` (API Gateway)
* **Why it exists**: It intercepts all requests coming into the system to verify if the user is logged in.
* **How it works**: It checks if the URL is public (e.g., `/api/auth/login`). If it is not, it extracts the token from the header, validates it, and injects user identity headers (`X-User-Id`, etc.) before forwarding the request.

### 2. `ElasticConsumer.java` (Tweet Service)
* **Why it exists**: It synchronizes Elasticsearch with PostgreSQL.
* **How it works**: It listens to Kafka topics. When a tweet is created or deleted, it saves/deletes the document in Elasticsearch. On startup, it queries all tweets from PostgreSQL and bulk-saves them to Elasticsearch.

### 3. `ViewCountScheduler.java` (Tweet Service)
* **Why it exists**: It prevents database congestion caused by constant view count updates.
* **How it works**: When a user reads a tweet, the view count is incremented in Redis. Every 5 minutes, this scheduler gathers the counts from Redis, updates PostgreSQL in a single database write, and updates Elasticsearch.

### 4. `TrendingServiceImpl.java` (Tweet Service)
* **Why it exists**: It calculates trending topics and tweets.
* **How it works**: It manages scores in Redis sorted sets. When interactions occur, it updates scores. It retrieves the trending list using a mathematical age-decay formula.

### 5. `ProfileEventListener.java` (Social Service)
* **Why it exists**: It auto-creates profiles.
* **How it works**: It listens for `user-registered` events from Kafka and inserts a row in the profile table.

---

## 8. Authentication, Authorization & JWT Flow

Authentication in microservices is stateless, using JWTs.

### The JWT Token Structure
A JWT is a string divided into three parts by dots: `Header.Payload.Signature`
- **Header**: Defines the algorithm (e.g., HS256).
- **Payload**: Contains "claims" (User ID, Email, Role, Expiry time). This data is encoded, NOT encrypted (anyone can read it, so never put passwords inside it).
- **Signature**: Prevents tampering. It is generated by hashing the Header + Payload with a secret key kept only on the servers.

### Silent Token Refresh Rotation Flow

```
   [ React Frontend ]               [ API Gateway ]             [ Auth Service ]
           │                               │                            │
           ├───── GET /api/tweets ────────>│                            │
           │      (Access Token Expired)   │                            │
           │<──── 401 Unauthorized ────────┤                            │
           │                               │                            │
           ├───── POST /api/auth/refresh ──────────────────────────────>│
           │      (Uses Refresh Token)     │                            │ (Verifies refresh token,
           │                               │                            │  deletes old, generates
           │<──── Return New Access + Refresh Token ────────────────────┤  new access + refresh)
           │                               │                            │
           ├───── GET /api/tweets ────────>│                            │
           │      (New Access Token)       │                            │
           │<──── Success Data ────────────┤                            │
```

---

## 9. Design Patterns & Architectural Choices

### 1. Gateway Routing Pattern
The API Gateway acts as a reverse proxy, translating external paths into internal microservice addresses. This shields internal service port configurations from client applications.

### 2. CQRS Pattern (Command Query Responsibility Segregation)
We split writes and reads for scalability:
- **Commands (Writes)**: Handled by PostgreSQL databases (reliable, transaction-safe ACID storage).
- **Queries (Reads/Search)**: Handled by Elasticsearch (extremely fast full-text indexes) and Redis (caching).
- **Synchronization**: Asynchronous, driven by Kafka events.

### 3. Write-Back Caching (View counts)
Views are cached in memory (Redis) and written back to PostgreSQL in bulk by a scheduler. This prevents database write locks during high-traffic reads.

### 4. Client-Side Load Balancing
API Gateway uses Eureka registries to route requests to multiple instances of a service. The client-side load balancer dynamically decides which instance to call based on health indicators.

---

## 10. Interview Preparation Guide

### Beginner Questions
1. **Q: What is a microservices architecture?**
   * *A*: It is an architectural style that structures an application as a collection of small, independent, and loosely coupled services, each running in its own process and communicating via lightweight protocols (like HTTP REST or message queues).
2. **Q: What is the role of the Eureka Server in this project?**
   * *A*: It acts as a service registry. All microservices register their ports and IP addresses here. Other services query Eureka to locate peer services dynamically.
3. **Q: What is a JWT and how is it structured?**
   * *A*: JSON Web Token is a compact, URL-safe container used for stateless authentication. It consists of three parts separated by dots: Header (metadata), Payload (claims like user ID and roles), and Signature (secret verification hash).

### Intermediate Questions
1. **Q: Explain how we prevent brute-force login attacks in our project.**
   * *A*: The login request triggers a check in `RateLimitService` using Redis counters. If login fails, the Auth Service increments the `failedAttempts` column in the database. When it reaches 5, the account is locked (`accountLocked = true`) and a `lockTime` is set. Further attempts are rejected for 15 minutes.
2. **Q: How are tweets synchronized between PostgreSQL and Elasticsearch?**
   * *A*: When a tweet is created, updated, or deleted, `tweet-service` publishes a corresponding event (`TweetCreatedEvent`, etc.) to Kafka. The `ElasticConsumer` reads this event and updates the Elasticsearch index asynchronously. On service startup, a sync method copies all PostgreSQL records to Elasticsearch.
3. **Q: What is the purpose of the fallback profile creation in the Social Service?**
   * *A*: If the Kafka event that triggers profile creation on user signup is lost, fetching a profile would return a 404. To prevent this, the Social Service includes a lazy-creation check: if a profile is requested but doesn't exist, it creates a blank profile on the fly, making the system self-healing.

### Advanced Questions
1. **Q: Explain the design of the STOMP WebSocket connection in the Chat Service.**
   * *A*: Standard HTTP headers cannot easily be sent with HTML5 WebSockets. The client attaches the JWT as a query parameter. The request hits the API Gateway, which validates the token, mutates the request with `X-User-Id` header, and forwards it to the Chat Service. The `ChatHandshakeInterceptor` extracts the user ID, stashes it in session attributes, and `StompAuthChannelInterceptor` assigns it as the connection's `Principal` for authentication.
2. **Q: Why did we use Write-Back Caching for tweet view counts? What are the trade-offs?**
   * *A*: Direct writes to PostgreSQL on every view would cause row locks, slowing down the database. Storing increments in Redis and flushing them in bulk via a scheduler prevents locks. The trade-off is eventual consistency: if the service crashes before the scheduler runs, view counts updated since the last flush are lost.
3. **Q: How does the API Gateway handle WebSocket routing and what filter ordering is required?**
   * *A*: API Gateway uses paths starting with `lb:ws://` to load balance WebSocket connections. The `AuthenticationFilter` must run before Spring Cloud Gateway's internal `WebsocketRoutingFilter`. We achieve this by overriding `getOrder()` in `AuthenticationFilter` to return `-1`, placing it early in the filter pipeline.

---

## 11. Project Explanations (Pitch Scripts)

### Explain this project in 2 minutes
> "I built Twitter-X, a clone of Twitter using a Spring Boot microservices architecture and a React frontend. The application contains services for Authentication, Tweets, Social interactions, Media storage, Notifications, and Chatting. Services register themselves on a Eureka Discovery Server and communicate through an API Gateway, which validates JWT tokens and routes requests. 
> To handle heavy traffic, I implemented the CQRS pattern. Writes are saved to PostgreSQL databases, and reads are optimized using Redis for caching and Elasticsearch for fast tweet search. Communication between services is decoupled using Kafka message topics. For example, when a user likes a tweet in the Social Service, it publishes a Kafka event. The Tweet Service consumes this event, updates the database, increments trending metrics in Redis, and updates the search index asynchronously."

### Explain this project in 5 minutes
> "Twitter-X is a microservices-based social network built using Spring Boot, React, and Docker. The project is split into independent services to ensure high availability and scalability.
> 
> The journey of a request starts at the React frontend. The frontend sends requests through Vite's dev proxy to the API Gateway on port 8089. The gateway uses a custom global filter that extracts and validates the user's JWT. If the token is valid, the gateway injects the user's ID, email, and role as HTTP headers and routes the request to downstream services registered with the Eureka Discovery Server.
> 
> The business logic is split across several services:
> - **Auth Service**: Handles login, registration, password resets, and session management. It locks accounts after 5 failed login attempts and blacklists logged-out tokens in Redis.
> - **Tweet Service**: Manages tweets, media URLs, and hashtags. It uses a scheduler to flush view counts from Redis to PostgreSQL in bulk every 5 minutes to avoid row locks.
> - **Social Service**: Manages follows, likes, replies, bookmarks, and profiles. It uses OpenFeign to talk to other services synchronously and publishes interaction events to Kafka.
> - **Media Service**: Uploads images, videos, and GIFs to MinIO (S3-compatible object storage) and saves metadata references.
> - **Notification Service**: Listens to Kafka topics and pushes live notifications to users using WebSockets.
> - **Chat Service**: Facilitates direct messaging. It uses STOMP over WebSockets for full-duplex communication and implements read receipts and typing events.
> 
> To maximize performance under load, I implemented a CQRS design where PostgreSQL acts as our command database, and Elasticsearch serves search queries. Caching is handled by Redis. I also built a trending algorithm based on engagement and age-decay, maintaining lists in Redis sorted sets."

---

## 12. Workspace Folder Structure

Here is the structural organization of the Twitter-X repository:

```
Twitter-X/
├── ApiGateway/                # Spring Cloud Gateway routing & JWT security filter
├── auth-service/              # Accounts, logins, rate limits, device sessions
├── chat-service/              # 1-to-1 DMs (STOMP WebSockets)
├── common-events/             # Shared Kafka Event DTOs (Maven library module)
├── eureka-server/             # Spring Cloud Discovery Server (Registry)
├── media-service/             # MinIO object storage connection wrapper
├── notification-service/      # WebSocket server pushing live Kafka notifications
├── social-service/            # Profiles, follows, likes, replies, bookmarks
├── tweet-service/             # Tweets, trending sets, Elasticsearch indexer
├── twitter-frontend/          # React + Vite + TypeScript + Tailwind CSS application
├── docker-compose.yml         # Starts Postgres, Kafka, Redis, and MinIO
├── init.sql                   # Database initializer script
└── start-backend.sh           # Backend microservices startup script
```

---
*Created by Antigravity - Powered by Google DeepMind.*
