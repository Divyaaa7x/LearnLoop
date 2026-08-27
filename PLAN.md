# LearnLoop - Implementation Plan

## 📋 Project Overview
**LearnLoop** - A gamified peer-to-peer skill exchange platform for college students with mentor marketplace, assessments, achievements, and leaderboards. Zero build step, pure HTML/CSS/JS, localStorage state management.

**Target Path**: `C:\Users\DELL\OneDrive\Desktop\projects\LearnLoop\`

---

## ✅ Confirmed Decisions

| Item | Decision |
|------|----------|
| OTP Delivery | Displayed on-screen (dev mode, no backend) |
| Mentors | 12 specific profiles with full details |
| Assessments | 45 real MCQs + instant feedback per question |
| College Selection | Autocomplete from predefined list (50+ universities) |
| Avatars | UI Avatars API |
| GitHub Pages | No SPA fallback needed |
| Priority Order | Phase order as planned |

---

## 📦 Phase Breakdown

### **Phase 1: Foundation & Core Infrastructure** (Days 1-2)

#### Files to Create:
| File | Purpose |
|------|---------|
| `css/variables.css` | Updated theme: `--primary: #6C63FF`, `--dark: #1E1E2E`, full dark mode |
| `css/auth.css` | Auth page styles |
| `css/dashboard.css` | Dashboard styles |
| `css/mentor.css` | Mentor marketplace styles |
| `css/sessions.css` | Sessions page styles |
| `css/assessments.css` | Assessments page styles |
| `css/achievements.css` | Achievements page styles |
| `css/leaderboard.css` | Leaderboard styles |
| `css/growth.css` | Growth center styles |
| `css/settings.css` | Settings page styles |
| `js/state.js` | Reactive localStorage singleton (AppState) |
| `js/router.js` | Route guard, auth checks |
| `js/theme.js` | Dark/Light toggle, persists to localStorage |
| `js/ui.js` | Modals, toasts, confirm dialogs, form validation |
| `js/seed.js` | All dummy data (mentors, questions, badges, achievements, rewards, leaderboard) |

#### Key Implementation Details:
- **AppState Singleton**: Proxy-based reactive store with `subscribe(key, callback)` for cross-component updates
- **Theme System**: Applies `.dark-mode` to `<html>`, syncs across tabs via `storage` event
- **College Autocomplete**: 50+ universities in `seed.js`, filterable datalist input
- **Responsive Breakpoints**: Mobile (<640px), Tablet (640-1024px), Desktop (>1024px)

---

### **Phase 2: Authentication Module** (Days 2-3)

#### Files to Create:
| File | Purpose |
|------|---------|
| `verify.html` | OTP screen: 6-digit display, 5-min countdown, resend button |
| `forgot.html` | Email → OTP → New password + confirm |
| `js/auth.js` | College email validator, password strength, OTP gen/verify |

#### Features:
- **College Email Validator**: Regex + domain allowlist (`.edu`, `.ac.in`, `.ac.uk`, `.edu.au` + custom list)
- **OTP System**: 6-digit code, 5-min expiry, stored in localStorage, displayed on-screen
- **Password Strength Meter**: Visual bar + checklist (8 chars, upper, lower, number, special)
- **Remember Me**: 30-day session vs session-only
- **Redirect Logic**: If logged in → dashboard; if not → index.html

---

### **Phase 3: Dashboard - Complete Activity Hub** (Days 3-4)

#### File: `dashboard.html` (Complete Rewrite)

#### Sections:
```
├── Welcome Card (gradient, level badge, streak, SP)
├── 4 Animated Counters (SP, Level, Streak, Sessions)
├── Quick Actions Grid (6 cards)
├── Recent Activity Feed (last 5: sessions, assessments, badges, level-ups)
├── Daily Challenges (3 items with "Complete" buttons → +SP)
├── Weekly Challenges (2 items with progress bars)
├── Recommended Skills (based on profile + trending)
└── Unlocked Skill Paths (visual progress)
```

#### File: `js/dashboard.js`
- Animated counter interpolation
- Activity aggregation from sessions, assessments, badges
- Challenge completion → SP award + streak update

---

### **Phase 4: Profile Module** (Days 4-5)

#### File: `profile.html` (Enhanced with Tabs)

#### Tabs/Sections:
| Section | Features |
|---------|----------|
| **Profile View/Edit** | Modal: name, email, college (autocomplete), bio, skills (multi-select), avatar (UI Avatars) |
| **Statistics** | 6 cards: Sessions, Assessments, Badges, Achievements, SP, Level |
| **Badges Earned** | Grid of 8 badges with earned date, progress for locked |
| **Active Rewards** | Equipped theme/frame/title with preview |

#### File: `js/profile.js`
- Inline edit → Save → Updates AppState.user → Navbar instant update
- Skill multi-select with tag UI
- Avatar preview with UI Avatars API

---

### **Phase 5: Mentor Marketplace** (Days 5-6)

#### File: `mentors.html`

#### Structure:
```
├── Search Bar (real-time filter by name/skill)
├── Skill Filter Tabs (All, Python, Java, Web Dev, React, Data Science, ML)
├── Mentor Grid (12 cards: avatar, name, skill, rating, experience, college, price/hr)
├── View Profile Modal (full details + reviews)
└── Book Session Flow
```

#### File: `js/mentors.js`

#### Booking Logic:
```
Book Session Click
    ↓
Check: First session with THIS mentor?
    ├── YES → Cost = 0 SP (FREE)
    └── NO  → Cost = mentor.hourlyRate SP
    ↓
Validate user.skillPoints >= cost
    ├── YES → Open Booking Modal (date, time slot, topic, notes)
    └── NO  → Toast: "Need X more SP. Complete assessments/sessions to earn!"
    ↓
Create session in PENDING → Deduct SP (if not free) → Update navbar SP
```

#### Mentor Data (12 mentors, 2 per skill):
- Python: Dr. Rajesh Kumar (IIT Bombay), Prof. Anita Sharma (IISc)
- Java: Michael Chen (Stanford), Sarah Johnson (MIT)
- Web Dev: Alex Rivera (UC Berkeley), Priya Patel (BITS Pilani)
- React: David Kim (Harvard), Emily Watson (Oxford)
- Data Science: Dr. Vikram Singh (IIT Delhi), Lisa Chen (CMU)
- ML: Prof. James Wilson (Caltech), Maria Garcia (ETH Zurich)

---

### **Phase 6: Sessions Management** (Days 6-7)

#### File: `sessions.html`

#### 3 Tabs:
```
[Pending] [Upcoming] [Completed]

Each Tab → Session Cards:
├── Mentor avatar + name
├── Skill badge
├── Date + Time
├── Status badge (Pending/Upcoming/Completed/Cancelled)
└── Actions:
    ├── Pending: [Approve] [Cancel]
    ├── Upcoming: [Cancel] [Mark Complete]
    └── Completed: [View Review] [Rate Mentor]
```

#### "+ Book Session" Button (Fixed Bottom)
- Opens booking modal (same as mentor page)
- Pre-fills mentor if navigated from mentor profile

#### File: `js/sessions.js`
- Tab switching logic
- Approve/Cancel/Complete actions
- Auto SP award on completion: `AppState.addSkillPoints(session.rewardPoints)`

---

### **Phase 7: Assessments** (Days 7-9)

#### File: `assessments.html`

#### 3-Step Flow:
```
Step 1: Subject Selection (Programming, Web Development, Data Science)
Step 2: Difficulty Selection (Easy 10min / Medium 15min / Hard 20min)
Step 3: "Start Quiz" → Exam View
    ├── Timer (countdown, red at <1min)
    ├── 15 MCQs (5 per subject for selected difficulty)
    ├── Progress indicator (Question 1/15)
    ├── Navigation: Prev/Next, Flag for review
    ├── Instant Feedback per Question:
    │   ├── On option click → disable all options
    │   ├── If correct: green highlight + "✓ Correct!" toast
    │   └── If wrong: red highlight user's choice, green highlight correct + "✗ Wrong. Correct: [answer]" + explanation
    └── Submit: Confirm modal → Auto-submit at 0:00
Step 4: Results Screen
    ├── Score % + Pass/Fail (40% threshold)
    ├── Points earned = score × 10 × difficultyMultiplier (1x/1.5x/2x)
    ├── Review: Each Q with user answer, correct answer, explanation
    └── "Retake" / "Back to Assessments"
```

#### File: `js/assessments.js`
- Timer with auto-submit
- Instant feedback logic
- Scoring with difficulty multipliers
- Persistence: `AppState.saveAssessmentAttempt({subject, difficulty, score, points, answers, timestamp})`

#### Assessment Questions (45 total):
```javascript
// 3 subjects × 3 difficulties × 5 questions each
const SUBJECTS = ['Programming', 'Web Development', 'Data Science'];
const DIFFICULTIES = ['easy', 'medium', 'hard'];
// Each question: {id, subject, difficulty, question, options[4], correctIndex, explanation, points}
```

---

### **Phase 8: Achievements & Badges** (Days 9-10)

#### File: `achievements.html`

#### Dual Tabs:
```
[Badges (8)]     [Achievements (15)]

Each Tab → Filters: [All] [Unlocked] [Locked]

Badge Card:
├── Icon + Name
├── Description
├── Progress bar (if locked: "Complete 5 Python sessions")
├── Unlock date (if earned)
└── "New!" badge for recent

Achievement Card:
├── Category badge (Learning/Assessment/Streak/Social)
├── Title + Description
├── Progress (current/target)
├── SP reward
└── Unlock status
```

#### Badges (8):
| Badge | Unlock Criteria |
|-------|-----------------|
| Python Beginner | Complete 5 Python sessions |
| Java Explorer | Complete 5 Java sessions |
| Web Dev Starter | Complete 5 Web Dev sessions |
| Assessment Master | Pass 10 assessments |
| Top Learner | Reach 1000 SkillPoints |
| Top Mentor | Complete 5 sessions as mentor |
| Consistency Champion | 7-day streak |
| Skill Guru | Unlock all 6 skill paths |

#### Achievements (15):
| Category | Achievements |
|----------|--------------|
| Learning | First Session, Session Streak (3, 7, 30), Skill Collector (5, 10 skills) |
| Assessment | First Pass, Perfect Score, Speed Demon (<50% time), Subject Master (all 3) |
| Streak | 3-day, 7-day, 14-day, 30-day |
| Social | Mentor Reviewer, Referral (invite 3), Community Helper |

#### File: `js/achievements.js`
- Unlock logic in `AppState` - checks on every relevant action
- Auto-unlock + toast notification + add to user.badges/achievements

---

### **Phase 9: Leaderboard** (Day 10)

#### File: `leaderboard.html`

#### 3 Tabs:
```
[Top Learners] [Top Mentors] [Top Colleges]

Each Tab:
├── Rank 1-3: Medal (🥇🥈🥉) + large card
├── Rank 4-10: Standard cards
├── Current user: Highlighted row with "You" badge
└── College Tab: Progress bars (college total SP / max)
```

#### Cross-College Competition:
- Mentors have `college` field
- Booking mentor from another college → adds SP to both user's college AND mentor's college
- College leaderboard aggregates all students' SP per college

#### File: `js/leaderboard.js`
- Sorting and ranking logic
- User highlight detection
- College aggregation

---

### **Phase 10: Growth Center** (Days 10-11)

#### File: `growth.html`

#### Sections:
```
├── Level Progress Card
│   ├── Current Level badge (L1-L6)
│   ├── Visual progress bar (current SP / next level threshold)
│   └── Thresholds: 0→100→300→600→1000→2000 SP
├── 6 Stat Cards Grid
│   ├── Total SP | Sessions Done | Assessments Passed
│   ├── Badges Earned | Achievements Unlocked | Current Streak
├── Journey Stages (Horizontal timeline)
│   ├── Learn (sessions booked) → Assess (tests taken)
│   ├── Earn (SP gained) → Grow (level ups)
│   └── Spending breakdown per stage
├── Recent Activity (last 10)
├── College Contribution (your SP / college total)
└── Milestones Timeline (level ups, badge unlocks, firsts)
```

#### File: `js/growth.js`
- Level threshold calculation
- Spending breakdown per journey stage
- Milestone timeline generation

---

### **Phase 11: Settings** (Day 11)

#### File: `settings.html` (Enhanced)

#### Sections:
```
├── Profile Settings (same fields as profile edit)
├── Change Password (current + new + confirm, strength meter)
├── Notifications (5 toggles: email, push, session reminders, challenge alerts, leaderboard updates)
├── Appearance
│   ├── Theme: [Dark] [Light] [System] - instant preview
│   └── Animations toggle
└── Danger Zone
    ├── Delete Account button
    └── Confirmation Modal: "Type DELETE to confirm" → [Cancel] [Delete]
```

#### File: `js/settings.js`
- Theme sync across tabs via `storage` event
- Delete account: Clear ALL localStorage keys → Redirect to index.html

---

### **Phase 12: Integration & Polish** (Days 11-12)

#### Cross-Module Integration:
- Navbar SP updates globally via `AppState.subscribe('skillPoints', callback)`
- Theme change propagates to all open tabs via `storage` event
- Activity feed aggregates from sessions, assessments, badges, achievements
- Challenges update on relevant actions

#### Testing Checklist:
- [ ] All 12 pages load without errors
- [ ] Auth flow: Register → OTP → Login → Dashboard
- [ ] Dark/Light toggle persists across refresh
- [ ] College email validation rejects non-university emails
- [ ] First mentor session free, subsequent cost SP
- [ ] Assessment timer works, auto-submits, scoring correct
- [ ] Instant feedback shows correct answer on wrong selection
- [ ] Badges/achievements unlock at correct thresholds
- [ ] Leaderboard highlights current user
- [ ] Growth center level calculation matches thresholds
- [ ] Delete account clears all data
- [ ] Mobile responsive on all pages
- [ ] No console errors

---

## 📁 Complete File Inventory

### HTML Pages (12 total)
| Page | Status |
|------|--------|
| index.html | ✅ Exists (needs auth integration) |
| verify.html | 🆕 New |
| forgot.html | 🆕 New |
| dashboard.html | 🔄 Rewrite |
| profile.html | 🔄 Enhance |
| mentors.html | 🆕 New |
| sessions.html | 🆕 New |
| assessments.html | 🆕 New |
| achievements.html | 🆕 New |
| leaderboard.html | 🆕 New |
| growth.html | 🆕 New |
| settings.html | 🔄 Enhance |

### CSS Files (13 total)
| File | Status |
|------|--------|
| variables.css | 🔄 Update |
| base.css | ✅ Exists |
| components.css | ✅ Exists |
| layout.css | ✅ Exists |
| auth.css | 🆕 New |
| dashboard.css | 🆕 New |
| mentor.css | 🆕 New |
| sessions.css | 🆕 New |
| assessments.css | 🆕 New |
| achievements.css | 🆕 New |
| leaderboard.css | 🆕 New |
| growth.css | 🆕 New |
| settings.css | 🆕 New |

### JavaScript Modules (16 total)
| File | Status |
|------|--------|
| state.js | 🆕 New |
| auth.js | 🆕 New |
| router.js | 🆕 New |
| ui.js | 🆕 New |
| theme.js | 🆕 New |
| seed.js | 🆕 New |
| dashboard.js | 🆕 New |
| profile.js | 🆕 New |
| mentors.js | 🆕 New |
| sessions.js | 🆕 New |
| assessments.js | 🆕 New |
| achievements.js | 🆕 New |
| leaderboard.js | 🆕 New |
| growth.js | 🆕 New |
| settings.js | 🆕 New |
| charts.js | ✅ Exists |
| main.js | ✅ Exists (needs updates) |

---

## 🎯 College Autocomplete Data (in seed.js)

```javascript
const COLLEGES = [
  // India - IITs
  'IIT Bombay', 'IIT Delhi', 'IIT Madras', 'IIT Kanpur', 'IIT Kharagpur',
  'IIT Roorkee', 'IIT Guwahati', 'IIT Hyderabad', 'IIT BHU', 'IIT Indore',
  // India - NITs
  'NIT Trichy', 'NIT Surathkal', 'NIT Warangal', 'NIT Calicut', 'NIT Rourkela',
  // India - Others
  'IISc Bangalore', 'BITS Pilani', 'BITS Goa', 'BITS Hyderabad',
  'VIT Vellore', 'VIT Chennai', 'VIT Bhopal', 'VIT Amaravati',
  'MIT Manipal', 'SRM Chennai', 'SRM AP', 'Amrita Vishwa Vidyapeetham',
  'Delhi University', 'Mumbai University', 'Anna University', 'Jadavpur University',
  // US Universities
  'Stanford University', 'MIT', 'Harvard University', 'UC Berkeley', 'Caltech',
  'Carnegie Mellon University', 'University of Washington', 'Georgia Tech',
  'University of Illinois Urbana-Champaign', 'University of Texas Austin',
  // UK Universities
  'University of Oxford', 'University of Cambridge', 'Imperial College London',
  'UCL', 'London School of Economics', 'University of Edinburgh',
  // Others
  'University of Toronto', 'University of British Columbia', 'University of Melbourne',
  'Australian National University', 'National University of Singapore', 'Nanyang Technological University',
  'ETH Zurich', 'EPFL', 'Technical University of Munich',
];
```

---

## 📝 Assessment Questions Sample (in seed.js)

```javascript
// Programming - Easy
{
  id: 'prog_easy_1',
  subject: 'Programming',
  difficulty: 'easy',
  question: 'What is the output of: console.log(typeof null)?',
  options: ['"null"', '"object"', '"undefined"', '"boolean"'],
  correctIndex: 1,
  explanation: 'In JavaScript, typeof null returns "object" due to a legacy bug that was never fixed.',
  points: 10
},
// Programming - Medium
{
  id: 'prog_medium_1',
  subject: 'Programming',
  difficulty: 'medium',
  question: 'What is the time complexity of binary search?',
  options: ['O(n)', 'O(log n)', 'O(n log n)', 'O(1)'],
  correctIndex: 1,
  explanation: 'Binary search divides the search space in half each iteration, giving O(log n) complexity.',
  points: 15
},
// ... 43 more questions across all subjects/difficulties
```

---

## 🏁 Getting Started Commands

```bash
# Navigate to project
cd C:\Users\DELL\OneDrive\Desktop\projects\LearnLoop

# Serve locally
python -m http.server 8000
# or
npx serve
# or VS Code Live Server

# Open browser
# http://localhost:8000
```

---

## 📌 Next Steps

1. **Start Phase 1** - Create core CSS variables and JS foundation modules
2. **Commit after each phase** - Keep git history clean
3. **Test incrementally** - Verify each module before moving to next

---

**Ready to begin implementation?** Starting with Phase 1: Foundation & Core Infrastructure.