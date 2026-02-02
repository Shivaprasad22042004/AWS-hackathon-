# Design Document: ASKQUESTIONS! Real-Time Knowledge OS

## Overview

ASKQUESTIONS! is a Human-Centered AI system designed as a real-time knowledge operating system for educational environments. The system processes incoming questions from participants, performs semantic analysis and clustering, filters content based on curriculum relevance, and provides instructors with organized, actionable insights while maintaining full human control over the learning process.

The architecture follows a modular monolith pattern with Clean Architecture principles, ensuring separation of concerns while maintaining deployment simplicity. The system leverages modern web technologies including React 19+ with Vite, FastAPI with async patterns, Socket.IO for real-time communication, and advanced AI components including Sentence Transformers and FAISS for semantic processing.

Key design principles include:
- **Human-Centered AI**: AI assists but never replaces human judgment
- **Real-Time Performance**: Sub-200ms response times for critical operations
- **Semantic Intelligence**: Advanced NLP for question understanding and clustering
- **Scalable Architecture**: Support for 500+ concurrent participants per session
- **Data Preservation**: All questions preserved, even when filtered as noise

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React 19+ UI]
        WS[Socket.IO Client]
    end
    
    subgraph "API Gateway"
        FP[FastAPI Server]
        SIO[Socket.IO Server]
    end
    
    subgraph "Core Services"
        QS[Question Service]
        CS[Clustering Service]
        RS[Relevance Service]
        SS[Session Service]
        AS[Artifact Service]
    end
    
    subgraph "AI/ML Layer"
        ST[Sentence Transformers]
        FAISS[FAISS Vector Store]
        IC[Incremental Clustering]
    end
    
    subgraph "Data Layer"
        MONGO[(MongoDB)]
        CACHE[Vector Cache]
        FILES[File Storage]
    end
    
    UI --> FP
    WS <--> SIO
    SIO --> QS
    FP --> SS
    FP --> AS
    
    QS --> CS
    QS --> RS
    CS --> ST
    CS --> FAISS
    CS --> IC
    RS --> ST
    
    QS --> MONGO
    CS --> CACHE
    RS --> MONGO
    SS --> MONGO
    AS --> FILES
```

### Clean Architecture Layers

The system implements Clean Architecture with the following layers:

1. **Presentation Layer**: React frontend and FastAPI endpoints
2. **Application Layer**: Use cases and orchestration logic
3. **Domain Layer**: Core business entities and rules
4. **Infrastructure Layer**: External services, databases, and AI models

### Technology Stack

- **Frontend**: React 19+ with Vite, TailwindCSS v4 with Shadcn UI, Socket.IO client
- **Backend**: FastAPI with async/await, Python 3.9+, Motor for async MongoDB
- **Real-Time**: Socket.IO for bidirectional communication (upgrade from HTTP polling)
- **AI/ML**: Sentence Transformers (MiniLM, MPNet models), FAISS for vector similarity, scikit-learn for clustering
- **Database**: MongoDB Atlas/Local for document storage and metadata
- **Vector Storage**: FAISS binary indices with JSON metadata files on local filesystem
- **PDF Processing**: pypdf for curriculum document parsing
- **Report Generation**: ReportLab/WeasyPrint for PDF artifact creation

## Components and Interfaces

### Core Domain Entities

```python
# Domain Models
class Question:
    id: str
    session_id: str
    content: str
    participant_id: str
    timestamp: datetime
    embedding: Optional[List[float]]
    cluster_id: Optional[str]
    relevance_score: float
    status: QuestionStatus
    flagged: bool

class QuestionCluster:
    id: str
    session_id: str
    representative_question: Question
    questions: List[Question]
    centroid: List[float]
    created_at: datetime
    updated_at: datetime

class Session:
    id: str
    name: str
    instructor_id: str
    access_code: str
    curriculum_context: Optional[CurriculumContext]
    status: SessionStatus
    created_at: datetime
    participants: List[str]

class CurriculumContext:
    id: str
    session_id: str
    documents: List[Document]
    embeddings: List[List[float]]
    processed_at: datetime
```

### Service Interfaces

```python
# Core Service Interfaces
class QuestionService:
    async def submit_question(self, question: Question) -> Question
    async def get_questions_by_session(self, session_id: str) -> List[Question]
    async def update_question_status(self, question_id: str, status: QuestionStatus) -> Question
    async def flag_question(self, question_id: str) -> Question

class ClusteringService:
    async def assign_to_cluster(self, question: Question) -> QuestionCluster
    async def get_clusters_by_session(self, session_id: str) -> List[QuestionCluster]
    async def update_cluster_incrementally(self, question: Question) -> QuestionCluster

class RelevanceService:
    async def calculate_relevance(self, question: Question, context: CurriculumContext) -> float
    async def filter_by_relevance(self, questions: List[Question], threshold: float) -> Tuple[List[Question], List[Question]]

class SessionService:
    async def create_session(self, session_data: SessionCreateRequest) -> Session
    async def join_session(self, access_code: str, participant_id: str) -> Session
    async def upload_curriculum(self, session_id: str, files: List[UploadFile]) -> CurriculumContext
```

### Real-Time Communication Interface

```python
# Socket.IO Event Handlers
class SocketIOHandler:
    async def on_connect(self, sid: str, environ: dict) -> None
    async def on_disconnect(self, sid: str) -> None
    async def on_join_session(self, sid: str, data: dict) -> None
    async def on_submit_question(self, sid: str, data: dict) -> None
    async def on_update_question_status(self, sid: str, data: dict) -> None
    async def on_flag_question(self, sid: str, data: dict) -> None

# Real-time Events
EVENTS = {
    'question_submitted': 'question_submitted',
    'question_clustered': 'question_clustered',
    'question_status_updated': 'question_status_updated',
    'cluster_updated': 'cluster_updated',
    'session_stats_updated': 'session_stats_updated'
}
```

## Data Models

### MongoDB Collections

```javascript
// Events Collection (Enhanced from your architecture)
{
  _id: ObjectId,
  event_id: String, // UUID for external reference
  organizer_id: String, // Default "default" for MVP
  event_name: String,
  topic: String,
  keywords: String,
  script_text: String, // Full presentation script
  chunk_count: Number, // Number of processed chunks
  created_at: ISODate,
  relevance_threshold: Number, // Default 0.55
  status: String, // 'active', 'paused', 'ended'
  participants: [String], // Participant IDs
  settings: {
    max_participants: Number,
    auto_clustering: Boolean,
    real_time_updates: Boolean
  }
}

// Questions Collection (Enhanced with real-time fields)
{
  _id: ObjectId,
  event_id: String, // Links to events collection
  question_text: String,
  participant_id: String,
  timestamp: ISODate,
  embedding: [Number], // Cached vector embedding
  similarity: Number, // Similarity score to curriculum
  is_relevant: Boolean, // Above relevance threshold
  cluster_id: String, // Assigned cluster
  status: String, // 'pending', 'answered', 'flagged'
  flagged: Boolean,
  metadata: {
    ip_address: String,
    user_agent: String,
    processing_time_ms: Number
  }
}

// Clusters Collection (New for real-time clustering)
{
  _id: ObjectId,
  event_id: String,
  representative_question_id: ObjectId,
  question_ids: [ObjectId],
  centroid: [Number], // Cluster centroid vector
  created_at: ISODate,
  updated_at: ISODate,
  size: Number,
  avg_similarity: Number
}
```

### FAISS Vector Store Structure

```javascript
// File System Layout (Based on your architecture)
/backend/vector_store/
├── {event_id}_curriculum_minilm.index     // Curriculum embeddings
├── {event_id}_curriculum_minilm_meta.json // Curriculum metadata
├── {event_id}_questions_minilm.index      // Question embeddings
├── {event_id}_questions_minilm_meta.json  // Question metadata
├── {event_id}_clusters_centroids.index    // Cluster centroids
└── models/
    ├── sentence-transformers/              // Cached models
    └── model_registry.json                 // Model metadata

// Metadata JSON Structure (Enhanced)
[
  {
    "chunk_index": 0,
    "chunk_text": "Welcome to our conference on AI...",
    "embedding_id": "uuid-string",
    "document_type": "curriculum|question|cluster",
    "created_at": "2024-12-17T10:30:00Z",
    "model_version": "all-MiniLM-L6-v2"
  }
]
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements document to determine which ones are testable as properties.

### Property 1: Question Submission and Broadcasting
*For any* valid question submitted by a participant, the system should immediately add it to the question feed and broadcast it to all connected clients within 200ms without data loss, even under concurrent submission scenarios.
**Validates: Requirements 1.1, 1.2, 1.3**

### Property 2: Connection Resilience and Recovery
*For any* network connectivity issue or connection loss, the system should queue questions locally, automatically reconnect, and sync all missed questions without data loss.
**Validates: Requirements 1.4, 2.4**

### Property 3: Session Capacity and Performance
*For any* session with up to 500 concurrent participants, the system should maintain responsiveness and handle all concurrent requests using asynchronous processing.
**Validates: Requirements 1.5, 9.2**

### Property 4: Session State Synchronization
*For any* instructor joining an active session, the system should send all existing questions for that session, maintaining complete state synchronization.
**Validates: Requirements 2.3**

### Property 5: Semantic Clustering Behavior
*For any* set of questions with similar semantic meaning, the system should group them into semantic clusters and assign new questions to existing clusters or create new ones within 200ms.
**Validates: Requirements 3.1, 3.3**

### Property 6: Cluster Representation and Access
*For any* question cluster, the system should display the most representative question as the cluster title and allow instructors to view all questions within the cluster.
**Validates: Requirements 3.4, 3.5**

### Property 7: Relevance Analysis and Filtering
*For any* question submitted with curriculum context available, the system should analyze its relevance and move off-topic questions to the admin tab while preserving them and keeping them visible to instructors.
**Validates: Requirements 4.2, 4.3**

### Property 8: Instructor Control and Override
*For any* question and category, instructors should be able to adjust relevance thresholds in real-time, manually override AI decisions, and move questions between categories.
**Validates: Requirements 4.5, 5.5**

### Property 9: Data Preservation and Admin Visibility
*For any* question filtered as noise, the system should preserve it in the admin tab without deletion and show all questions including filtered ones with relevance scores in the admin interface.
**Validates: Requirements 5.1, 5.4**

### Property 10: Question Status Management
*For any* question, instructors should be able to mark it as answered with one-click action or flag it for special attention, with status updates reflected immediately.
**Validates: Requirements 5.2, 5.3**

### Property 11: Vector Caching and Retrieval
*For any* question embedding generated, the system should cache it in MongoDB and retrieve cached vectors before generating new ones, maintaining cache consistency across the session lifecycle.
**Validates: Requirements 6.1, 6.4, 6.5**

### Property 12: Incremental Clustering Updates
*For any* new question arrival, the system should perform incremental clustering updates rather than full recalculation, maintaining clustering efficiency.
**Validates: Requirements 6.3**

### Property 13: Session Artifact Generation
*For any* completed session, the system should generate a downloadable PDF artifact containing question clusters with frequency statistics, top questions ranked by engagement and relevance, and relevance statistics with filtering metrics.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4**

### Property 14: Responsive Interface Design
*For any* device type (desktop or mobile), the system should provide responsive design and immediate visual feedback for all user interactions.
**Validates: Requirements 8.3, 8.4**

### Property 15: Session Management and Isolation
*For any* session created, the system should generate unique session identifiers and access codes, authenticate participants against session codes, allow instructors to manage session states (start, pause, end), isolate questions and data between different sessions, and maintain session state for reconnection.
**Validates: Requirements 10.1, 10.2, 10.3, 10.4, 10.5**

## Error Handling

### Error Categories and Strategies

**Network and Connectivity Errors**:
- WebSocket connection failures: Implement exponential backoff reconnection with maximum retry limits
- Socket.IO transport errors: Graceful fallback to long-polling when WebSocket fails
- Network timeouts: Queue operations locally and sync when connectivity is restored
- Concurrent connection limits: Implement connection pooling and rate limiting

**AI/ML Processing Errors**:
- Sentence transformer model loading failures: Implement model caching and fallback to simpler similarity metrics
- FAISS index corruption: Rebuild index from cached embeddings in MongoDB
- Embedding generation failures: Retry with exponential backoff, fallback to keyword-based similarity
- Clustering algorithm failures: Fall back to simple distance-based grouping

**Data Persistence Errors**:
- MongoDB connection failures: Implement connection pooling with automatic reconnection
- Document write failures: Retry with exponential backoff, maintain local cache for critical operations
- Vector cache inconsistencies: Implement cache validation and automatic repair mechanisms
- File upload failures: Implement chunked upload with resume capability

**Session Management Errors**:
- Invalid session codes: Return clear error messages with suggested actions
- Session capacity exceeded: Implement waiting queues with position notifications
- Instructor authentication failures: Implement secure token refresh mechanisms
- Session state corruption: Implement state recovery from persistent storage

**PDF Processing and Generation Errors**:
- Curriculum PDF parsing failures: Implement fallback text extraction methods
- Report generation failures: Retry with simplified templates, provide plain text alternatives
- File size limitations: Implement document chunking and compression
- Encoding issues: Implement robust character encoding detection and conversion

### Error Response Patterns

```python
# Standardized Error Response
class ErrorResponse:
    error_code: str
    message: str
    details: Optional[Dict]
    retry_after: Optional[int]
    fallback_action: Optional[str]

# Error Recovery Strategies
class ErrorRecovery:
    max_retries: int = 3
    backoff_multiplier: float = 2.0
    fallback_enabled: bool = True
    user_notification: bool = True
```

## Testing Strategy

### Dual Testing Approach

The system employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions including:
- Specific question submission scenarios
- Integration points between services
- Error handling for network failures
- PDF processing edge cases
- Socket.IO connection management

**Property Tests**: Verify universal properties across all inputs including:
- Question processing behavior across random inputs
- Clustering consistency with various question sets
- Performance characteristics under load
- Data preservation guarantees
- Session isolation properties

### Property-Based Testing Configuration

The system uses **Hypothesis** (Python) for property-based testing with the following configuration:
- **Minimum 100 iterations** per property test to ensure statistical significance
- Each property test references its corresponding design document property
- Tag format: **Feature: askquestions-realtime-knowledge-os, Property {number}: {property_text}**

### Test Categories

**Real-Time Communication Tests**:
- WebSocket connection stability under various network conditions
- Message delivery guarantees with concurrent users
- Reconnection behavior with state synchronization
- Performance under high concurrent load (500+ users)

**Semantic Processing Tests**:
- Question clustering accuracy with various similarity thresholds
- Embedding generation consistency and caching behavior
- Incremental clustering performance and correctness
- Relevance scoring accuracy against curriculum context

**Data Integrity Tests**:
- Question preservation during filtering operations
- Session data isolation between concurrent sessions
- Vector cache consistency across operations
- PDF artifact generation completeness

**User Interface Tests**:
- Responsive design across device types and screen sizes
- Real-time updates and visual feedback responsiveness
- Instructor control functionality and override capabilities
- Admin interface completeness and data visibility

### Performance Testing

**Load Testing Scenarios**:
- 500 concurrent participants submitting questions simultaneously
- High-frequency question submission (10+ questions per second)
- Large curriculum document processing (100+ page PDFs)
- Extended session duration (4+ hours) with continuous activity

**Performance Benchmarks**:
- Question submission to broadcast: < 200ms
- Clustering assignment: < 200ms
- Relevance analysis: < 500ms
- PDF artifact generation: < 30 seconds for typical sessions

### Integration Testing

**End-to-End Workflows**:
- Complete session lifecycle from creation to artifact generation
- Multi-user scenarios with concurrent question submission and clustering
- Instructor workflow including curriculum upload, question management, and reporting
- Error recovery scenarios including network failures and service restarts

**External Service Integration**:
- MongoDB connection resilience and data consistency
- FAISS index operations and performance
- Socket.IO server stability and message delivery
- PDF processing pipeline reliability

The testing strategy ensures that both specific use cases and general system properties are validated, providing confidence in system correctness and performance under real-world conditions.