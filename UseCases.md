# Use Cases & Design

## Table of Contents
1. [Use Case 1: Create Complete Study Schedule](#use-case-1-create-complete-study-schedule)
2. [Use Case 2: Get AI Study Assistance](#use-case-2-get-ai-study-assistance)
3. [Use Case 3: Export Study Schedule as PDF](#use-case-3-export-study-schedule-as-pdf)
4. [High-Level System Design](#high-level-system-design)
5. [Data Flow Diagram](#data-flow-diagram)

---

## Use Case 1: Create Complete Study Schedule

### **UC-01: Create Complete Study Schedule**

**Actor**: Student (University/High School)

**Trigger**: Student has an upcoming exam/project deadline and wants to create a structured study plan

**Preconditions**:
1. Student has access to a web browser
2. Application is loaded and running
3. Student knows their exam deadline
4. Student has identified topics to study
5. Student knows their available study time slots during the week

**Main Flow**:

**Step 1: Set Academic Goal**
1. Student navigates to the Study Planner application
2. System displays Step 1: Goal Setting screen
3. Student selects goal type from options:
   - Final Exam
   - Midterm Exam
   - Project Deadline
   - Presentation
   - Assignment
   - Quiz
4. Student enters course/subject name (e.g., "Data Structures & Algorithms")
5. Student selects deadline date from calendar picker
6. Student selects preferred session length (45/60/90/120 minutes)
7. Student clicks "Continue to Topics"
8. System validates all fields are filled
9. System advances to Step 2

**Step 2: Add Study Topics**
1. System displays Step 2: Topics screen with one empty topic row
2. Student enters first topic name (e.g., "Binary Search Trees")
3. Student selects difficulty level:
   - Easy (🟢)
   - Medium (🟡)
   - Hard (🔴)
4. Student selects priority level:
   - Low
   - Medium
   - High
5. Student clicks "Add Another Topic" to add more topics
6. Steps 2-5 repeat for each additional topic
7. Student can remove topics using trash icon
8. Student clicks "Continue to Availability"
9. System validates at least one topic has a name
10. System advances to Step 3

**Step 3: Define Weekly Availability**
1. System displays Step 3: Availability screen with 7 days (Monday-Sunday)
2. For each day student is available:
   a. Student clicks "Add Slot" button for that day
   b. System adds a time slot row
   c. Student selects start time (e.g., "09:00")
   d. Student selects end time (e.g., "11:00")
3. Student can add multiple slots per day
4. Student can remove slots using trash icon
5. Student clicks "Generate Schedule"
6. System validates at least one time slot exists
7. System calculates schedule using intelligent algorithm
8. System advances to Step 4

**Step 4: View Generated Schedule**
1. System displays comprehensive study schedule
2. Student reviews:
   - Schedule header with goal, deadline, total hours
   - Daily breakdown of study sessions
   - Topics assigned to specific time slots
   - Difficulty indicators and revision sessions
   - Pro tips for effective studying
3. Student can either:
   - Download schedule as PDF
   - Start a new plan
   - Get AI assistance via chatbot

**Postconditions**:
- Student has a concrete, actionable study schedule
- Schedule is balanced across available time
- Difficult topics have more allocated time
- Revision sessions are included for critical topics
- Schedule is ready for export/use

**Alternate Flow 1: Missing Required Information**
- **Point of Divergence**: Step 1.8 or Step 2.9 or Step 3.6
- **Alternate Steps**:
  1. System detects missing required fields
  2. System displays alert: "Please fill in all fields"
  3. Student remains on current step
  4. Student completes missing information
  5. Flow resumes at main flow

**Alternate Flow 2: Student Wants to Modify Earlier Steps**
- **Point of Divergence**: Any step in the wizard
- **Alternate Steps**:
  1. Student clicks "Back" button
  2. System navigates to previous step
  3. Student modifies information
  4. Student clicks Continue
  5. System validates and proceeds
  6. Flow resumes at main flow

**Alternate Flow 3: No Available Time Slots**
- **Point of Divergence**: Step 3.6
- **Alternate Steps**:
  1. Student clicks "Generate Schedule" without adding time slots
  2. System displays alert: "Please add at least one time slot"
  3. Student adds availability
  4. Flow resumes at Step 3.6

**Exception Flow: Deadline in the Past**
- **Point of Divergence**: Step 1.5
- **Exception Steps**:
  1. Student attempts to select a past date
  2. System prevents selection (date picker min = today)
  3. Student must select today or future date
  4. Flow resumes at Step 1.6

---

## Use Case 2: Get AI Study Assistance

### **UC-02: Get AI Study Assistance**

**Actor**: Student

**Trigger**: Student needs study tips, motivation, or advice on time management

**Preconditions**:
1. Student is on any page of the application
2. AI chatbot backend is running (API key configured)
3. Student has internet connection

**Main Flow**:

1. Student clicks floating "AI Study Assistant" button (bottom-right corner with Sparkles icon)
2. System opens AI chatbot modal dialog
3. System displays welcome message:
   - "Hi! I'm your AI Study Assistant"
   - "Ask me about study tips, time management, or any study-related questions!"
4. Student types question in text input area (e.g., "How can I stay focused while studying?")
5. Student presses Enter or clicks Send button
6. System displays user message in chat (right-aligned, gradient background)
7. System sends request to `/api/chat` endpoint with:
   - Current message
   - Conversation history
8. System displays loading spinner
9. Backend AI service (Cerebras with llama-3.3-70b model) processes request
10. System receives streaming response via Server-Sent Events (SSE)
11. System displays AI response in real-time (left-aligned, white background)
12. System renders markdown formatting (bold, lists, emojis, etc.)
13. Student reads AI response
14. Student can:
    - Ask follow-up questions (repeats steps 4-12)
    - Close chat modal
    - Continue conversation

**Postconditions**:
- Student receives helpful study advice
- Conversation history is maintained within session
- Student feels supported and motivated

**Alternate Flow 1: Empty Message**
- **Point of Divergence**: Step 5
- **Alternate Steps**:
  1. Student clicks Send with empty input
  2. System does nothing (Send button disabled)
  3. Student must type message first
  4. Flow resumes at Step 4

**Alternate Flow 2: Multiple Questions**
- **Point of Divergence**: Step 13
- **Alternate Steps**:
  1. Student asks another question
  2. System appends new user message to chat
  3. System includes full conversation history in API request
  4. AI provides contextual response based on conversation
  5. Flow resumes at Step 6

**Exception Flow: AI Service Unavailable**
- **Point of Divergence**: Step 9
- **Exception Steps**:
  1. AI service fails to respond (API error, network issue)
  2. System catches error
  3. System displays error message: "Sorry, there was an error processing your request."
  4. Student can try again or close chat
  5. Flow ends

**Exception Flow: Slow Network**
- **Point of Divergence**: Step 10
- **Exception Steps**:
  1. Response takes longer than expected
  2. System continues showing loading spinner
  3. Student waits for response
  4. Eventually response arrives or times out
  5. Flow resumes at Step 11 or goes to Exception Flow above

---

## Use Case 3: Export Study Schedule as PDF

### **UC-03: Export Study Schedule as PDF**

**Actor**: Student

**Trigger**: Student wants to save/print their generated study schedule

**Preconditions**:
1. Student has completed Use Case 1 (schedule is generated)
2. Student is viewing Step 4: Schedule Display
3. Browser supports PDF download

**Main Flow**:

1. Student reviews generated schedule on screen
2. Student clicks "Download PDF" button (gradient button with download icon)
3. System collects schedule data:
   - Goal name and type
   - Deadline date
   - Total study hours
   - Total sessions count
   - All scheduled days and sessions
   - Pro tips
4. System initializes jsPDF document
5. System creates professional PDF layout:

   **Page 1 Header:**
   - Indigo gradient header bar
   - Title: "Study Schedule"
   - Subtitle: Course/Subject name
   - Deadline and goal type

   **Summary Section:**
   - Total Study Time: X hours
   - Total Sessions: Y
   - Session Length: Z minutes

   **Daily Schedule Sections:**
   For each day:
   - Day header (e.g., "Monday, Dec 9")
   - Table with columns: Topic | Time | Duration | Level
   - Color-coded difficulty indicators (🔴🟡🟢)
   - Revision session markers (↻)

   **Pro Tips Section:**
   - Yellow background box
   - 3 randomly selected study tips

   **Footer:**
   - Page numbers
   - "Generated with Study Planner" branding

6. System handles pagination (adds new page if content exceeds 250mm)
7. System generates PDF file
8. System triggers browser download
9. Browser saves file as: `Study-Schedule-[CourseName].pdf`
10. Student receives downloaded PDF
11. Student can view/print PDF offline

**Postconditions**:
- PDF file is downloaded to student's device
- PDF contains complete, formatted study schedule
- PDF is printable and shareable
- Student can reference schedule offline

**Alternate Flow 1: Long Schedule (Multiple Pages)**
- **Point of Divergence**: Step 6
- **Alternate Steps**:
  1. System detects Y-position exceeds page limit (250mm)
  2. System calls `doc.addPage()`
  3. System continues rendering on new page
  4. System adds page numbers to all pages
  5. Flow resumes at Step 7

**Alternate Flow 2: Student Wants Different Format**
- **Point of Divergence**: After Step 11
- **Alternate Steps**:
  1. Student closes PDF
  2. Student returns to application
  3. Student can click "Download PDF" again (generates fresh PDF)
  4. Flow resumes at Step 3

**Exception Flow: Browser Blocks Download**
- **Point of Divergence**: Step 8
- **Exception Steps**:
  1. Browser popup blocker prevents download
  2. System cannot force download
  3. Browser shows "Download blocked" notification
  4. Student manually allows download
  5. Flow resumes at Step 9

**Exception Flow: PDF Generation Error**
- **Point of Divergence**: Step 7
- **Exception Steps**:
  1. jsPDF library encounters error (memory limit, invalid data)
  2. System catches JavaScript error
  3. System logs error to console
  4. System displays alert: "Failed to generate PDF. Please try again."
  5. Student can retry or report issue
  6. Flow ends

---

## High-Level System Design

### Architecture Overview

The Study Session Planner follows a **client-side focused architecture** with minimal backend services:

```
┌─────────────────────────────────────────────────────────────┐
│                         USER INTERFACE                       │
│  (Next.js 14 React App - Client-Side Rendered)              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐ │
│  │   Step 1:      │  │   Step 2:      │  │   Step 3:     │ │
│  │  Goal Setting  │→ │  Topics        │→ │  Availability │ │
│  │                │  │  Management    │  │               │ │
│  └────────────────┘  └────────────────┘  └───────────────┘ │
│                                                    ↓         │
│                          ┌────────────────────────────┐     │
│                          │   Step 4:                  │     │
│                          │   Schedule Display         │     │
│                          │   + PDF Export             │     │
│                          └────────────────────────────┘     │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │   Floating AI Chatbot                                 │  │
│  │   (Modal Overlay - Always Accessible)                 │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              ↓
                    ┌──────────────────┐
                    │  Client-Side     │
                    │  Services        │
                    └──────────────────┘
                              ↓
      ┌───────────────────────┼───────────────────────┐
      ↓                       ↓                       ↓
┌────────────┐     ┌──────────────────┐    ┌────────────────┐
│ Schedule   │     │  PDF Generation  │    │  AI Chat API   │
│ Algorithm  │     │  (jsPDF)         │    │  (Next.js API) │
│ (Client)   │     │  (Client-Side)   │    │                │
└────────────┘     └──────────────────┘    └────────────────┘
                                                     ↓
                                          ┌──────────────────┐
                                          │  Cerebras Cloud  │
                                          │  LLM Service     │
                                          │  (llama-3.3-70b) │
                                          └──────────────────┘
```

### Component Breakdown

#### **1. Frontend (Client-Side)**
- **Technology**: Next.js 14.2, React 18
- **Styling**: Tailwind CSS with custom gradients
- **State Management**: React hooks (useState, useEffect)
- **Responsibilities**:
  - User interface rendering
  - Form validation
  - Schedule generation algorithm
  - PDF creation
  - AI chat UI

#### **2. Scheduling Algorithm (Client-Side)**
- **Location**: `/app/code/page.js` - `generateSchedule()` function
- **Inputs**:
  - Topics with difficulty and priority
  - Weekly availability (time slots)
  - Session length preference
  - Deadline date
- **Processing**:
  1. Calculate total available minutes
  2. Assign weights to topics (difficulty × priority)
  3. Allocate time proportionally to topic weights
  4. Distribute sessions across available time slots
  5. Add revision sessions in final 3 days
- **Output**: Array of daily schedules with assigned topics

#### **3. PDF Export Service (Client-Side)**
- **Technology**: jsPDF + jspdf-autotable
- **Location**: `/app/code/page.js` - `exportScheduleToPDF()` function
- **Responsibilities**:
  - Professional PDF formatting
  - Table generation for daily schedules
  - Page management (auto-pagination)
  - Color-coded difficulty levels
  - File download trigger

#### **4. AI Chat API (Server-Side)**
- **Technology**: Next.js API Routes
- **Location**: `/app/api/chat/route.js`
- **Model**: Cerebras Cloud - llama-3.3-70b
- **Features**:
  - Server-Sent Events (SSE) streaming
  - Conversation history (last 10 messages)
  - Study-focused system prompt
  - Error handling

### Data Models

#### **Topic Model**
```javascript
{
  name: string,           // "Binary Search Trees"
  difficulty: string,     // "easy" | "medium" | "hard"
  priority: string,       // "low" | "medium" | "high"
  weight: number,         // Calculated: base × difficulty × priority
  allocatedMinutes: number, // Calculated total time
  sessions: [             // Assigned study sessions
    { duration: number, date: string }
  ]
}
```

#### **Availability Model**
```javascript
{
  monday: [
    { start: "09:00", end: "11:00" },
    { start: "14:00", end: "16:00" }
  ],
  tuesday: [...],
  // ... other days
}
```

#### **Schedule Model**
```javascript
[
  {
    date: "Dec 9",        // Display format
    day: "Monday",
    sessions: [
      {
        topic: "Binary Search Trees",
        time: "09:00 - 11:00",
        duration: 90,     // minutes
        type: "learning" | "revision",
        difficulty: "easy" | "medium" | "hard" | "revision"
      }
    ]
  }
]
```

#### **Chat Message Model**
```javascript
{
  type: "user" | "assistant",
  content: string         // Supports markdown
}
```

---

## Data Flow Diagram

### Flow 1: Schedule Generation

```
┌──────────┐
│  USER    │
└────┬─────┘
     │
     │ 1. Enter Goal (subject, deadline, session length)
     ↓
┌────────────────┐
│   Step 1 UI    │
│  (Goal Form)   │
└────┬───────────┘
     │ 2. Submit
     ↓
┌────────────────┐
│  Validation    │ ─── Invalid ──→ Show Error
└────┬───────────┘
     │ Valid
     ↓
┌────────────────┐
│   Step 2 UI    │ ←──┐
│  (Topics)      │    │ 4. Add Another Topic
└────┬───────────┘    │
     │ 3. Enter topic │
     │    (name,      │
     │    difficulty, │
     │    priority)   │
     ├────────────────┘
     │ 5. Continue
     ↓
┌────────────────┐
│   Step 3 UI    │ ←──┐
│ (Availability) │    │ 7. Add Time Slot
└────┬───────────┘    │
     │ 6. Select days │
     │    and times   │
     ├────────────────┘
     │ 8. Generate Schedule
     ↓
┌────────────────────────────────┐
│  SCHEDULING ALGORITHM          │
│  (Client-Side JavaScript)      │
│                                │
│  1. Calculate total minutes    │
│  2. Compute topic weights      │
│  3. Allocate time per topic    │
│  4. Distribute across slots    │
│  5. Add revision sessions      │
└────┬───────────────────────────┘
     │ 9. Schedule Array
     ↓
┌────────────────┐
│   Step 4 UI    │
│  (Schedule     │
│   Display)     │
└────┬───────────┘
     │
     │ 10. User views schedule
     ↓
┌────────────┐
│    USER    │
└────────────┘
```

### Flow 2: AI Chat Interaction

```
┌──────────┐
│  USER    │
└────┬─────┘
     │ 1. Click "AI Study Assistant" button
     ↓
┌────────────────┐
│  AI Chat UI    │
│  (Modal Open)  │
└────┬───────────┘
     │ 2. Type question
     │ 3. Click Send
     ↓
┌────────────────────────┐
│  Frontend State        │
│  - Add user message    │
│  - Set loading = true  │
└────┬───────────────────┘
     │ 4. POST /api/chat
     │    { message, conversationHistory }
     ↓
┌────────────────────────────────┐
│  Backend API Route             │
│  /app/api/chat/route.js        │
│                                │
│  1. Receive request            │
│  2. Build messages array:      │
│     - System prompt            │
│     - Last 10 history messages │
│     - Current message          │
└────┬───────────────────────────┘
     │ 5. API call to Cerebras
     ↓
┌────────────────────────────────┐
│  Cerebras Cloud                │
│  LLM: llama-3.3-70b            │
│  - Temperature: 0.2            │
│  - Stream: true                │
│  - Max tokens: 2048            │
└────┬───────────────────────────┘
     │ 6. SSE Stream Response
     ↓
┌────────────────────────────────┐
│  Backend API Route             │
│  - Create ReadableStream       │
│  - Encode chunks as SSE        │
│  - Send: data: {...}\n\n       │
└────┬───────────────────────────┘
     │ 7. Stream to client
     ↓
┌────────────────────────────────┐
│  Frontend Chat Handler         │
│  - Read stream chunks          │
│  - Parse SSE data              │
│  - Extract content delta       │
│  - Accumulate message          │
│  - Update UI in real-time      │
└────┬───────────────────────────┘
     │ 8. Display complete response
     ↓
┌────────────────┐
│  AI Chat UI    │
│  - Show AI msg │
│  - Markdown    │
│  - loading=off │
└────┬───────────┘
     │ 9. User reads response
     ↓
┌────────────┐
│    USER    │
└────────────┘
```

### Flow 3: PDF Export

```
┌──────────┐
│  USER    │
└────┬─────┘
     │ 1. Click "Download PDF"
     ↓
┌────────────────────────────────┐
│  exportScheduleToPDF()         │
│  (Client-Side Function)        │
│                                │
│  1. Create new jsPDF doc       │
│  2. Add header (indigo bg)     │
│  3. Add title & subtitle       │
│  4. Add summary section        │
└────┬───────────────────────────┘
     │ 2. For each day in schedule
     ↓
┌────────────────────────────────┐
│  Loop: Daily Schedule          │
│                                │
│  For each day:                 │
│    - Add day header            │
│    - Build table data          │
│    - Call autoTable()          │
│    - Check page height         │
│    - Add new page if needed    │
└────┬───────────────────────────┘
     │ 3. After all days
     ↓
┌────────────────────────────────┐
│  Add Pro Tips Section          │
│  - Yellow background box       │
│  - 3 random tips               │
└────┬───────────────────────────┘
     │ 4. Add footer to all pages
     ↓
┌────────────────────────────────┐
│  Generate & Save PDF           │
│  - doc.save(filename)          │
│  - Trigger browser download    │
└────┬───────────────────────────┘
     │ 5. PDF file
     ↓
┌──────────────────┐
│  USER's Device   │
│  (Downloads)     │
└──────────────────┘
```

---

## System Dependencies

### External Services:
1. **Cerebras Cloud API**
   - Model: llama-3.3-70b
   - Purpose: AI study assistant
   - Authentication: API key via environment variable

### Client Libraries:
1. **jsPDF** - PDF document generation
2. **jspdf-autotable** - Table formatting in PDFs
3. **react-markdown** - Render markdown in chat
4. **remark-gfm** - GitHub-flavored markdown support
5. **lucide-react** - Icon library

### Framework:
- **Next.js 14.2** - React framework with API routes
- **Tailwind CSS** - Utility-first styling
- **@tailwindcss/typography** - Prose styling for markdown

---

**Document Version**: 1.0
**Last Updated**: December 2024
**Project**: Study Session Planner Assistant
