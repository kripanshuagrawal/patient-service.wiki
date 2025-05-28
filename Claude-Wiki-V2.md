# Patient Service - Extended Technical Documentation
**Last Updated:** 2025-05-28 15:29:03 UTC  
**Author:** kripanshuagrawal

[Previous sections remain the same until Sequence Diagrams...]

### 4.1.3 Patient Update Flow
```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Gateway
    participant Auth as Auth Service
    participant PS as Patient Service
    participant DB as Database
    participant Cache as Redis Cache
    
    C->>API: PUT /api/patients/{id}
    API->>Auth: Validate Token
    Auth-->>API: Token Valid
    API->>PS: Update Patient Request
    PS->>DB: Get Current Patient
    DB-->>PS: Patient Data
    PS->>PS: Validate Changes
    PS->>DB: Save Updated Patient
    DB-->>PS: Update Confirmed
    PS->>Cache: Invalidate Cache
    Cache-->>PS: Cache Updated
    PS-->>API: Update Success
    API-->>C: 200 OK
```

### 4.1.4 Search Patients Flow
```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Gateway
    participant PS as Patient Service
    participant Cache as Redis Cache
    participant DB as Database
    
    C->>API: GET /api/patients?search=query
    API->>PS: Search Request
    PS->>Cache: Check Cache
    alt Cache Hit
        Cache-->>PS: Return Cached Results
    else Cache Miss
        PS->>DB: Execute Search
        DB-->>PS: Search Results
        PS->>Cache: Cache Results
        Cache-->>PS: Cache Updated
    end
    PS-->>API: Return Results
    API-->>C: 200 OK with Results
```

### 4.1.5 Appointment Cancellation Flow
```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Gateway
    participant AS as Appointment Service
    participant PS as Patient Service
    participant NS as Notification Service
    participant DB as Database
    
    C->>API: DELETE /api/appointments/{id}
    API->>AS: Cancel Request
    AS->>DB: Get Appointment
    DB-->>AS: Appointment Details
    AS->>DB: Update Status
    DB-->>AS: Status Updated
    AS->>PS: Get Patient Details
    PS-->>AS: Patient Details
    AS->>NS: Send Cancellation Notice
    NS-->>AS: Notification Sent
    AS-->>API: Cancellation Confirmed
    API-->>C: 200 OK
```

## 6. API Design (Extended)

### 6.1.2 Appointment Management APIs

##### Schedule Appointment
```http
POST /api/v1/appointments
Content-Type: application/json
Authorization: Bearer {token}

{
    "patientId": "12345",
    "doctorId": "67890",
    "appointmentTime": "2025-06-01T14:30:00Z",
    "appointmentType": "REGULAR_CHECKUP",
    "notes": "Annual health checkup"
}
```

Response:
```json
{
    "id": "app_789",
    "patientId": "12345",
    "doctorId": "67890",
    "appointmentTime": "2025-06-01T14:30:00Z",
    "status": "SCHEDULED",
    "appointmentType": "REGULAR_CHECKUP",
    "notes": "Annual health checkup",
    "createdAt": "2025-05-28T15:29:03Z"
}
```

##### Update Appointment
```http
PUT /api/v1/appointments/{appointmentId}
Content-Type: application/json
Authorization: Bearer {token}

{
    "appointmentTime": "2025-06-02T10:30:00Z",
    "notes": "Rescheduled due to doctor availability"
}
```

##### Search Appointments
```http
GET /api/v1/appointments/search?patientId=12345&status=SCHEDULED&fromDate=2025-06-01&toDate=2025-06-30
Authorization: Bearer {token}
```

### 6.1.3 Doctor Management APIs

##### Get Doctor Availability
```http
GET /api/v1/doctors/{doctorId}/availability?date=2025-06-01
Authorization: Bearer {token}
```

Response:
```json
{
    "doctorId": "67890",
    "date": "2025-06-01",
    "availableSlots": [
        {
            "startTime": "2025-06-01T09:00:00Z",
            "endTime": "2025-06-01T09:30:00Z",
            "status": "AVAILABLE"
        },
        {
            "startTime": "2025-06-01T09:30:00Z",
            "endTime": "2025-06-01T10:00:00Z",
            "status": "BOOKED"
        }
    ]
}
```

## 7. Configuration (Extended)

### 7.4 Monitoring Configuration

#### Prometheus Configuration
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'patient-service'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8080']
```

#### Grafana Dashboard Configuration
```json
{
  "dashboard": {
    "id": null,
    "title": "Patient Service Metrics",
    "panels": [
      {
        "title": "API Response Times",
        "type": "graph",
        "datasource": "Prometheus",
        "targets": [
          {
            "expr": "http_server_requests_seconds_count{service=\"patient-service\"}"
          }
        ]
      }
    ]
  }
}
```

### 7.5 Load Balancer Configuration

#### NGINX Configuration
```nginx
upstream patient_service {
    least_conn;
    server patient-service-1:8080;
    server patient-service-2:8080;
    server patient-service-3:8080;
}

server {
    listen 80;
    server_name api.patient-service.com;

    location /api/v1/ {
        proxy_pass http://patient_service;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 7.6 Deployment Configurations

#### Docker Compose
```yaml
version: '3.8'

services:
  patient-service:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_HOST=mysql
      - REDIS_HOST=redis
    depends_on:
      - mysql
      - redis

  mysql:
    image: mysql:8.0
    environment:
      - MYSQL_ROOT_PASSWORD=root
      - MYSQL_DATABASE=patient_db
    volumes:
      - mysql-data:/var/lib/mysql

  redis:
    image: redis:6.2
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

volumes:
  mysql-data:
  redis-data:
```

#### Kubernetes Production Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: patient-service
  namespace: healthcare
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: patient-service
  template:
    metadata:
      labels:
        app: patient-service
    spec:
      containers:
      - name: patient-service
        image: patient-service:latest
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        readinessProbe:
          httpGet:
            path: /actuator/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 15
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "prod"
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: patient-service-config
              key: db-host
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: patient-service-secrets
              key: db-password
---
apiVersion: v1
kind: Service
metadata:
  name: patient-service
  namespace: healthcare
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
  selector:
    app: patient-service
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: patient-service-hpa
  namespace: healthcare
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: patient-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### 7.7 Backup and Disaster Recovery

#### Database Backup Configuration
```bash
#!/bin/bash
# backup-script.sh

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backup/patient-service"
DB_NAME="patient_db"

# Create backup
mysqldump -h ${DB_HOST} -u ${DB_USER} -p${DB_PASSWORD} ${DB_NAME} > ${BACKUP_DIR}/backup_${TIMESTAMP}.sql

# Compress backup
gzip ${BACKUP_DIR}/backup_${TIMESTAMP}.sql

# Upload to cloud storage
aws s3 cp ${BACKUP_DIR}/backup_${TIMESTAMP}.sql.gz s3://patient-service-backups/

# Clean up old backups (keep last 7 days)
find ${BACKUP_DIR} -name "backup_*.sql.gz" -mtime +7 -delete
```