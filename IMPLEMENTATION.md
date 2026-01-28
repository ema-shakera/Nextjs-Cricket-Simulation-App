# 🏏 Cricket Match Simulation Application

## Complete Functional Overview

This is a **realistic ball-by-ball cricket simulation application** built with Next.js, MongoDB, and NextAuth. The application implements the entire cricket match flow as specified in the functional requirements.

---

## ✨ Latest Updates (v1.0.0)

- ✅ **Teams in Database**: All teams and players now stored in MongoDB (not hardcoded)
- ✅ **6 Teams Available**: Bangladesh, India, Pakistan, Sri Lanka, Australia, England
- ✅ **Toss Logic Fixed**: "Bowl First" option now correctly sets user's team as bowling team
- ✅ **Resume Paused Matches**: Paused matches show "Resume" button in dashboard
- ✅ **Completed Match View**: Read-only detailed match statistics page
- ✅ **Target Achievement**: Second innings ends immediately when target is reached
- ✅ **Match History**: Enhanced with status indicators and action buttons
- ✅ **Admin Setup Page**: `/admin/setup` to seed teams to database

---

## 🎯 Features Implemented

### 1️⃣ **Entry & Authentication Flow**

#### Landing Page (/)

- Public page with app overview
- Login and Create Account buttons
- Auto-redirects authenticated users to dashboard

#### Login Page (/login)

- Google OAuth
- GitHub OAuth
- Credentials-based login (Email + Password)
- Link to Sign Up

#### Sign Up Page (/signup)

- Google OAuth signup
- GitHub OAuth signup
- Credentials-based signup (Name + Email + Password)
- Link to Sign In
- Password validation (min 6 characters)

**Technology:**

- NextAuth v4.24.13 with JWT sessions
- OAuth providers: Google, GitHub
- Credentials provider with bcrypt hashing
- MongoDB for user storage

---

### 2️⃣ **Post-Login Dashboard** (/dashboard)

Authenticated users see:

- ✅ **Profile Section**
  - User name and email
  - Profile image (from OAuth or placeholder)
  - Authentication method indicator
- ✅ **Statistics Cards**
  - Total Matches Played (fetched from DB)
  - Frequent Player (placeholder for future)
- ✅ **Start New Match Button**
  - Navigates to `/match/new`
- ✅ **Match History Table** with columns:
  - Teams (e.g., "Bangladesh vs India")
  - Overs
  - Status (⏸ PAUSED / ✅ COMPLETED / ▶ IN PROGRESS)
  - Result (Winner and winning margin: "X runs" or "X wickets")
  - Action Buttons:
    - **Continue** (blue): For in-progress matches → `/match/[id]/play`
    - **Resume** (orange): For paused matches → `/match/[id]/play`
    - **View** (gray): For completed matches → `/match/[id]/view` (read-only)

---

### 3️⃣ **Create New Match** (/match/new)

- ✅ **Dynamic Team Selection**
  - Fetches teams from MongoDB
  - Shows 6 teams: Bangladesh, India, Pakistan, Sri Lanka, Australia, England
  - Each team displays country name
- ✅ **Team Selection**
  - Select Team A
  - Select Team B (cannot be same as Team A)
- ✅ **Overs Selection**
  - 2 Overs (Quick Match)
  - 5 Overs (Standard)
  - 10 Overs (Extended)
- ✅ **Match Summary Display**
  - Shows selected teams and overs before creation
- ✅ **Create Match Button**
  - POST to `/api/match/create`
  - Creates match in CREATED status
  - Redirects to toss page

---

### 4️⃣ **Team Management**

#### Admin Setup Page (/admin/setup)

- One-click button to seed teams
- POST to `/api/admin/seed-teams`
- Creates 6 teams with 11 players each
- Only works if no teams exist
- Shows success/error messages

#### Teams API (/api/teams)

- GET: Fetch all teams with players
- POST: Create new team (for future admin features)
- Teams fetched dynamically in match creation

---

### 5️⃣ **Toss System** (/match/[id])

- ✅ **Coin Flip Animation**
  - Click "Flip Coin" button
  - 1-second animation
  - Random winner (Team A or Team B)
- ✅ **Decision Options**
  - **🏏 Bat First**: User's team bats first
  - **🎯 Bowl First**: User's team bowls first (other team bats)
- ✅ **Correct Toss Logic**
  - If User selects "bat": User's team becomes batting team
  - If User selects "bowl": User's team becomes bowling team
  - Other team plays opposite role
- ✅ **Toss Completion**
  - POST to `/api/match/toss`
  - Initializes first innings
  - Sets match status to IN_PROGRESS
  - Redirects to play page

---

### 6️⃣ **Ball-by-Ball Cricket Engine**

#### Match Play Page (/match/[id]/play)

- ✅ **Live Scorecard Display**
  - Current batting team and score: `Runs/Wickets (Overs.Balls)`
  - Current bowling team
  - Target (for 2nd innings)
  - Striker name and current batting info
  - Bowler name and current bowling info
- ✅ **Play Ball Button**
  - Generates random outcome: 0, 1, 2, 3, 4, 6, or W
  - Updates all statistics
  - POST to `/api/match/play-ball`
- ✅ **Real-Time Updates**
  - Auto-refresh every 5 seconds (polling)
  - Shows live match progress
  - Disables polling on match completion

#### Ball Outcomes & Logic

- **0 Runs**: No action, striker stays
- **1 Run**: Adds 1 run, swaps striker (odd run rule)
- **2 Runs**: Adds 2 runs, striker stays
- **3 Runs**: Adds 3 runs, swaps striker (odd run rule)
- **4 Runs**: Adds 4 runs, striker stays
- **6 Runs**: Adds 6 runs, striker stays
- **Wicket (W)**: Removes batter, brings next available batsman

#### Innings Management

- **Striker Swap**
  - End of odd-run plays
  - End of each over
- **Bowler Rotation**
  - Changes every 6 balls (1 over)
  - Cycles through available bowlers
- **Batsman Tracking**
  - Name, runs scored, balls faced, status
  - Status: batting, out, yet_to_bat
- **Bowler Tracking**
  - Name, overs bowled, runs conceded, wickets taken
- **Match End Conditions**
  - 10 wickets down (all out)
  - Overs limit reached
  - Target achieved in 2nd innings

---

### 7️⃣ **Two Innings System**

#### First Innings

- Team from toss decision bats
- Opponent bowls
- Runs and wickets tracked
- Continues until:
  - 10 wickets down, OR
  - Overs complete

#### Between Innings

- First innings completion detected
- **"Start Second Innings" button** shown
- Calculates target = First innings runs + 1
- POST to `/api/match/start-innings`

#### Second Innings

- Opponent team now bats (chasing)
- First innings team bowls
- Target displayed prominently
- **Early Match End**: If target is reached, innings completes immediately
  - Even if wickets remain
  - Even if overs remain
- **Winner Determination**:
  - If chasing team reaches target: **Won by X wickets**
  - If defending team prevents target: **Won by X runs**

---

### 8️⃣ **Pause & Resume Functionality**

#### Pause Match

- "⏸ Pause Match" button during gameplay
- POST to `/api/match/pause`
- Changes status to PAUSED
- Preserves all innings data

#### Resume Match

- Dashboard shows "▶ Resume" button (orange)
- Clicking resumes from `/match/[id]/play`
- All data intact from last state
- Continue playing without losing progress

#### In-Progress vs Paused

- **In-Progress**: Show "Continue" button (blue)
- **Paused**: Show "Resume" button (orange)
- **Completed**: Show "View" button (gray, read-only)

---

### 9️⃣ **Match Completion & Results**

#### Match Completion

- Status changes to COMPLETED
- Result object created with:
  - `winner`: Winning team name
  - `winType`: "runs" or "wickets"
  - `winMargin`: Number of runs/wickets

#### Result Display

- Dashboard shows winner in result column
- Format: "{Team Name}" and "{X runs}" or "{X wickets}"
- Example: "India won by 5 runs"

---

### 🔟 **Completed Match View** (/match/[id]/view)

#### Read-Only Match Details Page

- ✅ **Match Header**
  - Teams (A vs B)
  - Match ID
  - Format (overs)
- ✅ **Match Result** (Green box)
  - Winner
  - Winning margin (runs or wickets)
- ✅ **Toss Information**
  - Toss winner
  - Decision (Bat First or Bowl First)
- ✅ **First Innings Statistics**
  - Batting team, bowling team
  - Score: Runs/Wickets (Overs.Balls)
  - **Batting Stats Table**: Player name, runs, balls, status
  - **Bowling Stats Table**: Bowler, overs, runs, wickets
- ✅ **Second Innings Statistics**
  - Batting team, bowling team
  - Score: Runs/Wickets (Overs.Balls)
  - Target displayed
  - **Batting Stats Table**: Player name, runs, balls, status
  - **Bowling Stats Table**: Bowler, overs, runs, wickets
- ✅ **Read-Only Access**
  - No play buttons
  - No edit capabilities
  - View-only data display

---

## 🗄️ Database Schema

### Team Model

```javascript
{
  name: String (unique),        // "Bangladesh"
  country: String,              // "Bangladesh"
  players: [String],            // 11 player names
  createdAt: Date,
  timestamps: true
}
```

### Match Model

```javascript
{
  teamA: String,
  teamB: String,
  createdBy: ObjectId,          // User who created
  oversLimit: Number,           // 2, 5, or 10
  status: String,               // CREATED, IN_PROGRESS, PAUSED, COMPLETED
  toss: {
    winner: String,             // Team name
    decision: String            // "bat" or "bowl"
  },
  innings: [InningsSchema],
  currentInnings: Number,       // 0 or 1
  result: {
    winner: String,
    winType: String,            // "runs" or "wickets"
    winMargin: Number
  },
  createdAt: Date,
  updatedAt: Date
}
```

### Innings Schema

```javascript
{
  inningsNumber: Number,        // 1 or 2
  battingTeam: String,
  bowlingTeam: String,
  runs: Number,
  wickets: Number,
  overs: Number,
  balls: Number,
  target: Number,               // Only in 2nd innings
  oversLimit: Number,
  striker: String,
  nonStriker: String,
  currentBowler: String,
  currentBowlerIndex: Number,
  batsmen: [BatsmanSchema],
  bowlers: [BowlerSchema],
  ballLog: [BallLogSchema],
  completed: Boolean
}
```

### Batsman Schema

```javascript
{
  name: String,
  runs: Number,
  balls: Number,
  status: String               // "batting", "out", "yet_to_bat"
}
```

### Bowler Schema

```javascript
{
  name: String,
  overs: Number,
  runs: Number,
  wickets: Number
}
```

### Ball Log Schema

```javascript
{
  over: Number,
  ball: Number,
  outcome: Mixed,              // 0, 1, 2, 3, 4, 6, or "W"
  runs: Number
}
```

---

## 🌐 API Endpoints

### Authentication

- `POST /api/auth/register` - Sign up
- `POST /api/auth/login` - Login
- `POST /api/auth/logout` - Logout (via NextAuth)

### Teams

- `GET /api/teams` - Get all teams
- `POST /api/teams` - Create team

### Admin

- `POST /api/admin/seed-teams` - Seed initial teams

### Match

- `POST /api/match/create` - Create new match
- `GET /api/match/[id]` - Get match details
- `POST /api/match/toss` - Complete toss
- `POST /api/match/play-ball` - Play a ball
- `POST /api/match/pause` - Pause match
- `POST /api/match/resume` - Resume match
- `POST /api/match/start-innings` - Start 2nd innings
- `GET /api/match/history` - Get user's match history

---

## 🚀 Setup Instructions

### 1. Environment Setup

```bash
# .env.local
MONGODB_URI=mongodb://...
NEXTAUTH_SECRET=your-secret-key
NEXTAUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Seed Teams (First Time)

1. Run: `npm run dev`
2. Visit: `http://localhost:3000/admin/setup`
3. Click "🌱 Seed Teams"
4. Confirm success message

### 4. Run Application

```bash
npm run dev
```

---

## 🎮 Playing a Match - Step by Step

1. **Sign Up/Login** → Create account or login
2. **Dashboard** → Click "🏏 Start New Match"
3. **Create Match** → Select teams, choose overs
4. **Toss Page** → Flip coin, choose bat/bowl
5. **Play Match** →
   - Click "Play Ball" repeatedly
   - Watch striker/bowler change automatically
   - Track runs and wickets
6. **First Innings Ends** → See popup, click "Start Second Innings"
7. **Chase Phase** →
   - Team 2 chases target
   - Match ends when target reached
8. **View Results** →
   - Go to Dashboard
   - Click "📖 View" on completed match
   - See detailed statistics

---

## ✅ Key Implementation Details

### Teams Management

- **6 Teams**: Bangladesh, India, Pakistan, Sri Lanka, Australia, England
- **Players**: 11 per team
- **Stored in MongoDB**: Fetched dynamically
- **Seeding**: Via `/api/admin/seed-teams`

### Toss Logic

- **Bat First**: User's team bats
- **Bowl First**: User's team bowls
- **Correct Assignment**: Ensures teams play opposite roles

### Target Achievement

- Second innings ends immediately when target is reached
- Winner declared even if wickets/overs remain
- Winning margin calculated correctly

### Match Status Tracking

- **CREATED**: Just created, pending toss
- **IN_PROGRESS**: Active gameplay
- **PAUSED**: User paused the match
- **COMPLETED**: Match finished, result determined

### Real-Time Updates

- Polling interval: 5 seconds
- Reduces server load
- Disables on match completion

---

## 🐛 Troubleshooting

### Match History shows 401

**Solution**: Check NextAuth session. Falls back to `session.user._id` if `id` not available.

### Play Ball fails

**Solution**: Ensure MongoDB schema includes nested arrays (BatsmanSchema, BowlerSchema). Already fixed in current implementation.

### Teams not showing

**Solution**: Visit `/admin/setup` and seed teams. Restart dev server if needed.

### Toss decision not working

**Solution**: Ensure TossDecision component correctly exports function. Check that "bowl" option sets correct team as bowler.

---

## 📋 Checklist - All Features Implemented

- [x] User authentication (OAuth + credentials)
- [x] Teams in database (not hardcoded)
- [x] Dynamic team selection in match creation
- [x] Correct toss logic ("bowl first" sets correct team)
- [x] Ball-by-ball cricket engine
- [x] Realistic match outcomes
- [x] Two full innings
- [x] Target calculation and tracking
- [x] Early match end on target achievement
- [x] Pause and resume functionality
- [x] Match history in dashboard
- [x] Completed match view (read-only)
- [x] Winner determination
- [x] Real-time polling
- [x] Admin setup page for teams
- [x] Detailed match statistics
- [x] Batsmen and bowler tracking

---

**Last Updated**: January 28, 2026  
**Version**: 1.0.0 - Complete Implementation

- ✅ **Statistics**
  - Total matches played
  - Frequent player (coming soon)

- ✅ **Match History**
  - List of all previous matches
  - Teams, overs, and status
  - Quick action buttons (View/Continue)

- ✅ **Start New Match Button**
  - Navigate to match creation

---

### 3️⃣ **Match Creation** (/match/new)

Create a new match by selecting:

- ✅ Team A (from available teams)
- ✅ Team B (must be different from Team A)
- ✅ Number of Overs (2, 5, or 10)
- Summary preview
- Proceed to Toss button

Available Teams:

- Bangladesh
- India

---

### 4️⃣ **Toss Page** (/match/[id])

- ✅ **Coin Flip Animation**
  - Click to flip coin
  - Random winner selection (50/50)

- ✅ **Toss Decision**
  - Winning team chooses Bat or Bowl
  - Sets first innings batting order

- ✅ **Start Innings**
  - Confirm to start first innings

---

### 5️⃣ **Match Play** (/match/[id]/play)

#### First Innings Flow

**Score Display:**

- Batting team name
- Total runs
- Wickets fallen
- Overs.balls completed
- Run rate calculation

**Player Information:**

- Current Striker (batting player)
  - Runs scored
  - Balls faced
- Non-Striker
- Current Bowler
  - Runs conceded
  - Wickets taken

**Batsmen Scorecard:**

- All 11 players listed
- Individual runs and balls
- Current status (batting, out, yet_to_bat)

**Controls:**

- ▶ **Play Ball** - Generate next ball outcome
- ⏸ **Pause Match** - Temporarily pause
- ▶ **Resume Match** - Continue after pause

#### Ball-by-Ball Engine

Each ball generates:

- **Runs:** 0, 1, 2, 3, 4, 6
- **Wicket:** W (dismissal)

**Updates Applied:**

- ✅ Striker's statistics (runs, balls)
- ✅ Bowler's statistics (runs conceded, wickets)
- ✅ Team total runs
- ✅ Strikers swap on odd runs
- ✅ Strikers swap at end of over (6 balls)
- ✅ Bowler rotation after each over
- ✅ New batsman entry after wicket

#### First Innings Completion

When overs limit OR 10 wickets:

- ✅ Display scoreline
- ✅ Calculate target: First Innings Runs + 1
- ✅ Show popup with match summary
- ✅ Option to start second innings

---

### 6️⃣ **Second Innings**

- ✅ Teams swap roles (batting/bowling)
- ✅ Target displayed prominently
- ✅ Ball-by-ball play continues
- ✅ Win conditions:
  - Target achieved → Chasing team wins
  - Overs completed → Batting team loses (if target not reached)
  - 10 wickets → Bowling team wins

#### Match Result

When second innings completed:

- ✅ Winner determined
- ✅ Win type: Runs or Wickets
- ✅ Win margin calculation
- ✅ Match saved to database
- ✅ Added to user's match history

---

### 7️⃣ **Core Cricket Rules**

| Rule                          | Implementation                                |
| ----------------------------- | --------------------------------------------- |
| 2 Innings                     | Both teams bat sequentially                   |
| Toss affects only 1st innings | Toss winner chooses, 2nd innings is automatic |
| 1 Over = 6 balls              | Implemented in playBall logic                 |
| 10 Wickets = All Out          | Innings ends when wickets = 10                |
| Overs limit                   | Innings ends when overs = limit               |
| Striker logic                 | Swap on odd runs, end of over                 |
| Bowler rotation               | Change after every 6 balls                    |
| New batsman                   | Automatically enters after wicket             |

---

### 8️⃣ **API Endpoints**

#### Authentication

- `POST /api/auth/register` - Sign up with credentials
- `POST /api/auth/[...nextauth]` - NextAuth handler

#### Match Management

- `POST /api/match/create` - Create new match
- `GET /api/match/[id]` - Get match details
- `GET /api/match/history` - Get user's match history
- `POST /api/match/toss` - Complete toss
- `POST /api/match/play-ball` - Play one ball
- `POST /api/match/pause` - Pause match
- `POST /api/match/resume` - Resume match
- `POST /api/match/[id]/start-innings` - Start second innings

---

### 9️⃣ **Data Models**

#### User Schema

```javascript
{
  name: String,
  email: String (unique),
  provider: "google" | "credentials",
  password: String (hashed, credentials only),
  matchHistory: [ObjectId] → Match
}
```

#### Match Schema

```javascript
{
  createdBy: ObjectId → User,
  teamA: String,
  teamB: String,
  oversLimit: Number,
  toss: {
    winner: String,
    decision: "bat" | "bowl"
  },
  status: "CREATED" | "IN_PROGRESS" | "PAUSED" | "COMPLETED",
  currentInnings: Number (0 or 1),
  innings: [InningsData],
  result: {
    winner: String,
    winType: "runs" | "wickets",
    winMargin: Number
  }
}
```

#### Innings Schema

```javascript
{
  inningsNumber: 1 | 2,
  battingTeam: String,
  bowlingTeam: String,
  runs: Number,
  wickets: Number,
  overs: Number,
  balls: Number (0-5),
  completed: Boolean,
  target: Number (2nd innings only),
  striker: String,
  nonStriker: String,
  currentBowler: String,
  batsmen: [{ name, runs, balls, status }],
  bowlers: [{ name, overs, runs, wickets }],
  ballLog: [{ over, ball, outcome, runs }]
}
```

---

## 🛠️ Technology Stack

- **Framework:** Next.js 16.1.1
- **Runtime:** React 19.2.3
- **Authentication:** NextAuth 4.24.13
- **Database:** MongoDB 9.1.3
- **Password Hashing:** bcryptjs 3.0.3
- **Token:** JWT (jsonwebtoken 9.0.3)
- **Styling:** Tailwind CSS 4
- **Language:** JavaScript/JSX

---

## 📋 Setup Instructions

### Prerequisites

- Node.js 18+
- MongoDB Atlas account (or local MongoDB)
- Google OAuth credentials
- GitHub OAuth credentials

### Installation

1. **Clone/Navigate to Project**

```bash
cd cricket-simulation
```

2. **Install Dependencies**

```bash
npm install
```

3. **Configure Environment**
   Create `.env.local`:

```env
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/Cricket-Game
NEXTAUTH_SECRET=your-secret-key
NEXTAUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret
```

4. **Run Development Server**

```bash
npm run dev
```

5. **Access Application**

- Open `http://localhost:3000`
- Start from landing page

---

## 🎮 Usage Flow

### As a New User

1. **Land on Home Page** → See app overview
2. **Click Sign Up** → Create account (Credentials, Google, or GitHub)
3. **Redirect to Dashboard** → See empty match history
4. **Click "Start New Match"** → Select teams and overs
5. **Complete Toss** → Flip coin and choose bat/bowl
6. **Play First Innings** → Click Play Ball repeatedly
   - Watch striker/bowler updates
   - Pause/Resume as needed
7. **Complete First Innings** → See target for 2nd innings
8. **Play Second Innings** → Chase or defend target
9. **View Match Result** → Return to dashboard

### Match History

- All matches saved in user's profile
- View completed matches anytime
- Continue paused matches
- Track statistics

---

## 🧪 Testing Checklist

- ✅ Landing page loads correctly
- ✅ Login with Google
- ✅ Login with GitHub
- ✅ Login with credentials
- ✅ Signup creates new user
- ✅ Dashboard displays user info
- ✅ Match history loads
- ✅ Create new match works
- ✅ Toss completes successfully
- ✅ Play ball generates outcomes
- ✅ First innings completes
- ✅ Second innings starts
- ✅ Match result calculated
- ✅ Pause/Resume works
- ✅ Logout works

---

## 🐛 Known Limitations

- Frequent player stat coming soon
- Profile image customization not yet implemented
- Limited to 2 teams (Bangladesh, India) - can be extended
- Ball outcomes are random - no player-specific difficulty levels
- No real-time multiplayer support

---

## 🚀 Future Enhancements

- Real-time WebSocket support
- Multiplayer matches
- Player statistics and analytics
- More teams and players
- Custom team creation
- Match replays
- Leaderboards
- Mobile app version

---

## 📧 Support

For issues or questions, contact the development team.

---

**Last Updated:** January 28, 2026
**Version:** 1.0.0
