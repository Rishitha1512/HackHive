# 🐝 HackHive

**Find your hive. Build together. Hack together.**

HackHive is a full-stack university hackathon platform that brings students, skills, and opportunities together. Discover hackathons, find compatible teammates, build teams, and collaborate — all in one place.

## ✨ Key Features

- **Authentication & Student Profiles**
  - Secure sign-up and login with Supabase Auth and Google OAuth.
  - Student profiles with university details, skills, and profile pictures.

- **Hackathon Discovery**
  - Explore hackathons and their details.
  - Discover opportunities to participate and build something together.

- **GitHub-Based Skill Extraction**
  - Analyze linked GitHub repositories to identify students' technical skills.
  - Extract skills using repository metadata, programming languages, and project dependencies.
  - Automatically consolidate duplicate skills.

- **Intelligent Team Matching**
  - Match students against teams based on their technical skills and required skills.
  - Calculate skill-match percentages.
  - Highlight matched and missing skills to help students find the right team.

- **Team Creation & Recruitment**
  - Create teams with custom descriptions, required skills, and team size.
  - Set recruitment deadlines and find suitable teammates.

- **Application Management**
  - Apply to multiple teams and track application statuses.
  - Team creators can review applications and accept or reject candidates.
  - Students can submit up to 5 active applications.

- **Database-Enforced Team Validation**
  - One team creation per student per hackathon.
  - One active team membership per student at a time.
  - Before accepting an application, the database checks whether the student already belongs to another active team.
  - Prevents multiple team acceptances and enforces team capacity restrictions.
  - Membership restrictions are enforced through database functions and triggers, not just frontend checks.

- **Real-Time Team Workspace & Chat**
  - Private workspaces for team creators and accepted members.
  - View team details and member information.
  - Real-time group messaging powered by Supabase Realtime.
  - Messages persist in the database and are available when members return.

- **GitHub API Rate Limiting**
  - Database-backed request quotas for repository analysis.
  - Per-user and global rate limits to control API usage.
  - Prevents excessive requests and helps protect against GitHub API rate limits.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Icons | Lucide React |
| Backend | Next.js Route Handlers, Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth, Google OAuth |
| Storage | Supabase Storage |
| Real-Time Communication | Supabase Realtime |
| External API | GitHub REST API |

## 📁 Project Structure

```text
hackhive/
├── public/                     # Static assets and images
├── src/
│   ├── app/
│   │   ├── (auth)/             # Authentication pages
│   │   ├── (user)/             # Protected application pages
│   │   └── api/                 # Server-side API routes
│   ├── components/              # Reusable UI components
│   ├── context/                 # Application context
│   ├── hooks/                   # Custom React hooks
│   ├── lib/
│   │   ├── supabase/            # Supabase clients
│   │   ├── github/              # GitHub analysis and skill detection
│   │   └── matching.ts          # Team skill matching logic
│   └── types/                   # TypeScript definitions
├── .env.local                   # Environment variables
├── package.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Node.js (LTS)
- npm
- A Supabase project
- GitHub account (for linking and analyzing repositories)

### 1. Clone the repository

```bash
git clone https://github.com/Rishitha1512/HackHive.git
cd HackHive
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

Configure Google OAuth in your Supabase dashboard to enable Google sign-in.

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to access HackHive.

## 🔐 Security & Validation

- **Authentication:** Supabase Auth manages user authentication and sessions.
- **Database Security:** PostgreSQL Row Level Security (RLS) protects data access.
- **Data Integrity:** Database functions and triggers enforce team creation, application, and membership restrictions.
- **API Protection:** Server-side GitHub analysis and database-backed rate limiting control repository requests.
- **Workspace Privacy:** Only team creators and accepted members can access their team's workspace and chat.

## 🏗️ Production Build

```bash
npm run build
npm start
```

---

**HackHive — Bringing students, skills, and hackathon opportunities together. 🐝**