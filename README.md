# Worker Productivity Dashboard

AI-powered worker productivity monitoring system for manufacturing facilities.

## 🌐 Live Demo

- **Dashboard:** https://worker-productivity-dashboard-frontend.onrender.com
- **Backend API:** https://worker-productivity-backend-b3ka.onrender.com
- **API Health:** https://worker-productivity-backend-b3ka.onrender.com/api/health
- **GitHub:** https://github.com/s5021/worker-productivity-dashboard

## 📊 Architecture Overview

### System Architecture
```
[AI Cameras] → [Edge Processing] → [Backend API] → [Database] → [Frontend Dashboard]
```

### Components

1. **Edge Layer (Simulated)**
   - AI-powered CCTV cameras with computer vision
   - Generates structured event data (working, idle, absent, product_count)
   - Sends events via HTTP POST to backend

2. **Backend API (Node.js + Express)**
   - **Event Ingestion:** Receives events from AI cameras
   - **Data Validation:** Validates event structure and types
   - **Deduplication:** Prevents duplicate events using unique constraints
   - **Metrics Computation:** Calculates productivity metrics in real-time
   - **REST API:** Exposes endpoints for frontend consumption

3. **Database (PostgreSQL + Prisma)**
   - **Workers Table:** Stores worker metadata
   - **Workstations Table:** Stores workstation metadata
   - **Events Table:** Stores all AI-generated events with timestamps
   - **Relationships:** Foreign keys linking events to workers and workstations

4. **Frontend Dashboard (React + TypeScript)**
   - **Factory Overview:** Real-time factory-level metrics
   - **Worker Performance:** Individual worker productivity tracking
   - **Workstation Status:** Station utilization and throughput
   - **Recent Activity:** Live event feed
   - **Auto-refresh:** Updates every 30 seconds

### Technology Stack

**Backend:**
- Node.js 18, Express.js, TypeScript
- Prisma ORM, PostgreSQL 15
- Docker containerization

**Frontend:**
- React 18, TypeScript, Vite
- Tailwind CSS, Lucide React icons
- Recharts for visualizations

**DevOps:**
- Docker & Docker Compose
- Render (backend + database)
- Vercel (frontend)

---

## 🗄️ Database Schema

### Workers Table
```sql
CREATE TABLE workers (
  id UUID PRIMARY KEY,
  workerId VARCHAR UNIQUE,  -- W1, W2, W3, W4, W5, W6
  name VARCHAR,
  department VARCHAR,
  shift VARCHAR,
  createdAt TIMESTAMP,
  updatedAt TIMESTAMP
);
```

### Workstations Table
```sql
CREATE TABLE workstations (
  id UUID PRIMARY KEY,
  stationId VARCHAR UNIQUE,  -- S1, S2, S3, S4, S5, S6
  name VARCHAR,
  type VARCHAR,  -- Assembly, Packaging, Quality Control
  location VARCHAR,
  createdAt TIMESTAMP,
  updatedAt TIMESTAMP
);
```

### Events Table
```sql
CREATE TABLE events (
  id UUID PRIMARY KEY,
  timestamp TIMESTAMP,
  workerId VARCHAR REFERENCES workers(workerId),
  workstationId VARCHAR REFERENCES workstations(stationId),
  eventType ENUM('working', 'idle', 'absent', 'product_count'),
  confidence FLOAT,
  count INTEGER DEFAULT 1,
  processed BOOLEAN DEFAULT false,
  createdAt TIMESTAMP,
  UNIQUE(timestamp, workerId, workstationId, eventType)
);

CREATE INDEX idx_events_timestamp ON events(timestamp);
CREATE INDEX idx_events_worker ON events(workerId, timestamp);
CREATE INDEX idx_events_station ON events(workstationId, timestamp);
```

---

## 📈 Metrics Definitions

### Worker-Level Metrics

**1. Total Active Time**
- Sum of duration for all 'working' events
- Duration = time between consecutive events
- Formula: `Σ(next_event.timestamp - current_event.timestamp)` where `event_type = 'working'`

**2. Total Idle Time**
- Sum of duration for all 'idle' events
- Formula: `Σ(next_event.timestamp - current_event.timestamp)` where `event_type = 'idle'`

**3. Utilization Percentage**
- (Active Time / Total Time) × 100
- Formula: `(Total Active Time / (Total Active Time + Total Idle Time)) × 100`

**4. Total Units Produced**
- Sum of all 'product_count' event counts
- Formula: `Σ(count)` where `event_type = 'product_count'`

**5. Units Per Hour**
- Production rate normalized by active time
- Formula: `Total Units Produced / (Total Active Time in hours)`

### Workstation-Level Metrics

**1. Occupancy Time**
- Total time workers spent at this station
- Sum of all 'working' event durations at this station

**2. Utilization Percentage**
- (Occupancy Time / Total Available Time) × 100
- Assumes 8-hour shifts

**3. Total Units Produced**
- Sum of product_count events at this station

**4. Throughput Rate**
- Units per hour produced at this station
- Formula: `Total Units / Occupancy Hours`

### Factory-Level Metrics

**1. Total Productive Time**
- Sum of all workers' active time
- Aggregation of worker-level active times

**2. Total Production Count**
- Sum of all product_count events across all workers/stations

**3. Average Production Rate**
- Total Production / Total Productive Time (in hours)

**4. Average Utilization**
- Mean utilization across all workers
- Formula: `Σ(worker.utilization) / number_of_workers`

### Time Calculation Method

Events are sorted chronologically. Duration between consecutive events is calculated as:
```
duration = next_event.timestamp - current_event.timestamp
```

For the last event, a default duration of 5 minutes is assumed.

---

## 🤔 Assumptions and Tradeoffs

### Assumptions

1. **Time Duration Calculation**
   - Event duration = time until next event
   - Last event has 5-minute default duration
   - Alternative: Could use shift end time, but adds complexity

2. **Worker Assignment**
   - Workers are uniquely assigned to one station at a time
   - No concurrent multi-station work
   - Simplifies tracking but may not reflect reality

3. **Product Count Events**
   - product_count events are independent of working/idle states
   - Counts are cumulative within time windows
   - Assumes accurate AI detection

4. **Shift Times**
   - All workers on same 8-hour shift
   - No night shifts or overtime modeled
   - Simplifies utilization calculations

5. **Event Reliability**
   - AI confidence scores stored but not used for filtering
   - All events treated as valid
   - Could add confidence threshold (e.g., >0.8)

### Tradeoffs

**1. Real-time vs Batch Processing**
- **Chosen:** Real-time event ingestion
- **Tradeoff:** Higher database load vs immediate visibility
- **Why:** Manufacturing needs instant alerts

**2. Data Retention**
- **Chosen:** Store all events indefinitely
- **Tradeoff:** Storage cost vs historical analysis capability
- **Future:** Could archive old data (>90 days)

**3. Metrics Computation**
- **Chosen:** On-demand calculation from events
- **Tradeoff:** Query time vs storage for pre-computed metrics
- **Why:** Flexibility to change metrics logic

**4. Database Choice**
- **Chosen:** PostgreSQL (relational)
- **Tradeoff:** Structured schema vs NoSQL flexibility
- **Why:** ACID compliance, strong relationships

**5. Deduplication Strategy**
- **Chosen:** Database unique constraint
- **Tradeoff:** Database enforcement vs application logic
- **Why:** Guaranteed uniqueness, no race conditions

---

## 🔧 Edge Cases & Resilience

### 1. Intermittent Connectivity

**Problem:** Edge devices lose connection to backend

**Solution:**
- **Edge Buffering:** Cameras buffer events locally during outages
- **Batch Upload:** On reconnection, send events in batches
- **Idempotent API:** Backend handles duplicate submissions gracefully
- **Timestamp Preservation:** Events keep original timestamp, not arrival time

**Implementation:**
```typescript
// Backend: Unique constraint prevents duplicates
@@unique([timestamp, workerId, workstationId, eventType])

// Returns 200 OK even for duplicates (idempotent)
```

### 2. Duplicate Events

**Problem:** Network retries cause duplicate event submissions

**Solution:**
- **Database Constraint:** Unique index on (timestamp, workerId, workstationId, eventType)
- **Hash-based Deduplication:** Events with identical key fields are rejected
- **Graceful Handling:** API returns success (200) for duplicates, not errors

**Code Location:** `backend/prisma/schema.prisma` - unique constraint

### 3. Out-of-Order Timestamps

**Problem:** Events arrive in different order than they occurred

**Solution:**
- **Dual Timestamps:** Store both event_timestamp and arrival_timestamp
- **Sorted Processing:** Metrics always computed from chronologically sorted events
- **Recomputation:** Metrics recalculated when late events arrive
- **Event Ordering:** Database queries always ORDER BY timestamp ASC

**Implementation:**
```typescript
// Metrics service sorts events before calculation
events.sort((a, b) => a.timestamp - b.timestamp)
```

---

## 🤖 Model Management

### 1. Model Versioning

**Strategy:**
- Add `model_version` field to events table
- Track which AI model generated each event
- Store model metadata (training date, accuracy, architecture)

**Implementation:**
```typescript
interface Event {
  model_version: string  // e.g., "cv-model-v2.1.0"
  model_confidence: number
}
```

**Benefits:**
- A/B test new models alongside old ones
- Rollback if new model performs worse
- Analyze performance by model version

### 2. Model Drift Detection

**Monitoring Metrics:**
- **Confidence Score Distribution:** Alert if avg confidence drops >10%
- **Event Type Ratios:** Track working/idle/absent ratios over time
- **Production Count Accuracy:** Compare AI counts vs actual production
- **Temporal Patterns:** Detect unusual activity patterns

**Detection Methods:**
- **Statistical Analysis:** Monitor mean, std dev of confidence scores
- **Comparison Windows:** Compare last 7 days vs previous 30 days
- **Ground Truth Validation:** Sample events for human verification

**Alert Triggers:**
- Avg confidence < 0.80 for 3 consecutive days
- Production count error > 15% vs ground truth
- Unusual spike in 'absent' events (>30% of workforce)

### 3. Retraining Triggers

**Automated Triggers:**
1. **Performance Degradation:** Confidence drops below threshold
2. **Drift Detection:** Statistical drift in event distributions
3. **Scheduled Retraining:** Monthly refresh with new data
4. **Human Feedback:** Operators report >10 incorrect detections

**Retraining Pipeline:**
```
[Collect New Data] → [Label Ground Truth] → [Train Model] 
    → [Validate] → [A/B Test] → [Gradual Rollout] → [Monitor]
```

**Implementation:**
- Store flagged events for retraining dataset
- Maintain validation set for model comparison
- Automated retraining pipeline (MLOps)
- Canary deployment: 10% → 50% → 100%

---

## 📈 Scaling Strategy

### Phase 1: 5 Cameras → 20 Cameras (Current)

**Current Architecture:** Monolithic backend + single PostgreSQL

**Adequate because:**
- PostgreSQL handles 1000s events/sec
- Single server sufficient for <20 cameras
- Simple deployment and maintenance

### Phase 2: 20 Cameras → 100 Cameras

**Changes Needed:**

**1. Message Queue (RabbitMQ/Kafka)**
- Decouple event ingestion from processing
- Buffer traffic spikes (e.g., shift changes)
- Enable async processing

**2. Horizontal Scaling**
- Load balancer (Nginx/AWS ALB)
- Multiple stateless API servers (3-5 instances)
- Database connection pooling (PgBouncer)

**3. Database Optimization**
- Read replicas for metrics queries
- Time-series partitioning (monthly partitions)
- Materialized views for common aggregations

**4. Caching Layer**
- Redis for 30-second metric caching
- Reduces database load by 80%

**Architecture:**
```
[Cameras] → [Load Balancer] → [API Servers (5x)] → [RabbitMQ] 
    → [Processing Workers] → [PostgreSQL Primary + 2 Replicas]
                            ↑ [Redis Cache]
```

**Expected Performance:**
- <100ms event ingestion
- <500ms metrics API response
- <2s dashboard load time

### Phase 3: Multi-Site (100+ Cameras per site)

**Changes Needed:**

**1. Regional Data Partitioning**
- Each factory site has local database + API
- Events processed locally (low latency)
- Site identifier in all tables

**2. Central Data Warehouse**
- One-way replication: site → central
- Cross-site analytics and reporting
- Historical data aggregation

**3. Edge Computing**
- Local metrics computation at each site
- Reduces bandwidth to central
- Real-time alerts stay local

**4. Multi-Region Deployment**
- Deploy backend in multiple regions
- Route cameras to nearest endpoint
- Cross-region replication for disaster recovery

**Architecture:**
```
[Site A Cameras] → [Site A Edge] → [Site A DB] ──┐
[Site B Cameras] → [Site B Edge] → [Site B DB] ──┼→ [Central Warehouse]
[Site C Cameras] → [Site C Edge] → [Site C DB] ──┘     ↓
                                                  [Global Analytics Dashboard]
```

**Scaling Limits:**
- 1000+ cameras per site: Use time-series DB (InfluxDB/TimescaleDB)
- 10+ sites: Implement data lake (S3 + Spark)
- Global scale: Event streaming (Kafka) + distributed tracing

---

## 🚀 Getting Started

### Prerequisites
- Docker & Docker Compose
- Node.js 18+
- PostgreSQL 15+

### Local Development
```bash
# Clone repository
git clone https://github.com/s5021/worker-productivity-dashboard.git
cd worker-productivity-dashboard

# Run with Docker
docker-compose up --build

# Access
Dashboard: http://localhost:3000
API: http://localhost:5000
Health: http://localhost:5000/api/health
```

### Manual Setup

**Backend:**
```bash
cd backend
npm install
cp .env.example .env  # Configure DATABASE_URL
npx prisma migrate dev
npx prisma db seed
npm run dev
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

---

## 📡 API Endpoints

### Events
- `POST /api/events/ingest` - Ingest single or batch events
- `GET /api/events` - Retrieve all events
- `GET /api/events/recent` - Get recent 20 events

### Metrics
- `GET /api/metrics/factory` - Factory-level metrics
- `GET /api/metrics/workers` - All workers' metrics
- `GET /api/metrics/workers/:workerId` - Single worker metrics
- `GET /api/metrics/workstations` - All workstations' metrics
- `GET /api/metrics/workstations/:stationId` - Single workstation metrics

### Data
- `GET /api/workers` - List all workers
- `GET /api/workstations` - List all workstations
- `GET /api/health` - Health check

---

## 🧪 Testing
```bash
# Test health
curl http://localhost:5000/api/health

# Test event ingestion
curl -X POST http://localhost:5000/api/events/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "timestamp": "2026-01-29T10:30:00Z",
    "worker_id": "W1",
    "workstation_id": "S1",
    "event_type": "working",
    "confidence": 0.95,
    "count": 1
  }'

# Get factory metrics
curl http://localhost:5000/api/metrics/factory
```

---

## 📸 Screenshots

![Dashboard]![Alt text](<Screenshot 2026-01-29 150024.png>)
![Workstations]![Alt text](<Screenshot 2026-01-29 150053.png>)
![Activity Feed]![Alt text](<Screenshot 2026-01-29 150126.png>)

---

## 👥 Team

Built by Soni for BizTech Analytics Technical Assessment

## 📄 License

MIT