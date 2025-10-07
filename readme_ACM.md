ACM-UDST Arcade Dashboard: A Gamified Community Hub
Welcome to the ACM-UDST Arcade Dashboard! This project is a retro 90s RPG/arcade-themed web application built for the ACM UDST Student Chapter. It transforms the student chapter experience into an engaging game, encouraging participation, learning, and community interaction through a unique, pixelated interface.
The application is fully functional in a standalone demo mode, requiring no backend setup to explore all its features.
✨ Key Features
Retro 90s/Arcade Theme: A unique visual style combining pixel art, 90s web aesthetics, and arcade UI elements for a nostalgic feel.
Gamified Student Dashboard: A personalized hub showing your avatar, XP, level, login streak, and collected badges.
Events & Quests (Courses): Participate in events and complete learning "quests" to earn XP and unlock rewards.
XP Redemption System: Redeem your hard-earned XP for real-world rewards like coffee vouchers and exclusive merchandise.
Live Leaderboard: A classic high-score-style leaderboard ranking all members by their XP.
Community Hub:
Connect with other users with a friend request system.
Discover and join study groups for various courses and topics.
Comprehensive Admin Console: A secure, role-protected dashboard for administrators to manage every aspect of the app:
View system analytics and online users.
Manage users (add, delete, change roles).
Full CRUD (Create, Read, Update, Delete) for Events, Courses, and Rewards.
Manage the Community: create/delete study groups, manage members, and approve/reject connection requests.
Demo Mode: Runs entirely in the browser using a mock API, making it easy to test and demo without any Supabase setup.
🚀 Local Setup & Running the Project
The app is configured to run in Demo Mode by default, so you don't need any external services or API keys.
Prerequisites
Node.js and npm (or yarn) installed on your machine.
Steps to Run
Clone or Download the Project: Get the project files onto your local machine.
Install Dependencies: Open a terminal in the project's root directory and run:
code
Bash
npm install
Run the Development Server: Once the installation is complete, run:
code
Bash
npm run dev
Open in Browser: The terminal will provide a local URL (usually http://localhost:5173). Open this URL in your web browser to start using the application.
🎮 How to Use the Website
1. Signing Up & Logging In
Student Account: On the Signup page, select the "Student" role, fill in your details, and click "START GAME".
Admin Account: To test the admin features, select the "Admin" role on the Signup page. An extra field will appear for a "Secret Code". Use the code RETRO to create an admin account.
Login: Use the credentials you created to log in as either a student or an admin. The system will direct you to the appropriate dashboard.
2. The Student Dashboard
This is your main hub. Here you can see:
Your Profile: Avatar, username, email, and login streak.
XP Bar: Your current level and progress towards the next one.
Badges: Any badges you've earned from completing courses. Hover over them to see details.
Navigation Portals: Quick links to other sections of the app like Events, Quests (Courses), Leaderboard, and Rewards.
3. Navigating the App
Events: View a list of upcoming and past events. Click the "Participate" button on an event to "attend" it and earn the specified XP reward. The button will change to "Attended" to show your completion.
Courses (Quests): This section lists available learning quests. Click "Complete Quest" to finish it, earn XP, and unlock a special badge if one is offered.
Leaderboard: See how you rank against other players in the "Hall of Fame". You can click on any user's name to view their public profile.
Community:
Study Groups: Browse available study groups. Click "Request to Join" to send a request. You can also click on a group card to view its members and details.
All Users: See a list of all other users in the system. You can send connection requests by clicking the "Connect" button. The button will instantly update to "Pending" without a page reload. If someone has sent you a request, you will see an "Accept" button.
Rewards: Use the XP you've earned to redeem real-world rewards. Click "Redeem" on an item and confirm in the pop-up modal. Your XP balance will update automatically. You can also see a history of your past redemptions.
Profile Page: Click your avatar/username in the header to go to your profile. Here you can:
View your bio, badges, and XP progress.
Click the "Edit" button to open a modal where you can change your username, bio, and select a new pixel-art avatar.
4. The Admin Console
If you are logged in as an admin, you will see an "Admin" link in the header. This is your control center.
Analytics: View a dashboard with key metrics like the number of online users, total users, events, courses, and rewards redeemed.
User Management:
View a table of all registered users and their online status.
Promote students to admins or demote admins to students.
Delete users permanently.
Add new users manually (only available in demo mode).
Event Management: Create new events, edit existing ones (change dates, descriptions, XP rewards), or delete them from the system.
Course Management: Create, edit, or delete courses. You can also manage student enrollment for each course by clicking the "Enrollment" button.
Rewards Management:
Create new rewards, edit their costs and descriptions, or delete them.
Switch to the "View Redemptions" tab to see a log of all rewards redeemed by users and mark pending redemptions as "Completed".
Community Management:
Manage Groups: Create or delete study groups. For any group, you can click "Members" to open a modal where you can manually add/remove users and approve/reject pending join requests.
Manage Connections: View a list of all pending connection requests between users and have the power to approve or reject them on their behalf.
🏆 Gamification Features Explained
Experience Points (XP): The core of the game. Earn XP by participating in events and completing courses. Your total XP determines your rank on the leaderboard.
Levels: Your level increases for every 1000 XP you earn. It's a quick visual indicator of your progress.
Login Streaks: Log in on consecutive days to build up your streak, which is displayed with a flame icon on your dashboard.
Badges: Special collectibles awarded for completing specific courses, showcasing your skills and achievements.
Rewards Loop: The primary gameplay loop: Engage (Events/Courses) -> Earn XP -> Redeem Rewards. This creates a tangible incentive for participation.
🛠️ Technology Stack
Frontend: React, TypeScript, Vite
Styling: Tailwind CSS for utility-first styling and a retro aesthetic.
Routing: React Router for client-side navigation.
Backend (Simulated): The app runs in a self-contained demo mode using an in-memory mock API that mimics a real backend.
Backend (Optional): Full integration with Supabase is included for authentication, a PostgreSQL database, and real-time features. Instructions for setting it up are in README.md (though not required for the demo).