# 📱 Mobile Team Meeting Notes - 1

## ✅ Decided Mobile Tech Stack

| Technology              | Purpose                                       | Reason for Selection |
|-------------------------|-----------------------------------------------|----------------------|
| **React Native**        | Cross-platform mobile app development         | Shared codebase for Android & iOS, wide ecosystem, and fast prototyping |
| **Expo**                | Build & deployment workflow                   | Simplifies development with hot reloading, easy builds, and device previews |
| **React Navigation**    | Screen routing (Login, Feed, Task, Profile)   | Community standard for navigation with stack/tab support |

## 🔧 Development Guidelines

- All mobile developers will use the same versions of **React Native**, **Expo**, and **Node.js** to avoid compatibility issues.  
- A common `.env` setup will be used for managing base API URLs and tokens.  
- Component structure will follow **feature-based folder organization** (e.g., `screens/`, `components/`, `redux/`, `api/`).

## 📋 Task Distribution
| Page              | Assignee                                       |
|-------------------------|-----------------------------------------------|
| **Login/Register + Create Request**        | Abdullah         |
| **Home**                | Alperen                   |
| **Request Details**    | Ebru   |
| **Profile**    | Batuhan   |