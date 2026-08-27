# LearnLoop - Gamified Skill Exchange Platform

A modern, zero-build-step peer-to-peer learning platform built with pure HTML, CSS, and JavaScript. Features college email authentication, mentor marketplace, assessments, achievements, leaderboards, and a complete gamified learning experience.

## 🚀 Features Overview

### 🔐 Authentication & User Management
- **College Email Only Registration** - Validates `.edu`, `.ac.in`, and university domains
- **OTP Email Verification** - 6-digit OTP sent to college email before platform access (displayed on-screen for demo)
- **Password Strength Meter** - Real-time validation with visual feedback
- **Session Persistence** - localStorage-based authentication (no backend required)
- **Forgot Password Flow** - OTP-based password reset
- **Account Deletion** - Confirmation modal with "DELETE" typing requirement

### 📊 Dashboard - Complete Student Activity Hub
- Welcome card with gradient, level badge, streak, SkillPoints
- 4 animated stat counters (SkillPoints, Level, Streak, Sessions)
- Quick actions grid
- Recent activity feed (last 5 transactions)
- Daily/Weekly challenges with completion tracking
- Unlocked skill paths display
- Recommended skills based on profile

### 👨‍🏫 Mentor Marketplace
- 12+ mentors across 6 skills (Python, Java, Web Dev, React, Data Science, ML)
- Search + skill filter tabs
- Mentor profile modals with ratings, experience, reviews
- **First session FREE per mentor** (0 points even for new users)
- Subsequent bookings cost mentor's points
- Points validation with friendly error messages
- Navbar points update instantly (no reload)

### 📅 Sessions Management
- 3 tabs: **Pending / Upcoming / Completed**
- Session cards with mentor avatar, skill, date, time, status badges
- Actions: Approve, Cancel, Mark Complete
- Auto SkillPoints on completion
- "+ Book Session" form with mentor selector, date, time, cost display

### 📝 Assessments
- 45 questions across 3 subjects × 3 difficulties
- Subject & difficulty selection (Easy/Medium/Hard)
- Timer (10/15/20 min), confirm-then-submit, auto-submit at 0
- 40% pass threshold, points = score × 10 (scaled by difficulty)
- **Instant feedback per question** - shows correct answer if wrong, confirms if right
- Review screen with correct/incorrect answers
- Persisted to localStorage

### 🏆 Achievements & Badges
- **8 Badges**: Python Beginner, Java Explorer, Web Dev Starter, Assessment Master, Top Learner (1000 SP), Top Mentor (5 sessions), Consistency Champion (7-day streak), Skill Guru
- **15 Achievements** across learning, assessment, streak, social categories
- Tabs: Badges / Achievements with filters (All/Unlocked/Locked)
- Progress tracking per badge/achievement

### 📈 Leaderboard
- 3 tabs: Top Learners (by SP), Top Mentors (by sessions), Top Colleges (by total SP)
- Rank medals (🥇🥈🥉) for top 3
- Current user highlighted
- College progress bars
- Cross-college competition (students book mentors from other colleges)

### 📈 Growth Center
- Level progress card (thresholds: 0→100→300→600→1000→2000 SP)
- 6 stat cards (sessions, assessments, badges, achievements, streak, college rank)
- Journey stages: Learn / Assess / Earn / Grow with spending breakdown
- Recent Activity, College Contribution, Milestones timeline

### ⚙️ Settings
- Profile settings (name, email, college, bio, skills)
- Password change with strength meter
- Notifications (5 toggles)
- Appearance: **Dark/Light theme switch** (persisted)
- Danger Zone: Delete Account (requires typing "DELETE")

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **Markup** | HTML5 (semantic) |
| **Styling** | CSS3 with Custom Properties (CSS Variables) |
| **Scripting** | Vanilla ES6+ JavaScript (modules) |
| **Icons** | Phosphor Icons (CDN) |
| **Charts** | Chart.js (CDN) |
| **State** | localStorage (zero backend) |
| **Fonts** | Inter (Google Fonts) |
| **Deployment** | Any static host (GitHub Pages, Netlify, Vercel) |

## 📁 Project Structure

```
LearnLoop/
├── index.html              # Authentication (Login/Register/OTP/Forgot Password)
├── verify.html             # OTP verification screen
├── forgot.html             # Password reset flow
├── dashboard.html          # Main dashboard with all activity
├── profile.html            # Student profile with edit, stats, badges, rewards
├── mentors.html            # Mentor marketplace with booking
├── sessions.html           # Sessions management (3 tabs)
├── assessments.html        # Assessments with MCQ, timer, difficulty
├── achievements.html       # Badges & achievements
├── leaderboard.html        # Leaderboard (3 tabs)
├── growth.html             # Growth center with level progression
├── settings.html           # Settings with theme toggle & delete account
├── css/
│   ├── variables.css       # CSS custom properties (light/dark themes)
│   ├── base.css            # Reset, typography, animations
│   ├── components.css      # Buttons, forms, cards, badges, progress
│   ├── layout.css          # Sidebar, topbar, page layout, responsive
│   ├── auth.css            # Auth-specific styles
│   ├── dashboard.css       # Dashboard-specific styles
│   ├── mentor.css          # Mentor marketplace styles
│   ├── sessions.css        # Sessions page styles
│   ├── assessments.css     # Assessments page styles
│   ├── achievements.css    # Achievements page styles
│   ├── leaderboard.css     # Leaderboard styles
│   ├── growth.css          # Growth center styles
│   └── settings.css        # Settings page styles
├── js/
│   ├── state.js            # localStorage state management (singleton)
│   ├── auth.js             # Authentication logic
│   ├── router.js           # SPA-style navigation guard
│   ├── ui.js               # Shared UI utilities (modals, toasts, etc.)
│   ├── theme.js            # Dark/Light theme management
│   ├── seed.js             # Dummy data seeding
│   ├── dashboard.js        # Dashboard logic
│   ├── profile.js          # Profile logic
│   ├── mentors.js          # Mentor marketplace logic
│   ├── sessions.js         # Sessions management logic
│   ├── assessments.js      # Assessments logic
│   ├── achievements.js     # Achievements logic
│   ├── leaderboard.js      # Leaderboard logic
│   ├── growth.js           # Growth center logic
│   ├── settings.js         # Settings logic
│   ├── charts.js           # Chart.js initializations
│   └── main.js             # App initialization, sidebar, navigation
├── assets/                 # Images, icons (using CDN)
└── README.md
```

## 🎨 Design System

### Color Palette (CSS Variables)
```css
:root {
  /* Light Mode (Default) */
  --primary: #6C63FF;       /* Primary brand color */
  --primary-hover: #5A52D6;
  --secondary: #8B5CF6;     /* Secondary brand */
  --accent: #EC4899;        /* Accent/pink */
  --dark: #1E1E2E;          /* Dark surface */
  --bg-color: #F8FAFC;      /* Page background */
  --surface: #FFFFFF;       /* Card/surface background */
  --text-main: #0F172A;     /* Primary text */
  --text-muted: #64748B;    /* Muted text */
  --success: #10B981;
  --warning: #F59E0B;
  --danger: #EF4444;
  --border-color: #E2E8F0;
}

.dark-mode {
  --bg-color: #0F172A;
  --surface: #1E1E2E;
  --text-main: #F8FAFC;
  --text-muted: #94A3B8;
  --border-color: #334155;
  --dark: #11111B;
}
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- A local server (Live Server, Python http.server, etc.)

### Installation
```bash
# Clone the repository
git clone https://github.com/Divyaaa7x/LearnLoop.git
cd LearnLoop

# Serve locally (choose one)
# Option 1: VS Code Live Server (Right-click index.html → Open with Live Server)
# Option 2: Python
python -m http.server 8000
# Option 3: Node.js
npx serve
# Option 4: PHP
php -S localhost:8000
```

Open `http://localhost:8000` in your browser.

## 💾 Data Persistence (localStorage Schema)

All user data, sessions, assessments, achievements, and leaderboard data stored in localStorage with reactive updates via `AppState` singleton.

## 🎯 College Email Validation

Accepted domains: `.edu`, `.ac.in`, `.ac.uk`, `.edu.au` + 50+ predefined universities with autocomplete.

## 🔒 Security Features (Frontend)
- Route protection via `router.js`
- Session validation on every page load
- Email format validation (regex + domain check)
- Password strength enforcement
- XSS prevention (textContent over innerHTML)

## 🌐 Deployment

### GitHub Pages
1. Push to `main` branch
2. Settings → Pages → Source: Deploy from branch → `main` / `/root`
3. Access at `https://divyaaa7x.github.io/LearnLoop`

## 📄 License
MIT License

---

**Built with ❤️ for students, by students. LearnLoop - Share skills, connect, grow together.**