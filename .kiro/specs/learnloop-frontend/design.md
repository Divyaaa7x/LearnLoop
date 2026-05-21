# Design Document: LearnLoop Frontend

## Overview

LearnLoop is a multi-page frontend web application for college students to share skills, find learning partners, and track their learning journey. It is built with vanilla HTML, CSS, and JavaScript (no frameworks), using Chart.js for data visualisation. The application consists of five pages — Login/Register, Profile, Skill Listing, Request, and Dashboard — connected by a shared sidebar navigation that appears on all post-login pages.

The design follows a card-based UI with a blue-purple gradient palette, Inter/Poppins typography, full responsiveness across desktop/tablet/mobile, smooth animations, toast notifications, and optional dark mode. All AI recommendations and analytics data are static/mock — there is no backend; state is managed in `localStorage`.

---

## Architecture

### Page Flow

```mermaid
graph TD
    A[index.html — Login/Register] -->|Successful auth| B[profile.html — Profile]
    B --> C[skills.html — Skill Listing]
    B --> D[request.html — Request]
    B --> E[dashboard.html — Dashboard]
    C --> D
    C --> E
    D --> E
    E --> B
    E --> C
    E --> D
```

### File Structure

```mermaid
graph TD
    ROOT[learnloop/]
    ROOT --> INDEX[index.html]
    ROOT --> PROFILE[profile.html]
    ROOT --> SKILLS[skills.html]
    ROOT --> REQUEST[request.html]
    ROOT --> DASHBOARD[dashboard.html]
    ROOT --> CSS[css/]
    CSS --> BASE[base.css]
    CSS --> LAYOUT[layout.css]
    CSS --> COMPONENTS[components.css]
    CSS --> PAGES[pages.css]
    CSS --> DARK[dark-mode.css]
    ROOT --> JS[js/]
    JS --> APP[app.js]
    JS --> AUTH[auth.js]
    JS --> PROFILE_JS[profile.js]
    JS --> SKILLS_JS[skills.js]
    JS --> REQUEST_JS[request.js]
    JS --> DASHBOARD_JS[dashboard.js]
    JS --> STORE[store.js]
    JS --> UTILS[utils.js]
    JS --> MOCK[mock-data.js]
    ROOT --> ASSETS[assets/]
    ASSETS --> ICONS[icons/]
    ASSETS --> IMAGES[images/]
```

### Module Dependency Graph

```mermaid
graph LR
    MOCK[mock-data.js] --> STORE[store.js]
    STORE --> AUTH[auth.js]
    STORE --> PROFILE_JS[profile.js]
    STORE --> SKILLS_JS[skills.js]
    STORE --> REQUEST_JS[request.js]
    STORE --> DASHBOARD_JS[dashboard.js]
    UTILS[utils.js] --> AUTH
    UTILS --> PROFILE_JS
    UTILS --> SKILLS_JS
    UTILS --> REQUEST_JS
    UTILS --> DASHBOARD_JS
    APP[app.js] --> AUTH
    APP --> UTILS
```

---

## Sequence Diagrams

### Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as index.html
    participant A as auth.js
    participant S as store.js
    participant P as profile.html

    U->>F: Fill login form & submit
    F->>A: handleLogin(formData)
    A->>A: validateForm(formData)
    alt Validation fails
        A-->>F: showToast(errorMessage)
    else Validation passes
        A->>S: getUsers()
        S-->>A: users[]
        A->>A: matchCredentials(formData, users)
        alt No match
            A-->>F: showToast("Invalid credentials")
        else Match found
            A->>S: setCurrentUser(user)
            A-->>F: redirect to profile.html
            F->>P: window.location.href = "profile.html"
        end
    end
```

### Skill Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant R as request.html
    participant RJ as request.js
    participant S as store.js
    participant D as dashboard.html

    U->>R: Fill request form & submit
    R->>RJ: handleSendRequest(formData)
    RJ->>RJ: validateRequest(formData)
    alt Invalid
        RJ-->>R: showToast("Please fill all fields")
    else Valid
        RJ->>S: getCurrentUser()
        S-->>RJ: currentUser
        RJ->>RJ: buildRequestObject(formData, currentUser)
        RJ->>S: saveRequest(requestObj)
        S-->>RJ: success
        RJ-->>R: showToast("Request sent!")
        RJ->>R: renderRequestCards()
    end
```

### Dashboard Data Load Flow

```mermaid
sequenceDiagram
    participant D as dashboard.html
    participant DJ as dashboard.js
    participant S as store.js
    participant M as mock-data.js
    participant C as Chart.js

    D->>DJ: DOMContentLoaded
    DJ->>S: getCurrentUser()
    S-->>DJ: currentUser
    DJ->>S: getRequests(currentUser.id)
    S-->>DJ: requests[]
    DJ->>M: getSkillPopularityData()
    M-->>DJ: popularityData[]
    DJ->>M: getWeeklyProgressData(currentUser.id)
    M-->>DJ: weeklyData[]
    DJ->>DJ: computeStats(currentUser, requests)
    DJ->>D: renderStatCards(stats)
    DJ->>C: new Chart(ctx, skillPopularityConfig)
    DJ->>C: new Chart(ctx, weeklyProgressConfig)
    DJ->>D: renderActivityFeed(currentUser)
    DJ->>D: renderRecommendedSkills(currentUser)
```

---

## Components and Interfaces

### Component 1: Sidebar Navigation

**Purpose**: Persistent navigation present on all post-login pages (Profile, Skills, Request, Dashboard).

**Interface**:
```javascript
// layout.js (inlined in each post-login page via shared include pattern)
function renderSidebar(activePage) {
  // activePage: 'profile' | 'skills' | 'request' | 'dashboard'
}

function toggleSidebar() {}          // collapse/expand on mobile
function handleLogout() {}           // clear store, redirect to index.html
```

**Responsibilities**:
- Highlight the active page link
- Collapse to icon-only mode on tablet, hamburger drawer on mobile
- Show current user avatar and name
- Provide logout action

---

### Component 2: Toast Notification

**Purpose**: Non-blocking feedback messages (success, error, info, warning).

**Interface**:
```javascript
// utils.js
function showToast(message, type = 'info', duration = 3000) {
  // type: 'success' | 'error' | 'info' | 'warning'
}
```

**Responsibilities**:
- Inject a toast element into `#toast-container`
- Auto-dismiss after `duration` ms
- Stack multiple toasts vertically
- Animate in (slide-up) and out (fade)

---

### Component 3: Skill Tag

**Purpose**: Reusable pill/chip element for displaying and removing skills.

**Interface**:
```javascript
// utils.js
function createSkillTag(skillName, removable = false, onRemove = null) {
  // Returns: HTMLElement
}
```

**Responsibilities**:
- Render a styled `<span>` pill with skill name
- If `removable`, show an × button that calls `onRemove(skillName)`

---

### Component 4: Skill Card

**Purpose**: Card displayed in the Skill Listing page grid.

**Interface**:
```javascript
// skills.js
function createSkillCard(skill) {
  // skill: SkillData
  // Returns: HTMLElement
}
```

**Responsibilities**:
- Display skill name, category badge, description, teacher count, popularity bar
- Hover lift effect via CSS
- "Request to Learn" button that navigates to request.html with skill pre-selected

---

### Component 5: Request Card

**Purpose**: Chat-style card showing a sent or received skill request.

**Interface**:
```javascript
// request.js
function createRequestCard(request) {
  // request: RequestData
  // Returns: HTMLElement
}
```

**Responsibilities**:
- Display requester avatar, skill name, mode, timing, notes
- Show status badge: Pending / Accepted / Rejected
- Color-coded border per status

---

### Component 6: Stat Card

**Purpose**: Summary metric tile on the Dashboard.

**Interface**:
```javascript
// dashboard.js
function createStatCard(label, value, iconClass, colorClass) {
  // Returns: HTMLElement
}
```

**Responsibilities**:
- Display icon, numeric value, and label
- Animate count-up on page load

---

## Data Models

### User

```javascript
/**
 * @typedef {Object} User
 * @property {string} id          - UUID v4
 * @property {string} fullName
 * @property {string} email
 * @property {string} passwordHash - SHA-256 hex (client-side, demo only)
 * @property {string} university
 * @property {string} department
 * @property {string} yearOfStudy - '1st' | '2nd' | '3rd' | '4th' | 'PG'
 * @property {string} bio
 * @property {string} avatarUrl   - data URL or path
 * @property {string[]} knownSkills
 * @property {string[]} interestedSkills
 * @property {string} createdAt   - ISO 8601
 */
```

**Validation Rules**:
- `email` must match `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
- `password` minimum 8 characters, at least one number
- `fullName` non-empty, max 100 characters
- `knownSkills` and `interestedSkills` arrays must not overlap

---

### SkillData

```javascript
/**
 * @typedef {Object} SkillData
 * @property {string} id
 * @property {string} name
 * @property {string} category    - 'Programming' | 'Design' | 'Marketing' | 'AI/ML' | 'Communication'
 * @property {string} description
 * @property {number} teacherCount
 * @property {number} popularityPct - 0–100
 */
```

---

### RequestData

```javascript
/**
 * @typedef {Object} RequestData
 * @property {string} id
 * @property {string} requesterId
 * @property {string} partnerId
 * @property {string} skillId
 * @property {'Online'|'Offline'} mode
 * @property {string[]} timings    - e.g. ['Mon 10am', 'Wed 2pm']
 * @property {string} notes
 * @property {'Pending'|'Accepted'|'Rejected'} status
 * @property {string} createdAt
 */
```

---

### AIRecommendation (mock)

```javascript
/**
 * @typedef {Object} AIRecommendation
 * @property {string} skillName
 * @property {string} reason      - e.g. "Because you know Java"
 * @property {number} matchScore  - 0–100
 */
```

---

### ActivityFeedItem

```javascript
/**
 * @typedef {Object} ActivityFeedItem
 * @property {string} id
 * @property {'session'|'request'|'accepted'} type
 * @property {string} description
 * @property {string} timestamp
 */
```

---

## Algorithmic Pseudocode

### Algorithm 1: User Registration

```pascal
ALGORITHM registerUser(formData)
INPUT: formData { fullName, email, password, confirmPassword }
OUTPUT: { success: boolean, error?: string }

BEGIN
  // Preconditions
  ASSERT formData IS NOT null
  ASSERT formData.fullName IS NOT empty
  ASSERT formData.email matches EMAIL_REGEX
  ASSERT formData.password.length >= 8
  ASSERT formData.password contains at least one digit

  IF formData.password NOT EQUALS formData.confirmPassword THEN
    RETURN { success: false, error: "Passwords do not match" }
  END IF

  users ← store.getUsers()

  FOR each user IN users DO
    IF user.email EQUALS formData.email THEN
      RETURN { success: false, error: "Email already registered" }
    END IF
  END FOR

  newUser ← {
    id: generateUUID(),
    fullName: formData.fullName,
    email: formData.email,
    passwordHash: sha256(formData.password),
    university: "",
    department: "",
    yearOfStudy: "",
    bio: "",
    avatarUrl: DEFAULT_AVATAR,
    knownSkills: [],
    interestedSkills: [],
    createdAt: now()
  }

  store.saveUser(newUser)
  store.setCurrentUser(newUser)

  // Postconditions
  ASSERT store.getUser(newUser.id) IS NOT null
  ASSERT store.getCurrentUser().id EQUALS newUser.id

  RETURN { success: true }
END
```

**Preconditions**: All form fields are present; email is syntactically valid; password meets strength rules.
**Postconditions**: New user persisted in localStorage; current session set; caller redirects to profile.html.
**Loop Invariant**: All previously iterated users have emails different from formData.email.

---

### Algorithm 2: Skill Search and Filter

```pascal
ALGORITHM filterSkills(allSkills, searchQuery, categoryFilter)
INPUT:
  allSkills: SkillData[]
  searchQuery: string (may be empty)
  categoryFilter: string (may be "All")
OUTPUT: SkillData[]

BEGIN
  // Preconditions
  ASSERT allSkills IS array
  ASSERT searchQuery IS string
  ASSERT categoryFilter IS string

  result ← []
  query ← toLower(trim(searchQuery))

  FOR each skill IN allSkills DO
    // Loop invariant: result contains only skills matching all applied filters so far
    nameMatch ← (query IS empty) OR (toLower(skill.name) contains query)
                  OR (toLower(skill.description) contains query)
    categoryMatch ← (categoryFilter EQUALS "All") OR (skill.category EQUALS categoryFilter)

    IF nameMatch AND categoryMatch THEN
      result.append(skill)
    END IF
  END FOR

  // Sort by popularityPct descending
  result ← sortDescending(result, key: skill.popularityPct)

  // Postconditions
  ASSERT every skill IN result satisfies nameMatch AND categoryMatch
  ASSERT result IS sorted by popularityPct descending

  RETURN result
END
```

**Preconditions**: `allSkills` is a non-null array; query and filter are strings.
**Postconditions**: Returned array contains only skills matching both filters, sorted by popularity.
**Loop Invariant**: At each iteration, `result` contains only skills that satisfy both filter conditions.

---

### Algorithm 3: AI Skill Recommendation (Mock)

```pascal
ALGORITHM getRecommendations(user, allSkills)
INPUT:
  user: User
  allSkills: SkillData[]
OUTPUT: AIRecommendation[]

BEGIN
  // Preconditions
  ASSERT user IS NOT null
  ASSERT user.knownSkills IS array
  ASSERT user.interestedSkills IS array

  RECOMMENDATION_MAP ← {
    "Java"       : ["Spring Boot", "Android Dev", "Kotlin"],
    "Python"     : ["Machine Learning", "Django", "Data Science"],
    "JavaScript" : ["React", "Node.js", "TypeScript"],
    "HTML/CSS"   : ["UI/UX Design", "Figma", "Tailwind CSS"],
    "C++"        : ["Game Dev", "Embedded Systems", "Competitive Programming"]
  }

  recommendations ← []
  seen ← Set()

  FOR each knownSkill IN user.knownSkills DO
    // Loop invariant: recommendations contains only unique skills not already known or interested
    suggested ← RECOMMENDATION_MAP[knownSkill] OR []

    FOR each suggestion IN suggested DO
      alreadyKnown ← user.knownSkills contains suggestion
      alreadyInterested ← user.interestedSkills contains suggestion
      alreadySeen ← seen contains suggestion

      IF NOT alreadyKnown AND NOT alreadyInterested AND NOT alreadySeen THEN
        matchScore ← computeMatchScore(suggestion, user, allSkills)
        recommendations.append({
          skillName: suggestion,
          reason: "Because you know " + knownSkill,
          matchScore: matchScore
        })
        seen.add(suggestion)
      END IF
    END FOR
  END FOR

  recommendations ← sortDescending(recommendations, key: r.matchScore)
  RETURN first 5 items of recommendations
END

ALGORITHM computeMatchScore(skillName, user, allSkills)
INPUT: skillName: string, user: User, allSkills: SkillData[]
OUTPUT: number (0–100)

BEGIN
  skill ← find in allSkills where name EQUALS skillName
  IF skill IS null THEN RETURN 50 END IF

  score ← skill.popularityPct * 0.6
  IF user.interestedSkills contains skillName THEN
    score ← score + 40
  END IF
  RETURN clamp(round(score), 0, 100)
END
```

**Preconditions**: `user.knownSkills` is a non-empty array; `RECOMMENDATION_MAP` is populated.
**Postconditions**: Returns at most 5 unique recommendations not already in known/interested lists, sorted by match score.
**Loop Invariant**: `seen` set prevents duplicate recommendations across outer loop iterations.

---

### Algorithm 4: Dashboard Stats Computation

```pascal
ALGORITHM computeDashboardStats(user, allRequests)
INPUT:
  user: User
  allRequests: RequestData[]
OUTPUT: DashboardStats { totalKnown, totalLearning, sessionsCompleted, pendingCount, acceptedCount }

BEGIN
  // Preconditions
  ASSERT user IS NOT null
  ASSERT allRequests IS array

  userRequests ← filter allRequests WHERE requesterId EQUALS user.id

  totalKnown       ← user.knownSkills.length
  totalLearning    ← user.interestedSkills.length
  pendingCount     ← count of userRequests WHERE status EQUALS "Pending"
  acceptedCount    ← count of userRequests WHERE status EQUALS "Accepted"
  sessionsCompleted ← acceptedCount  // mock: accepted = completed session

  // Postconditions
  ASSERT totalKnown >= 0
  ASSERT pendingCount + acceptedCount <= userRequests.length

  RETURN { totalKnown, totalLearning, sessionsCompleted, pendingCount, acceptedCount }
END
```

---

### Algorithm 5: Form Validation

```pascal
ALGORITHM validateForm(fields, rules)
INPUT:
  fields: { [fieldName]: value }
  rules:  { [fieldName]: ValidationRule[] }
OUTPUT: { valid: boolean, errors: { [fieldName]: string } }

BEGIN
  errors ← {}

  FOR each fieldName IN keys(rules) DO
    // Loop invariant: errors contains only violations found so far
    value ← fields[fieldName]
    fieldRules ← rules[fieldName]

    FOR each rule IN fieldRules DO
      IF NOT rule.test(value) THEN
        errors[fieldName] ← rule.message
        BREAK  // first failing rule wins per field
      END IF
    END FOR
  END FOR

  RETURN { valid: (errors IS empty), errors }
END
```

**Preconditions**: `fields` and `rules` share the same keys; each rule has `.test(value)` and `.message`.
**Postconditions**: `valid` is true iff `errors` is empty; at most one error message per field.
**Loop Invariant**: `errors` contains only entries for fields whose rules have been fully evaluated.

---

## Key Functions with Formal Specifications

### store.js — Persistence Layer

```javascript
// store.js

/**
 * Retrieve all registered users.
 * @precondition  localStorage is accessible
 * @postcondition Returns array (may be empty); never null
 * @returns {User[]}
 */
function getUsers() {}

/**
 * Persist a user object.
 * @precondition  user.id is unique among existing users
 * @postcondition getUser(user.id) returns the saved user
 * @param {User} user
 */
function saveUser(user) {}

/**
 * Retrieve a single user by ID.
 * @precondition  id is a non-empty string
 * @postcondition Returns User if found, null otherwise
 * @param {string} id
 * @returns {User|null}
 */
function getUser(id) {}

/**
 * Set the currently authenticated user in session.
 * @precondition  user is a valid User object
 * @postcondition getCurrentUser() returns this user
 * @param {User} user
 */
function setCurrentUser(user) {}

/**
 * Get the currently authenticated user.
 * @precondition  A user has previously been set via setCurrentUser
 * @postcondition Returns User or null if no session
 * @returns {User|null}
 */
function getCurrentUser() {}

/**
 * Save a skill request.
 * @precondition  request.id is unique; requesterId and partnerId reference existing users
 * @postcondition getRequests(request.requesterId) includes this request
 * @param {RequestData} request
 */
function saveRequest(request) {}

/**
 * Get all requests for a given user (as requester or partner).
 * @precondition  userId is a non-empty string
 * @postcondition Returns array of RequestData; may be empty
 * @param {string} userId
 * @returns {RequestData[]}
 */
function getRequests(userId) {}

/**
 * Update the status of an existing request.
 * @precondition  requestId exists in storage; status is valid enum value
 * @postcondition getRequests returns the request with updated status
 * @param {string} requestId
 * @param {'Pending'|'Accepted'|'Rejected'} status
 */
function updateRequestStatus(requestId, status) {}

/**
 * Clear the current user session (logout).
 * @postcondition getCurrentUser() returns null
 */
function clearSession() {}
```

---

### auth.js — Authentication

```javascript
/**
 * Handle login form submission.
 * @precondition  formData.email and formData.password are non-empty strings
 * @postcondition On success: current user set, redirect to profile.html
 *                On failure: toast shown, no redirect
 * @param {{ email: string, password: string }} formData
 */
function handleLogin(formData) {}

/**
 * Handle registration form submission.
 * @precondition  All formData fields are present and non-empty
 * @postcondition On success: user saved, session set, redirect to profile.html
 *                On failure: toast shown with specific error
 * @param {{ fullName, email, password, confirmPassword }} formData
 */
function handleRegister(formData) {}

/**
 * Toggle password field visibility.
 * @precondition  inputId references an existing <input type="password">
 * @postcondition Input type toggles between 'password' and 'text'
 * @param {string} inputId
 * @param {HTMLElement} toggleIcon
 */
function togglePasswordVisibility(inputId, toggleIcon) {}

/**
 * Guard: redirect to index.html if no session exists.
 * Called at top of every post-login page script.
 * @postcondition If no current user: redirect to index.html
 *                If current user exists: no-op
 */
function requireAuth() {}
```

---

### profile.js — Profile Management

```javascript
/**
 * Render the profile page with current user data.
 * @precondition  getCurrentUser() returns a valid User
 * @postcondition All profile fields populated in DOM
 */
function renderProfile() {}

/**
 * Save edited profile fields back to store.
 * @precondition  All required fields are non-empty; email is valid
 * @postcondition store.getUser(id) returns updated user
 * @param {Partial<User>} updates
 */
function saveProfile(updates) {}

/**
 * Add a skill to a user's skill list.
 * @precondition  skillName is non-empty; listType is 'known' or 'interested'
 *                skillName not already in the target list
 *                skillName not in the opposite list (no overlap)
 * @postcondition Skill appears in DOM tag list and persisted user object
 * @param {string} skillName
 * @param {'known'|'interested'} listType
 */
function addSkill(skillName, listType) {}

/**
 * Remove a skill from a user's skill list.
 * @precondition  skillName exists in the target list
 * @postcondition Skill removed from DOM and persisted user object
 * @param {string} skillName
 * @param {'known'|'interested'} listType
 */
function removeSkill(skillName, listType) {}

/**
 * Render AI skill recommendations based on known skills.
 * @precondition  getCurrentUser().knownSkills is an array (may be empty)
 * @postcondition Recommendation cards rendered; empty state shown if no recommendations
 */
function renderRecommendations() {}

/**
 * Render trending skills with progress bars.
 * @precondition  mock-data.js is loaded
 * @postcondition Progress bars rendered with correct width percentages
 */
function renderTrendingSkills() {}
```

---

### skills.js — Skill Listing

```javascript
/**
 * Initialise the skill listing page.
 * @precondition  mock-data.js loaded; DOM ready
 * @postcondition All skill cards rendered; search and filter listeners attached
 */
function initSkillsPage() {}

/**
 * Render skill cards into the grid.
 * @precondition  skills is a non-null array
 * @postcondition Grid contains exactly skills.length cards; empty state shown if 0
 * @param {SkillData[]} skills
 */
function renderSkillCards(skills) {}

/**
 * Handle search input change.
 * @precondition  Event target has a string value
 * @postcondition filterSkills called; grid re-rendered with results
 * @param {InputEvent} event
 */
function handleSearch(event) {}

/**
 * Handle category filter button click.
 * @precondition  category is a valid category string or "All"
 * @postcondition Active filter button highlighted; grid re-rendered
 * @param {string} category
 */
function handleCategoryFilter(category) {}
```

---

### request.js — Skill Requests

```javascript
/**
 * Handle request form submission.
 * @precondition  All required fields selected; current user exists
 * @postcondition Request saved to store; request cards re-rendered; form reset
 * @param {SubmitEvent} event
 */
function handleSendRequest(event) {}

/**
 * Render all request status cards for the current user.
 * @precondition  getCurrentUser() returns valid user
 * @postcondition Cards rendered grouped by status; empty state shown if none
 */
function renderRequestCards() {}

/**
 * Populate the learning partner dropdown from mock users.
 * @precondition  mock-data.js loaded; select element exists in DOM
 * @postcondition Dropdown populated with all users except current user
 */
function populatePartnerDropdown() {}

/**
 * Pre-select a skill in the form (called from skills.html "Request to Learn").
 * @precondition  skillId is a valid skill identifier
 * @postcondition Skill dropdown shows the pre-selected skill
 * @param {string} skillId
 */
function preselectSkill(skillId) {}
```

---

### dashboard.js — Dashboard

```javascript
/**
 * Initialise the dashboard page.
 * @precondition  Chart.js loaded; getCurrentUser() returns valid user
 * @postcondition Stats, charts, feed, and recommendations all rendered
 */
function initDashboard() {}

/**
 * Render stat cards with count-up animation.
 * @precondition  stats object has all required numeric fields
 * @postcondition Five stat cards rendered with animated values
 * @param {DashboardStats} stats
 */
function renderStatCards(stats) {}

/**
 * Render the skill popularity bar chart using Chart.js.
 * @precondition  canvas#skillChart exists; Chart.js loaded
 * @postcondition Chart rendered with mock popularity data
 */
function renderSkillChart() {}

/**
 * Render the weekly learning progress line chart using Chart.js.
 * @precondition  canvas#progressChart exists; Chart.js loaded
 * @postcondition Line chart rendered with 7-day mock data
 */
function renderProgressChart() {}

/**
 * Render the activity feed.
 * @precondition  getCurrentUser() returns valid user
 * @postcondition Feed items rendered in reverse-chronological order; empty state if none
 */
function renderActivityFeed() {}

/**
 * Animate a numeric value counting up from 0 to target.
 * @precondition  element exists in DOM; target >= 0; duration > 0
 * @postcondition Element textContent equals target after duration ms
 * @param {HTMLElement} element
 * @param {number} target
 * @param {number} duration - milliseconds
 */
function animateCountUp(element, target, duration) {}
```

---

### utils.js — Shared Utilities

```javascript
/**
 * Display a toast notification.
 * @precondition  #toast-container exists in DOM
 * @postcondition Toast visible for duration ms then removed from DOM
 * @param {string} message
 * @param {'success'|'error'|'info'|'warning'} type
 * @param {number} duration
 */
function showToast(message, type, duration) {}

/**
 * Generate a UUID v4 string.
 * @postcondition Returns string matching UUID v4 pattern
 * @returns {string}
 */
function generateUUID() {}

/**
 * Format an ISO date string to a human-readable relative time.
 * @precondition  isoString is a valid ISO 8601 date string
 * @postcondition Returns string like "2 hours ago", "Yesterday", "3 days ago"
 * @param {string} isoString
 * @returns {string}
 */
function timeAgo(isoString) {}

/**
 * Debounce a function call.
 * @precondition  fn is callable; delay >= 0
 * @postcondition Returns a function that delays fn invocation by delay ms,
 *                resetting the timer on each call
 * @param {Function} fn
 * @param {number} delay
 * @returns {Function}
 */
function debounce(fn, delay) {}

/**
 * Toggle dark mode class on document root and persist preference.
 * @postcondition document.documentElement has 'dark-mode' class toggled;
 *                preference saved to localStorage
 */
function toggleDarkMode() {}

/**
 * Clamp a number between min and max.
 * @precondition  min <= max
 * @postcondition Returns value such that min <= result <= max
 * @param {number} value
 * @param {number} min
 * @param {number} max
 * @returns {number}
 */
function clamp(value, min, max) {}
```

---

## Example Usage

### Registration and Login

```javascript
// auth.js — registration
document.getElementById('register-form').addEventListener('submit', (e) => {
  e.preventDefault()
  const formData = {
    fullName: document.getElementById('reg-name').value,
    email: document.getElementById('reg-email').value,
    password: document.getElementById('reg-password').value,
    confirmPassword: document.getElementById('reg-confirm').value
  }
  handleRegister(formData)
  // On success: showToast("Account created!", "success") then redirect
})

// auth.js — login
document.getElementById('login-form').addEventListener('submit', (e) => {
  e.preventDefault()
  handleLogin({
    email: document.getElementById('login-email').value,
    password: document.getElementById('login-password').value
  })
})
```

### Adding a Skill on Profile Page

```javascript
// profile.js
document.getElementById('add-known-skill-btn').addEventListener('click', () => {
  const input = document.getElementById('known-skill-input')
  const skillName = input.value.trim()
  if (skillName) {
    addSkill(skillName, 'known')
    input.value = ''
  }
})

// addSkill internally:
function addSkill(skillName, listType) {
  const user = getCurrentUser()
  const list = listType === 'known' ? user.knownSkills : user.interestedSkills
  const opposite = listType === 'known' ? user.interestedSkills : user.knownSkills

  if (list.includes(skillName) || opposite.includes(skillName)) {
    showToast('Skill already added', 'warning')
    return
  }
  list.push(skillName)
  saveUser(user)
  renderSkillTags(listType)
  showToast(`"${skillName}" added!`, 'success')
}
```

### Filtering Skills

```javascript
// skills.js
const searchInput = document.getElementById('skill-search')
searchInput.addEventListener('input', debounce(handleSearch, 300))

function handleSearch(event) {
  const query = event.target.value
  const category = getActiveCategory()
  const results = filterSkills(mockSkills, query, category)
  renderSkillCards(results)
}
```

### Sending a Request

```javascript
// request.js
document.getElementById('request-form').addEventListener('submit', handleSendRequest)

function handleSendRequest(event) {
  event.preventDefault()
  const formData = {
    skillId: document.getElementById('skill-select').value,
    partnerId: document.getElementById('partner-select').value,
    mode: document.querySelector('input[name="mode"]:checked').value,
    timings: Array.from(document.querySelectorAll('input[name="timing"]:checked'))
               .map(cb => cb.value),
    notes: document.getElementById('notes').value
  }
  const validation = validateForm(formData, REQUEST_RULES)
  if (!validation.valid) {
    showToast(Object.values(validation.errors)[0], 'error')
    return
  }
  const request = {
    id: generateUUID(),
    requesterId: getCurrentUser().id,
    partnerId: formData.partnerId,
    skillId: formData.skillId,
    mode: formData.mode,
    timings: formData.timings,
    notes: formData.notes,
    status: 'Pending',
    createdAt: new Date().toISOString()
  }
  saveRequest(request)
  showToast('Request sent successfully!', 'success')
  event.target.reset()
  renderRequestCards()
}
```

### Initialising Dashboard Charts

```javascript
// dashboard.js
function renderSkillChart() {
  const ctx = document.getElementById('skillChart').getContext('2d')
  const data = getSkillPopularityData() // from mock-data.js
  new Chart(ctx, {
    type: 'bar',
    data: {
      labels: data.map(d => d.name),
      datasets: [{
        label: 'Popularity %',
        data: data.map(d => d.popularityPct),
        backgroundColor: [
          'rgba(99, 102, 241, 0.8)',
          'rgba(139, 92, 246, 0.8)',
          'rgba(59, 130, 246, 0.8)',
          'rgba(16, 185, 129, 0.8)',
          'rgba(245, 158, 11, 0.8)'
        ],
        borderRadius: 6
      }]
    },
    options: {
      responsive: true,
      plugins: { legend: { display: false } },
      scales: { y: { beginAtZero: true, max: 100 } }
    }
  })
}
```

---

## Correctness Properties

These properties must hold at all times during application execution.

```javascript
// Property 1: No skill appears in both knownSkills and interestedSkills
// ∀ user ∈ Users: user.knownSkills ∩ user.interestedSkills = ∅
assert(user.knownSkills.every(s => !user.interestedSkills.includes(s)))

// Property 2: filterSkills result is a subset of input
// ∀ skill ∈ filterSkills(all, q, c): skill ∈ all
assert(results.every(r => allSkills.includes(r)))

// Property 3: filterSkills result is sorted by popularityPct descending
// ∀ i < results.length - 1: results[i].popularityPct >= results[i+1].popularityPct
assert(results.every((r, i) => i === 0 || results[i-1].popularityPct >= r.popularityPct))

// Property 4: All requests belong to existing users
// ∀ req ∈ Requests: ∃ user ∈ Users where user.id = req.requesterId
assert(requests.every(r => getUser(r.requesterId) !== null))

// Property 5: Request status is always a valid enum value
// ∀ req ∈ Requests: req.status ∈ { 'Pending', 'Accepted', 'Rejected' }
assert(requests.every(r => ['Pending','Accepted','Rejected'].includes(r.status)))

// Property 6: Stat counts are non-negative integers
// ∀ stat ∈ DashboardStats: stat >= 0
assert(Object.values(stats).every(v => Number.isInteger(v) && v >= 0))

// Property 7: AI recommendations do not include already-known or interested skills
// ∀ rec ∈ getRecommendations(user): rec.skillName ∉ user.knownSkills ∪ user.interestedSkills
assert(recs.every(r =>
  !user.knownSkills.includes(r.skillName) &&
  !user.interestedSkills.includes(r.skillName)
))

// Property 8: clamp always returns value within [min, max]
// ∀ v, min, max where min <= max: min <= clamp(v, min, max) <= max
assert(clamp(v, min, max) >= min && clamp(v, min, max) <= max)
```

---

## Error Handling

### Scenario 1: No Session on Protected Page

**Condition**: User navigates directly to profile.html, skills.html, request.html, or dashboard.html without being logged in.
**Response**: `requireAuth()` detects null current user and immediately redirects to `index.html`.
**Recovery**: User logs in normally; no data loss.

---

### Scenario 2: localStorage Unavailable

**Condition**: Browser blocks localStorage (private mode in some browsers, storage quota exceeded).
**Response**: `store.js` wraps all localStorage calls in try/catch; falls back to in-memory object for the session.
**Recovery**: App functions for the session but data is not persisted across page reloads; toast warns user.

---

### Scenario 3: Chart.js Fails to Load

**Condition**: CDN unreachable; Chart.js script not loaded.
**Response**: `dashboard.js` checks `typeof Chart !== 'undefined'` before calling chart functions; shows a fallback message card if unavailable.
**Recovery**: Charts replaced with static text summary of the same data.

---

### Scenario 4: Empty States

**Condition**: User has no known skills, no requests, no activity.
**Response**: Each section renders a dedicated empty-state illustration with a call-to-action (e.g., "Add your first skill →").
**Recovery**: Empty state disappears automatically when data is added.

---

### Scenario 5: Invalid Form Submission

**Condition**: User submits a form with missing or invalid fields.
**Response**: `validateForm()` returns errors; first error shown as a toast; invalid fields highlighted with red border via `.is-invalid` CSS class.
**Recovery**: User corrects fields and resubmits; no partial data saved.

---

## Testing Strategy

### Unit Testing Approach

Test pure utility and algorithm functions in isolation using a lightweight test runner (e.g., Jest or plain `console.assert` scripts).

Key unit test cases:
- `validateForm` with all valid inputs → `{ valid: true, errors: {} }`
- `validateForm` with missing required field → `{ valid: false, errors: { fieldName: "..." } }`
- `filterSkills` with empty query and "All" category → returns all skills
- `filterSkills` with query matching no skills → returns `[]`
- `filterSkills` result is always sorted by `popularityPct` descending
- `getRecommendations` never returns skills already in `knownSkills` or `interestedSkills`
- `clamp(150, 0, 100)` → `100`; `clamp(-5, 0, 100)` → `0`; `clamp(50, 0, 100)` → `50`
- `debounce` delays function call by specified duration
- `timeAgo` returns correct relative string for various timestamps

### Property-Based Testing Approach

**Property Test Library**: fast-check

```javascript
// Property: filterSkills result is always a subset of input
fc.assert(fc.property(
  fc.array(skillArbitrary), fc.string(), fc.constantFrom(...CATEGORIES),
  (skills, query, category) => {
    const result = filterSkills(skills, query, category)
    return result.every(r => skills.includes(r))
  }
))

// Property: No skill in both known and interested after addSkill
fc.assert(fc.property(
  userArbitrary, fc.string(), fc.constantFrom('known', 'interested'),
  (user, skillName, listType) => {
    addSkill(skillName, listType)
    const updated = getUser(user.id)
    return updated.knownSkills.every(s => !updated.interestedSkills.includes(s))
  }
))

// Property: clamp always within bounds
fc.assert(fc.property(
  fc.integer(), fc.integer(), fc.integer(),
  (v, a, b) => {
    const [min, max] = [Math.min(a, b), Math.max(a, b)]
    const result = clamp(v, min, max)
    return result >= min && result <= max
  }
))
```

### Integration Testing Approach

Manual walkthrough tests covering full user journeys:
1. Register → complete profile → add skills → view recommendations
2. Browse skills → filter by category → search → click "Request to Learn"
3. Send request → verify it appears in request cards with "Pending" status
4. Open dashboard → verify stat counts match stored data → charts render without errors
5. Toggle dark mode → refresh page → dark mode preference persists

---

## Performance Considerations

- All skill and user data is static mock data loaded once at page init — no network latency.
- `debounce(handleSearch, 300)` prevents excessive DOM re-renders during typing.
- Skill cards use CSS `will-change: transform` only on hover to avoid unnecessary compositing layers.
- Chart.js instances are stored in module-level variables and destroyed before re-creation to prevent memory leaks on hot reloads.
- Images (avatars) use `loading="lazy"` attribute.
- CSS animations use `transform` and `opacity` (GPU-composited properties) rather than `top`/`left` to avoid layout thrashing.

---

## Security Considerations

> Note: This is a frontend-only demo application with no real backend. The following apply to the demo context.

- Passwords are hashed client-side with SHA-256 (via Web Crypto API) before storing in localStorage — this is for demo purposes only and is not a substitute for server-side hashing.
- No real credentials or PII should be entered; the app is for demonstration.
- `innerHTML` is avoided for user-supplied content; `textContent` and `createElement` are used to prevent XSS.
- `requireAuth()` guard on every post-login page prevents direct URL access without a session.
- Dark mode preference and session data stored in localStorage are non-sensitive.

---

## Dependencies

| Dependency | Version | Purpose | Source |
|---|---|---|---|
| Chart.js | 4.x | Skill popularity and weekly progress charts | CDN: `cdn.jsdelivr.net/npm/chart.js` |
| Google Fonts — Inter | latest | Primary UI typography | `fonts.googleapis.com` |
| Google Fonts — Poppins | latest | Heading typography | `fonts.googleapis.com` |

No build tools, bundlers, or package managers are required. All dependencies are loaded via CDN `<script>` and `<link>` tags.
