# Marketplace Search Architecture: PostgreSQL + MeiliSearch

A production-ready, scalable marketplace search architecture that combines PostgreSQL as the source of truth with MeiliSearch as a high-performance search engine. This implementation demonstrates best practices for building search systems that can scale to millions of listings while maintaining sub-100ms search latency.

## 🏗️ Architecture Overview

This project implements a **hybrid search architecture** that leverages the strengths of both PostgreSQL and MeiliSearch:

- **PostgreSQL**: Serves as the single source of truth (SSOT) for all listing data, ensuring ACID compliance and data integrity
- **MeiliSearch**: Provides fast, typo-tolerant full-text search with faceted filtering and sorting capabilities
- **Real-time Synchronization**: Uses PostgreSQL's `LISTEN/NOTIFY` mechanism to keep the search index synchronized with database changes in near real-time

### Design Principles

1. **Separation of Concerns**: Write operations go to PostgreSQL; read operations for search go to MeiliSearch
2. **Event-Driven Sync**: Database triggers automatically notify the worker process of changes, eliminating polling overhead
3. **Eventual Consistency**: The search index is eventually consistent with the database, typically within milliseconds
4. **Horizontal Scalability**: Both the API server and worker processes can be scaled independently

### Architecture Diagram

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│   Client    │────────▶│  API Server  │────────▶│ PostgreSQL  │
│  (Browser)  │         │  (Express)   │         │  (Primary)  │
└─────────────┘         └──────────────┘         └──────┬──────┘
                                                          │
                                                          │ LISTEN/NOTIFY
                                                          │
                                                          ▼
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│   Client    │────────▶│  API Server  │────────▶│ MeiliSearch │
│  (Browser)  │         │  (Express)   │         │  (Search)   │
└─────────────┘         └──────────────┘         └──────▲──────┘
                                                        │
                                                        │ Sync Worker
                                                        │ (Background)
                                                        │
                                                ┌───────┴───────┐
                                                │ Sync Worker   │
                                                │ (LISTEN/NOTIFY)│
                                                └───────────────┘
```

## 📚 Related Article

This implementation accompanies the detailed architectural guide:

**[How to Design a Scalable Marketplace Search Architecture Using MeiliSearch and PostgreSQL](https://medium.com/@nivedhapalani08/how-to-design-a-scalable-marketplace-search-architecture-using-meilisearch-and-postgresql-8ed6e11ea180)**

The article covers:
- Why PostgreSQL alone isn't sufficient for search at scale
- When to introduce a dedicated search engine
- Detailed implementation patterns
- Performance considerations and trade-offs

## 🚀 Quick Start

### Prerequisites

- **Node.js** v18+ (LTS recommended)
- **Docker** and **Docker Compose** v2.0+
- **Git**

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/nivedhapalani96/marketplace-search-meilisearch-postgres.git
   cd marketplace-search-meilisearch-postgres
   ```

2. **Create environment file:**

   Create a `.env` file in the root directory:

   ```bash
   # PostgreSQL Configuration
   PGHOST=localhost
   PGPORT=5432
   PGUSER=postgres
   PGPASSWORD=postgres
   PGDATABASE=marketplace

   # MeiliSearch Configuration
   MEILI_HOST=http://localhost:7700
   MEILI_MASTER_KEY=masterKey
   MEILI_INDEX=listings

   # Server Configuration
   PORT=3000
   NODE_ENV=development
   ```

3. **Start infrastructure services:**

   ```bash
   docker-compose up -d
   ```

   This starts:
   - PostgreSQL 16 on port `5432`
   - MeiliSearch v1.10 on port `7700`

4. **Initialize the database:**

   ```bash
   # Create schema and triggers
   cat sql/schema.sql | docker exec -i marketplace_postgres psql -U postgres -d marketplace

   # Seed sample data
   cat sql/seed.sql | docker exec -i marketplace_postgres psql -U postgres -d marketplace
   ```

5. **Install dependencies:**

   ```bash
   npm install
   ```

6. **Start the services:**

   **Terminal 1 - Start the sync worker:**

   ```bash
   npm run worker
   ```

   You should see:
   ```
   Worker: listening on channel 'listing_changes'
   ```

   **Terminal 2 - Start the API server:**

   ```bash
   npm run dev
   ```

   You should see:
   ```
   API server listening on http://localhost:3000
   ```

7. **Verify the setup:**

     ```bash
   # Health check
     curl http://localhost:3000/health

   # Expected response: {"status":"ok"}
   ```

## 📖 API Documentation

### Health Check

Check if the API server is running.

```http
GET /health
```

**Response:**
```json
{
  "status": "ok"
}
```

### Create or Update Listing

Create a new listing or update an existing one. The worker will automatically sync changes to MeiliSearch.

```http
POST /listings
Content-Type: application/json
```

**Request Body:**
```json
{
  "id": "listing_6",
  "title": "Vintage leather handbag",
  "description": "Authentic vintage leather handbag in excellent condition",
  "category": "Accessories",
  "tags": ["vintage", "leather", "handbag"],
  "city": "Mumbai",
  "price": 3500,
  "rating": 4.6,
  "is_active": true
}
```

**Response:** `201 Created`
```json
{
  "id": "listing_6",
  "title": "Vintage leather handbag",
  "description": "Authentic vintage leather handbag in excellent condition",
  "category": "Accessories",
  "tags": ["vintage", "leather", "handbag"],
  "city": "Mumbai",
  "price": "3500.00",
  "rating": "4.6",
  "is_active": true,
  "created_at": "2024-01-15T10:30:00.000Z",
  "updated_at": "2024-01-15T10:30:00.000Z"
}
```

### Search Listings

Search listings with full-text search, filtering, and sorting capabilities.

```http
GET /search?q={query}&city={city}&category={category}&min_price={min}&max_price={max}&sort={sort}
```

**Query Parameters:**

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `q` | string | Search query (full-text) | `saree` |
| `city` | string | Filter by city | `Hyderabad` |
| `category` | string | Filter by category | `Clothing` |
| `min_price` | number | Minimum price filter | `1000` |
| `max_price` | number | Maximum price filter | `5000` |
| `sort` | string | Sort order: `price_asc`, `price_desc`, `rating_desc` | `price_asc` |

**Example Requests:**

     ```bash
# Basic search
curl "http://localhost:3000/search?q=saree"

# Search with filters
curl "http://localhost:3000/search?q=saree&city=Hyderabad&category=Clothing"

# Search with price range and sorting
curl "http://localhost:3000/search?q=shoes&min_price=1000&max_price=3000&sort=price_asc"

# Filter only (no search query)
curl "http://localhost:3000/search?city=Chennai&category=Food"
```

**Response:** `200 OK`
```json
{
  "hits": [
    {
      "id": "listing_3",
      "title": "Premium cotton saree",
      "description": "Soft cotton saree suitable for daily wear.",
      "category": "Clothing",
      "tags": ["saree", "cotton", "ethnic"],
      "city": "Hyderabad",
      "price": 1899,
      "rating": 4.5,
      "is_active": true,
      "created_at": "2024-01-15T08:00:00.000Z",
      "updated_at": "2024-01-15T08:00:00.000Z",
      "_formatted": {
        "title": "Premium cotton <em>saree</em>",
        "description": "Soft cotton <em>saree</em> suitable for daily wear."
      }
    }
  ],
  "query": "saree",
  "processingTimeMs": 12,
  "limit": 20,
  "offset": 0,
  "estimatedTotalHits": 1
}
```

## 🏛️ Architecture Deep Dive

### Database Schema

The `listings` table stores all marketplace listings with the following structure:

- **Primary Key**: `id` (VARCHAR) - Unique identifier for each listing
- **Searchable Fields**: `title`, `description`, `category`, `tags`, `city`
- **Filterable Fields**: `city`, `category`, `price`, `rating`, `is_active`
- **Sortable Fields**: `price`, `rating`, `created_at`
- **Metadata**: `created_at`, `updated_at` (automatically managed by triggers)

### Synchronization Mechanism

The system uses PostgreSQL's `LISTEN/NOTIFY` feature for real-time synchronization:

1. **Database Trigger**: A trigger function `notify_listing_change()` fires on `INSERT`, `UPDATE`, or `DELETE` operations
2. **Notification**: The trigger sends a JSON payload to the `listing_changes` channel via `pg_notify()`
3. **Worker Listener**: The worker process listens on this channel and processes notifications asynchronously
4. **Index Update**: The worker updates MeiliSearch accordingly (add/update/delete documents)

**Benefits:**
- **Low Latency**: Changes propagate within milliseconds
- **No Polling**: Eliminates the overhead of periodic database queries
- **Event-Driven**: Scales naturally with write volume
- **Reliable**: Built into PostgreSQL, no external message queue required

### MeiliSearch Configuration

The search index is configured with:

- **Primary Key**: `id` (matches database primary key)
- **Searchable Attributes**: `title`, `description`, `category`, `tags`, `city`
- **Filterable Attributes**: `city`, `category`, `price`, `rating`, `is_active`
- **Sortable Attributes**: `price`, `rating`, `created_at`

This configuration enables:
- **Typo Tolerance**: Users can make spelling mistakes and still find results
- **Faceted Search**: Filter by multiple attributes simultaneously
- **Relevance Ranking**: Results are ranked by relevance by default
- **Custom Sorting**: Sort by price, rating, or date

## 🔧 Production Considerations

### Current Implementation Status

This is a **minimal example** designed for learning and demonstration. For production use, consider implementing:

#### 1. **Error Handling & Resilience**
- [ ] Retry logic for failed MeiliSearch operations
- [ ] Dead letter queue for failed sync operations
- [ ] Circuit breaker pattern for external service calls
- [ ] Graceful degradation (fallback to PostgreSQL search if MeiliSearch is down)

#### 2. **Monitoring & Observability**
- [ ] Structured logging (e.g., Winston, Pino)
- [ ] Metrics collection (e.g., Prometheus)
- [ ] Distributed tracing (e.g., OpenTelemetry)
- [ ] Health checks for both API and worker
- [ ] Alerting for sync failures

#### 3. **Security**
- [ ] Input validation and sanitization
- [ ] Rate limiting
- [ ] Authentication and authorization
- [ ] CORS configuration
- [ ] Environment variable validation
- [ ] Secrets management (avoid hardcoded credentials)

#### 4. **Performance Optimization**
- [ ] Connection pooling tuning
- [ ] Batch processing for bulk operations
- [ ] Caching layer (Redis) for frequently accessed data
- [ ] Database indexes on frequently queried columns (`city`, `category`, `is_active`)
- [ ] Pagination controls (currently hardcoded to 20)

#### 5. **Scalability**
- [ ] Horizontal scaling for API servers (load balancer)
- [ ] Multiple worker instances with idempotent operations
- [ ] Database read replicas for read-heavy workloads
- [ ] MeiliSearch cluster configuration for high availability

#### 6. **Data Consistency**
- [ ] Initial bulk sync on worker startup
- [ ] Periodic full sync to catch any missed updates
- [ ] Conflict resolution strategies
- [ ] Data validation before indexing

#### 7. **Testing**
- [ ] Unit tests for business logic
- [ ] Integration tests for API endpoints
- [ ] End-to-end tests for sync workflow
- [ ] Load testing for performance validation

### Recommended Production Stack

```
┌─────────────────────────────────────────────────────────┐
│                    Load Balancer                        │
│                  (Nginx / HAProxy)                     │
└────────────────────┬────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
   ┌────▼────┐              ┌─────▼─────┐
   │ API Pod │              │ API Pod   │
   │ (K8s)   │              │ (K8s)     │
   └────┬────┘              └─────┬─────┘
        │                        │
        └────────────┬───────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
   ┌────▼────┐              ┌─────▼─────┐
   │PostgreSQL│             │ MeiliSearch│
   │ Primary │             │  Cluster   │
   └────┬────┘             └─────┬──────┘
        │                        │
   ┌────▼────┐              ┌─────▼─────┐
   │PostgreSQL│             │ Sync      │
   │ Replica  │             │ Workers   │
   └──────────┘             └───────────┘
```

## 🐛 Troubleshooting

### Worker not syncing changes

1. **Check if worker is running:**
   ```bash
   ps aux | grep worker
   ```

2. **Verify database connection:**
   ```bash
   docker exec -it marketplace_postgres psql -U postgres -d marketplace -c "SELECT 1;"
   ```

3. **Test LISTEN/NOTIFY manually:**
   ```sql
   -- In one terminal
   LISTEN listing_changes;
   
   -- In another terminal, trigger a change
   INSERT INTO listings (id, title, category, city, price, is_active)
   VALUES ('test_1', 'Test Item', 'Test', 'Test', 100, true);
   ```

### MeiliSearch connection issues

1. **Check MeiliSearch status:**
   ```bash
   curl http://localhost:7700/health
   ```

2. **Verify environment variables:**
   ```bash
   echo $MEILI_HOST
   echo $MEILI_MASTER_KEY
   ```

3. **Check MeiliSearch logs:**
   ```bash
   docker logs marketplace_meilisearch
   ```

### Search returns no results

1. **Verify data is indexed:**
   ```bash
   curl "http://localhost:7700/indexes/listings/documents?limit=5" \
     -H "Authorization: Bearer masterKey"
   ```

2. **Check if worker processed notifications:**
   - Look for log messages in the worker terminal
   - Verify `is_active = true` for listings you're searching

3. **Test direct MeiliSearch query:**
   ```bash
   curl "http://localhost:7700/indexes/listings/search" \
     -H "Authorization: Bearer masterKey" \
     -H "Content-Type: application/json" \
     -d '{"q": "saree"}'
   ```

## 📊 Performance Characteristics

- **Search Latency**: < 100ms for typical queries (depending on hardware)
- **Sync Latency**: < 500ms from database write to search index update
- **Throughput**: Handles thousands of searches per second (with proper scaling)
- **Index Size**: ~1KB per listing (varies by content length)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - see LICENSE file for details

## 👤 Author

**Nivedha Palani**

- GitHub: [@nivedhapalani96](https://github.com/nivedhapalani96)
- Medium: [@nivedhapalani08](https://medium.com/@nivedhapalani08)
- Blog: [How to Design a Scalable Marketplace Search Architecture](https://medium.com/@nivedhapalani08/how-to-design-a-scalable-marketplace-search-architecture-using-meilisearch-and-postgresql-8ed6e11ea180)

## 🙏 Acknowledgments

- [MeiliSearch](https://www.meilisearch.com/) for the excellent search engine
- [PostgreSQL](https://www.postgresql.org/) for the robust database with LISTEN/NOTIFY
- The open-source community for inspiration and best practices

---

**Note**: This is a demonstration project. For production deployments, implement the production considerations listed above and conduct thorough testing under your specific load conditions.
