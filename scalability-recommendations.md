# 📈 Ölçeklenebilirlik Önerileri

## Horizontal Scaling Stratejisi

### Microservice Mimarisi Genişletme

#### Mevcut Servisler
```
User Service     → Authentication, profiles, progress
Course Service   → Content management, lessons
Code Service     → Code execution, compiler management
```

#### Gelişmiş Microservice Yapısı
```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   User Service  │  │ Course Service  │  │  Code Service   │
│                 │  │                 │  │                 │
│ • Authentication│  │ • Content Mgmt  │  │ • Execution     │
│ • User Profiles │  │ • Lesson Data   │  │ • Compiler Mgmt │
│ • Progress      │  │ • Quizzes       │  │ • Result Cache  │
└─────────────────┘  └─────────────────┘  └─────────────────┘
         │                     │                     │
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│Analytics Service│  │Notification Svc │  │  Media Service  │
│                 │  │                 │  │                 │
│ • User Metrics  │  │ • Email/Push    │  │ • File Upload   │
│ • Learning Data │  │ • Streak Alerts │  │ • Image Resize  │
│ • Reporting     │  │ • Achievements  │  │ • CDN Mgmt      │
└─────────────────┘  └─────────────────┘  └─────────────────┘
         │                     │                     │
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Social Service │  │  AI Service     │  │ Payment Service │
│                 │  │                 │  │                 │
│ • Forums        │  │ • Code Review   │  │ • Subscriptions │
│ • Leaderboards  │  │ • Hint System   │  │ • Billing       │
│ • Comments      │  │ • Personalized │  │ • Invoicing     │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

### Database Scaling Stratejisi

#### Read Replicas Implementation
```javascript
// Database connection configuration
const databaseConfig = {
  master: {
    host: process.env.DB_MASTER_HOST,
    port: 5432,
    database: 'codelingo',
    username: process.env.DB_USERNAME,
    password: process.env.DB_PASSWORD,
    pool: {
      min: 5,
      max: 20,
      idle: 10000
    }
  },
  
  replicas: [
    {
      host: process.env.DB_REPLICA_1_HOST,
      port: 5432,
      database: 'codelingo',
      username: process.env.DB_USERNAME,
      password: process.env.DB_PASSWORD,
      pool: {
        min: 2,
        max: 10,
        idle: 10000
      }
    },
    {
      host: process.env.DB_REPLICA_2_HOST,
      port: 5432,
      database: 'codelingo',
      username: process.env.DB_USERNAME,
      password: process.env.DB_PASSWORD,
      pool: {
        min: 2,
        max: 10,
        idle: 10000
      }
    }
  ]
};

// Smart query routing
class DatabaseRouter {
  constructor(config) {
    this.master = new Pool(config.master);
    this.replicas = config.replicas.map(replica => new Pool(replica));
    this.currentReplicaIndex = 0;
  }

  // Write operations go to master
  async write(query, params) {
    return await this.master.query(query, params);
  }

  // Read operations go to replicas with load balancing
  async read(query, params) {
    const replica = this.getNextReplica();
    try {
      return await replica.query(query, params);
    } catch (error) {
      // Fallback to master if replica fails
      console.warn('Replica failed, falling back to master:', error.message);
      return await this.master.query(query, params);
    }
  }

  getNextReplica() {
    const replica = this.replicas[this.currentReplicaIndex];
    this.currentReplicaIndex = (this.currentReplicaIndex + 1) % this.replicas.length;
    return replica;
  }
}
```

#### Database Sharding Strategy
```javascript
// Sharding by user ID
class UserShardRouter {
  constructor() {
    this.shards = [
      { id: 'shard1', range: [0, 999999], connection: shard1Connection },
      { id: 'shard2', range: [1000000, 1999999], connection: shard2Connection },
      { id: 'shard3', range: [2000000, 2999999], connection: shard3Connection }
    ];
  }

  getShardForUser(userId) {
    const userIdNum = parseInt(userId.replace(/\D/g, '')) || 0;
    return this.shards.find(shard => 
      userIdNum >= shard.range[0] && userIdNum <= shard.range[1]
    ) || this.shards[0];
  }

  async getUserProgress(userId) {
    const shard = this.getShardForUser(userId);
    return await shard.connection.query(
      'SELECT * FROM user_progress WHERE user_id = $1',
      [userId]
    );
  }
}

// Content sharding by language
class ContentShardRouter {
  constructor() {
    this.languageShards = {
      'python': pythonContentDB,
      'javascript': jsContentDB,
      'java': javaContentDB,
      'cpp': cppContentDB
    };
  }

  getContentShard(language) {
    return this.languageShards[language] || this.languageShards['python'];
  }

  async getCourseContent(language, courseId) {
    const shard = this.getContentShard(language);
    return await shard.query(
      'SELECT * FROM courses WHERE id = $1',
      [courseId]
    );
  }
}
```

## Caching Stratejisi

### Multi-Level Caching
```javascript
// L1: Application-level cache (in-memory)
const NodeCache = require('node-cache');
const appCache = new NodeCache({ stdTTL: 300 }); // 5 minutes

// L2: Redis distributed cache
const redis = require('redis');
const redisClient = redis.createClient({
  host: process.env.REDIS_HOST,
  port: process.env.REDIS_PORT,
  password: process.env.REDIS_PASSWORD
});

// L3: CDN cache for static content
const CDN_BASE_URL = process.env.CDN_BASE_URL;

class CacheManager {
  async get(key) {
    // L1: Check application cache first
    let value = appCache.get(key);
    if (value) {
      return value;
    }

    // L2: Check Redis cache
    value = await redisClient.get(key);
    if (value) {
      // Store in L1 cache for faster access
      appCache.set(key, JSON.parse(value));
      return JSON.parse(value);
    }

    return null;
  }

  async set(key, value, ttl = 300) {
    // Store in both L1 and L2 caches
    appCache.set(key, value, ttl);
    await redisClient.setex(key, ttl, JSON.stringify(value));
  }

  async invalidate(pattern) {
    // Invalidate L1 cache
    appCache.flushAll();
    
    // Invalidate L2 cache
    const keys = await redisClient.keys(pattern);
    if (keys.length > 0) {
      await redisClient.del(keys);
    }
  }
}

// Cache strategies for different data types
const cacheStrategies = {
  // Course content - rarely changes, long TTL
  courseContent: {
    ttl: 3600, // 1 hour
    key: (courseId) => `course:${courseId}`,
    invalidateOn: ['course_update', 'lesson_update']
  },

  // User progress - frequently updated, short TTL
  userProgress: {
    ttl: 300, // 5 minutes
    key: (userId) => `progress:${userId}`,
    invalidateOn: ['progress_update', 'lesson_complete']
  },

  // Leaderboard - expensive to compute, medium TTL
  leaderboard: {
    ttl: 900, // 15 minutes
    key: (type, period) => `leaderboard:${type}:${period}`,
    invalidateOn: ['xp_update', 'achievement_unlock']
  },

  // Code execution results - temporary cache
  codeResults: {
    ttl: 60, // 1 minute
    key: (hash) => `code_result:${hash}`,
    invalidateOn: []
  }
};
```

### Redis Cluster Configuration
```javascript
// Redis Cluster setup for high availability
const Redis = require('ioredis');

const cluster = new Redis.Cluster([
  { host: 'redis-node-1', port: 7000 },
  { host: 'redis-node-2', port: 7000 },
  { host: 'redis-node-3', port: 7000 },
  { host: 'redis-node-4', port: 7000 },
  { host: 'redis-node-5', port: 7000 },
  { host: 'redis-node-6', port: 7000 }
], {
  redisOptions: {
    password: process.env.REDIS_PASSWORD
  },
  enableOfflineQueue: false,
  retryDelayOnFailover: 100,
  maxRetriesPerRequest: 3
});

// Cache with automatic failover
class ResilientCache {
  constructor() {
    this.primary = cluster;
    this.fallback = new Map(); // In-memory fallback
  }

  async get(key) {
    try {
      const value = await this.primary.get(key);
      return value ? JSON.parse(value) : null;
    } catch (error) {
      console.warn('Redis cluster failed, using fallback:', error.message);
      return this.fallback.get(key) || null;
    }
  }

  async set(key, value, ttl = 300) {
    try {
      await this.primary.setex(key, ttl, JSON.stringify(value));
    } catch (error) {
      console.warn('Redis cluster failed, using fallback:', error.message);
      this.fallback.set(key, value);
      // Clean up fallback cache periodically
      setTimeout(() => this.fallback.delete(key), ttl * 1000);
    }
  }
}
```

## Container Orchestration

### Kubernetes Deployment Strategy
```yaml
# kubernetes/api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: codelingo-api
  labels:
    app: codelingo-api
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  selector:
    matchLabels:
      app: codelingo-api
  template:
    metadata:
      labels:
        app: codelingo-api
    spec:
      containers:
      - name: api
        image: codelingo/api:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: DB_HOST
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: host
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health/live
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5

---
# Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: codelingo-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: codelingo-api
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
```

### Code Execution Scaling
```yaml
# kubernetes/code-executor-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: code-executor
spec:
  replicas: 10
  selector:
    matchLabels:
      app: code-executor
  template:
    metadata:
      labels:
        app: code-executor
    spec:
      containers:
      - name: executor
        image: codelingo/code-executor:latest
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        env:
        - name: MAX_CONCURRENT_EXECUTIONS
          value: "5"
        - name: EXECUTION_TIMEOUT
          value: "30"
        volumeMounts:
        - name: docker-sock
          mountPath: /var/run/docker.sock
      volumes:
      - name: docker-sock
        hostPath:
          path: /var/run/docker.sock

---
# Job Queue for code execution
apiVersion: batch/v1
kind: Job
metadata:
  name: code-execution-worker
spec:
  parallelism: 5
  completions: 50
  template:
    spec:
      containers:
      - name: worker
        image: codelingo/execution-worker:latest
        env:
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: redis-secret
              key: url
        - name: WORKER_CONCURRENCY
          value: "3"
      restartPolicy: OnFailure
```

## Load Balancing ve Traffic Management

### Nginx Configuration
```nginx
# nginx.conf
upstream api_backend {
    least_conn;
    server api-1:3000 max_fails=3 fail_timeout=30s;
    server api-2:3000 max_fails=3 fail_timeout=30s;
    server api-3:3000 max_fails=3 fail_timeout=30s;
    server api-4:3000 max_fails=3 fail_timeout=30s;
    server api-5:3000 max_fails=3 fail_timeout=30s;
}

upstream code_executor_backend {
    ip_hash; # Sticky sessions for code execution
    server executor-1:4000 max_fails=2 fail_timeout=20s;
    server executor-2:4000 max_fails=2 fail_timeout=20s;
    server executor-3:4000 max_fails=2 fail_timeout=20s;
}

# Rate limiting
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=code_limit:10m rate=5r/s;

server {
    listen 80;
    server_name api.codelingo.com;

    # API endpoints
    location /api/ {
        limit_req zone=api_limit burst=20 nodelay;
        
        proxy_pass http://api_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Request-ID $request_id;
        
        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        
        # Health check
        proxy_next_upstream error timeout http_500 http_502 http_503;
    }

    # Code execution endpoints
    location /api/code/ {
        limit_req zone=code_limit burst=10 nodelay;
        
        proxy_pass http://code_executor_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Longer timeout for code execution
        proxy_connect_timeout 5s;
        proxy_send_timeout 120s;
        proxy_read_timeout 120s;
    }

    # Static content
    location /static/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        try_files $uri @s3_fallback;
    }

    location @s3_fallback {
        proxy_pass https://codelingo-static.s3.amazonaws.com;
    }
}
```

### Circuit Breaker Pattern
```javascript
class CircuitBreaker {
  constructor(options = {}) {
    this.failureThreshold = options.failureThreshold || 5;
    this.resetTimeout = options.resetTimeout || 60000;
    this.monitoringPeriod = options.monitoringPeriod || 10000;
    
    this.state = 'CLOSED'; // CLOSED, OPEN, HALF_OPEN
    this.failureCount = 0;
    this.lastFailureTime = null;
    this.successCount = 0;
  }

  async execute(operation) {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailureTime > this.resetTimeout) {
        this.state = 'HALF_OPEN';
        this.successCount = 0;
      } else {
        throw new Error('Circuit breaker is OPEN');
      }
    }

    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }

  onSuccess() {
    this.failureCount = 0;
    
    if (this.state === 'HALF_OPEN') {
      this.successCount++;
      if (this.successCount >= 3) {
        this.state = 'CLOSED';
      }
    }
  }

  onFailure() {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    
    if (this.failureCount >= this.failureThreshold) {
      this.state = 'OPEN';
    }
  }
}

// Usage in API calls
const dbCircuitBreaker = new CircuitBreaker({
  failureThreshold: 5,
  resetTimeout: 30000
});

const getUserProgress = async (userId) => {
  return await dbCircuitBreaker.execute(async () => {
    return await prisma.userProgress.findMany({
      where: { userId }
    });
  });
};
```

## Global Scaling Considerations

### Multi-Region Deployment
```yaml
# Global load balancer configuration
apiVersion: networking.gke.io/v1
kind: ManagedCertificate
metadata:
  name: codelingo-ssl-cert
spec:
  domains:
    - codelingo.com
    - api.codelingo.com
    - eu.codelingo.com
    - asia.codelingo.com

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: global-ingress
  annotations:
    kubernetes.io/ingress.global-static-ip-name: "codelingo-global-ip"
    networking.gke.io/managed-certificates: "codelingo-ssl-cert"
    kubernetes.io/ingress.class: "gce"
spec:
  rules:
  - host: codelingo.com
    http:
      paths:
      - path: /api/*
        pathType: ImplementationSpecific
        backend:
          service:
            name: api-service-us
            port:
              number: 80
  - host: eu.codelingo.com
    http:
      paths:
      - path: /api/*
        pathType: ImplementationSpecific
        backend:
          service:
            name: api-service-eu
            port:
              number: 80
  - host: asia.codelingo.com
    http:
      paths:
      - path: /api/*
        pathType: ImplementationSpecific
        backend:
          service:
            name: api-service-asia
            port:
              number: 80
```

### Data Synchronization Strategy
```javascript
// Event-driven data synchronization between regions
class RegionSyncManager {
  constructor() {
    this.eventBus = new EventBus();
    this.regions = ['us-east', 'eu-west', 'asia-southeast'];
    this.currentRegion = process.env.AWS_REGION;
  }

  async syncUserProgress(userId, progressData) {
    // Update local region first
    await this.updateLocalProgress(userId, progressData);
    
    // Publish event for other regions
    await this.eventBus.publish('user.progress.updated', {
      userId,
      progressData,
      sourceRegion: this.currentRegion,
      timestamp: Date.now()
    });
  }

  async handleProgressSync(event) {
    // Don't sync back to source region
    if (event.sourceRegion === this.currentRegion) {
      return;
    }

    // Apply changes with conflict resolution
    await this.mergeProgressData(event.userId, event.progressData, event.timestamp);
  }

  async mergeProgressData(userId, incomingData, timestamp) {
    const localData = await this.getLocalProgress(userId);
    
    // Last-write-wins with timestamp comparison
    if (!localData.lastUpdated || timestamp > localData.lastUpdated) {
      await this.updateLocalProgress(userId, {
        ...incomingData,
        lastUpdated: timestamp
      });
    }
  }
}
```

Bu ölçeklenebilirlik stratejileri ile sistem milyonlarca kullanıcıya hizmet verebilir ve global ölçekte çalışabilir hale gelir.