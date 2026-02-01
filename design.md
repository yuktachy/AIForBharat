# AI-Based Lost Person Identification System - Alternative Design

## 1. Event-Driven Architecture Overview

### 1.1 System Architecture Philosophy
This alternative design adopts an event-driven, serverless-first architecture with emphasis on real-time processing, cost optimization, and horizontal scalability using cloud-native services.

```
┌─────────────────────────────────────────────────────────────────┐
│                    Client Layer                                 │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   React PWA     │   Mobile App    │    Admin Dashboard          │
│   (Next.js)     │   (React Native)│    (Vue.js)                 │
└─────────────────┴─────────────────┴─────────────────────────────┘
                                │
                    ┌───────────┴───────────┐
                    │    API Gateway        │
                    │   (AWS API Gateway)   │
                    └───────────┬───────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
┌───────┴───────┐    ┌─────────┴─────────┐    ┌────────┴────────┐
│  Event Bus     │    │   Lambda Functions │    │  GraphQL API    │
│ (EventBridge)  │    │   (Serverless)     │    │  (AppSync)      │
└───────┬───────┘    └─────────┬─────────┘    └────────┬────────┘
        │                      │                       │
        └──────────────────────┼───────────────────────┘
                               │
    ┌──────────────────────────┼──────────────────────────┐
    │                          │                          │
┌───┴────┐  ┌────────┐  ┌──────┴──────┐  ┌──────────┐  ┌─┴──────┐
│DynamoDB│  │   S3    │  │   ML/AI     │  │OpenSearch│  │  SQS   │
│        │  │(Images) │  │(SageMaker)  │  │          │  │(Queue) │
└────────┘  └─────────┘  └─────────────┘  └──────────┘  └────────┘
```

### 1.2 Core Design Principles
- **Event-First**: All system interactions generate events for loose coupling
- **Serverless-Native**: Minimize infrastructure management overhead
- **AI-Optimized**: Purpose-built ML pipeline with GPU acceleration
- **Cost-Effective**: Pay-per-use model with automatic scaling
- **Resilient**: Built-in fault tolerance and disaster recovery

## 2. Event-Driven Data Flow

### 2.1 Event Schema Design

```typescript
// Base Event Interface
interface BaseEvent {
  eventId: string;
  eventType: string;
  timestamp: string;
  source: string;
  version: string;
  correlationId?: string;
}

// Domain Events
interface PersonRegisteredEvent extends BaseEvent {
  eventType: 'person.registered';
  data: {
    personId: string;
    registeredBy: string;
    personalInfo: PersonalInfo;
    photos: PhotoMetadata[];
  };
}

interface PhotoProcessedEvent extends BaseEvent {
  eventType: 'photo.processed';
  data: {
    photoId: string;
    personId: string;
    faceEncodings: number[];
    ageProgression: AgeProgressionResult[];
    processingStatus: 'success' | 'failed';
  };
}

interface MatchFoundEvent extends BaseEvent {
  eventType: 'match.found';
  data: {
    matchId: string;
    missingPersonId: string;
    foundReportId: string;
    confidence: number;
    matchType: 'original' | 'age_progressed';
  };
}
```

### 2.2 Event Flow Patterns

```mermaid
graph TD
    A[User Upload] --> B[Photo.Uploaded Event]
    B --> C[Face Detection Lambda]
    C --> D[Photo.Processed Event]
    D --> E[Age Progression Lambda]
    E --> F[AgeProgression.Generated Event]
    F --> G[Matching Engine Lambda]
    G --> H[Match.Found Event]
    H --> I[Notification Lambda]
    I --> J[User Notification]
```

## 3. NoSQL Database Design (DynamoDB)

### 3.1 Single Table Design Pattern

```typescript
// Primary Table: LostPersonSystem
interface DynamoDBRecord {
  PK: string;        // Partition Key
  SK: string;        // Sort Key
  GSI1PK?: string;   // Global Secondary Index 1 PK
  GSI1SK?: string;   // Global Secondary Index 1 SK
  GSI2PK?: string;   // Global Secondary Index 2 PK
  GSI2SK?: string;   // Global Secondary Index 2 SK
  EntityType: string;
  CreatedAt: string;
  UpdatedAt: string;
  TTL?: number;      // Time to Live for temporary data
  [key: string]: any;
}

// Access Patterns
const AccessPatterns = {
  // Users
  getUserById: { PK: 'USER#${userId}', SK: 'PROFILE' },
  getUserByEmail: { GSI1PK: 'EMAIL#${email}', GSI1SK: 'USER' },
  
  // Missing Persons
  getMissingPerson: { PK: 'PERSON#${personId}', SK: 'METADATA' },
  getPersonPhotos: { PK: 'PERSON#${personId}', SK: 'PHOTO#${photoId}' },
  getActivePersons: { GSI1PK: 'STATUS#active', GSI1SK: 'PERSON#${timestamp}' },
  
  // Found Reports
  getFoundReport: { PK: 'FOUND#${reportId}', SK: 'METADATA' },
  getReportsByLocation: { GSI2PK: 'LOCATION#${location}', GSI2SK: 'FOUND#${timestamp}' },
  
  // Matches
  getMatch: { PK: 'MATCH#${matchId}', SK: 'METADATA' },
  getMatchesByPerson: { PK: 'PERSON#${personId}', SK: 'MATCH#${matchId}' },
  getMatchesByConfidence: { GSI1PK: 'CONFIDENCE#high', GSI1SK: 'MATCH#${timestamp}' }
};
```

### 3.2 Data Modeling Examples

```typescript
// Missing Person Record
const missingPersonRecord: DynamoDBRecord = {
  PK: 'PERSON#123e4567-e89b-12d3-a456-426614174000',
  SK: 'METADATA',
  GSI1PK: 'STATUS#active',
  GSI1SK: 'PERSON#2024-01-25T10:30:00Z',
  GSI2PK: 'REGISTERED_BY#user123',
  GSI2SK: 'PERSON#2024-01-25T10:30:00Z',
  EntityType: 'MissingPerson',
  Name: 'John Doe',
  AgeWhenMissing: 25,
  Gender: 'male',
  LastKnownLocation: 'Central Park, NYC',
  DateMissing: '2024-01-20',
  Status: 'active',
  RegisteredBy: 'user123',
  CreatedAt: '2024-01-25T10:30:00Z',
  UpdatedAt: '2024-01-25T10:30:00Z'
};

// Photo Record with Face Encoding
const photoRecord: DynamoDBRecord = {
  PK: 'PERSON#123e4567-e89b-12d3-a456-426614174000',
  SK: 'PHOTO#photo456',
  GSI1PK: 'PHOTO_TYPE#original',
  GSI1SK: 'PHOTO#2024-01-25T10:35:00Z',
  EntityType: 'Photo',
  PhotoId: 'photo456',
  S3Key: 'photos/person123/original/photo456.jpg',
  FaceEncoding: [0.123, -0.456, 0.789, ...], // 512-dimensional vector
  IsOriginal: true,
  IsAgeProgressed: false,
  AgeAtPhoto: 25,
  ProcessingStatus: 'completed',
  CreatedAt: '2024-01-25T10:35:00Z'
};
```

## 4. Serverless ML Pipeline Architecture

### 4.1 AWS SageMaker Integration

```python
# SageMaker Model Endpoints
class MLModelEndpoints:
    def __init__(self):
        self.face_detection_endpoint = 'face-detection-endpoint'
        self.face_encoding_endpoint = 'face-encoding-endpoint'
        self.age_progression_endpoint = 'age-progression-endpoint'
        self.similarity_endpoint = 'similarity-calculation-endpoint'
    
    async def detect_faces(self, image_s3_key: str) -> List[BoundingBox]:
        """Detect faces in uploaded image"""
        payload = {
            'image_s3_key': image_s3_key,
            'confidence_threshold': 0.8
        }
        
        response = await self.invoke_endpoint(
            self.face_detection_endpoint, 
            payload
        )
        
        return [BoundingBox(**face) for face in response['faces']]
    
    async def generate_face_encoding(self, face_crop_s3_key: str) -> List[float]:
        """Generate 512-dimensional face encoding"""
        payload = {'face_image_s3_key': face_crop_s3_key}
        
        response = await self.invoke_endpoint(
            self.face_encoding_endpoint,
            payload
        )
        
        return response['encoding']
    
    async def generate_age_progression(
        self, 
        face_s3_key: str, 
        current_age: int, 
        target_ages: List[int]
    ) -> List[str]:
        """Generate age-progressed images"""
        payload = {
            'face_image_s3_key': face_s3_key,
            'current_age': current_age,
            'target_ages': target_ages
        }
        
        response = await self.invoke_endpoint(
            self.age_progression_endpoint,
            payload
        )
        
        return response['generated_images_s3_keys']
```

### 4.2 Real-time Matching Engine

```python
# Lambda Function: Real-time Matching
import json
import boto3
import numpy as np
from typing import List, Dict, Tuple

class RealTimeMatchingEngine:
    def __init__(self):
        self.dynamodb = boto3.resource('dynamodb')
        self.opensearch = boto3.client('opensearchserverless')
        self.table = self.dynamodb.Table('LostPersonSystem')
        self.similarity_threshold = 0.75
        
    def lambda_handler(self, event, context):
        """Process found person report and find matches"""
        try:
            # Parse event
            found_report = json.loads(event['Records'][0]['body'])
            face_encoding = found_report['face_encoding']
            
            # Search for matches
            matches = self.find_matches(face_encoding)
            
            # Publish match events
            for match in matches:
                self.publish_match_event(match)
                
            return {
                'statusCode': 200,
                'body': json.dumps({
                    'matches_found': len(matches),
                    'high_confidence_matches': len([m for m in matches if m['confidence'] > 0.85])
                })
            }
            
        except Exception as e:
            print(f"Error processing match: {str(e)}")
            return {'statusCode': 500, 'body': json.dumps({'error': str(e)})}
    
    def find_matches(self, query_encoding: List[float]) -> List[Dict]:
        """Find similar faces using vector search"""
        matches = []
        
        # Search in OpenSearch for vector similarity
        search_body = {
            "query": {
                "knn": {
                    "face_encoding_vector": {
                        "vector": query_encoding,
                        "k": 50
                    }
                }
            },
            "_source": ["person_id", "photo_id", "is_age_progressed"],
            "size": 50
        }
        
        response = self.opensearch.search(
            index='face-encodings',
            body=search_body
        )
        
        for hit in response['hits']['hits']:
            similarity_score = hit['_score']
            
            if similarity_score >= self.similarity_threshold:
                matches.append({
                    'person_id': hit['_source']['person_id'],
                    'photo_id': hit['_source']['photo_id'],
                    'confidence': similarity_score,
                    'match_type': 'age_progressed' if hit['_source']['is_age_progressed'] else 'original'
                })
        
        return sorted(matches, key=lambda x: x['confidence'], reverse=True)
```

## 5. GraphQL API Design

### 5.1 Schema Definition

```graphql
# GraphQL Schema
type User {
  id: ID!
  email: String!
  role: UserRole!
  firstName: String
  lastName: String
  phone: String
  verified: Boolean!
  createdAt: AWSDateTime!
}

type MissingPerson {
  id: ID!
  name: String
  ageWhenMissing: Int
  gender: Gender
  lastKnownLocation: String
  dateMissing: AWSDate
  physicalDescription: String
  status: CaseStatus!
  photos: [Photo!]!
  matches: [Match!]!
  registeredBy: User!
  createdAt: AWSDateTime!
  updatedAt: AWSDateTime!
}

type Photo {
  id: ID!
  s3Key: String!
  isOriginal: Boolean!
  isAgeProgressed: Boolean!
  ageAtPhoto: Int
  faceEncoding: [Float!]
  processingStatus: ProcessingStatus!
  createdAt: AWSDateTime!
}

type FoundReport {
  id: ID!
  photoS3Key: String!
  locationFound: String
  approximateAge: Int
  conditionNotes: String
  faceEncoding: [Float!]
  status: ReportStatus!
  matches: [Match!]!
  reportedBy: User!
  createdAt: AWSDateTime!
}

type Match {
  id: ID!
  missingPerson: MissingPerson!
  foundReport: FoundReport!
  confidence: Float!
  matchType: MatchType!
  verified: Boolean!
  verifiedBy: User
  createdAt: AWSDateTime!
}

# Enums
enum UserRole {
  FAMILY
  CITIZEN
  POLICE
  ADMIN
}

enum Gender {
  MALE
  FEMALE
  OTHER
  UNKNOWN
}

enum CaseStatus {
  ACTIVE
  FOUND
  CLOSED
}

enum ProcessingStatus {
  PENDING
  PROCESSING
  COMPLETED
  FAILED
}

enum ReportStatus {
  PENDING
  MATCHED
  DISMISSED
}

enum MatchType {
  ORIGINAL
  AGE_PROGRESSED
}

# Queries
type Query {
  # User queries
  me: User
  
  # Missing person queries
  missingPersons(
    status: CaseStatus
    location: String
    ageRange: AgeRangeInput
    limit: Int
    nextToken: String
  ): MissingPersonConnection!
  
  missingPerson(id: ID!): MissingPerson
  
  # Found report queries
  foundReports(
    status: ReportStatus
    location: String
    limit: Int
    nextToken: String
  ): FoundReportConnection!
  
  foundReport(id: ID!): FoundReport
  
  # Match queries
  matches(
    minConfidence: Float
    verified: Boolean
    limit: Int
    nextToken: String
  ): MatchConnection!
  
  match(id: ID!): Match
}

# Mutations
type Mutation {
  # Authentication
  signUp(input: SignUpInput!): AuthPayload!
  signIn(input: SignInInput!): AuthPayload!
  
  # Missing person management
  registerMissingPerson(input: RegisterMissingPersonInput!): MissingPerson!
  updateMissingPerson(id: ID!, input: UpdateMissingPersonInput!): MissingPerson!
  uploadPersonPhoto(personId: ID!, photo: S3ObjectInput!): Photo!
  
  # Found report management
  submitFoundReport(input: SubmitFoundReportInput!): FoundReport!
  updateFoundReport(id: ID!, input: UpdateFoundReportInput!): FoundReport!
  
  # Match management
  verifyMatch(id: ID!, verified: Boolean!): Match!
  dismissMatch(id: ID!): Match!
}

# Subscriptions
type Subscription {
  # Real-time match notifications
  onMatchFound(userId: ID!): Match
    @aws_subscribe(mutations: ["verifyMatch"])
  
  # Case status updates
  onCaseStatusChanged(personId: ID!): MissingPerson
    @aws_subscribe(mutations: ["updateMissingPerson"])
  
  # New found reports in area
  onFoundReportInArea(location: String!): FoundReport
    @aws_subscribe(mutations: ["submitFoundReport"])
}
```

### 5.2 Resolver Implementation

```typescript
// AppSync Resolver (VTL Template)
// getMissingPersons resolver
{
  "version": "2018-05-29",
  "operation": "Query",
  "query": {
    "expression": "GSI1PK = :status",
    "expressionValues": {
      ":status": {
        "S": "STATUS#$ctx.args.status"
      }
    }
  },
  "index": "GSI1",
  "limit": $util.defaultIfNull($ctx.args.limit, 20),
  "nextToken": $util.toJson($util.defaultIfNullOrEmpty($ctx.args.nextToken, null)),
  "scanIndexForward": false
}

// JavaScript Resolver (AppSync JS)
export function request(ctx) {
  const { status, location, ageRange, limit, nextToken } = ctx.args;
  
  let filterExpression = '';
  let expressionValues = {};
  
  if (location) {
    filterExpression += 'contains(LastKnownLocation, :location)';
    expressionValues[':location'] = { S: location };
  }
  
  if (ageRange) {
    if (filterExpression) filterExpression += ' AND ';
    filterExpression += 'AgeWhenMissing BETWEEN :minAge AND :maxAge';
    expressionValues[':minAge'] = { N: ageRange.min.toString() };
    expressionValues[':maxAge'] = { N: ageRange.max.toString() };
  }
  
  return {
    operation: 'Query',
    query: {
      expression: 'GSI1PK = :status',
      expressionValues: {
        ':status': { S: `STATUS#${status}` },
        ...expressionValues
      },
      filterExpression: filterExpression || undefined
    },
    index: 'GSI1',
    limit: limit || 20,
    nextToken: nextToken,
    scanIndexForward: false
  };
}

export function response(ctx) {
  if (ctx.error) {
    util.error(ctx.error.message, ctx.error.type);
  }
  
  return {
    items: ctx.result.items.map(item => ({
      ...item,
      photos: [], // Will be resolved by photos resolver
      matches: []  // Will be resolved by matches resolver
    })),
    nextToken: ctx.result.nextToken
  };
}
```

## 6. Real-time Communication Architecture

### 6.1 WebSocket Implementation (API Gateway WebSocket)

```typescript
// WebSocket Connection Handler
export const connectHandler = async (event: APIGatewayProxyEvent) => {
  const connectionId = event.requestContext.connectionId!;
  const userId = getUserIdFromToken(event.headers.Authorization);
  
  // Store connection mapping
  await dynamodb.put({
    TableName: 'WebSocketConnections',
    Item: {
      ConnectionId: connectionId,
      UserId: userId,
      ConnectedAt: new Date().toISOString(),
      TTL: Math.floor(Date.now() / 1000) + 86400 // 24 hours
    }
  }).promise();
  
  return { statusCode: 200, body: 'Connected' };
};

// Message Broadcasting
export const broadcastMatch = async (matchEvent: MatchFoundEvent) => {
  const { missingPersonId, foundReportId, confidence } = matchEvent.data;
  
  // Get all relevant users (family, police in area)
  const relevantUsers = await getRelevantUsers(missingPersonId);
  
  // Get their active connections
  const connections = await getActiveConnections(relevantUsers);
  
  // Broadcast to all connections
  const apiGateway = new AWS.ApiGatewayManagementApi({
    endpoint: process.env.WEBSOCKET_ENDPOINT
  });
  
  const message = {
    type: 'MATCH_FOUND',
    data: {
      matchId: matchEvent.data.matchId,
      confidence,
      timestamp: matchEvent.timestamp
    }
  };
  
  await Promise.all(
    connections.map(async (connection) => {
      try {
        await apiGateway.postToConnection({
          ConnectionId: connection.ConnectionId,
          Data: JSON.stringify(message)
        }).promise();
      } catch (error) {
        if (error.statusCode === 410) {
          // Connection is stale, remove it
          await removeStaleConnection(connection.ConnectionId);
        }
      }
    })
  );
};
```

### 6.2 Push Notification System

```typescript
// Multi-platform Push Notifications
class PushNotificationService {
  private sns: AWS.SNS;
  private fcm: admin.messaging.Messaging;
  
  constructor() {
    this.sns = new AWS.SNS();
    this.fcm = admin.messaging();
  }
  
  async sendMatchNotification(userId: string, matchData: MatchData) {
    const user = await this.getUserById(userId);
    
    const notification = {
      title: 'Potential Match Found!',
      body: `A ${Math.round(matchData.confidence * 100)}% match has been found for your missing person case.`,
      data: {
        type: 'MATCH_FOUND',
        matchId: matchData.matchId,
        confidence: matchData.confidence.toString()
      }
    };
    
    // Send to all user's devices
    const promises = [];
    
    // iOS Push (APNs via SNS)
    if (user.iosDeviceTokens?.length) {
      promises.push(this.sendAPNsNotification(user.iosDeviceTokens, notification));
    }
    
    // Android Push (FCM)
    if (user.androidDeviceTokens?.length) {
      promises.push(this.sendFCMNotification(user.androidDeviceTokens, notification));
    }
    
    // Web Push
    if (user.webPushSubscriptions?.length) {
      promises.push(this.sendWebPushNotification(user.webPushSubscriptions, notification));
    }
    
    // SMS Fallback
    if (user.phone && user.smsNotificationsEnabled) {
      promises.push(this.sendSMSNotification(user.phone, notification));
    }
    
    // Email Fallback
    if (user.email && user.emailNotificationsEnabled) {
      promises.push(this.sendEmailNotification(user.email, notification));
    }
    
    await Promise.allSettled(promises);
  }
  
  private async sendFCMNotification(tokens: string[], notification: any) {
    const message = {
      notification: {
        title: notification.title,
        body: notification.body
      },
      data: notification.data,
      tokens
    };
    
    const response = await this.fcm.sendMulticast(message);
    
    // Handle failed tokens
    if (response.failureCount > 0) {
      const failedTokens = response.responses
        .map((resp, idx) => resp.success ? null : tokens[idx])
        .filter(token => token !== null);
      
      await this.removeInvalidTokens(failedTokens);
    }
  }
}
```

## 7. Security & Privacy Implementation

### 7.1 Zero-Trust Security Model

```typescript
// JWT Token Validation with Fine-grained Permissions
interface JWTPayload {
  sub: string; // User ID
  email: string;
  role: UserRole;
  permissions: Permission[];
  iat: number;
  exp: number;
  aud: string;
  iss: string;
}

interface Permission {
  resource: string;
  actions: string[];
  conditions?: Record<string, any>;
}

class AuthorizationService {
  validatePermission(
    userPermissions: Permission[],
    requiredResource: string,
    requiredAction: string,
    context: Record<string, any> = {}
  ): boolean {
    return userPermissions.some(permission => {
      // Check resource match
      if (!this.matchesResource(permission.resource, requiredResource)) {
        return false;
      }
      
      // Check action match
      if (!permission.actions.includes(requiredAction)) {
        return false;
      }
      
      // Check conditions
      if (permission.conditions) {
        return this.evaluateConditions(permission.conditions, context);
      }
      
      return true;
    });
  }
  
  private evaluateConditions(
    conditions: Record<string, any>,
    context: Record<string, any>
  ): boolean {
    // Example: Only allow access to own resources
    if (conditions.ownResource && context.resourceOwnerId !== context.userId) {
      return false;
    }
    
    // Example: Location-based access
    if (conditions.location && !this.isInAllowedLocation(context.userLocation, conditions.location)) {
      return false;
    }
    
    return true;
  }
}
```

### 7.2 Data Encryption Strategy

```typescript
// Field-level Encryption for Sensitive Data
class EncryptionService {
  private kms: AWS.KMS;
  private dataKeyCache: Map<string, Buffer> = new Map();
  
  constructor() {
    this.kms = new AWS.KMS();
  }
  
  async encryptSensitiveFields(data: any, keyId: string): Promise<any> {
    const sensitiveFields = ['name', 'phone', 'email', 'physicalDescription'];
    const encrypted = { ...data };
    
    for (const field of sensitiveFields) {
      if (data[field]) {
        encrypted[field] = await this.encryptField(data[field], keyId);
        encrypted[`${field}_encrypted`] = true;
      }
    }
    
    return encrypted;
  }
  
  async encryptFaceEncoding(encoding: number[], keyId: string): Promise<string> {
    // Convert to binary format for efficient storage
    const buffer = Buffer.from(new Float32Array(encoding).buffer);
    
    // Encrypt the binary data
    const encryptedBuffer = await this.encryptBuffer(buffer, keyId);
    
    // Return as base64 string
    return encryptedBuffer.toString('base64');
  }
  
  private async encryptBuffer(data: Buffer, keyId: string): Promise<Buffer> {
    const dataKey = await this.getOrCreateDataKey(keyId);
    
    const cipher = crypto.createCipher('aes-256-gcm', dataKey);
    const encrypted = Buffer.concat([
      cipher.update(data),
      cipher.final()
    ]);
    
    const authTag = cipher.getAuthTag();
    
    // Prepend auth tag to encrypted data
    return Buffer.concat([authTag, encrypted]);
  }
  
  private async getOrCreateDataKey(keyId: string): Promise<Buffer> {
    if (this.dataKeyCache.has(keyId)) {
      return this.dataKeyCache.get(keyId)!;
    }
    
    const result = await this.kms.generateDataKey({
      KeyId: keyId,
      KeySpec: 'AES_256'
    }).promise();
    
    const dataKey = result.Plaintext as Buffer;
    this.dataKeyCache.set(keyId, dataKey);
    
    // Cache for 1 hour
    setTimeout(() => {
      this.dataKeyCache.delete(keyId);
    }, 3600000);
    
    return dataKey;
  }
}
```

## 8. Monitoring & Observability

### 8.1 Distributed Tracing

```typescript
// AWS X-Ray Integration
import AWSXRay from 'aws-xray-sdk-core';

class TracingService {
  static traceAsyncFunction<T>(
    name: string,
    fn: () => Promise<T>,
    metadata?: Record<string, any>
  ): Promise<T> {
    return new Promise((resolve, reject) => {
      const segment = AWSXRay.getSegment();
      const subsegment = segment?.addNewSubsegment(name);
      
      if (metadata && subsegment) {
        subsegment.addMetadata('custom', metadata);
      }
      
      fn()
        .then(result => {
          subsegment?.close();
          resolve(result);
        })
        .catch(error => {
          if (subsegment) {
            subsegment.addError(error);
            subsegment.close();
          }
          reject(error);
        });
    });
  }
  
  static addCustomMetrics(metrics: Record<string, number>) {
    const segment = AWSXRay.getSegment();
    if (segment) {
      Object.entries(metrics).forEach(([key, value]) => {
        segment.addAnnotation(key, value);
      });
    }
  }
}

// Usage in Lambda functions
export const processPhotoHandler = async (event: any) => {
  return TracingService.traceAsyncFunction(
    'process-photo',
    async () => {
      const startTime = Date.now();
      
      // Process photo
      const result = await processPhoto(event.photoS3Key);
      
      // Add custom metrics
      TracingService.addCustomMetrics({
        'processing_time_ms': Date.now() - startTime,
        'faces_detected': result.faces.length,
        'confidence_score': result.averageConfidence
      });
      
      return result;
    },
    {
      photoS3Key: event.photoS3Key,
      userId: event.userId
    }
  );
};
```

### 8.2 Custom CloudWatch Metrics

```typescript
// Business Metrics Collection
class MetricsCollector {
  private cloudWatch: AWS.CloudWatch;
  
  constructor() {
    this.cloudWatch = new AWS.CloudWatch();
  }
  
  async recordMatchAccuracy(actualMatch: boolean, predictedConfidence: number) {
    const metrics = [
      {
        MetricName: 'MatchAccuracy',
        Value: actualMatch ? 1 : 0,
        Unit: 'Count',
        Dimensions: [
          {
            Name: 'ConfidenceRange',
            Value: this.getConfidenceRange(predictedConfidence)
          }
        ]
      },
      {
        MetricName: 'PredictionConfidence',
        Value: predictedConfidence,
        Unit: 'None'
      }
    ];
    
    await this.publishMetrics('LostPersonSystem/ML', metrics);
  }
  
  async recordUserEngagement(userId: string, action: string) {
    const metrics = [
      {
        MetricName: 'UserAction',
        Value: 1,
        Unit: 'Count',
        Dimensions: [
          {
            Name: 'Action',
            Value: action
          },
          {
            Name: 'UserType',
            Value: await this.getUserType(userId)
          }
        ]
      }
    ];
    
    await this.publishMetrics('LostPersonSystem/Engagement', metrics);
  }
  
  private async publishMetrics(namespace: string, metrics: any[]) {
    await this.cloudWatch.putMetricData({
      Namespace: namespace,
      MetricData: metrics.map(metric => ({
        ...metric,
        Timestamp: new Date()
      }))
    }).promise();
  }
  
  private getConfidenceRange(confidence: number): string {
    if (confidence >= 0.9) return 'VeryHigh';
    if (confidence >= 0.8) return 'High';
    if (confidence >= 0.7) return 'Medium';
    return 'Low';
  }
}
```

## 9. Cost Optimization Strategies

### 9.1 Intelligent Scaling

```typescript
// Auto-scaling based on usage patterns
class CostOptimizationService {
  async optimizeMLInference() {
    const currentHour = new Date().getHours();
    const currentDay = new Date().getDay();
    
    // Scale down during low-usage hours (2 AM - 6 AM)
    if (currentHour >= 2 && currentHour <= 6) {
      await this.scaleDownMLEndpoints();
    }
    
    // Scale up during peak hours (6 PM - 10 PM)
    if (currentHour >= 18 && currentHour <= 22) {
      await this.scaleUpMLEndpoints();
    }
    
    // Weekend scaling adjustments
    if (currentDay === 0 || currentDay === 6) {
      await this.applyWeekendScaling();
    }
  }
  
  async implementSpotInstanceStrategy() {
    // Use Spot instances for batch processing
    const batchJobs = await this.getPendingBatchJobs();
    
    if (batchJobs.length > 10) {
      await this.launchSpotInstancesForBatch(batchJobs);
    }
  }
  
  async optimizeStorageCosts() {
    // Move old images to cheaper storage classes
    const oldImages = await this.getImagesOlderThan(90); // 90 days
    
    for (const image of oldImages) {
      await this.moveToInfrequentAccess(image.s3Key);
    }
    
    // Archive resolved cases
    const resolvedCases = await this.getResolvedCasesOlderThan(365); // 1 year
    
    for (const case_ of resolvedCases) {
      await this.archiveCase(case_.id);
    }
  }
}
```

### 9.2 Resource Usage Analytics

```typescript
// Cost tracking and optimization recommendations
class CostAnalyticsService {
  async generateCostReport(): Promise<CostReport> {
    const services = [
      'Lambda',
      'DynamoDB',
      'S3',
      'SageMaker',
      'API Gateway',
      'CloudFront',
      'OpenSearch'
    ];
    
    const costs = await Promise.all(
      services.map(service => this.getServiceCost(service))
    );
    
    const recommendations = await this.generateOptimizationRecommendations(costs);
    
    return {
      totalMonthlyCost: costs.reduce((sum, cost) => sum + cost.amount, 0),
      serviceBreakdown: costs,
      recommendations,
      projectedSavings: recommendations.reduce((sum, rec) => sum + rec.potentialSavings, 0)
    };
  }
  
  private async generateOptimizationRecommendations(costs: ServiceCost[]): Promise<Recommendation[]> {
    const recommendations: Recommendation[] = [];
    
    // Lambda optimization
    const lambdaCost = costs.find(c => c.service === 'Lambda');
    if (lambdaCost && lambdaCost.amount > 100) {
      recommendations.push({
        service: 'Lambda',
        type: 'Memory Optimization',
        description: 'Consider optimizing Lambda memory allocation based on actual usage',
        potentialSavings: lambdaCost.amount * 0.15,
        implementation: 'Use AWS Lambda Power Tuning tool'
      });
    }
    
    // DynamoDB optimization
    const dynamoDBCost = costs.find(c => c.service === 'DynamoDB');
    if (dynamoDBCost && dynamoDBCost.amount > 200) {
      recommendations.push({
        service: 'DynamoDB',
        type: 'Capacity Mode',
        description: 'Consider switching to On-Demand pricing for variable workloads',
        potentialSavings: dynamoDBCost.amount * 0.25,
        implementation: 'Analyze traffic patterns and switch capacity mode'
      });
    }
    
    return recommendations;
  }
}
```

This alternative design provides a modern, event-driven, serverless-first architecture that emphasizes cost efficiency, real-time processing, and scalability while maintaining the core functionality of the lost person identification system.