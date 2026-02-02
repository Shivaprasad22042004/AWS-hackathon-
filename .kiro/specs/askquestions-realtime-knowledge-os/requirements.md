# Requirements Document

## Introduction

ASKQUESTIONS! is a Human-Centered AI system designed as a "Real-Time Knowledge OS for Distributed Intelligence" that acts as a signal-to-noise filter for educational environments including classrooms, tech talks, workshops, and training sessions. The system keeps the human instructor in command while automating the complex tasks of question management, semantic analysis, and insight generation.

## Glossary

- **System**: The ASKQUESTIONS! Real-Time Knowledge OS
- **Instructor**: The human facilitator leading a session (teacher, presenter, trainer)
- **Participant**: A student or attendee who can submit questions during sessions
- **Session**: A live educational event (classroom, tech talk, workshop, training)
- **Question_Feed**: Real-time stream of incoming questions from participants
- **Semantic_Cluster**: A group of questions with similar meaning or intent
- **Curriculum_Context**: Educational materials (PDFs) that define session relevance
- **Session_Artifact**: Generated PDF report containing session insights and analytics
- **Admin_Tab**: Hidden interface showing all questions including filtered noise
- **Relevance_Filter**: AI-powered system that determines question relevance to curriculum

## Requirements

### Requirement 1: Live Question Collection

**User Story:** As a participant, I want to submit questions in real-time during sessions, so that I can get clarification without disrupting the flow of instruction.

#### Acceptance Criteria

1. WHEN a participant submits a question, THE System SHALL immediately add it to the Question_Feed
2. WHEN multiple participants submit questions simultaneously, THE System SHALL handle concurrent submissions without data loss
3. WHEN a question is submitted, THE System SHALL broadcast it to all connected clients within 200ms
4. WHEN network connectivity is unstable, THE System SHALL queue questions locally and sync when connection is restored
5. THE System SHALL support at least 500 concurrent participants per session

### Requirement 2: Real-Time Question Broadcasting

**User Story:** As an instructor, I want to see questions appear instantly as they are submitted, so that I can respond to participant needs in real-time.

#### Acceptance Criteria

1. THE System SHALL use Socket.IO for real-time bidirectional communication
2. WHEN a question is submitted, THE System SHALL broadcast it to all connected clients immediately
3. WHEN an instructor joins a session, THE System SHALL send all existing questions for that session
4. WHEN connection is lost, THE System SHALL automatically reconnect and sync missed questions
5. THE System SHALL maintain connection state and handle reconnection gracefully

### Requirement 3: Semantic Question De-Duplication

**User Story:** As an instructor, I want similar questions to be grouped together, so that I can address multiple participants' concerns with a single comprehensive answer.

#### Acceptance Criteria

1. WHEN questions with similar semantic meaning are submitted, THE System SHALL group them into Semantic_Clusters
2. WHEN clustering questions, THE System SHALL use sentence transformers for semantic similarity analysis
3. WHEN a new question arrives, THE System SHALL assign it to an existing cluster or create a new one within 200ms
4. WHEN displaying clusters, THE System SHALL show the most representative question as the cluster title
5. THE System SHALL allow instructors to view all questions within a cluster

### Requirement 4: Curriculum-Aware Relevance Filtering

**User Story:** As an instructor, I want questions to be filtered based on session curriculum, so that I can focus on relevant inquiries while preserving all questions for later review.

#### Acceptance Criteria

1. WHEN curriculum materials are uploaded, THE System SHALL process PDF documents using pypdf
2. WHEN a question is submitted, THE System SHALL analyze its relevance against the Curriculum_Context
3. WHEN questions are determined to be off-topic, THE System SHALL move them to the Admin_Tab while keeping them visible to instructors
4. WHEN relevance scoring is performed, THE System SHALL use vector similarity between question embeddings and curriculum embeddings
5. THE System SHALL allow instructors to adjust relevance thresholds in real-time

### Requirement 5: Human-Centered AI Controls

**User Story:** As an instructor, I want full control over question management with AI assistance, so that I maintain authority while benefiting from automated organization.

#### Acceptance Criteria

1. WHEN questions are filtered as noise, THE System SHALL preserve them in the Admin_Tab without deletion
2. WHEN an instructor marks a question as answered, THE System SHALL update its status with one-click action
3. WHEN an instructor flags a question, THE System SHALL mark it for special attention or removal
4. WHEN viewing the admin interface, THE System SHALL show all questions including filtered ones with relevance scores
5. THE System SHALL allow instructors to override AI decisions and manually move questions between categories

### Requirement 6: Vector Caching and Performance Optimization

**User Story:** As a system administrator, I want question processing to be fast and efficient, so that the system can handle large sessions without performance degradation.

#### Acceptance Criteria

1. WHEN question embeddings are generated, THE System SHALL cache them in MongoDB for future retrieval
2. WHEN performing similarity searches, THE System SHALL use FAISS for O(1) vector lookup operations
3. WHEN new questions arrive, THE System SHALL perform incremental clustering updates rather than full recalculation
4. WHEN embeddings are requested, THE System SHALL retrieve cached vectors before generating new ones
5. THE System SHALL maintain embedding cache consistency across session lifecycle

### Requirement 7: Session Artifact Generation

**User Story:** As an instructor, I want to download comprehensive session reports, so that I can review participant engagement and identify knowledge gaps for future sessions.

#### Acceptance Criteria

1. WHEN a session ends, THE System SHALL generate a downloadable PDF Session_Artifact
2. WHEN creating reports, THE System SHALL include question clusters with frequency statistics
3. WHEN generating artifacts, THE System SHALL list top questions ranked by engagement and relevance
4. WHEN producing reports, THE System SHALL include relevance statistics and filtering metrics
5. THE System SHALL use ReportLab or WeasyPrint for professional PDF formatting

### Requirement 8: Modern Web Interface

**User Story:** As a user, I want an intuitive and visually appealing interface, so that I can focus on learning rather than struggling with the technology.

#### Acceptance Criteria

1. THE System SHALL implement the frontend using React 19+ with Vite build tooling
2. WHEN styling the interface, THE System SHALL use TailwindCSS v4 with Glassmorphism aesthetic design
3. WHEN displaying questions, THE System SHALL provide responsive design that works on desktop and mobile devices
4. WHEN users interact with the interface, THE System SHALL provide immediate visual feedback for all actions
5. THE System SHALL maintain consistent design patterns across all interface components

### Requirement 9: Scalable Backend Architecture

**User Story:** As a system architect, I want a robust and scalable backend, so that the system can handle growing user loads and maintain high availability.

#### Acceptance Criteria

1. THE System SHALL implement the backend using FastAPI with async/await patterns
2. WHEN handling concurrent requests, THE System SHALL use asynchronous processing to maintain responsiveness
3. WHEN storing data, THE System SHALL use MongoDB for flexible document storage and vector caching
4. WHEN processing AI workloads, THE System SHALL integrate Sentence-Transformers for semantic analysis
5. THE System SHALL follow Clean Architecture patterns with modular monolith design

### Requirement 10: Session Management

**User Story:** As an instructor, I want to create and manage multiple sessions, so that I can organize different classes or events separately.

#### Acceptance Criteria

1. WHEN creating a session, THE System SHALL generate a unique session identifier and access code
2. WHEN participants join, THE System SHALL authenticate them against the session code
3. WHEN managing sessions, THE System SHALL allow instructors to start, pause, and end sessions
4. WHEN sessions are active, THE System SHALL isolate questions and data between different sessions
5. THE System SHALL maintain session state and allow reconnection to ongoing sessions