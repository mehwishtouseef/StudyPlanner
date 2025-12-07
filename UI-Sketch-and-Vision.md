# UI Sketch & Future Vision

## Table of Contents
1. [Current MVP UI Overview](#current-mvp-ui-overview)
2. [UI Wireframes & Sketches](#ui-wireframes--sketches)
3. [Design System & Visual Language](#design-system--visual-language)
4. [Future UI Vision](#future-ui-vision)
5. [User Flow & Information Architecture](#user-flow--information-architecture)
6. [Accessibility & Inclusive Design](#accessibility--inclusive-design)

---

## Current MVP UI Overview

### Design Philosophy
The Study Session Planner follows a **modern, friendly, and focused** design approach that prioritizes:
- **Clarity**: Clean, uncluttered interfaces that guide users step-by-step
- **Encouragement**: Soft gradients and colors that reduce study anxiety
- **Efficiency**: Minimal clicks to create a complete study schedule
- **Delight**: Smooth animations and micro-interactions for engagement

### Color Palette (MVP)
```
Primary Brand Colors:
- Indigo-600: #4F46E5 (Trust, Intelligence)
- Purple-600: #9333EA (Creativity, Inspiration)
- White: #FFFFFF (Clarity, Space)

Background:
- Indigo-50: #EEF2FF (Soft, calming)
- Purple-50: #FAF5FF (Warm, welcoming)
- Gray-50: #F9FAFB (Neutral, clean)

Semantic Colors:
- Green-500: #22C55E (Success, Easy difficulty)
- Yellow-500: #EAB308 (Caution, Medium difficulty)
- Red-500: #EF4444 (Alert, Hard difficulty)
- Amber-500: #F59E0B (Revision sessions)

Text Colors:
- Gray-900: #111827 (Primary text)
- Gray-700: #374151 (Secondary text)
- Gray-500: #6B7280 (Tertiary text/placeholders)
```

### Typography
```
Headings:
- H1: font-size: 2.5rem (40px) / font-weight: 700 (Bold)
- H2: font-size: 1.875rem (30px) / font-weight: 700
- H3: font-size: 1.5rem (24px) / font-weight: 600

Body:
- Base: font-size: 1rem (16px) / font-weight: 400 (Normal)
- Small: font-size: 0.875rem (14px)
- Tiny: font-size: 0.75rem (12px)

Font Family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif
```

---

## UI Wireframes & Sketches

### Wireframe 1: Landing Page & Step 1 (Goal Setting)

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│          [📚 Icon]  Study Planner                                   │
│          "Create your personalized study schedule with AI"         │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  ████████████ PROGRESS BAR ██████████░░░░░░░░░░░░░░░░░       │  │
│  │  [●] Goal  [○] Topics  [○] Schedule  [○] Done                 │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                                                                │  │
│  │  What's your goal?                                             │  │
│  │  Let's start by setting up your study objective               │  │
│  │                                                                │  │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐                         │  │
│  │  │   🎯    │ │   📝    │ │   🚀    │                         │  │
│  │  │  Final  │ │ Midterm │ │ Project │                         │  │
│  │  │  Exam   │ │  Exam   │ │         │                         │  │
│  │  └─────────┘ └─────────┘ └─────────┘                         │  │
│  │                                                                │  │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐                         │  │
│  │  │   🎤    │ │   📄    │ │   ❓    │                         │  │
│  │  │Presenta │ │Assignmnt│ │  Quiz   │                         │  │
│  │  │  tion   │ │         │ │         │                         │  │
│  │  └─────────┘ └─────────┘ └─────────┘                         │  │
│  │                                                                │  │
│  │  Course/Subject Name                                           │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │ e.g., Data Structures & Algorithms                       │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  │                                                                │  │
│  │  Deadline                    Session Length                   │  │
│  │  ┌───────────────────────┐  ┌──────────────────────────────┐ │  │
│  │  │ 📅 Dec 14, 2024       │  │ 90 minutes              ▼    │ │  │
│  │  └───────────────────────┘  └──────────────────────────────┘ │  │
│  │                                                                │  │
│  │  ┌──────────────────────────────────────────────────────────┐ │  │
│  │  │       Continue to Topics  ➡                              │ │  │
│  │  └──────────────────────────────────────────────────────────┘ │  │
│  │                                                                │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│                                                [💬 AI Assistant]    │
└─────────────────────────────────────────────────────────────────────┘
```

**UI Decisions**:
- **Visual Goal Selection**: Card-based selection with large emoji icons for quick recognition
- **Progressive Disclosure**: Only show relevant fields (deadline, session length) after goal selected
- **Color Feedback**: Selected goal card has gradient border
- **Accessibility**: Large touch targets (44x44px minimum)

---

### Wireframe 2: Step 2 (Topics Entry)

```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  [●] Goal  [●] Topics  [○] Schedule  [○] Done                 │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  What topics will you cover?                                        │
│  Add all the topics you need to study                               │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Topic 1                                             [🗑️ Remove]│  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ Binary Search Trees                                    │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  │                                                                │  │
│  │  Difficulty              Priority                              │  │
│  │  ┌──────────────────┐  ┌──────────────────┐                   │  │
│  │  │ 🔴 Hard      ▼   │  │ High         ▼   │                   │  │
│  │  └──────────────────┘  └──────────────────┘                   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Topic 2                                             [🗑️ Remove]│  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ Dynamic Programming                                    │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  │                                                                │  │
│  │  Difficulty              Priority                              │  │
│  │  ┌──────────────────┐  ┌──────────────────┐                   │  │
│  │  │ 🔴 Hard      ▼   │  │ High         ▼   │                   │  │
│  │  └──────────────────┘  └──────────────────┘                   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │ ➕ Add Another Topic                                           │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────┐  ┌──────────────────────────────────────────────┐   │
│  │ ⬅ Back   │  │ Continue to Availability  ➡                  │   │
│  └──────────┘  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

**UI Decisions**:
- **Card-per-Topic**: Each topic in its own card for visual grouping
- **Inline Actions**: Remove button on each card
- **Visual Difficulty**: Emoji indicators (🟢🟡🔴) for quick scanning
- **Dashed Add Button**: Dotted border signals "add more" functionality

---

### Wireframe 3: Step 4 (Generated Schedule)

```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  [●] Goal  [●] Topics  [●] Schedule  [●] Done                 │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  📅  Your Study Schedule                                       │  │
│  │                                                                │  │
│  │  Data Structures & Algorithms • Final Exam • Dec 14, 2024     │  │
│  │                                                                │  │
│  │  [13.5 hours total] [12 sessions] [90 min each]               │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  ● Monday, Dec 9                                               │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ 📖 Binary Search Trees                     [🔴 Hard]     │   │  │
│  │  │ ⏰ 09:00 - 11:00 • 90 min                               │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ 📖 Dynamic Programming                     [🔴 Hard]     │   │  │
│  │  │ ⏰ 14:00 - 16:00 • 90 min  ⚠️ High difficulty          │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  ● Tuesday, Dec 10                                             │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ 📖 Graphs                                  [🟡 Medium]   │   │  │
│  │  │ ⏰ 10:00 - 12:00 • 90 min                               │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  [... more days ...]                                                │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  ● Friday, Dec 13                                              │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ 🔄 Dynamic Programming - Revision          [Revision]   │   │  │
│  │  │ ⏰ 09:00 - 10:45 • 45 min                               │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  💡 Pro Tips                                                   │  │
│  │  • Take 5-10 minute breaks between sessions                   │  │
│  │  • Use active recall instead of passive reading               │  │
│  │  • Sleep well to retain what you study                        │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────┐  ┌──────────────────────────────────────────┐   │
│  │ Start New    │  │ 📥 Download PDF                          │   │
│  │ Plan         │  └──────────────────────────────────────────┘   │
│  └──────────────┘                                                  │
└─────────────────────────────────────────────────────────────────────┘
```

**UI Decisions**:
- **Summary Card**: Quick stats at top (hours, sessions, length)
- **Color-Coded Sessions**: Difficulty indicated by border colors
- **Icon Semantics**: 📖 for learning, 🔄 for revision
- **Visual Hierarchy**: Day headers bold, sessions indented
- **Actionable CTAs**: Clear "Download PDF" button

---

### Wireframe 4: AI Chatbot Modal

```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  ✨ AI Study Assistant                               [✖]     │  │
│  │  ─────────────────────────────────────────────────────────   │  │
│  │                                                                │  │
│  │  [Initial State - Empty Chat]                                 │  │
│  │                                                                │  │
│  │         ┌───────────────────────┐                             │  │
│  │         │         ✨            │                             │  │
│  │         │ AI Study Assistant    │                             │  │
│  │         └───────────────────────┘                             │  │
│  │                                                                │  │
│  │         Hi! I'm your AI Study Assistant                       │  │
│  │         Ask me about study tips, time management,             │  │
│  │         or any study-related questions!                       │  │
│  │                                                                │  │
│  │  [Active Conversation State]                                  │  │
│  │                                                                │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ How can I improve my focus while studying?            │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  │                         USER MESSAGE (right-aligned, gradient)│  │
│  │                                                                │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ Here are a few concrete steps:                         │   │  │
│  │  │                                                         │   │  │
│  │  │ • **Pomodoro Technique** - Study for 25 min, break 5   │   │  │
│  │  │ • **Environment** - Find a quiet, dedicated space      │   │  │
│  │  │ • **Single-tasking** - Close social media & phone      │   │  │
│  │  │ • **Active recall** - Test yourself frequently 📝      │   │  │
│  │  │                                                         │   │  │
│  │  │ Try starting with just one 25-minute Pomodoro! 🌱      │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  │  AI RESPONSE (left-aligned, white background, markdown)       │  │
│  │                                                                │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ What is spaced repetition?                            │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  │                                                                │  │
│  │  [⏳ Loading...]                                               │  │
│  │                                                                │  │
│  │  ─────────────────────────────────────────────────────────   │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ Ask me anything about studying...                      │   │  │
│  │  │                                               [📤 Send]│   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│                                                [💬 AI Assistant]    │
│                                                (floating button)    │
└─────────────────────────────────────────────────────────────────────┘
```

**UI Decisions**:
- **Floating Access**: Always-visible AI button for accessibility
- **Modal Overlay**: Backdrop blur focuses attention
- **Message Bubbles**: Clear visual distinction (user vs AI)
- **Markdown Support**: Rich formatting for better readability
- **Streaming Indicator**: Loading state shows AI is "thinking"

---

## Design System & Visual Language

### Component Library

#### 1. Buttons
```
Primary (Gradient):
┌────────────────────────────┐
│  Continue to Topics  ➡     │  <- Gradient indigo→purple
└────────────────────────────┘    White text, rounded-xl

Secondary (Outline):
┌────────────────────────────┐
│  ⬅ Back                    │  <- Border gray-300
└────────────────────────────┘    Gray text, rounded-xl

Dashed (Add):
┌────────────────────────────┐
│  ➕ Add Another Topic       │  <- Dashed border
└────────────────────────────┘    Indigo text

Danger (Remove):
[🗑️]  <- Small icon button, red hover
```

#### 2. Form Inputs
```
Text Input:
┌──────────────────────────────────┐
│ Data Structures & Algorithms     │  <- 2px border gray-200
└──────────────────────────────────┘    Focus: border-indigo-600 + ring

Dropdown:
┌──────────────────────────────────┐
│ 90 minutes                    ▼  │  <- Native select styling
└──────────────────────────────────┘

Time Picker:
┌──────────────┐  ┌──────────────┐
│ 09:00     ▼  │  │ 11:00     ▼  │  <- Native time inputs
└──────────────┘  └──────────────┘
```

#### 3. Cards
```
Topic Card (Elevated):
┌────────────────────────────────────┐
│  Topic 1                  [🗑️]     │  <- Shadow-lg
│  ┌──────────────────────────────┐ │  Rounded-xl
│  │ Binary Search Trees          │ │  Gradient background
│  └──────────────────────────────┘ │
│  [🔴 Hard]  [High Priority]       │
└────────────────────────────────────┘

Schedule Day Card (Outlined):
┌────────────────────────────────────┐
│  ● Monday, Dec 9                   │  <- Border-2 gray-200
│  ┌──────────────────────────────┐ │  Hover: shadow-lg
│  │ 📖 Topic                      │ │
│  │ ⏰ 09:00-11:00 • 90 min       │ │
│  └──────────────────────────────┘ │
└────────────────────────────────────┘
```

#### 4. Progress Indicators
```
Stepper:
[●]────[●]────[○]────[○]
Goal   Topics Schedule Done

Progress Bar:
████████████░░░░░░░░░░░  <- 50% complete
```

### Spacing System
```
Padding/Margin Scale:
p-2:  8px   (tight spacing)
p-4:  16px  (default)
p-6:  24px  (comfortable)
p-8:  32px  (spacious)
p-12: 48px  (section spacing)

Gap Scale:
gap-2: 8px  (inline elements)
gap-3: 12px (cards in grid)
gap-4: 16px (sections)
```

### Responsive Grid
```
Mobile (< 640px):     1 column
Tablet (640-1024px):  2 columns
Desktop (> 1024px):   3 columns

Goal cards:
grid-cols-1 sm:grid-cols-2 lg:grid-cols-3
```

---

## Future UI Vision

### Version 2.0 (3-6 Months): Enhanced Visualization

#### Dashboard View
```
┌─────────────────────────────────────────────────────────────────────┐
│  ┌──────────────────┐  Welcome back, Sarah!  [Profile] [Settings]  │
│  │   📊 Dashboard   │                                                │
│  │   📅 Planner     │  ┌────────────────────────────────────────┐   │
│  │   📈 Analytics   │  │  📊 Study Stats (This Week)            │   │
│  │   🎯 Goals       │  │  ┌──────────┐ ┌──────────┐ ┌─────────┐│   │
│  │   ⚙️ Settings    │  │  │ 12.5 hrs │ │ 15/18    │ │ 83%     ││   │
│  └──────────────────┘  │  │ Studied  │ │ Sessions │ │ On Track││   │
│                        │  └──────────┘ └──────────┘ └─────────┘│   │
│                        └────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  📅 Today's Schedule                           [+ Add Session]│  │
│  │                                                                │  │
│  │  09:00 - 10:30  📖 Binary Search Trees        [✓ Complete]   │  │
│  │  11:00 - 12:30  📖 Dynamic Programming        [▶ In Progress]│  │
│  │  14:00 - 15:30  🔄 Linked Lists Revision      [ Start ]      │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  📈 Progress Chart                                             │  │
│  │     ┃                                                          │  │
│  │   12┃         ██                                               │  │
│  │   10┃      ██ ██                                               │  │
│  │    8┃   ██ ██ ██ ██                                            │  │
│  │    6┃   ██ ██ ██ ██ ██                                         │  │
│  │    4┃   ██ ██ ██ ██ ██ ██                                      │  │
│  │    2┃   ██ ██ ██ ██ ██ ██                                      │  │
│  │    0┗━━━━━━━━━━━━━━━━━━━━━━━━━━━                              │  │
│  │       Mon Tue Wed Thu Fri Sat Sun                              │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  🎯 Upcoming Exams                                             │  │
│  │  • Data Structures - 7 days left     [83% prepared] [🟢]      │  │
│  │  • Web Development - 14 days left    [45% prepared] [🟡]      │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

**New Features**:
- **Side Navigation**: Persistent menu for quick access
- **Dashboard**: Overview of all study activities
- **Progress Tracking**: Visual charts and completion percentages
- **Today View**: Focus on current day's tasks
- **Multi-Exam Management**: Handle multiple goals simultaneously

#### Calendar Integration View
```
┌─────────────────────────────────────────────────────────────────────┐
│  December 2024                                          [Month ▼]   │
│  ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┐                       │
│  │ Sun │ Mon │ Tue │ Wed │ Thu │ Fri │ Sat │                       │
│  ├─────┼─────┼─────┼─────┼─────┼─────┼─────┤                       │
│  │  1  │  2  │  3  │  4  │  5  │  6  │  7  │                       │
│  │     │ 3hrs│     │ 2hrs│     │     │     │                       │
│  ├─────┼─────┼─────┼─────┼─────┼─────┼─────┤                       │
│  │  8  │  9  │ 10  │ 11  │ 12  │ 13  │ 14  │                       │
│  │     │ 3hrs│ 2hrs│ 3hrs│     │ 2hrs│[📅] │  <- Exam Day          │
│  │     │ ████│ ██  │ ████│     │ ██  │     │                       │
│  └─────┴─────┴─────┴─────┴─────┴─────┴─────┘                       │
│                                                                     │
│  Legend: ████ Heavy (3+ hrs)  ██ Moderate (1-2 hrs)  ░░ Light      │
│                                                                     │
│  [Sync with Google Calendar] [Export to iCal]                      │
└─────────────────────────────────────────────────────────────────────┘
```

**New Features**:
- **Monthly View**: See entire month's study load at a glance
- **Heatmap Visualization**: Color intensity shows study hours
- **Calendar Sync**: Integration with external calendars
- **Drag-and-Drop**: Reschedule sessions visually

---

### Version 3.0 (1 Year): Intelligent Assistance

#### AI-Powered Insights
```
┌─────────────────────────────────────────────────────────────────────┐
│  🤖 AI Insights & Recommendations                                   │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  ⚠️ Warning: You're behind schedule                           │  │
│  │  You've completed only 8/15 planned sessions this week.       │  │
│  │                                                                │  │
│  │  Suggested Action:                                             │  │
│  │  • Add 2 extra 45-min sessions this weekend                   │  │
│  │  • Focus on: Dynamic Programming (only 30% covered)           │  │
│  │                                                                │  │
│  │  [Adjust Schedule] [Extend Deadline]                          │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  💡 Smart Suggestion                                           │  │
│  │  Based on your study patterns, you're most productive:        │  │
│  │  • Morning (9-11 AM): 85% completion rate                     │  │
│  │  • Evening (7-9 PM): 60% completion rate                      │  │
│  │                                                                │  │
│  │  Recommendation: Schedule hard topics in the morning.         │  │
│  │                                                                │  │
│  │  [Apply to Future Schedules]                                  │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  📊 Topic Mastery Prediction                                   │  │
│  │                                                                │  │
│  │  Binary Search Trees    ████████████████░░  90% Mastered      │  │
│  │  Linked Lists          ██████████████████  100% Mastered ✓    │  │
│  │  Dynamic Programming   ████░░░░░░░░░░░░░░  30% Mastered ⚠️    │  │
│  │  Graphs                ████████░░░░░░░░░░  50% Mastered       │  │
│  │                                                                │  │
│  │  AI Prediction: You need 6 more hours on DP to reach 80%     │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

**New Features**:
- **Progress Monitoring**: AI tracks completion rates
- **Predictive Alerts**: Warn about falling behind
- **Personalized Optimization**: Learn user's best study times
- **Mastery Estimation**: ML model predicts topic understanding
- **Adaptive Scheduling**: Auto-adjust based on performance

#### Study Resources Hub
```
┌─────────────────────────────────────────────────────────────────────┐
│  📚 Study Resources for: Binary Search Trees                        │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  🎥 Recommended Videos                                         │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ 📺 MIT OCW - Binary Search Trees (45 min)       [Watch] │   │  │
│  │  │ ⭐⭐⭐⭐⭐ 4.8/5 (2.3M views)                             │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  │  ┌────────────────────────────────────────────────────────┐   │  │
│  │  │ 📺 freeCodeCamp - BST Implementation (1hr)      [Watch] │   │  │
│  │  │ ⭐⭐⭐⭐⭐ 4.9/5 (890K views)                            │   │  │
│  │  └────────────────────────────────────────────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  📝 Practice Problems                                          │  │
│  │  • LeetCode: Insert into BST (Easy)             [Solve Now]   │  │
│  │  • LeetCode: Delete Node in BST (Medium)        [Solve Now]   │  │
│  │  • LeetCode: Validate BST (Medium)              [Completed ✓] │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  📄 Reading Materials                                          │  │
│  │  • CLRS Textbook - Chapter 12             [45 min read]       │  │
│  │  • GeeksforGeeks - BST Concepts           [15 min read]       │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  🎮 Interactive Quiz                                           │  │
│  │  Test your knowledge with 10 questions    [Start Quiz]        │  │
│  │  Last score: 7/10 (70%)                                       │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

**New Features**:
- **Content Aggregation**: Curated resources from YouTube, LeetCode, etc.
- **Smart Recommendations**: AI suggests resources based on learning style
- **Progress Tracking**: Mark resources as completed
- **Interactive Quizzes**: Built-in knowledge testing
- **Difficulty Matching**: Resources match topic difficulty level

---

### Version 4.0 (2 Years): Social & Collaborative Learning

#### Study Groups & Collaboration
```
┌─────────────────────────────────────────────────────────────────────┐
│  👥 Study Groups                                                     │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  🎯 Data Structures Study Group                               │  │
│  │  12 members • Created by Sarah J.                             │  │
│  │                                                                │  │
│  │  Upcoming Group Session:                                       │  │
│  │  📅 Saturday, Dec 14, 2024                                     │  │
│  │  ⏰ 2:00 PM - 4:00 PM                                          │  │
│  │  📍 Virtual (Zoom link available)                             │  │
│  │  📖 Topic: Dynamic Programming Review                         │  │
│  │                                                                │  │
│  │  [Join Session] [View Schedule] [Chat]                        │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  📊 Group Progress                                             │  │
│  │                                                                │  │
│  │  Average Progress: 72%                                         │  │
│  │  Your Progress:    83% ⬆️ Above average                        │  │
│  │                                                                │  │
│  │  Top Contributors:                                             │  │
│  │  🥇 Sarah J.  (You) - 15 study sessions completed             │  │
│  │  🥈 Mike D.          - 14 sessions                             │  │
│  │  🥉 Lisa K.          - 13 sessions                             │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  💬 Group Chat                                [View All]       │  │
│  │  Mike: "Can someone explain DP memoization?"  2 min ago       │  │
│  │  You:  "Sure! I'll share my notes..."         1 min ago       │  │
│  │  Lisa: "Thanks! Super helpful 🙏"             Just now        │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  [Create New Group] [Find Study Buddies] [Leaderboard]             │
└─────────────────────────────────────────────────────────────────────┘
```

**New Features**:
- **Study Groups**: Create/join groups with shared goals
- **Virtual Sessions**: Integrated video conferencing
- **Progress Comparison**: See how you're doing vs peers
- **Gamification**: Leaderboards, badges, achievements
- **Resource Sharing**: Share notes, links within group
- **Chat**: Real-time group messaging

---

## User Flow & Information Architecture

### Simplified User Journey
```
Entry Point → Goal Setup → Topic Entry → Availability → Schedule → Action
    ↓            ↓            ↓             ↓            ↓         ↓
  Landing    Choose Exam   Add Topics   Set Times   View Plan  Export/Chat
    Page       Type &      + Difficulty  Mon-Sun    with Stats   PDF or
              Subject      + Priority    Time Slots  & Tips      Get Help
```

### Information Hierarchy
```
Level 1: App Shell
├── Header (Logo, Title, Subtitle)
├── Main Content Area
│   └── Progress Stepper
│   └── Step Content (changes per step)
└── Footer (AI Chat Button)

Level 2: Step Content
├── Step Title & Description
├── Form Fields / Display Content
│   ├── Inputs
│   ├── Buttons
│   └── Validation Messages
└── Navigation (Back / Continue)

Level 3: AI Chat (Modal)
├── Modal Header (Title, Close)
├── Message List (Scrollable)
│   ├── User Messages
│   └── AI Messages (Markdown)
├── Input Area
│   ├── Textarea
│   └── Send Button
```

### Navigation Patterns
- **Linear Wizard**: Forward progression through steps (with Back option)
- **Non-Blocking AI**: Chat accessible from any step (floating button)
- **One-Click Export**: PDF download from final step
- **Restart Flow**: "Start New Plan" returns to Step 1

---

## Accessibility & Inclusive Design

### Current Accessibility Features (MVP)

#### 1. Keyboard Navigation
- ✅ All interactive elements focusable
- ✅ Logical tab order (top to bottom, left to right)
- ✅ Enter key works on buttons
- ✅ Escape key closes modal

#### 2. Visual Accessibility
- ✅ Sufficient color contrast (WCAG AA compliant)
- ✅ Minimum font size: 16px (readability)
- ✅ Color + icons for status (not color alone)
- ✅ Clear focus indicators (ring on active elements)

#### 3. Touch Targets
- ✅ Minimum 44x44px touch areas (iOS guidelines)
- ✅ Adequate spacing between tappable elements
- ✅ Large buttons on mobile

### Future Accessibility (v2.0+)

#### 1. Screen Reader Support
```
<!-- Semantic HTML -->
<nav aria-label="Study planner steps">
  <ol>
    <li aria-current="step">Goal Setting</li>
    <li>Topics</li>
    <li>Schedule</li>
    <li>Done</li>
  </ol>
</nav>

<!-- ARIA Labels -->
<button aria-label="Add another study topic">
  <PlusIcon /> Add Topic
</button>

<!-- Live Regions -->
<div role="status" aria-live="polite">
  Schedule generated successfully!
</div>
```

#### 2. High Contrast Mode
- Support Windows High Contrast Mode
- Provide theme toggle (light/dark/high-contrast)

#### 3. Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

#### 4. Multi-Language Support
- i18n framework integration
- RTL language support (Arabic, Hebrew)
- Cultural date/time formats

---

## Design Principles Summary

### 1. **Progressive Enhancement**
Start with core functionality (schedule generation), enhance with features (AI chat, PDF export)

### 2. **Mobile-First**
Design for smallest screen first, scale up (not down)

### 3. **Visual Feedback**
Every action has a reaction (button states, loading indicators, success messages)

### 4. **Cognitive Load Reduction**
- One task per step
- Clear labels and instructions
- Minimal choices at each decision point

### 5. **Delight in Details**
- Smooth animations
- Emoji for warmth
- Encouraging language ("You've got this!")
- Pro tips for added value

---

**UI Vision Version**: 1.0
**Last Updated**: December 7, 2025
**Next Review**: After MVP user testing
**Design System**: Work in Progress (Figma designs planned for v2.0)
