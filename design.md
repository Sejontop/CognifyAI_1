# Cognify AI - Design Document

## System Architecture Overview

Cognify AI implements a modern, cloud-native architecture leveraging AWS services to deliver a scalable, secure, and intelligent personalized learning platform. The system follows microservices principles with event-driven communication and serverless computing where appropriate.

## High-Level Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   React/Next.js │    │   Amazon CloudFront │    │   AWS WAF       │
│   Frontend      │◄──►│   CDN              │◄──►│   Security      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │
         ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Application   │    │   Amazon Cognito │    │   AWS Lambda    │
│   Load Balancer │◄──►│   Authentication │◄──►│   Functions     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │
         ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   API Gateway   │    │   Amazon S3      │    │   AWS Textract  │
│   REST APIs     │◄──►│   File Storage   │◄──►│   OCR Service   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │
         ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Amazon RDS    │    │   Amazon Bedrock │    │   OpenSearch    │
│   PostgreSQL    │◄──►│   AI/ML Models   │◄──►│   Vector Store  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## Component Architecture

### 1. Frontend Layer (React + Next.js)

#### 1.1 Component Structure
```
src/
├── components/
│   ├── auth/
│   │   ├── LoginForm.tsx
│   │   ├── RegisterForm.tsx
│   │   └── ProtectedRoute.tsx
│   ├── upload/
│   │   ├── FileUploader.tsx
│   │   ├── ProgressIndicator.tsx
│   │   └── FilePreview.tsx
│   ├── chat/
│   │   ├── ChatInterface.tsx
│   │   ├── MessageBubble.tsx
│   │   └── InputBox.tsx
│   ├── dashboard/
│   │   ├── Analytics.tsx
│   │   ├── ContentLibrary.tsx
│   │   └── LearningProgress.tsx
│   └── common/
│       ├── Layout.tsx
│       ├── Navigation.tsx
│       └── LoadingSpinner.tsx
├── pages/
│   ├── api/
│   ├── auth/
│   ├── dashboard/
│   ├── chat/
│   └── upload/
├── hooks/
│   ├── useAuth.ts
│   ├── useUpload.ts
│   ├── useChat.ts
│   └── useAnalytics.ts
├── services/
│   ├── api.ts
│   ├── auth.ts
│   └── storage.ts
└── utils/
    ├── constants.ts
    ├── helpers.ts
    └── types.ts
```

#### 1.2 State Management
- **Context API**: Global state for authentication and user preferences
- **React Query**: Server state management and caching
- **Local Storage**: Offline capability and user preferences
- **Session Storage**: Temporary data and form state

### 2. Backend Services Architecture

#### 2.1 API Gateway Configuration
```yaml
Resources:
  CognifyAPI:
    Type: AWS::ApiGateway::RestApi
    Properties:
      Name: cognify-ai-api
      EndpointConfiguration:
        Types:
          - REGIONAL
      Policy:
        Statement:
          - Effect: Allow
            Principal: "*"
            Action: execute-api:Invoke
            Resource: "*"
            Condition:
              IpAddress:
                aws:SourceIp: 
                  - "0.0.0.0/0"
```

#### 2.2 Lambda Functions
```
lambda-functions/
├── auth/
│   ├── login/
│   ├── register/
│   └── refresh-token/
├── content/
│   ├── upload/
│   ├── process/
│   ├── search/
│   └── delete/
├── chat/
│   ├── message/
│   ├── context-retrieval/
│   └── response-generation/
└── analytics/
    ├── track-usage/
    ├── generate-reports/
    └── user-insights/
```

### 3. Data Architecture

#### 3.1 PostgreSQL Schema (Amazon RDS)
```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cognito_id VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    learning_preferences JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Documents table
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    file_type VARCHAR(50) NOT NULL,
    file_size BIGINT NOT NULL,
    s3_key VARCHAR(500) NOT NULL,
    processing_status VARCHAR(50) DEFAULT 'pending',
    extracted_text TEXT,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Content chunks table
CREATE TABLE content_chunks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
    chunk_text TEXT NOT NULL,
    chunk_index INTEGER NOT NULL,
    vector_id VARCHAR(255),
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Chat sessions table
CREATE TABLE chat_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255),
    context_documents UUID[],
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Chat messages table
CREATE TABLE chat_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES chat_sessions(id) ON DELETE CASCADE,
    role VARCHAR(20) NOT NULL, -- 'user' or 'assistant'
    content TEXT NOT NULL,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Learning analytics table
CREATE TABLE learning_analytics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    session_id UUID REFERENCES chat_sessions(id),
    event_type VARCHAR(100) NOT NULL,
    event_data JSONB,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 3.2 OpenSearch Index Structure
```json
{
  "mappings": {
    "properties": {
      "document_id": { "type": "keyword" },
      "user_id": { "type": "keyword" },
      "chunk_id": { "type": "keyword" },
      "content": { "type": "text" },
      "vector_embedding": {
        "type": "dense_vector",
        "dims": 1536
      },
      "metadata": {
        "properties": {
          "title": { "type": "text" },
          "subject": { "type": "keyword" },
          "tags": { "type": "keyword" },
          "difficulty_level": { "type": "integer" },
          "content_type": { "type": "keyword" }
        }
      },
      "created_at": { "type": "date" }
    }
  }
}
```

## Data Flow Diagrams

### 1. Document Upload and Processing Flow
```
User Upload → S3 Storage → Lambda Trigger → Textract Processing → 
Text Extraction → Bedrock Embedding → OpenSearch Indexing → 
Database Update → User Notification
```

### 2. RAG-Based Chat Flow
```
User Query → Query Embedding (Bedrock) → Vector Search (OpenSearch) → 
Context Retrieval → Prompt Construction → LLM Generation (Bedrock) → 
Response Formatting → User Interface → Analytics Tracking
```

### 3. Authentication Flow
```
User Login → Cognito Authentication → JWT Token → API Gateway → 
Lambda Authorization → Database Query → User Session → Frontend State
```

## RAG Implementation Details

### 1. Document Processing Pipeline
```typescript
interface DocumentProcessor {
  async processDocument(file: File): Promise<ProcessedDocument> {
    // 1. Upload to S3
    const s3Key = await this.uploadToS3(file);
    
    // 2. Extract text using Textract
    const extractedText = await this.extractText(s3Key);
    
    // 3. Chunk text for optimal embedding
    const chunks = await this.chunkText(extractedText);
    
    // 4. Generate embeddings using Bedrock
    const embeddings = await this.generateEmbeddings(chunks);
    
    // 5. Index in OpenSearch
    await this.indexContent(chunks, embeddings);
    
    // 6. Update database
    return await this.updateDatabase(file, chunks);
  }
}
```

### 2. Context Retrieval System
```typescript
interface ContextRetriever {
  async retrieveContext(query: string, userId: string): Promise<Context[]> {
    // 1. Generate query embedding
    const queryEmbedding = await this.embedQuery(query);
    
    // 2. Perform vector search
    const searchResults = await this.vectorSearch(queryEmbedding, userId);
    
    // 3. Re-rank results based on relevance
    const rankedResults = await this.reRankResults(searchResults, query);
    
    // 4. Extract and format context
    return this.formatContext(rankedResults);
  }
}
```

### 3. Response Generation
```typescript
interface ResponseGenerator {
  async generateResponse(query: string, context: Context[]): Promise<string> {
    // 1. Construct prompt with context
    const prompt = this.constructPrompt(query, context);
    
    // 2. Call Bedrock LLM
    const response = await this.callBedrock(prompt);
    
    // 3. Post-process response
    return this.postProcessResponse(response);
  }
  
  private constructPrompt(query: string, context: Context[]): string {
    return `
      Context: ${context.map(c => c.content).join('\n\n')}
      
      Question: ${query}
      
      Instructions: Provide a helpful, accurate response based on the context above.
      If the context doesn't contain relevant information, say so clearly.
    `;
  }
}
```

## Security Architecture

### 1. Authentication & Authorization
```typescript
// Cognito User Pool Configuration
const userPool = new CognitoUserPool({
  UserPoolId: process.env.COGNITO_USER_POOL_ID,
  ClientId: process.env.COGNITO_CLIENT_ID,
  region: 'us-east-1',
  authenticationFlowType: 'USER_SRP_AUTH',
  mfaConfiguration: 'OPTIONAL',
  passwordPolicy: {
    minimumLength: 8,
    requireUppercase: true,
    requireLowercase: true,
    requireNumbers: true,
    requireSymbols: true
  }
});

// JWT Token Validation
const validateToken = async (token: string): Promise<CognitoUser> => {
  const decoded = jwt.verify(token, jwksClient.getSigningKey);
  return decoded as CognitoUser;
};
```

### 2. Data Encryption
```yaml
# S3 Bucket Encryption
S3Bucket:
  Type: AWS::S3::Bucket
  Properties:
    BucketEncryption:
      ServerSideEncryptionConfiguration:
        - ServerSideEncryptionByDefault:
            SSEAlgorithm: aws:kms
            KMSMasterKeyID: !Ref S3KMSKey
    PublicAccessBlockConfiguration:
      BlockPublicAcls: true
      BlockPublicPolicy: true
      IgnorePublicAcls: true
      RestrictPublicBuckets: true

# RDS Encryption
RDSInstance:
  Type: AWS::RDS::DBInstance
  Properties:
    StorageEncrypted: true
    KmsKeyId: !Ref RDSKMSKey
```

### 3. API Security
```typescript
// Rate Limiting
const rateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP'
});

// Input Validation
const validateInput = (schema: Joi.Schema) => {
  return (req: Request, res: Response, next: NextFunction) => {
    const { error } = schema.validate(req.body);
    if (error) {
      return res.status(400).json({ error: error.details[0].message });
    }
    next();
  };
};
```

## Scalability Design

### 1. Auto Scaling Configuration
```yaml
# Lambda Auto Scaling
LambdaFunction:
  Type: AWS::Lambda::Function
  Properties:
    ReservedConcurrencyLimit: 100
    ProvisionedConcurrencyConfig:
      ProvisionedConcurrencyExecutions: 10

# RDS Auto Scaling
RDSCluster:
  Type: AWS::RDS::DBCluster
  Properties:
    Engine: aurora-postgresql
    EngineMode: provisioned
    ScalingConfiguration:
      AutoPause: true
      MinCapacity: 2
      MaxCapacity: 16
      SecondsUntilAutoPause: 300
```

### 2. Caching Strategy
```typescript
// Redis Cache Configuration
const redisClient = new Redis({
  host: process.env.REDIS_ENDPOINT,
  port: 6379,
  retryDelayOnFailover: 100,
  maxRetriesPerRequest: 3
});

// Cache Implementation
class CacheService {
  async get(key: string): Promise<any> {
    const cached = await redisClient.get(key);
    return cached ? JSON.parse(cached) : null;
  }
  
  async set(key: string, value: any, ttl: number = 3600): Promise<void> {
    await redisClient.setex(key, ttl, JSON.stringify(value));
  }
}
```

### 3. Database Optimization
```sql
-- Indexes for performance
CREATE INDEX idx_documents_user_id ON documents(user_id);
CREATE INDEX idx_content_chunks_document_id ON content_chunks(document_id);
CREATE INDEX idx_chat_messages_session_id ON chat_messages(session_id);
CREATE INDEX idx_learning_analytics_user_timestamp ON learning_analytics(user_id, timestamp);

-- Partitioning for large tables
CREATE TABLE chat_messages_2024 PARTITION OF chat_messages
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
```

## Monitoring and Observability

### 1. CloudWatch Configuration
```yaml
# Custom Metrics
CustomMetrics:
  - MetricName: DocumentProcessingTime
    Namespace: CognifyAI/Processing
    Dimensions:
      - Name: FileType
        Value: !Ref FileType
  
  - MetricName: ChatResponseTime
    Namespace: CognifyAI/Chat
    Dimensions:
      - Name: ModelType
        Value: !Ref BedrockModel

# Alarms
HighErrorRateAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: CognifyAI-HighErrorRate
    MetricName: Errors
    Threshold: 10
    ComparisonOperator: GreaterThanThreshold
    EvaluationPeriods: 2
```

### 2. Logging Strategy
```typescript
// Structured Logging
const logger = winston.createLogger({
  level: 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.CloudWatchLogs({
      logGroupName: '/aws/lambda/cognify-ai',
      logStreamName: () => {
        const date = new Date().toISOString().split('T')[0];
        return `${date}-${process.env.AWS_LAMBDA_FUNCTION_VERSION}`;
      }
    })
  ]
});
```

## Deployment Architecture

### 1. Infrastructure as Code (AWS CDK)
```typescript
export class CognifyAIStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);

    // VPC
    const vpc = new Vpc(this, 'CognifyVPC', {
      maxAzs: 2,
      natGateways: 1
    });

    // RDS
    const database = new DatabaseCluster(this, 'CognifyDB', {
      engine: DatabaseClusterEngine.auroraPostgres({
        version: AuroraPostgresEngineVersion.VER_13_7
      }),
      instanceProps: {
        instanceType: InstanceType.of(InstanceClass.R5, InstanceSize.LARGE),
        vpc
      }
    });

    // Lambda Functions
    const apiLambda = new Function(this, 'APILambda', {
      runtime: Runtime.NODEJS_18_X,
      handler: 'index.handler',
      code: Code.fromAsset('lambda'),
      environment: {
        DATABASE_URL: database.clusterEndpoint.socketAddress
      }
    });

    // API Gateway
    const api = new RestApi(this, 'CognifyAPI', {
      restApiName: 'Cognify AI API',
      description: 'API for Cognify AI platform'
    });
  }
}
```

### 2. CI/CD Pipeline
```yaml
# buildspec.yml
version: 0.2
phases:
  pre_build:
    commands:
      - echo Logging in to Amazon ECR...
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
  build:
    commands:
      - echo Build started on `date`
      - npm install
      - npm run build
      - npm run test
      - docker build -t $IMAGE_REPO_NAME:$IMAGE_TAG .
      - docker tag $IMAGE_REPO_NAME:$IMAGE_TAG $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME:$IMAGE_TAG
  post_build:
    commands:
      - echo Build completed on `date`
      - docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME:$IMAGE_TAG
```

## Performance Optimization

### 1. Frontend Optimization
```typescript
// Code Splitting
const ChatInterface = lazy(() => import('./components/ChatInterface'));
const Dashboard = lazy(() => import('./components/Dashboard'));

// Image Optimization
const optimizedImageLoader = ({ src, width, quality }) => {
  return `https://d1234567890.cloudfront.net/${src}?w=${width}&q=${quality || 75}`;
};

// Service Worker for Caching
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js');
}
```

### 2. Backend Optimization
```typescript
// Connection Pooling
const pool = new Pool({
  host: process.env.DB_HOST,
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  port: 5432,
  max: 20,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000
});

// Query Optimization
const getDocumentsByUser = async (userId: string) => {
  const query = `
    SELECT d.*, COUNT(cc.id) as chunk_count
    FROM documents d
    LEFT JOIN content_chunks cc ON d.id = cc.document_id
    WHERE d.user_id = $1
    GROUP BY d.id
    ORDER BY d.created_at DESC
    LIMIT 50
  `;
  return await pool.query(query, [userId]);
};
```

This design document provides a comprehensive blueprint for building Cognify AI as a production-ready, scalable AWS-based personalized learning platform with robust RAG capabilities.