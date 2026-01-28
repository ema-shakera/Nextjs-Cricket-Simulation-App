# 🚀 Complete Setup & Getting Started Guide

## Prerequisites

- Node.js 18+ installed
- MongoDB database (Atlas or local)
- Google OAuth credentials (optional, for OAuth login)
- GitHub OAuth credentials (optional, for OAuth login)

---

## Step 1: Initial Setup

### 1.1 Clone/Navigate to Project

```bash
cd /home/sbh/Documents/Intern-Shakera/Next.js/Cricket-Match/cricket-simulation
```

### 1.2 Install Dependencies

```bash
npm install
```

### 1.3 Create Environment File

Create `.env.local` in project root:

```bash
# MongoDB
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/cricketdb

# NextAuth
NEXTAUTH_SECRET=your-random-secret-key-here-make-it-long
NEXTAUTH_URL=http://localhost:3000

# Google OAuth (optional)
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-client-secret

# GitHub OAuth (optional)
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret
```

### 1.4 Generate NEXTAUTH_SECRET

```bash
openssl rand -base64 32
```

---

## Step 2: Run Development Server

```bash
npm run dev
```

Server runs at: `http://localhost:3000`

---

## Step 3: Seed Teams to Database

### 3.1 Visit Admin Setup Page

Open browser and go to: **http://localhost:3000/admin/setup**

### 3.2 Click "🌱 Seed Teams" Button

### 3.3 Confirm Success

You should see:

```
✅ Success!
Message: Teams seeded successfully
Teams Created: 6
Teams:
- Bangladesh (Bangladesh) - 11 players
- India (India) - 11 players
- Pakistan (Pakistan) - 11 players
- Sri Lanka (Sri Lanka) - 11 players
- Australia (Australia) - 11 players
- England (England) - 11 players
```

---

## Step 4: Test the Application

### 4.1 Create Account

1. Go to: http://localhost:3000
2. Click "Create Account"
3. Sign up with email/password or use Google/GitHub OAuth
4. You'll be redirected to dashboard

### 4.2 Create First Match

1. Click "🏏 Start New Match"
2. Select **Bangladesh** as Team A
3. Select **India** as Team B
4. Choose **5 Overs** format
5. Click "🎯 Proceed to Toss"

### 4.3 Complete Toss

1. Click "Flip Coin"
2. Wait for coin flip animation
3. Choose "🏏 Bat First" (your team bats) OR "🎯 Bowl First" (your team bowls)
4. Match will start

### 4.4 Play Ball-by-Ball

1. See striker and bowler names
2. View current score
3. Click "Play Ball" button repeatedly
4. Watch outcomes (0-6 runs or W for wicket)

### 4.5 First Innings Ends

- You'll see popup when all-out or overs complete
- Click "👍 Got it" to dismiss
- Click "Start Second Innings" button

### 4.6 Second Innings

1. Other team now bats (chasing)
2. Try to reach target
3. Match ends when:
   - Target reached (immediate end)
   - All-out (10 wickets)
   - Overs complete

### 4.7 View Results

1. Go back to Dashboard
2. Find completed match
3. Click "📖 View" button
4. See full match statistics (read-only)

---

## Testing Different Scenarios

### Test 1: Pause & Resume

1. Create a match and play 3-4 balls
2. Click "⏸ Pause Match"
3. Go to Dashboard
4. Click "▶ Resume" button
5. Verify you can continue from same point

### Test 2: Bowl First Logic

1. Win toss
2. Select "🎯 Bowl First"
3. Verify your team is shown as **bowling team**
4. Other team shown as **batting team**

### Test 3: Target Achievement

1. Play through first innings
2. In second innings, watch for target
3. When batting team reaches target, match should end immediately
4. Check result shows correct margin (wickets for chasing team)

### Test 4: Match History

1. Create and complete 3-4 matches
2. Go to Dashboard
3. Verify all matches show in history
4. Check status indicators correct:
   - Paused matches: ⏸ PAUSED
   - In progress: ▶ IN PROGRESS
   - Completed: ✅ COMPLETED

---

## API Testing (Optional)

### Get All Teams

```bash
curl http://localhost:3000/api/teams
```

### Create a Match (Manual)

```bash
curl -X POST http://localhost:3000/api/match/create \
  -H "Content-Type: application/json" \
  -d '{
    "teamA": "Bangladesh",
    "teamB": "India",
    "overs": 5
  }'
```

### Get Match Details

```bash
curl http://localhost:3000/api/match/YOUR_MATCH_ID
```

---

## Troubleshooting

### Issue: Teams Not Showing in Team Selection

**Solution**:

1. Visit `/admin/setup`
2. Click "🌱 Seed Teams"
3. Check MongoDB has data: `db.teams.find()`
4. Restart dev server

### Issue: Cannot Login

**Solution**:

1. Check `.env.local` has MONGODB_URI
2. Verify MongoDB connection string
3. Check NextAuth secret is set
4. Clear browser cookies

### Issue: Play Ball Returns 500 Error

**Solution**:

1. Ensure toss is completed
2. Check MongoDB has match data
3. Look at server terminal for detailed error
4. Verify innings are initialized

### Issue: "Unauthorized" When Viewing History

**Solution**:

1. Log out and log back in
2. Check session cookie is set
3. NextAuth now checks both `user.id` and `user._id`

### Issue: Cannot See Teams in Dropdown

**Solution**:

1. Make sure `/api/teams` returns data
2. Check browser console for fetch errors
3. Verify teams are seeded in MongoDB

---

## File Locations

### Important Files

- `.env.local` - Environment variables (CREATE THIS)
- `src/lib/db.js` - MongoDB connection
- `src/services/matchService.js` - Cricket logic engine
- `src/models/` - Database schemas
- `src/app/api/` - All API routes
- `src/app/dashboard/page.jsx` - Main dashboard
- `src/app/match/new/page.jsx` - Match creation
- `src/app/match/[id]/play/page.jsx` - Live match play
- `src/app/match/[id]/view/page.jsx` - Match stats (read-only)

---

## Useful Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Lint code
npm run lint

# Format code
npm run format
```

---

## MongoDB Collections Created

After seeding, your MongoDB will have:

1. **teams** - Team data (6 documents)
2. **users** - User accounts
3. **matches** - Match data with innings
4. **sessions** - NextAuth sessions (if using DB sessions)

---

## Default Admin Setup URL

- Setup page: `http://localhost:3000/admin/setup`
- Teams API: `http://localhost:3000/api/teams`
- Dashboard: `http://localhost:3000/dashboard`

---

## Performance Tips

1. **Polling**: Matches poll every 5 seconds. Adjust in `/src/app/match/[id]/play/page.jsx` if needed
2. **Database**: Create indexes on frequently queried fields
3. **Images**: OAuth profile images are external URLs

---

## Production Deployment

When deploying to production:

1. Set `NEXTAUTH_URL` to your production domain
2. Use a strong random `NEXTAUTH_SECRET`
3. Use production MongoDB connection string
4. Set OAuth redirect URIs to production domain
5. Enable HTTPS
6. Run `npm run build` and `npm start`

---

## Support

For issues or questions:

1. Check IMPLEMENTATION.md for feature details
2. Check COMPLETION_SUMMARY.md for what's implemented
3. Check server console (terminal) for detailed errors
4. Check browser console for client-side errors
5. Verify MongoDB connection string in `.env.local`

---

**Setup Complete!** 🎉

You're ready to:

1. ✅ Create matches
2. ✅ Play ball-by-ball cricket
3. ✅ Pause and resume matches
4. ✅ View completed match statistics
5. ✅ Manage teams and players

**Enjoy your cricket simulation!** 🏏
