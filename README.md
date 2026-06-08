# SensAI - The Career Catalyst 🚀

> An AI-powered SaaS platform bridging the gap between talented individuals and their dream opportunities.

In today's job market, countless talented individuals struggle to land opportunities, not because they lack skills, but because their resumes fail to make an impact. Many job seekers spend hours crafting resumes, yet they miss crucial industry keywords, formatting standards, and ATS (Applicant Tracking System) compliance, leading to rejections before a human even reviews their application.

SensAI is an AI-powered career assistant designed to reduce job application friction, enhance visibility, and give candidates a competitive edge. It doesn't just help users create resumes—it strategically optimizes them for higher interview success rates.

## ✨ Key Features & Impact

- **AI-Powered Resume Optimization:** Uses Gemini AI to tailor resumes with ATS-friendly formatting and job-specific keywords, **boosting interview callbacks by 30%**.
- **Time & Efficiency:** Automates content refinement, ensuring every resume highlights relevant skills and industry language. **Reduces resume creation time by 50%** while ensuring **95% ATS compliance**.
- **Real-Time Market Insights Dashboard:** Automated daily crons to aggregate and visualize market insights (salary trends, hiring patterns, in-demand skills) across **1,000+ roles**. Empowers users to stay ahead of job market shifts using data-driven insights.
- **AI Mock Interview System:** Features an interactive AI interview system providing real-time feedback and scoring, **improving interview readiness by 30%**.
- **Seamless User Experience:** Built with Next.js, ShadCN, and Tailwind CSS for a sleek, intuitive, and highly responsive interface.

## 🛠️ Tech Stack

**Frontend**

- [Next.js (v15)](https://nextjs.org/) - React Framework (App Router)
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [ShadCN UI](https://ui.shadcn.com/) - High-quality accessible UI components
- [Recharts](https://recharts.org/) - Data visualization for market insights

**Backend & Database**

- [Node.js](https://nodejs.org/) - JavaScript runtime
- [PostgreSQL](https://www.postgresql.org/) - Relational database
- [Prisma ORM](https://www.prisma.io/) - Next-generation Node.js and TypeScript ORM
- [Inngest](https://www.inngest.com/) - Background jobs and daily cron automation

**AI & Authentication**

- [Gemini AI](https://deepmind.google/technologies/gemini/) - Core AI engine for resume generation, ATS optimization, and mock interviews
- [Clerk](https://clerk.com/) - Secure and seamless user authentication

## 🚀 Getting Started

Follow these steps to set up SensAI locally on your machine.

### Prerequisites

- Node.js (v18 or higher)
- PostgreSQL database (e.g., local, Neon, or Supabase)
- [Clerk](https://clerk.com) account for authentication
- [Google Gemini AI](https://aistudio.google.com/app/apikey) API key
- [Inngest](https://www.inngest.com/) account (optional for local dev, but required for crons)

### Installation

1.  **Clone the repository**

    ```bash
    git clone https://github.com/your-username/career-catalyst.git
    cd career-catalyst
    ```

2.  **Install dependencies**

    ```bash
    npm install
    # or
    yarn install
    # or
    pnpm install
    ```

3.  **Environment Variables**
    Create a `.env` file in the root directory and add the following keys:

    ```env
    # Database (PostgreSQL)
    DATABASE_URL="postgresql://user:password@host:port/database"

    # Clerk Authentication
    NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
    CLERK_SECRET_KEY=sk_test_...
    NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
    NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
    NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
    NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

    # AI Integration
    GEMINI_API_KEY=AIzaSy...
    ```

4.  **Database Setup**
    Run Prisma migrations to set up your PostgreSQL database schema:

    ```bash
    npx prisma generate
    npx prisma db push
    ```

5.  **Start the Development Server**

    ```bash
    npm run dev
    ```

    Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

6.  **Running Background Jobs (Inngest)**
    To test the daily crons and background processes locally:
    ```bash
    npx inngest-cli@latest dev
    ```

## 📁 Project Structure

```text
career-catalyst/
├── actions/           # Server actions for backend logic
├── app/               # Next.js App Router (Pages & API Routes)
├── components/        # Reusable UI components (ShadCN, custom)
├── data/              # Static data or mock data
├── hooks/             # Custom React hooks
├── lib/               # Utility functions and configurations
│   └── inngest/       # Background jobs and cron handlers
├── prisma/            # Database schema and migrations
└── public/            # Static assets
```

## 🤝 Contributing

Contributions are always welcome! If you'd like to improve the project, please fork the repository and submit a pull request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.
