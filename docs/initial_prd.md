# BackPocket OS - Product Requirements Document (PRD)

## Version 1.0 | April 2026

---

## 1. Executive Summary

BackPocket OS is a local-first, privacy-driven Digital Twin platform designed specifically for Australian sole traders. The system operates entirely on the user's device, ensuring that sensitive business data never leaves the local machine. By leveraging Agentic RAG (Retrieval-Augmented Generation) and local large language models via Ollama, BackPocket OS handles critical business administrative tasks including invoicing, BAS (Business Activity Statement) preparation, ATO compliance, email triage, and document processing—all without cloud dependencies or monthly subscriptions.

The platform addresses a significant market gap: Australian sole traders spend over 10 hours weekly on administrative tasks while existing solutions require cloud uploads, ongoing subscription fees, and trust that big technology companies will not monetise their financial data. BackPocket OS provides an alternative that puts business owners in complete control of their data while delivering enterprise-grade AI capabilities through a privacy-native architecture.

This PRD outlines the comprehensive requirements for building the Flutter mobile application that extends the existing web-based dashboard functionality, incorporating local vision processing for document OCR and vision detection, along with a complete voice coaching module for speech analysis and practice.

---

## 2. Problem Statement

### 2.1 Market Context

The Australian market presents a substantial opportunity for privacy-focused business tools. With over 1.2 million sole traders operating in Australia and an estimated $3.2 billion spent annually on business administration tools, there exists a significant gap between the administrative burden borne by small business owners and the tools available to them. Traditional business management software requires users to surrender sensitive financial data to cloud servers, creating privacy concerns and ongoing subscription costs that accumulate significantly over time.

### 2.2 Specific Pain Points

Australian sole traders face multiple interconnected challenges that BackPocket OS addresses directly. The first major pain point involves excessive time expenditure on administrative tasks, with invoicing, BAS preparation, ATO compliance, and email management consuming in excess of ten hours weekly for many sole traders. This time represents opportunity cost that could be directed toward revenue-generating activities or personal well-being.

The second pain point relates to privacy concerns and data sovereignty. Existing business solutions require complete trust in cloud providers regarding data handling, retention, and potential monetisation. Australian regulations including GDPR, Privacy Act 1988, and Australian Privacy Principles (APPs) create compliance obligations that become complicated when data resides on overseas servers. Sole traders handling client financial information bear legal responsibility for data protection, yet have limited visibility into how cloud-based tools process and store their data.

The third pain point concerns the complexity and cost barrier created by subscription-based pricing models. Monthly fees for business administration tools accumulate to thousands of dollars annually, creating ongoing financial pressure on businesses with tight cash flows. Furthermore, the transition between different tools incurs significant data migration costs and operational disruption.

The fourth pain point involves the lack of integrated AI assistance tailored to Australian business requirements. Generic AI tools lack understanding of Australian tax obligations, Fair Work guidelines, ATO compliance requirements, and local business practices. Users must either manually input Australian-specific context or accept generic outputs that require significant refinement.

### 2.3 Competitive Landscape

Current market offerings fall into several categories, each with significant limitations relative to the BackPocket OS value proposition. Cloud-based accounting software such as Xero, MYOB, and QuickBooks provide comprehensive features but require complete data upload to external servers with ongoing subscription costs ranging from $25 to $150 monthly depending on feature tier. Generic AI assistants like ChatGPT and Claude provide conversational AI capabilities but lack integration with business workflows and Australian compliance frameworks.

Local-only solutions exist but typically focus on specific use cases rather than comprehensive business management. Open-source accounting tools like GnuCash or invoicing-focused applications provide limited AI capabilities and require significant technical knowledge to deploy and maintain. The combination of local-first privacy, comprehensive business features, Australian compliance integration, and AI-powered automation represents a market position not currently occupied by existing solutions.

---

## 3. Product Overview

### 3.1 Product Vision

BackPocket OS aims to become the definitive privacy-native business operating system for Australian sole traders, providing a comprehensive digital twin that handles administrative tasks while keeping all business data securely on the user's device. The product accomplishes this through a sophisticated combination of local AI processing, Agentic RAG architecture, and workflow automation that learns from user behavior to provide increasingly relevant assistance.

The vision extends beyond simple task automation toward creating an intelligent business partner that understands the unique context of each user's business, anticipates needs based on seasonal patterns and business cycles, and provides actionable insights derived from comprehensive data analysis—all while maintaining absolute data sovereignty. The product serves as the digital backbone for sole traders, supporting their operations from client onboarding through invoice generation, BAS submission, and ongoing communication management.

### 3.2 Core Value Propositions

The primary value proposition centres on privacy-native operation. BackPocket OS represents the only comprehensive business management solution that guarantees zero data transmission to external servers. All processing occurs locally on the user's device, leveraging Ollama for AI operations and local databases for data storage. This architectural decision addresses the fundamental concern of business owners who handle sensitive client information and bear legal responsibility for its protection.

The second value proposition involves AI-powered automation that reduces administrative burden without sacrificing accuracy or compliance. The Agentic RAG system retrieves relevant context from stored documents—including ATO guidelines, Fair Work regulations, and business-specific SOPs—to provide accurate, contextually appropriate responses and actions. This approach overcomes the generic output limitations of standalone AI assistants by grounding all responses in verified local knowledge.

The third value proposition addresses the financial barrier created by subscription-based pricing. BackPocket OS operates on a single upfront purchase model, eliminating ongoing costs that accumulate over time. Users make a one-time investment in their business infrastructure rather than renting access to cloud services, resulting in lower total cost of ownership and eliminating the risk of service termination due to non-payment.

### 3.3 Target Users

The primary target demographic comprises Australian sole traders operating as independent businesses without dedicated administrative staff. This includes consultants, freelancers, tradespeople, creative professionals, and small service providers who manage their own business operations alongside service delivery. These users typically possess moderate technical literacy and seek tools that simplify rather than complicate their operations.

The secondary target demographic includes small accounting practices serving multiple sole trader clients. The privacy-first architecture appeals to accountants who must handle sensitive client data and face regulatory obligations regarding data protection. BackPocket OS provides a recommendation for client setups that aligns with professional obligations while reducing the administrative burden on both practitioner and client.

---

## 4. Product Features

### 4.1 Email Management Module

The Email Management module provides comprehensive handling of business email communications with AI-powered triage and response assistance. The system integrates with local email clients through standard protocols (IMAP/SMTP) to maintain data locality while providing intelligent assistance throughout the email lifecycle.

The triage functionality automatically categorises incoming emails based on sender rules, content analysis, and business priorities. The system applies Fair Work guidelines and Australian employment regulations when processing correspondence related to workplace matters, ensuring compliance with local legal requirements. Emails are classified into categories including urgent (requiring immediate attention), pending (awaiting user action), routine (standard business correspondence), and promotional (low priority).

The approval workflow implements human-in-the-loop controls for all outgoing communications. The system drafts responses based on user instructions and stored knowledge, presenting suggestions for review before transmission. Users can approve drafts as-is, request modifications, or generate alternative suggestions. This workflow ensures that AI assistance enhances rather than replaces human judgment on all external communications.

The history component maintains comprehensive logs of all email interactions, enabling pattern analysis and future reference. Search functionality allows retrieval of past communications based on sender, date range, content keywords, or conversation thread. The history system supports compliance requirements for document retention while remaining fully local.

### 4.2 Document Management Module

The Document Management module handles all business documentation including invoices, receipts, contracts, and client forms. The system integrates local vision processing for OCR capabilities that extract structured data from scanned documents and photographs, eliminating manual data entry while maintaining accuracy.

The upload functionality accepts documents through multiple channels including file selection, camera capture, and cloud storage integration. Supported formats include PDF, JPEG, PNG, and common document formats. The preprocessing pipeline normalizes image quality, applies perspective correction for photographed documents, and prepares inputs for vision model analysis.

The OCR processing utilises local Ollama vision models to extract text and structured data from documents. The LLaVA model family provides document understanding capabilities, while Gemma 3 offers an alternative for specific use cases. The extraction process identifies document type (invoice, receipt, tax form, contract, ID document), extracts key entities (client name, amounts, dates, addresses), and generates structured data suitable for database storage.

The vision detection component extends beyond text extraction to identify visual elements within documents. This capability supports verification of document authenticity, identification of missing required elements, and classification into appropriate categories. The detection system provides real-time feedback during document capture, guiding users toward optimal image quality.

The document classification engine automatically determines document type and relevance based on content analysis. Invoices route to the invoicing workflow, receipts to expense tracking, tax documents to BAS preparation, and client forms to onboarding processes. This automatic routing reduces manual intervention while ensuring documents reach appropriate processing pipelines.

The suggestion engine generates contextual recommendations based on document content and business rules. For invoices, suggestions might include appropriate payment terms based on client history or GST treatment based on document details. For receipts, suggestions include expense category assignment and tax deductibility flags. These suggestions accelerate processing while maintaining user control over final decisions.

### 4.3 My Twins Module

The My Twins module implements multiple AI agent personalities, each specialised for specific business functions. The Agentic RAG architecture provides each twin with domain-specific knowledge retrieval capabilities, enabling accurate and contextually appropriate assistance across diverse business scenarios.

The Accountant Twin handles financial tasks including invoice generation, expense tracking, BAS preparation, and tax compliance guidance. This twin accesses knowledge of ATO requirements, GST treatment, and Australian accounting standards to provide accurate recommendations. Integration with the document processing module enables automatic extraction of financial data from uploaded documents, reducing manual data entry while maintaining accuracy.

The Auditor Twin provides review and verification capabilities, examining business documents and processes for compliance and accuracy. This twin applies established audit frameworks and regulatory requirements to identify potential issues before they become problems. The Auditor can review drafted communications, processed documents, or financial entries to provide quality assurance.

The Admin Twin manages routine administrative tasks including scheduling, follow-up reminders, and process automation. This twin operates with extensive automation capabilities, handling recurring tasks based on user-defined triggers while escalating unusual situations for human attention. The Admin Twin integrates with the instruction system to apply user-specific preferences and business rules.

Each twin maintains independent context and knowledge bases, enabling specialised expertise while sharing underlying data when appropriate. Users interact with twins through the unified chat interface, with system automatically routing queries to the appropriate twin based on content analysis.

### 4.4 Voice Coaching Module

The Voice Coaching module provides speech analysis and practice capabilities, replacing cloud-based alternatives like Yoodli with a completely local implementation. This module addresses professional development needs for business owners who regularly engage in verbal communications including client calls, presentations, and meetings.

The recording functionality captures user speech through device microphone with adjustable quality settings. The system supports both real-time recording with live feedback and post-recording analysis for thorough review. Audio processing occurs entirely locally, with no external transmission of voice data.

The speech-to-text conversion leverages the Whisper model through Ollama for accurate transcription. The local processing ensures complete privacy for all recorded content while providing accuracy comparable to cloud-based alternatives. Multiple Whisper model sizes accommodate different device capabilities, with the base model suitable for most modern devices.

The analysis engine examines transcribed speech across multiple dimensions. Filler word detection identifies instances of "um," "uh," "like," "so," "you know," and similar non-content speech patterns. Pace analysis calculates words per minute and compares against optimal ranges for different communication contexts. Clarity scoring assesses transcription confidence and identifies areas where articulation may have been unclear. Tone analysis provides feedback on the overall impression created by the speech pattern.

The coaching feedback system generates actionable recommendations based on analysis results. Rather than simply reporting metrics, the system provides specific suggestions for improvement aligned with the user's practice goals. Recommendations might include slowing pace to improve clarity, reducing filler word usage through conscious substitution of pauses, or adjusting tone for specific communication contexts.

The AI roleplay component provides practice scenarios with simulated conversations. The LLM generates contextually appropriate responses based on chosen scenarios (sales calls, client meetings, interviews, presentations, difficult conversations), creating realistic practice opportunities without requiring human partners. Voice output through local TTS (Coqui XTTS or VocalFlow) provides verbal interaction even when typed input is preferred.

The progress tracking system maintains historical analysis data, enabling users to observe improvement over time. Metrics visualise development across dimensions including filler word reduction, pace optimisation, and clarity improvement. This tracking provides motivation and identifies areas requiring continued practice focus.

### 4.5 Instructions Module

The Instructions module provides comprehensive control over system behavior through configurable rules and knowledge bases. This module ensures that AI assistance aligns with user preferences and business requirements across all system interactions.

The Email Rules component defines handling patterns for different email categories. Users specify conditions (sender, subject keywords, content patterns) and corresponding actions (auto-categorise, flag priority, trigger specific workflow). The rule system supports both simple matching and complex conditional logic, enabling sophisticated automation while maintaining predictability.

The SOPs (Standard Operating Procedures) component stores procedural knowledge for business processes. Users document step-by-step procedures for common tasks, and the AI references these documents when providing assistance. This creates a knowledge base that grows with the business, enabling consistent execution regardless of which team member (human or AI) performs the task.

The Twin Instructions component configures individual twin personalities and capabilities. Users define the specific responsibilities, communication style, and decision boundaries for each twin. This customisation ensures that AI assistance aligns with unique business requirements rather than applying generic defaults.

The Sender Rules component manages communication patterns for specific contacts. Users configure how the system handles emails from particular clients, suppliers, or other contacts. This might include priority levels, response expectations, and escalation triggers.

The Document Rules component defines processing pipelines for different document types. Users specify classification logic, extraction requirements, and routing for various document categories. This enables the document processing system to apply appropriate handling based on document type and content.

The Marketing Rules component configures outbound communication guidelines. Users define acceptable content types, frequency limits, and approval workflows for marketing communications. This ensures marketing activities align with user preferences and regulatory requirements.

The Client Rules component implements client-specific handling patterns. Users configure how the system manages interactions with specific clients, including communication preferences, document requirements, and special handling instructions. This enables personalised service at scale.

### 4.6 Marketing Module

The Marketing module provides tools for creating, scheduling, and analysing marketing content. The system maintains local storage for all marketing assets while providing AI assistance for content generation and optimisation.

The Social Media component enables creation and scheduling of posts across platforms. The system provides content suggestions based on business type, target audience, and seasonal factors. Scheduling functionality ensures consistent presence without requiring real-time attention.

The Content Calendar component visualises planned content and provides overview of marketing activities. The calendar integrates with scheduling functionality, enabling drag-and-drop adjustment of publication times. Visual indicators show content status (draft, scheduled, published, failed) for quick assessment.

The Analytics component tracks performance metrics for marketing activities. The system maintains local logs of engagement metrics, enabling trend analysis and optimisation decisions. Privacy-first architecture means all data remains local while providing actionable insights.

The Newsletter component facilitates regular communication with subscriber lists. The system provides templates, content suggestions, and scheduling capabilities for email marketing. Subscriber management maintains local lists with full control over data and compliance with privacy regulations.

### 4.7 Google Sheets Integration

The Google Sheets integration enables bidirectional synchronisation with spreadsheets used for business tracking. The integration operates through local APIs rather than cloud-based automation, maintaining privacy while providing valuable data connectivity.

The BPS_Client_Master integration connects with client management spreadsheets. The sync enables automatic client data population from uploaded documents and forms. Changes in either system reflect in the other, maintaining consistency without manual data entry.

The sync operates on user-initiated basis rather than continuous real-time update, providing predictable data flow and enabling review before changes propagate. Users control sync frequency and direction, maintaining complete control over data movement between systems.

### 4.8 Twin Chat Interface

The Twin Chat interface provides unified access to all AI assistance through conversational interface. The system maintains multiple conversation threads, enabling users to work with different twins while maintaining context separation.

The chat interface supports both typed input and voice input through the integrated voice module. Rich response formatting includes code blocks, tables, and structured data presentation where appropriate. Conversation history persists locally, enabling reference to past interactions while maintaining complete data sovereignty.

The command system provides shortcuts for common actions. Commands include /pending to show items requiring attention, /approve to confirm and send drafted communications, /revise to request AI-generated modifications, /coach to initiate voice practice sessions, /status to review system health, and /help to display available commands. This command interface enables efficient navigation without leaving the chat context.

---

## 5. Technical Architecture

### 5.1 System Architecture Overview

The BackPocket OS system comprises three primary layers: the Flutter application layer operating on user devices, the Ollama runtime providing local AI capabilities, and the local data layer maintaining business information. This architecture ensures complete data sovereignty while providing sophisticated AI-powered assistance.

The Flutter application layer implements the user interface and business logic for mobile and web deployment. This layer handles all user interactions, coordinates with AI services, manages local data storage, and implements workflow automation. The application follows clean architecture principles with clear separation between presentation, domain, and data layers.

The Ollama runtime layer provides the AI processing capabilities through local model execution. This layer includes the Ollama daemon running on the device or local network, multiple models for different tasks (text generation, vision processing, speech recognition), and the API interfaces for application integration. Models execute entirely locally, with no external communication beyond initial model download.

The local data layer maintains all business information in privacy-preserving storage. This includes SQLite for structured business data, ChromaDB for vector embeddings supporting RAG functionality, and filesystem storage for documents and media. All data resides on user devices, with no cloud backup or synchronisation by default.

### 5.2 Flutter Application Architecture

The Flutter application follows feature-based architecture with clear separation of concerns. The application comprises core modules including authentication, network management, and storage abstraction, along with feature modules implementing specific business capabilities.

The core module provides foundational services used throughout the application. The Ollama service manages communication with the local AI runtime, handling connection management, model selection, and response processing. The storage service abstracts local database operations, providing consistent interfaces regardless of underlying storage implementation. The network service manages connectivity with external services when required, providing graceful degradation when offline.

The presentation layer implements UI components using Flutter's widget system. State management employs BLoC (Business Logic Component) pattern for complex state, providing clear separation between UI and business logic while enabling testability. The UI follows material design guidelines while implementing custom components for specific feature requirements.

The domain layer contains business logic independent of presentation or data implementation. This includes use cases orchestrating complex operations, entities representing business concepts, and repositories defining data access interfaces. This separation enables business logic testing without UI or database dependencies.

The data layer implements repository interfaces defined in the domain layer. Local data sources handle SQLite and filesystem operations, while remote data sources manage communication with external services when required. Data models transform between internal representations and storage formats.

### 5.3 Ollama Integration Architecture

The Ollama integration provides the foundation for all AI capabilities within BackPocket OS. The integration architecture supports multiple deployment scenarios while maintaining the privacy-first design principle.

The primary deployment mode runs Ollama on the same device as the Flutter application. This provides complete offline capability with optimal latency for all AI operations. Device requirements vary by model selection, with lighter models suitable for mobile devices while heavier models may require desktop or laptop hardware.

The secondary deployment mode runs Ollama on a local server (typically a desktop computer or NAS device) with the Flutter application connecting via local network. This addresses hardware limitations on mobile devices while maintaining local-only operation. The connection uses local IP addresses with no external communication, preserving privacy while enabling use of larger models.

The API integration uses the Ollama REST API through the ollama_dart package. The package provides complete coverage of Ollama capabilities including chat completions, embeddings generation, model management, and vision processing. Connection configuration supports both local and remote endpoints with automatic failover handling.

Model selection guidance helps users choose appropriate models based on their hardware capabilities and task requirements. The default recommendation for vision tasks is LLaVA 13B for accuracy, with LLaVA 7B or Gemma 3 4B for resource-constrained environments. The recommendation for voice processing is Whisper base for transcription and Gemma 4B for response generation.

### 5.4 Data Flow Architecture

Data flows through the system in patterns reflecting the privacy-first design. All user data originates within the local environment, passes through processing stages on-device, and results in locally stored outputs. No data traverses external networks during normal operation.

User interactions flow through the application layer where they receive initial processing. The application layer determines whether AI processing is required and routes requests to the Ollama service. The Ollama service selects appropriate models based on task type, executes inference locally, and returns results to the application layer.

Document processing follows a specific flow beginning with file acquisition through upload or capture. The preprocessing stage normalizes the input, converting PDFs to images and applying quality enhancements. Vision model processing extracts text and entities, which flow to the classification engine for document type determination. Extracted data routes to appropriate storage locations based on classification.

RAG augmentation follows a distinct flow where the system retrieves relevant context before generating responses. The embedding service converts user queries to vector representations, which query the ChromaDB vector store. Retrieved documents provide context alongside the original query when requesting model responses. This approach grounds responses in verified local knowledge rather than relying solely on model training data.

---

## 6. Technology Stack

### 6.1 Frontend Technology

The Flutter framework serves as the foundation for cross-platform mobile and web application development. Flutter provides significant advantages for the BackPocket OS requirements, including superior performance for on-device ML tasks due to ahead-of-time compilation, excellent UI consistency across platforms through custom rendering engine, and comprehensive support for local AI integration through the ollama_dart package.

Flutter version 3.6 or higher provides the foundation for development, with specific version requirements determined by package dependencies and platform support needs. The framework enables development for iOS, Android, and web platforms from a single codebase, reducing development and maintenance effort while ensuring consistent user experience across platforms.

The ollama_dart package provides the critical integration point for local AI capabilities. This package offers a pure Dart implementation with no Flutter dependency, enabling use across all Flutter-supported platforms. The package supports chat completions, streaming responses, embeddings generation, vision processing, and model management through a type-safe interface.

State management employs the BLoC (Business Logic Component) pattern through the flutter_bloc package. This approach provides clear separation between UI presentation and business logic, enabling testability and maintainability. The pattern supports complex state management requirements for features like multi-twin conversations and document processing workflows.

Additional Flutter packages support specific requirements including local database operations (drift/sqflite), audio recording (record, flutter_sound), file handling (path_provider), and network operations (dio for external APIs when needed).

### 6.2 Backend Technology

The backend architecture relies primarily on local execution through Ollama, eliminating traditional server-side components for core functionality. The Ollama runtime serves as the computational backbone, handling all AI processing including text generation, vision analysis, and speech recognition.

The local Python backend from the original backpocket-os implementation provides supplementary processing capabilities. This includes the invoice engine, compliance module, email triage, and RAG orchestration components. The Flutter application interfaces with this backend through HTTP when deployed on the same device, or the functionality migrates to Dart implementations over time.

Database technology comprises SQLite for structured data and ChromaDB for vector embeddings. SQLite provides reliable, lightweight storage for business data including client records, invoices, and configuration. ChromaDB maintains vector indexes supporting the RAG system, enabling efficient similarity searches over document embeddings.

File storage uses the device filesystem through platform-appropriate directories. Application documents reside in designated storage locations with appropriate access controls. File organisation follows a logical structure separating documents by type and processing status.

### 6.3 AI Models

The model strategy balances capability against resource requirements, providing recommendations for different deployment scenarios while enabling user choice based on their specific hardware and needs.

For text generation, the default recommendation is Gemma 4B for speed and efficiency, with Phi-3.5 available for Microsoft ecosystem integration. Both models execute efficiently on consumer hardware while providing adequate capability for business assistance tasks. Larger models are available for users with more capable hardware who require maximum accuracy.

For vision processing, LLaVA 1.6 provides the primary capability across three parameter sizes: 7B (approximately 4GB VRAM), 13B (approximately 8GB VRAM), and 34B (approximately 20GB VRAM). The 7B model provides good balance for mobile deployment, while the 13B model offers improved accuracy for desktop use. Gemma 3 (4B or 12B) serves as an alternative with good text recognition performance.

For speech processing, Whisper provides speech-to-text capabilities across multiple model sizes. The base model offers good accuracy with modest resource requirements, suitable for most deployment scenarios. Larger models provide improved accuracy for challenging audio or domain-specific vocabulary.

For voice synthesis, Coqui XTTS provides text-to-speech capabilities with voice cloning support. VocalFlow offers an alternative with integrated transcription through Whisper and web-based interface for users preferring that interaction model.

### 6.4 Dependencies

The Flutter application requires the following primary dependencies (version constraints indicate minimum requirements, with later versions generally acceptable):

```yaml
dependencies:
  flutter:
    sdk: flutter
  ollama_dart: ^2.0.1
  flutter_bloc: ^8.1.6
  drift: ^2.18.0
  sqflite: ^2.3.3
  path_provider: ^2.1.4
  record: ^5.1.2
  audioplayers: ^6.1.0
  image_picker: ^1.1.2
  pdf_render: ^1.4.12
  dio: ^5.5.0
  get_it: ^7.7.0
  equatable: ^2.0.5
  uuid: ^4.4.2
  intl: ^0.19.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^4.0.0
  drift_dev: ^2.18.0
  build_runner: ^2.4.11
```

The Python backend (from original implementation) requires:

```
streamlit>=1.30.0
chromadb>=0.4.22
ollama>=0.1.0
fpdf2>=2.7.0
reportlab>=4.0.0
python-dotenv>=1.0.0
pydantic>=2.0.0
pdf2image>=1.16.0
Pillow>=10.0.0
```

System dependencies include FFmpeg for audio processing (brew install ffmpeg on macOS, apt install ffmpeg on Ubuntu), and poppler-utils for PDF processing (apt install poppler-utils on Ubuntu, brew install poppler on macOS).

---

## 7. User Interface Design

### 7.1 Navigation Structure

The application employs a drawer-based navigation pattern providing access to all major modules from a consistent entry point. The navigation drawer displays module categories with appropriate icons and labels, enabling quick access regardless of current context.

The primary navigation structure mirrors the deployed website dashboard:

- **Home**: Dashboard overview with quick stats and pending items
- **Email**: Email management with triage, approvals, drafts, and history
- **Documents**: Document upload, processing, and management
- **My Twins**: Twin selection and chat interface
- **Coach**: Voice coaching and practice features
- **Instructions**: Rule and knowledge base management
- **Marketing**: Content creation and scheduling
- **Google Sheets**: Integration and sync management
- **Twin Chat**: Conversation history and management

Secondary navigation within each module follows consistent patterns. Lists display items with essential information and swipe actions for common operations. Detail views provide comprehensive information with action buttons for available operations.

### 7.2 Visual Design

The visual design follows material design 3 principles while implementing custom theming appropriate for business applications. The design emphasises clarity and efficiency, prioritising information density while maintaining comfortable reading experience.

Color scheme implementation uses primary brand colours (based on existing BackPocket OS branding) with semantic colours for state indication. Success states use green tones, warnings use amber, errors use red, and neutral information uses grey. Dark mode support provides alternative appearance for low-light usage.

Typography employs system fonts with clear hierarchy through size and weight variations. Body text uses 16sp for comfortable reading on mobile screens, with supporting text at 14sp and captions at 12sp. Headers follow standard material sizing with appropriate weight distinctions.

Spacing follows an 8dp grid system with consistent padding and margins throughout the interface. Touch targets meet accessibility minimums of 48dp, ensuring comfortable interaction on all device sizes.

### 7.3 Component Library

The component library provides reusable UI elements across the application. Core components include buttons (primary, secondary, text, icon variants), input fields (text, number, date, dropdown), cards (standard, elevated, interactive), list items (simple, complex with actions), and dialogs (alert, confirmation, input).

Specialised components address feature-specific requirements. The document viewer provides PDF and image display with zoom and pan capabilities. The audio player displays waveform visualization with playback controls. The chart components visualise metrics for analytics displays. The chat bubble components implement the conversation interface.

Components support consistent configuration through theming, enabling appearance customisation without code modifications. Theme configuration covers colors, typography, spacing, and component-specific attributes.

---

## 8. Data Architecture

### 8.1 Database Schema

The database schema implements relational storage for business data with appropriate normalisation and indexing for performance. The schema supports all module requirements while maintaining referential integrity and data consistency.

Core tables include:

The clients table stores client information with fields for id (UUID), name, email, phone, address, notes, created_at, updated_at, and custom fields (JSON). The clients table supports the client forms feature and provides reference for communications and documents.

The documents table stores processed document metadata with fields for id, client_id (foreign key), type (enum: invoice, receipt, tax_form, contract, client_form, id_document), file_path, extracted_data (JSON), status, processed_at, and created_at. This table enables document history and retrieval.

The invoices table stores invoice data with fields for id, client_id, invoice_number, date, due_date, amount, gst_amount, status (draft, sent, paid, overdue), line_items (JSON), notes, and timestamps. This table supports the invoicing workflow and financial tracking.

The communications table stores email records with fields for id, direction (incoming/outgoing), sender, recipient, subject, body (plain text), status (pending, approved, sent, failed), thread_id, and timestamps. This table supports the email module and audit requirements.

The instructions table stores user-defined rules with fields for id, category (email, document, marketing, client, etc.), name, conditions (JSON), actions (JSON), priority, enabled, and timestamps. This table supports the instructions module.

The conversations table stores twin chat history with fields for id, twin_type, title, last_message_at, and metadata. The messages table stores individual messages with fields for id, conversation_id, role (user/assistant), content, timestamp, and attachments (JSON).

### 8.2 Vector Store

The ChromaDB vector store maintains embeddings for the RAG system, enabling semantic search over stored documents and knowledge bases. The vector store organisation follows collection-based structure with appropriate metadata indexing.

Collections include:

The sop_collection stores embeddings of standard operating procedures, enabling retrieval of relevant procedural knowledge during task execution. Metadata includes document type, relevant operations, and timestamp.

The compliance_collection stores embeddings of regulatory documents including ATO guidelines, Fair Work regulations, and Australian business requirements. Metadata includes jurisdiction, topic area, and applicability.

The email_context_collection stores embeddings of past email communications, enabling reference to historical context during response generation. Metadata includes sender, date, thread, and status.

The twin_knowledge_collection stores embeddings of user-provided knowledge specific to each twin's domain. Metadata includes twin type, topic, and confidence level.

The document_context_collection stores embeddings of processed documents, enabling retrieval of relevant context during similar document processing. Metadata includes document type, client, and processing timestamp.

### 8.3 File Storage

File storage maintains documents, audio recordings, and media assets on the local filesystem. The storage organisation follows logical structure with appropriate access controls and lifecycle management.

Directory structure:

```
~/.backpocket/
├── documents/
│   ├── raw/           # Unprocessed uploads
│   ├── processed/     # OCR processed files
│   ├── invoices/      # Generated invoices
│   └── templates/     # Document templates
├── audio/
│   ├── recordings/    # Voice coaching recordings
│   ├── transcriptions/ # Whisper outputs
│   └── synthesis/     # TTS outputs
├── media/             # Images and other media
├── exports/           # Exported data packages
└── backups/           # Local backup storage
```

File naming follows consistent patterns enabling identification and management. UUID-based names prevent conflicts while metadata stored in database enables meaningful organisation. Retention policies manage file lifecycle, with user-configurable settings for automatic cleanup of old files.

---

## 9. Security and Privacy

### 9.1 Privacy Architecture

The privacy architecture implements defense in depth through multiple protective layers. All data remains on user devices by default, with network communication limited to essential external connections (primarily initial model download and optional cloud storage integration when explicitly enabled).

The data layer enforces locality through storage implementation. All database operations occur against local SQLite and ChromaDB instances. File storage uses device filesystem with appropriate access controls. No cloud backup or sync occurs without explicit user configuration.

The AI processing layer maintains privacy through Ollama's localhost-only operation. All model inference occurs on the local device or local network, with no external API calls for AI processing. The only network communication occurs for model download during initial setup and optional integration features.

The application layer implements privacy controls through permission management and data handling policies. Sensitive operations require authentication, and data export requires explicit user action. Audit logging records data access for user review.

### 9.2 Threat Model

The threat model identifies potential attack vectors and corresponding mitigations:

Data exfiltration represents the primary threat, with mitigation through network isolation. All data operations remain bound to the local filesystem with no external transmission paths in standard operation. Network inspection confirms zero outbound connections during normal use.

Model poisoning represents a secondary threat, with mitigation through model verification. Ollama model checksums verify integrity, and GNUPG signatures provide authenticity verification where available. Users retain control over model selection and can verify sources before download.

Memory scraping represents a theoretical threat in multi-user environments, with mitigation through process isolation. Standard single-user deployment presents minimal risk. Multi-user configurations require OS-level permission controls.

Supply chain threats represent an external threat, with mitigation through dependency management. Requirements files pin specific versions, and pip audit identifies known vulnerabilities. Regular updates maintain security while balancing stability requirements.

### 9.3 Data Handling

Data handling practices ensure user data remains under user control:

Data ownership remains with the user throughout the system. No data uploads to external servers by default, and no licensing agreements transfer data ownership. Export functionality enables complete data retrieval in standard formats.

Data export enables users to retrieve their data in portable formats. SQLite databases export as SQL or CSV. Vector stores export as JSON or standard embedding formats. Documents remain in original format or export as PDF.

Data deletion provides complete removal capability. User-initiated deletion removes all associated data from databases and storage. Bulk deletion capabilities support complete account removal when desired.

Data portability enables movement between devices. Backup and restore functionality transfers complete system state to new installations. Users maintain complete control over data location and migration.

---

## 10. Implementation Phases

### 10.1 Phase 1: Foundation (Weeks 1-4)

The foundation phase establishes core infrastructure enabling subsequent feature development. This phase delivers the basic application shell with navigation, core services, and essential integrations.

Week 1 focuses on project setup and core architecture. Activities include Flutter project initialisation with proper structure, dependency installation and verification, navigation framework implementation, and basic theme configuration. Deliverables include a runnable application shell with drawer navigation and theming.

Week 2 focuses on Ollama integration. Activities include ollama_dart package integration, connection management with local/remote detection, model listing and selection UI, and basic chat interface. Deliverables include functional Ollama integration with model selection and basic chat capability.

Week 3 focuses on data layer implementation. Activities include SQLite database setup with schema, CRUD operations for core entities, file storage management, and initial data models. Deliverables include working database layer with core entity management.

Week 4 focuses on navigation and module scaffolding. Activities include drawer navigation implementation, module entry points for all features, placeholder screens for each module, and cross-module routing. Deliverables include complete navigation structure with module access points.

### 10.2 Phase 2: Core Features (Weeks 5-10)

The core features phase implements primary business functionality across all modules. This phase delivers working features for email management, document processing, and twin interaction.

Weeks 5-6 focus on document processing implementation. Activities include image preprocessing pipeline, LLaVA integration for OCR, document classification engine, entity extraction, and storage integration. Deliverables include functional document upload with OCR and classification.

Weeks 7-8 focus on Email module implementation. Activities include email protocol integration, triage rules engine, draft generation, approval workflow, and history management. Deliverables include functional email management with AI assistance.

Weeks 9-10 focus on Twins module implementation. Activities include twin personality configuration, RAG integration for context retrieval, conversation management, and multi-twin coordination. Deliverables include functional twin chat with context-aware responses.

### 10.3 Phase 3: Voice and Advanced Features (Weeks 11-16)

The advanced features phase implements voice coaching and sophisticated capabilities. This phase delivers complete voice module functionality and advanced automation features.

Weeks 11-12 focus on Voice module implementation. Activities include audio recording capability, Whisper STT integration, speech analysis engine, and feedback generation. Deliverables include functional voice coaching with analysis.

Weeks 13-14 focus on Voice module advanced features. Activities include AI roleplay scenarios, TTS integration for voice output, progress tracking, and practice session management. Deliverables include complete voice coaching with practice scenarios.

Weeks 15-16 focus on remaining modules and integration. Activities include Instructions module implementation, Marketing module implementation, Google Sheets integration, and system testing. Deliverables include complete feature set matching deployed website.

### 10.4 Phase 4: Polish and Release (Weeks 17-20)

The polish phase ensures quality and prepares for release. This phase addresses performance optimisation, user experience refinement, and release preparation.

Week 17 focuses on performance optimisation. Activities include profiling and optimisation of AI operations, database query optimisation, UI responsiveness improvements, and memory management. Deliverables include optimised application performance.

Week 18 focuses on testing and bug fixes. Activities include comprehensive testing across all features, issue resolution, edge case handling, and stability improvements. Deliverables include stable, production-ready application.

Week 19 focuses on documentation and preparation. Activities include user documentation, developer documentation, store listing preparation, and release process preparation. Deliverables include complete documentation and release-ready application.

Week 20 focuses on release and deployment. Activities include app store submissions, beta testing programme, initial user onboarding, and monitoring setup. Deliverables include successfully deployed application.

---

## 11. Risk Assessment

### 11.1 Technical Risks

Model execution on mobile devices presents a technical risk related to resource constraints. Mobile devices may lack sufficient memory or processing capability for larger models. Mitigation involves supporting multiple model sizes and providing clear guidance for model selection based on device capabilities.

Audio processing latency presents a risk for real-time voice features. Speech recognition and synthesis may introduce perceptible delays that degrade user experience. Mitigation involves implementing appropriate buffering, providing feedback during processing, and optimising for lowest possible latency.

Offline operation reliability presents a risk when transitioning between online and offline states. Network state changes may disrupt operations that assume consistent connectivity. Mitigation involves implementing graceful degradation and state management for connectivity changes.

### 11.2 Market Risks

User adoption presents a risk related to the paradigm shift required for local-first operation. Users accustomed to cloud-based tools may resist the changes required for local operation. Mitigation involves providing clear guidance, demonstrating benefits, and ensuring smooth transition from existing workflows.

Technical support burden presents a risk related to the diversity of user technical environments. Support requests may increase due to configuration complexity or hardware compatibility issues. Mitigation involves comprehensive documentation, self-service troubleshooting guides, and clear system requirements.

Competition response presents a risk related to potential market entrants or existing providers adding privacy-focused features. Competitors may replicate core value propositions or offer alternatives. Mitigation involves maintaining development momentum, building user loyalty through superior execution, and continuously advancing capabilities.

### 11.3 Operational Risks

Model availability presents a risk related to Ollama model updates or removal. Changes to model availability may impact functionality. Mitigation involves supporting multiple model options and maintaining ability to use alternative models when needed.

Development timeline presents a risk related to complexity of implementation. Technical challenges may extend development timeline beyond planned duration. Mitigation involves regular milestone review, scope adjustment when necessary, and clear communication of timeline changes.

---

## 12. Success Metrics

### 12.1 Technical Metrics

Performance metrics measure technical execution quality. Model response time measures latency from user input to AI response, with target under 3 seconds for standard queries on recommended hardware. Document processing time measures end-to-end OCR processing, with target under 10 seconds for standard documents. Application launch time measures cold start duration, with target under 3 seconds on recommended devices. Memory usage measures baseline application memory footprint, with target under 200MB idle and under 2GB during intensive AI operations.

Reliability metrics measure system stability. Uptime measures availability in typical usage scenarios, with target 99% for locally-operated features. Crash rate measures unexpected termination frequency, with target below 0.1% of sessions. Error rate measures operation failure frequency, with target below 1% of operations.

### 12.2 Business Metrics

User engagement metrics measure adoption and usage. Daily active users measure returning users, with target growth demonstrating product-market fit. Session duration measures time spent in application, with target indicating productive use rather than accidental launches. Feature adoption measures usage of specific features, with target indicating value delivery across all modules.

Business outcome metrics measure value delivered. Task completion measures successful completion of business tasks through the application. Time savings measures reduction in administrative time compared to baseline. Data privacy confidence measures user satisfaction with privacy architecture, with target high satisfaction rating.

---

## 13. Appendix

### 13.1 Glossary

**Agentic RAG**: Architecture combining retrieval-augmented generation with autonomous agent capabilities, enabling AI systems to retrieve relevant context, reason about tasks, and execute multi-step operations.

**ATO**: Australian Tax Office, the Australian government agency responsible for tax collection and administration.

**BAS**: Business Activity Statement, an Australian tax reporting document required for businesses registered for GST.

**ChromaDB**: Vector database for storing and querying embeddings, used in the RAG system for semantic search over documents.

**Gemma**: Family of open-source AI models from Google, available in various parameter sizes for different deployment scenarios.

**Human-in-the-Loop**: Design pattern where AI operations require human approval before executing external actions, ensuring human oversight of automated decisions.

**LLaVA**: Large Language and Vision Assistant, multimodal model family supporting image understanding and text generation.

**Ollama**: Platform for running large language models locally, providing API access to various open-source models.

**OCR**: Optical Character Recognition, technology for converting images of text into machine-readable text.

**RAG**: Retrieval-Augmented Generation, architecture that enhances AI responses by retrieving relevant context from knowledge bases.

**SOPs**: Standard Operating Procedures, documented processes for consistent task execution.

**Whisper**: OpenAI's speech recognition model, providing transcription capabilities for voice processing.

### 13.2 References

- Ollama Documentation: https://github.com/ollama/ollama
- ollama_dart Package: https://pub.dev/packages/ollama_dart
- Flutter Documentation: https://docs.flutter.dev
- BackPocket OS Original Repository: https://github.com/backpocket-os
- LLaVA Model Documentation: https://llava-vl.github.io
- Gemma Model Information: https://ai.google.dev/gemini

---

## 14. Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | April 2026 | BackPocket OS Team | Initial PRD |

---

*This document defines the product requirements for BackPocket OS Flutter application development. Requirements reflect current understanding and may evolve through development process.*