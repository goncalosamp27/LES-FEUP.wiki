# MatchBy - Product Overview

Welcome to the MatchBy documentation wiki. This is the main entry point for all project documentation.

## Quick Navigation

- [Product Vision](Product-Vision.md) - Vision, target group, and business goals
- [User Stories](User-Stories.md) - Complete list of user stories and requirements
- [Architecture](Architecture.md) - System architecture and design patterns
- [Database Schema](Database-Schema.md) - Database structure and relationships
- [Deployment](Deployment.md) - CI/CD, branching strategy, and deployment
- [UI Mockups](UI‐Mockups.md) - User interface designs
- [Sprint Reviews](Iteration-1.md) - Sprint retrospectives and deliverables

---

## Domain Model

<p align="center">
  <img src="https://github.com/user-attachments/assets/b8927670-ecef-4749-8646-e044b52f01be" alt="Domain Model" width="700"/>
</p>

<p align="center"><i>Figure 1 — Domain Model Overview</i></p>

---

## What is MatchBy?

MatchBy is a platform that connects people who want to play sports, making it easy to create, find, and join games nearby. The platform centralizes everything (players, time, and location) to remove coordination hassle.

### Key Features

- **Smart Match Discovery:** Location-based games and player search
- **Easy Game Creation:** Set up matches in seconds
- **Integrated Chat & Notifications:** Seamless coordination
- **Reputation & Fair Play System:** Ratings and feedback for trust

---

## Technology Stack

| Layer                        | Technology                                     | 
|------------------------------|------------------------------------------------|
| **Frontend & Backend**       | Blazor Server (.NET 9)                         | 
| **Runtime Hosting**          | Azure App Service                              | 
| **Database**                 | PostgreSQL (Supabase)                          |  
| **CI/CD**                    | GitHub Actions                                 | 
| **File Storage**             | AWS S3                                         |
| **Email Service**            | Resend                                         |
| **Real-time Communication**  | SignalR                                        |
| **UI Framework**             | Blazorise with Tailwind CSS                    |

---

For detailed information, see the documentation pages listed above.
