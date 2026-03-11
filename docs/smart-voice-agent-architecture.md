# Smart Voice Agent Platform – Technical Architecture Proposal

**Created for**: Codefeast  
**Use Case**: Multilingual Smart Voice Agent Platform for Service Businesses  

---

## 1. Explanation – How the System Works

### 1.1 What Is This Platform?

The Smart Voice Agent Platform is a **multilingual, cloud-native voice automation system** for service-based businesses. It:

- **Answers inbound phone calls** from customers.
- **Initiates outbound phone calls** for reminders and notifications.
- **Understands and speaks multiple languages**, including 28–35 Indian languages, English, Spanish, German, Chinese, and Japanese.
- **Executes transactional workflows** such as bookings, reservations, visit scheduling, and reminders, and **records all outcomes in connected CRMs** (HubSpot, Salesforce, Zoho, etc.).

Operationally, the platform:

- Provides consistent, policy-aligned greetings and scripts.
- Detects and adapts to the caller’s language and intent in real time.
- Guides the caller through structured flows (e.g., appointment booking, room reservation, site visit scheduling).
- Captures complete interaction data (audio, transcript, summary, and metadata) for analytics and compliance.

### 1.2 Core Capabilities (Executive View)

- **Omnichannel telephony entry point**: Integrates with existing business numbers via Amazon Connect/Chime for inbound and outbound calls.
- **Multilingual conversation handling**: Automatic language detection and localized responses for India, USA, Europe, and Japan.
- **Industry-agnostic booking engine**: Generic data model for service, resource, time, location, and party size that supports healthcare, education, hospitality, salons/spas, real estate, and other service verticals.
- **Model Context Protocol (MCP)**: The voice agent acts as an **MCP client** with a **required set of tools** (availability, booking, CRM updates, notifications, escalation). Tools are exposed via MCP servers so the LLM discovers and invokes them in a standardized, auditable way.
- **CRM and notification integration**: Bi-directional integration with CRMs and messaging channels (SMS/WhatsApp/email), invoked by the agent through MCP tool calls.
- **Analytics and observability**: End-to-end metrics on volume, success/conversion, latency, and agent performance, with drill-down to individual calls where permitted.

### 1.3 How an Inbound Booking Call Works (Cross-Industry Examples)

1. **Call comes in** to the business’s existing phone number.
1. The call is routed to our **Smart Voice Agent** in the cloud.
1. The platform:

   - Looks up the customer in the CRM and internal profile store (DynamoDB) to see if a **preferred language** is already stored.
   - For Indian tenants, optionally presents a short **language selection menu** (DTMF/voice) if no preference is known (for example, “Press 1 for English, 2 for Hindi, 3 for Tamil…”), in parallel with automatic language detection.
   - For non‑Indian tenants, presents a simple **two-option language menu** if no preference is known (for example, “Press 1 for Japanese, 2 for English” in Japan, or “Press 1 for German, 2 for English” in Germany), with automatic language detection and mid-call language switching as fallbacks.

1. Once the language is determined (from profile, user choice, or detection), the agent:

   - Greets the caller in that language.
   - Persists or updates the caller’s **preferred_language** in the CRM and platform store, so that future inbound and outbound calls can start in the right language.

1. The agent then asks questions like:

- “Which service or staff member do you want?” (doctor, course advisor, stylist, property agent, etc.).
- “What date and time would you prefer?”
- “How many guests/people?” (for hotels/events).

1. As the caller replies, the system:

- **Converts speech to text**.
- **Understands the intent** (e.g., book visit, reserve room, schedule site visit, reschedule, cancel).
- **Checks available time slots or inventory** in the business’s booking system or CRM.

1. If a suitable slot is found:

- The agent confirms the date and time.
- Updates the **CRM/booking system** with the booking/visit/reservation.
- Sends a **confirmation SMS/WhatsApp/email** to the customer.

1. If no slot is available:

- The agent offers alternative times.
- Or, if needed, **transfers the call to a human staff member**.

1. After the call:

- The **full audio**, **text transcript**, and a **short summary** are stored securely.
- This can be used for audits, training, and analytics.

### 1.4 How an Outbound Reminder Call Works (Example: Scheduled Appointment/Visit Reminder)

1. The business uploads or syncs a list of upcoming **appointments, visits, or reservations** (for example, tomorrow’s clinic appointments, today’s hotel check‑ins, or scheduled property visits).
1. At the scheduled time, the platform:

   - Automatically **dials each customer**.
   - Fetches the customer profile (CRM + DynamoDB) to read any stored **preferred language**.
   - Greets the customer in their preferred language if available; otherwise, uses the tenant’s default language with automatic language detection as a fallback.

1. The agent explains:

- The purpose of the call (e.g., “This is a reminder for your appointment with Dr. Sharma tomorrow at 11:00 AM. You can confirm, reschedule, or cancel this visit.”).

1. The customer can respond with intents such as:

- **Confirm**: “Yes, I will come as scheduled.”
- **Reschedule**: “I want to change the time to afternoon.”
- **Cancel**: “Please cancel this appointment.”
- **Need more information / other**: “Can you tell me the clinic address?” or “What documents do I need?”
- **Speak to a human**: “I want to talk to someone.”

1. The system then:

- Uses MCP tools (for example, `update_booking`, `check_availability`, `create_booking`, `log_outcome`) to:
  - Mark the appointment/visit as **confirmed**, **rescheduled** (with a new slot), or **canceled** in the CRM/booking system.
  - If rescheduling is requested, propose alternative slots and update the booking accordingly.
- Sends **updated details** (confirmation or new schedule) by SMS/WhatsApp/email as appropriate.
- **Transfers to a human** if the customer requests an agent or if automated handling fails (for example, no suitable slot found).

1. A **short call summary** is stored (for example, “Visit confirmed as scheduled”, “Rescheduled to 4:30 PM”, or “Customer canceled the reservation.”).

### 1.5 Why Multilingual Support Is Critical

- In markets like **India, Europe, and Japan**, customers are far more comfortable speaking in **their local language**.
- Most service businesses (clinics, schools, hotels, salons, real estate agencies, and others) cannot practically hire staff fluent in **30+ languages** across all shifts and locations.
- This platform:
  - Detects the caller’s language automatically (via Transcribe streaming or Call Analytics).
  - Responds in that language with natural, human-like speech (Polly or configured TTS).
  - Supports **code-mixed speech** (e.g., Hindi + English) where the underlying AWS services support it; exact coverage for 28–35 Indian languages depends on current [Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) and [Polly](https://docs.aws.amazon.com/polly/latest/dg/supported-languages.html) language matrices.

This directly improves:

- **Customer satisfaction** – people feel understood.
- **Conversion rates** – fewer drop-offs because of language barriers.
- **Brand perception** – businesses appear modern, accessible, and customer-centric.

### 1.6 Key Business Benefits

- **24/7 availability**: No missed calls during lunch, holidays, or after hours.
- **Higher booking rates**: The agent never forgets to ask for required details and can handle many callers at once.
- **Operational cost savings**: Fewer human agents needed; humans focus on complex or high-value calls.
- **Consistency and compliance**: Every call is handled according to a defined script and policy.
- **Rich analytics**:
  - How many calls came in?
  - How many led to successful bookings?
  - Where are customers dropping off?
  - Average call duration and response times.

For a non-technical executive: **this is your always-on, multilingual, fully-traceable call center assistant that plugs into your existing tools (CRMs, calendars, messaging apps) and scales as your business grows.**

---

## 2. End-to-End Flowcharts

### 2.1 Flowchart 1 — Inbound Booking/Visit/Reservation Call (Multi-Industry)

```mermaid
flowchart TD
    A[Call Received by Business Number] --> B[Route Call to Smart Voice Agent (Amazon Connect)]
    B --> C[Start Streaming Audio]
    C --> D[Fetch Customer Profile & Preferred Language<br/>(CRM + DynamoDB)]
    D --> E{Preferred Language Known?}

    E -->|Yes| F[Play Greeting in Preferred Language]
    E -->|No| G{India Tenant?}

    G -->|Yes| H[Offer Short Language Menu<br/>(Multiple Indian Languages)]
    G -->|No| I[Offer Two-Option Menu<br/>(Native Language / English)]

    H --> J[Confirm Selected Language<br/>& Store Preference]
    I --> J
    F --> K[Understand Caller Intent<br/>(Booking / Visit / Reservation / Other)]
    J --> K

    K -->|Booking/Visit/Reservation Intent| L[Collect Details<br/>(Service/Resource, Date, Time, Party Size, Customer Info)]
    K -->|Non-booking / Other| M[Handle FAQ / Route to Human]

    L --> N[Check Slot/Inventory Availability<br/>(Business Scheduling/Reservation System or CRM)]
    N -->|Slot Available| O[Confirm Booking Details with Caller]
    O --> P[Create/Update Booking in CRM]
    P --> Q[Send Confirmation via SMS/WhatsApp/Email]
    Q --> R[Generate and Store Call Summary & Logs]
    R --> S[End Call]

    N -->|Slot Not Available| T[Offer Alternative Slots]
    T -->|Caller Accepts| O
    T -->|Caller Declines| U[Offer Human Agent or End Call]
    U -->|Transfer to Human| V[Connect to Human Agent Queue]
    U -->|End Call| S

    K -->|Caller Requests Human| V

    %% Call drop handling
    C --> W{Call Dropped?}
    K --> W
    L --> W
    N --> W
    W -->|Yes| X[Persist Partial Data & Mark as Dropped]
    X --> S
    W -->|No| K
```

### 2.2 Flowchart 2 — Outbound Reminder Call (Example: Scheduled Appointment/Visit Reminder)

```mermaid
flowchart TD
    A[Scheduled/Triggered Outbound Campaign] --> B[Fetch Customer List & Context from CRM]
    B --> C[Initiate Outbound Call via Amazon Connect]
    C --> D{Call Answered?}
    D -->|No (No Answer / Busy)| E[Apply Retry Policy or Mark as Not Reached]
    E --> F[Log Outcome in CRM & Analytics]

    D -->|Yes| G[Start Streaming Audio]
    G --> H[Fetch Customer Profile & Preferred Language<br/>(CRM + DynamoDB)]
    H --> I{Preferred Language Known?}

    I -->|Yes| J[Play Personalized Reminder<br/>in Preferred Language]
    I -->|No| K[Language Detection<br/>+ Default Tenant Language]

    K --> J

    J --> L[Capture User Response (STT + NLU)]
    L --> M{Response Type?}

    M -->|Confirm Visit / Stay| N[Update Booking Status<br/>(Confirmed)]
    M -->|Reschedule Requested| O[Check New Slot Availability<br/>(Booking System / CRM)]
    M -->|Cancel Visit / Reservation| P[Update Booking Status<br/>(Canceled)]
    M -->|Need More Information / Other| Q[Handle FAQ or Route to Human]
    M -->|Request Human Agent| R[Transfer Call to Human Agent Queue]

    O -->|New Slot Available| S[Update Booking with New Slot]
    O -->|No Suitable Slot| R

    N --> T[Generate Call Summary & Outcome]
    S --> T
    P --> T
    Q --> T
    R --> T

    T --> U[Store Audio, Transcript, Summary, and Metadata]
    U --> V[Send Optional Notification to Business (Slack/Email)]
    V --> W[End Call]
```

---

## 3. Production Architecture Diagram (AWS)

### 3.1 High-Level Architecture Overview

```mermaid
flowchart TB
    subgraph T["1. Telephony Layer"]
        AC[Amazon Connect / Chime SDK]
    end

    subgraph S["2. Real-Time Streaming Pipeline"]
        direction TB
        KVS[Kinesis Video Streams<br/>Live media from Connect]
        L1[Lambda: KVS consumer + Transcribe orchestrator]
    end

    subgraph SP["3. Real-Time Speech Processing"]
        direction LR
        TRS[Transcribe Streaming]
        POL[Polly TTS]
        LCD[Language Detection]
    end

    subgraph C["4. Conversation Intelligence - MCP"]
        direction TB
        DSG[Dialogue State Manager]
        MCPClient[MCP Client - Voice Agent]
        LLM[LLM Backend<br/>(Bedrock or External Model API)]
        RAG[RAG - OpenSearch]
        DDBState[(DynamoDB State)]
        DSG --> MCPClient
        MCPClient --> LLM
        MCPClient --> RAG
    end

    subgraph MCP["5. MCP Tool Servers"]
        Tools[Booking, CRM, Notify, Escalate]
    end

    subgraph B["6. Business Logic"]
        direction LR
        SFN[Step Functions]
        L2[Lambda - Booking & CRM]
        EVT[EventBridge]
    end

    subgraph I["7. Integration Layer"]
        direction LR
        CRM[(CRMs)]
        MSG[SMS/WhatsApp]
        EM[Email]
        SLK[Slack]
    end

    subgraph D["8. Data Storage"]
        direction LR
        S3Rec[(S3 Audio)]
        DDBConv[(DynamoDB)]
        AUR[(Aurora)]
        OS[(OpenSearch)]
        RS[(Redshift)]
    end

    subgraph O["9. Observability & Evaluation"]
        direction LR
        CW[CloudWatch]
        XR[X-Ray]
        CT[CloudTrail]
        LOBS[LangSmith / Langfuse / Galileo<br/>AI Observability]
    end

    AC -->|Live media stream| KVS
    KVS -->|Audio consumed by| L1
    L1 -->|Audio chunks| TRS
    TRS -->|Partial transcripts| L1
    L1 --> DSG
    L1 --> POL
    POL -->|Audio out| AC
    MCPClient -->|tools/call| Tools
    Tools --> SFN
    Tools --> L2
    L2 --> CRM
    L2 --> MSG
    L2 --> EM
    L2 --> SLK
    L1 --> S3Rec
    L1 --> DDBConv
    L2 --> AUR
    DDBConv --> RS
    AUR --> RS
    AC --> CW
    L1 --> CW
    SFN --> CW
    MCPClient --> LOBS
```

### 3.2 Telephony Layer

- **Amazon Connect / Chime SDK**:
  - Manages **inbound and outbound PSTN calls**.
  - Provides **IVR flows**, call routing, agent queues, and contact flows.
  - Connect flows invoke **AWS Lambda functions** and streaming endpoints.
  - For custom web/mobile clients, **Chime SDK** can be used for WebRTC-based calling.

Key responsibilities:

- Call routing (inbound to voice agent, outbound campaigns).
- Call control (answer, hold, transfer, hang up).
- Bridging audio to/from the **real-time streaming pipeline**.

### 3.3 Real-Time Speech Processing Layer

- **Amazon Transcribe Streaming**:
  - Converts live audio into text **in near real-time**.
  - Provides **partial transcripts** as the user is speaking.
- **Amazon Polly**:
  - Converts text responses into **natural-sounding speech**.
  - Supports multiple languages and voices.
- **Language Detection**:
  - Can be implemented via:
    - Amazon Transcribe’s multi-language support + confidence scores, or
    - Amazon Comprehend’s language detection on partial transcripts.

### 3.4 Real-Time Streaming Pipeline

- **Amazon Kinesis Video Streams (KVS)**:
  - Amazon Connect streams **live customer audio** to KVS (one stream per active call) via the **Start media streaming** block in contact flows. Audio is 8 kHz; streams are created automatically per call.
  - A **Lambda function or container-based consumer** reads audio from KVS using the `GetMedia` API (Kinesis Video Media), decodes the stream, and sends audio chunks to **Amazon Transcribe Streaming** (or **Transcribe Call Analytics streaming** for real-time sentiment, PII, and call analytics).
  - Partial transcripts and events from Transcribe are processed by the same orchestration Lambda.
- **Lambda (Orchestration / KVS consumer)**:
  - Reads customer (and optionally agent) audio from KVS; invokes **Transcribe Streaming** (`StartStreamTranscription`) or **Transcribe Call Analytics** (`StartCallAnalyticsStreamTranscription`) for real-time STT and optional language identification.
  - Subscribes to partial transcript events; manages **turn-taking** (when user stops speaking).
  - Triggers the **conversation intelligence layer** for each partial or full utterance.

Latency strategies:

- Use partial transcripts and confidence thresholds to **start LLM reasoning early**.
- Stream responses from the LLM back to **Polly + Connect** as they become available.

### 3.5 Conversation Intelligence Layer (Model Context Protocol)

The voice agent is implemented as an **MCP (Model Context Protocol) client**. The LLM receives conversation context and **discovers and invokes tools** via MCP in a standardized way, ensuring a clear contract between the agent and backend capabilities (booking, CRM, notifications, escalation).

- **MCP client (voice agent)**:
  - Runs in the conversation pipeline (Lambda/orchestration).
  - Connects to one or more **MCP servers** that expose the **required tool set**.
  - Sends user turns (transcripts + dialogue state) to the **LLM (Amazon Bedrock)**; the model returns tool calls when an action is needed.
  - Executes tool calls via MCP `tools/call`; results are fed back into the conversation for the next turn.
- **Dialogue State Manager (DSM)**:
  - Maintains **per-call state** (caller identity, intent, collected slots, next step).
  - Can be implemented with **Lambda + LangChain/LangGraph** or equivalent; state is persisted in DynamoDB.
- **LLM Conversation Engine (Pluggable Backend, Codefeast-Managed)**:
  - The MCP client calls an abstract **LLM backend** that is always **managed by Codefeast**, not by individual tenants. Codefeast can choose per-environment or per-tenant which backend to use:
    - **Amazon Bedrock**, using models such as Claude, Llama, or Titan; and/or
    - A **Codefeast-hosted model-as-a-service**, exposed via HTTPS APIs (for example, a proprietary model on ECS/EKS, SageMaker, or another LLM endpoint under Codefeast control).
  - A thin adapter layer normalizes prompts, responses, and error handling so the rest of the system is agnostic to which concrete LLM provider Codefeast selects.
  - Receives **tool definitions** from MCP (name, description, input schema); invocations are logged and can be gated for safety and compliance.
- **RAG Layer (DynamoDB + OpenSearch)**:
  - Can be exposed to the agent as **MCP resources** or as context injected by the pipeline (FAQs, industry playbooks).
  - Supplies domain-specific knowledge (policies, menus, availability rules) per tenant/industry.
- **Conversation State Storage (DynamoDB)**:
  - Stores call/session ID, current call language, stored **preferred_language**, tenant/market, current step, and intermediate data (e.g., collected booking fields, retry counts).

#### 3.5.1 Required MCP Tool Set

The following tools are exposed to the agent via **MCP servers** (implemented by Lambda or adapter services that call Step Functions, CRM APIs, and notification gateways). The agent uses these to fulfill booking, visit, reservation, and reminder flows.

| Tool name                 | Purpose                                                                                                  | Typical backend                          |
| ------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `check_availability`      | Query available slots or inventory for a service/resource and date range                                 | Lambda + tenant scheduling system or CRM |
| `create_booking`          | Create or hold a booking/visit/reservation with collected details                                        | Lambda + Step Functions + CRM            |
| `update_booking`          | Modify or cancel an existing booking                                                                     | Lambda + CRM                             |
| `get_customer_context`    | Fetch customer profile or past interactions from CRM (including any stored preferred language)           | Lambda + CRM connector                   |
| `set_language_preference` | Create or update the customer’s stored **preferred_language** in CRM and DynamoDB based on call behavior | Lambda + CRM connector + DynamoDB        |
| `send_confirmation`       | Send confirmation via SMS, WhatsApp, or email                                                            | Lambda + messaging/email provider        |
| `escalate_to_human`       | Transfer call to human agent queue and log reason                                                        | Amazon Connect + Lambda                  |
| `get_faq_or_policy`       | Retrieve FAQ or policy snippet for a topic (optional; can also be RAG context)                           | Lambda + OpenSearch / RAG                |
| `log_outcome`             | Write structured outcome (e.g., “reminder delivered”, “promise to pay”) to CRM and analytics             | Lambda + CRM + EventBridge               |

Tool discovery uses MCP `tools/list`; invocation uses `tools/call` with the tool name and arguments. All invocations are logged (e.g., in CloudWatch and X-Ray) for auditing and latency analysis.

### 3.6 Business Logic Layer (Exposed via MCP Tools)

Business logic is invoked by the **voice agent via MCP tool calls**. MCP servers (Lambda or adapter services) translate tool invocations into calls to Step Functions, CRM, and messaging.

- **AWS Step Functions**:
  - Orchestrates multi-step workflows (booking, outbound campaigns, retry and escalation).
  - Invoked by MCP tools such as `create_booking` and outbound workflow triggers.
- **AWS Lambda**:
  - Implements the handlers behind each MCP tool (availability checks, booking writes, notification sends).
- **Amazon EventBridge**:
  - Receives business events (`CALL_COMPLETED`, `BOOKING_CONFIRMED`, `PAYMENT_REMINDER_SENT`) from Lambda/tool handlers for downstream integrations.

### 3.7 Integration Layer (Used by MCP Tool Handlers and LLM Adapters)

CRM, messaging, external LLMs, and other APIs are not called directly by the LLM; they are called by **Lambda functions or services that implement MCP tool handlers and LLM adapters**. The integration layer is thus behind the MCP tool and adapter boundary.

- **Amazon API Gateway**:
  - Exposes REST APIs for:
    - CRM webhooks and callbacks.
    - Partner integrations.
    - Admin APIs (tenant registration, flow configuration).
    - **Codefeast-hosted LLM endpoints**, when Codefeast runs its own model-as-a-service instead of, or in addition to, Bedrock.
- **Lambda Connectors / Adapters**:
  - CRM: HubSpot, Salesforce, Zoho (e.g., for `get_customer_context`, `create_booking`, `log_outcome`).
  - Messaging: Twilio, WhatsApp Business API, Gupshup, or SMS aggregators (for `send_confirmation`).
  - Email: Amazon SES or external providers (confirmations, reminders).
  - Slack: Alerts and call summaries.
  - **LLM Adapter**: Lambda or container that wraps calls to:
    - Amazon Bedrock (Claude, Llama, Titan).
    - Or Codefeast-hosted LLM APIs, normalizing errors and response format for the MCP client.

### 3.8 Data Storage Layer

- **Amazon S3**:
  - Stores **audio recordings** and supporting artifacts.
  - Encrypted with **SSE-KMS**.
- **Amazon DynamoDB**:
  - Stores:
    - Conversation logs.
    - Call transcripts (optionally chunked).
    - Booking metadata and call outcomes.
- **Amazon Aurora Serverless**:
  - Stores **relational data**:
    - Tenant configurations.
    - Pricing plans.
    - Structured reporting tables requiring SQL.
- **Amazon OpenSearch**:
  - Stores:
    - Vector embeddings for semantic search.
    - Indexed transcripts for fast keyword search.
- **Amazon Redshift**:
  - Acts as the **analytics warehouse**.
  - Holds aggregated metrics and supports BI tools (QuickSight, Tableau, etc.).

### 3.9 Observability Layer

- **Amazon CloudWatch**:
  - Centralized logs and metrics for all services.
  - Custom metrics for:
    - Calls per minute/hour/day.
    - Average/95th-percentile latency.
    - Error rates by component.
- **AWS X-Ray**:
  - Traces calls across Lambdas, APIs, and external calls.
  - Used to debug latency hotspots.
- **AWS CloudTrail**:
  - Captures all **control-plane actions** for auditing.
- **AI Agent Observability & Evaluation (LangSmith / Langfuse / Galileo)**:
  - Optional, non-AWS managed services used to observe and evaluate **LLM agent behavior and conversation quality**.
  - Ingests structured events from the conversation pipeline (inputs, outputs, tool calls, latency, error tags, evaluation scores) via HTTPS APIs or SDKs.
  - Supports:
    - Traces across turns and tool calls (prompt → LLM → MCP tools → responses).
    - Automatic and human-in-the-loop evaluations (e.g., correctness, hallucination risk, policy compliance, tone).
    - Experimentation (A/B testing prompts, models, routing strategies) and regression detection on conversation quality.

### 3.10 AWS Implementation Notes and Constraints

All components in this architecture are implementable on AWS. The following points align the document with current AWS behavior and should be validated at implementation time.

| Area                          | AWS reality                                                                                                                                                               | Implementation note                                                                                                                                                                                                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Connect → real-time audio** | Amazon Connect streams live media to **Amazon Kinesis Video Streams (KVS)** only, not Kinesis Data Streams.                                                               | Use **Start media streaming** in the contact flow; one KVS stream per call. A Lambda or container consumes the stream via `GetMedia` (Kinesis Video Media) and forwards audio to Transcribe.                                                                                                              |
| **Transcribe real-time**      | **Transcribe Streaming** (`StartStreamTranscription`) and **Transcribe Call Analytics** (`StartCallAnalyticsStreamTranscription`) support real-time, bidirectional audio. | Use PCM/Opus/FLAC; 16 kHz recommended. Call Analytics adds real-time sentiment, PII, and language identification. Streaming language support is a subset of batch; check [supported languages](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html) for Indian and other languages. |
| **Polly**                     | Supports multiple languages and voices; Indian languages include Hindi and Indian English (e.g. Aditi, Kajal).                                                            | For 28–35 Indian languages, verify [Polly supported languages](https://docs.aws.amazon.com/polly/latest/dg/supported-languages.html); some languages may need batch or third-party TTS for full coverage.                                                                                                 |
| **Bedrock**                   | Claude (Anthropic), Llama (Meta), and Titan (Amazon) are available; Titan is strong for embeddings and image, Claude/Llama for chat.                                      | Use **InvokeModelWithResponseStream** for streaming LLM responses. Lambda can stream Bedrock responses to the client via Lambda response streaming (Function URL or API Gateway).                                                                                                                         |
| **MCP**                       | Model Context Protocol is **not** an AWS service.                                                                                                                         | MCP servers and client run in your stack: e.g. Lambda (with adapter), containers (ECS/EKS), or EC2. Tool discovery (`tools/list`) and invocation (`tools/call`) are implemented by your code and can call Lambda, Step Functions, and external APIs.                                                      |
| **OpenSearch**                | Amazon OpenSearch Service supports vector search and full-text search.                                                                                                    | Use for RAG (embeddings + hybrid search) and transcript search. Same VPC/security and IAM as rest of platform.                                                                                                                                                                                            |
| **Connect + Lex**             | Optional: Amazon Lex can power bots inside Connect.                                                                                                                       | This design uses a **custom voice agent** (Bedrock + MCP) instead of Lex; Connect still handles telephony and can pass audio to your streaming pipeline (KVS → Lambda → Transcribe → Bedrock).                                                                                                            |

**References (AWS docs):** [Connect live media streaming](https://docs.aws.amazon.com/connect/latest/adminguide/customer-voice-streams.html), [Transcribe streaming](https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html), [Transcribe Call Analytics streaming](https://docs.aws.amazon.com/transcribe/latest/dg/call-analytics-streaming.html), [Bedrock streaming](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-runtime_example_bedrock-runtime_InvokeModelWithResponseStream_AnthropicClaude_section.html).

---

## 4. Data & Storage Plan

**Assumptions:**

- Average call duration: **5 minutes**.
- Audio format: **8 kHz, mono, compressed (e.g., Opus/MP3)** ≈ **8–16 KB/s** → ~**3–5 MB per call** (conservative: 5 MB).
- Transcript length: ~750–1,000 words per call (~5–7 KB plain text).
- Summary and metadata are relatively small (KB-level).

| Data Type        | Assumption                                                      | Estimated Size per Call | Retention Policy                      | AWS Storage Service       |
| ---------------- | --------------------------------------------------------------- | ----------------------- | ------------------------------------- | ------------------------- |
| Audio Recording  | 5 min call, compressed audio ~5 MB                              | **5 MB**                | 6–24 months (configurable per tenant) | S3 (versioned, SSE-KMS)   |
| Transcript       | 750–1,000 words, stored as text/JSON                            | **5–10 KB**             | 24+ months (for analytics & QA)       | DynamoDB (hot), S3 (cold) |
| Summary Notes    | Short structured summary (intent, outcome, sentiment)           | **1–2 KB**              | 24+ months                            | DynamoDB                  |
| Booking Metadata | Customer ID, time, resource, status, channel                    | **2–4 KB**              | 36+ months (for reporting)            | DynamoDB / Aurora         |
| Agent Logs       | Turn-level logs (timestamps, latency, errors, intents, actions) | **10–30 KB**            | 12–24 months (summarized to Redshift) | S3 (raw), Redshift (agg.) |

Data lifecycle:

- Recent data (0–90 days):
  - **DynamoDB** (fast query for recent interactions).
  - **S3 Standard** for audio.
- Warm data (3–12 months):
  - **DynamoDB → S3** export.
  - **S3 Standard-IA / S3 Intelligent-Tiering**.
- Cold data (>12 months):
  - **S3 Glacier / Glacier Deep Archive** as per client compliance.

---

## 5. Cost & Scaling Analysis

> Note: These are **order-of-magnitude estimates** based on public AWS pricing (approximate) and typical usage patterns. Exact costs will vary by region and negotiated rates.

### 5.1 Core Cost Assumptions

- **Average call duration**: 5 minutes.
- **Telephony (Amazon Connect usage)**:
  - Contact center usage + per-minute PSTN. Approx: **$0.015 per minute** blended (inbound/outbound India/US mix).
  - Call cost per 5 min: ~**$0.075**.
- **Amazon Transcribe Streaming**:
  - Approx **$0.024 per audio minute** → 5 min ≈ **$0.12**.
- **Amazon Polly**:
  - Approx **$16 per 1M characters**.  
  - Assume 700 characters per minute spoken (≈3,500 chars / call) → **$0.000056 per call** (~negligible compared to STT/LLM).
- **LLM (Amazon Bedrock)**:
  - Assume $0.002 per 1K input tokens and $0.006 per 1K output tokens (example mid-tier model).  
  - Assume 3K tokens in + 2K tokens out per call → 5K tokens → **$0.025 per call**.
- **Storage**:
  - Audio (5 MB) @ $0.023/GB-month → per call: ~$0.000115/month.
  - DynamoDB/Redshift costs relatively minor on a per-call basis at these volumes.
- **Monitoring & overhead**:
  - Add **~15% overhead** for logs, monitoring, data transfer, etc.

### 5.2 Per-Call Cost Approximation

| Component             | Estimated Cost per 5-min Call |
| --------------------- | ----------------------------- |
| Telephony (Connect)   | **$0.075**                    |
| STT (Transcribe)      | **$0.120**                    |
| TTS (Polly)           | **$0.0001**                   |
| LLM (Bedrock)         | **$0.025**                    |
| Storage (S3, DBs)     | **$0.001**                    |
| Monitoring & Overhead | **~$0.03**                    |
| **Total (approx.)**   | **~$0.25 per call**           |

We will use **$0.25/call** as a working assumption.

### 5.3 Scenario 1 – Small Client (2,000 Calls/Month)

- Calls/month: **2,000**.
- Raw usage cost: **2,000 × $0.25 = $500/month**.
- With 15–20% buffer for regional variations and unexpected load:
  - **Estimated total cloud cost**: **$550–$600/month**.

### 5.4 Scenario 2 – Medium Client (20,000 Calls/Month)

- Calls/month: **20,000**.
- Raw usage cost: **20,000 × $0.25 = $5,000/month**.
- With volume discounts and optimization (e.g., batching, model choice, partial processing):
  - Likely effective cost: **$4,000–$5,000/month**.
- Including monitoring, analytics, and backup overhead:
  - **Estimated total**: **$4,500–$5,500/month**.

### 5.5 Scenario 3 – Large Client (200,000 Calls/Month)

- Calls/month: **200,000**.
- Raw usage cost: **200,000 × $0.25 = $50,000/month**.
- At this scale:
  - Aggressive optimizations:
    - **Cheaper STT/TTS in some languages** where quality allows.
    - **Token optimization** for LLM calls (shorter prompts, tools-first flows).
    - Use of **tiered model mix** (cheaper models for simple reminders, premium models for complex flows).
  - Reasonable target: **$35,000–$45,000/month**.

### 5.6 Scaling Characteristics

- **Telephony**:
  - Amazon Connect scales linearly; capacity can be configured via concurrency limits.
- **Lambdas & Step Functions**:
  - Fully managed, auto-scale based on concurrency.
- **Transcribe & Polly**:
  - Designed for large-scale streaming with soft limits that can be increased.
- **Bedrock**:
  - Scales with provisioned or on-demand throughput. For large clients, consider **provisioned throughput**.
- **DynamoDB**:
  - Adaptive capacity, on-demand mode for unpredictable workloads.
- **Kinesis Video Streams**:
  - One stream per active call; scaling is automatic (streams created on demand). Service quotas apply per account/region; request increases for high concurrency.

At 200,000 calls/month (~6,700 calls/day, ~280 calls/hour on average), the system can run comfortably on modest configurations, with headroom for peaks (e.g., reminders spiking in specific hours).

---

## 6. Latency & Performance Strategy

Target: **End-to-end response latency  2 seconds** from user finishing a sentence to hearing the agent’s spoken response.

### 6.1 Streaming Speech Recognition

- Use **Amazon Transcribe Streaming** with:
  - Partial hypotheses to get text as the user speaks.
  - Voice activity detection to identify when a user has likely finished speaking.

### 6.2 Partial Transcript Processing

- As soon as partial transcripts reach a **confidence threshold** or contain clear intent (e.g., “Yes”, “No”, a date, a time), the **Dialogue State Manager**:
  - Starts evaluating the next action.
  - Can pre-fetch data (e.g., doctor availability, booking slots).

This overlaps **thinking time with speaking time**, reducing perceived latency.

### 6.3 Streaming LLM Responses

- Use **Bedrock with streaming output**:
  - LLM starts generating tokens as soon as it has enough context.
  - The system pipes tokens to **Polly** to begin speech synthesis early.
  - Amazon Connect plays audio as the response is synthesized.

User perceives near real-time responsiveness even if full sentence generation takes longer.

### 6.4 Caching Conversation State

- Conversation state cached in **DynamoDB** and in-memory inside the Lambda execution context:
  - Avoids repeated loading of context from database for every turn.
  - Use compact, structured state rather than full raw transcripts.

### 6.5 Parallel Processing

- Parallelize:
  - **Availability checks** (multiple calendars/CRMs).
  - **Notification triggers** (SMS, email, Slack) off the main call path using **EventBridge**.
  - **Analytics ingestion** as asynchronous processes.

This keeps the **call path focused only on essential user-facing operations**.

### 6.6 Performance Tuning

- Keep prompts **compact and task-optimized**.
- Use **MCP tools-first pattern**:
  - The LLM chooses which MCP tool to call and with what arguments; execution is handled by deterministic MCP server implementations (Lambda), reducing token use and latency (e.g., `check_availability`, `create_booking`).
- Preload frequent context (e.g., standard FAQs and industry-specific policies) via RAG or MCP resources for efficient retrieval.

---

## 7. Risk & Compliance

### 7.1 Call Recording Consent

- Provide **configurable call opening message**:
  - “This call may be recorded for quality and training purposes.”
  - Allow tenant-specific scripts based on legal requirements in India, EU, US, Japan.
- Optional **DTMF or verbal opt-out**:
  - If the user objects, reduce data retention or disable recording.

### 7.2 GDPR and PII Protection

- **Data Minimization**:
  - Store only required personal data (phone number, name, booking details).
- **Encryption**:
  - At rest:
    - **S3, DynamoDB, Aurora, Redshift** encrypted with **AWS KMS-managed keys**.
  - In transit:
    - All internal APIs via **TLS**.
- **Access Control**:
  - Fine-grained **IAM roles** for services.
  - Tenant-level access control for dashboards and APIs.
- **Data Subject Rights** (for EU/UK clients):
  - Provide tools/APIs to:
    - Search for user data by identifier.
    - Export or delete per data subject.

### 7.3 Opt-Out Handling & Spam Prevention

- Maintain **suppression lists per tenant**:
  - Numbers that must not be called (user requested stop, DNC lists).
- Enforce:
  - **Rate limiting** per tenant for outbound campaigns.
  - **Compliance checks** before outbound dialing (time of day, country rule).

### 7.4 Secure Access to Call Data

- Use **role-based access control** in the admin portal:
  - Agent-level vs supervisor-level vs admin-level permissions.
- Restrict access to:
  - Audio playback.
  - Full transcripts and metadata.
- **Audit logging** via CloudTrail and application logs:
  - Who accessed which call, when, and what actions were taken.

### 7.5 AWS Security Features

- **IAM**:
  - Least-privilege roles for Lambdas, Connect, Bedrock, Kinesis Video Streams, etc.
- **KMS**:
  - CMKs (Customer Managed Keys) for S3, DynamoDB, Aurora, Redshift.
- **VPC**:
  - Private subnets for sensitive services.
  - Access to external APIs via **NAT gateways** or **VPC endpoints**.
- **Security Hub / GuardDuty (optional)**:
  - Continuous monitoring for misconfigurations or threats.

---

## 8. MVP Development Plan

### 8.1 Roadmap Overview

Focus on **smallest functional system** that can:

- Handle **one or two languages initially** (e.g., English + Hindi).
- Support **basic inbound booking/visit/reservation flows** across a small set of appointment-based service industries (e.g., clinics, salons, small hotels).
- Provide **basic call logs and summaries**.

### 8.2 MVP Development Table

| Timeframe | Milestone                | Features                                                                                                                                 | Target Market                                |
| --------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| Week 1–2  | Basic Voice Prototype    | - Simple inbound call via Amazon Connect - English/Hindi greeting - Manual capture of booking/visit details (no CRM)                     | Internal demo, early design partners (India) |
| Week 3–4  | Inbound Booking MVP      | - Language detection (2–3 languages) - Generic booking/visit/reservation flow (service/resource, date, time) - Store transcripts & audio | Small clinics, salons, small hotels          |
| Month 2   | CRM & Notifications      | - Integrations with 1 CRM (e.g., Zoho) - SMS/WhatsApp/email confirmations - Basic analytics dashboard                                    | Clinics, salons, hotels, real estate         |
| Month 3   | Outbound Reminders v1    | - Outbound reminders for appointments, visits, and payments - Simple campaign management - Structured call summaries                     | Healthcare, education, real estate, salons   |
| Month 4   | Multilingual Expansion   | - Add 8–10 more Indian languages - Add Spanish/German - Better language detection                                                        | India + initial EU customers                 |
| Month 5–6 | Scalable Multi-Tenant v1 | - Tenant configuration and billing - Role-based access control - Redshift-based analytics & reports                                      | India, USA, Europe, Japan                    |

### 8.3 MVP Scope Constraints

- Start with:
  - **A small group of appointment-based industries** (e.g., clinics, salons, small hotels), but keep flows and data models **domain-agnostic** so new industries (schools/colleges, real estate, other services) can be added without redesign.
  - **Limited language set** then scale up.
- Outbound campaigns:
  - Start with **appointment/visit reminders and basic confirmations** before expanding to payment reminders and marketing.
- Analytics:
  - Phase 1: simple metrics (total calls, success rate, average duration).
  - Phase 2: advanced funnels, per-intent conversion, latency breakdown.

---

## 9. Summary

This architecture describes the **platform Codefeast is developing**—a scalable, low-latency, multilingual voice agent system built on proven AWS services for its clients (tenant businesses).  
The **AI agent uses the Model Context Protocol (MCP)** to discover and invoke a **required set of tools** (availability, booking, CRM, notifications, escalation), keeping a clear contract between the LLM and backend systems.  
It balances **real-time streaming performance** (Kinesis Video Streams, Transcribe Streaming, Polly, Bedrock) with **robust data storage and analytics** (S3, DynamoDB, Redshift) and **enterprise-grade security** (IAM, KMS, CloudTrail).  
The MVP roadmap focuses on delivering value quickly—starting with a focused inbound booking/visit/reservation assistant—while laying the foundations for a full **global, multi-tenant Smart Voice Agent platform** serving diverse service industries.
