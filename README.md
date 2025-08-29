# 📱 Saint App – SQA Test Report

**Project Type:** Android Mobile Application (Social Media)  
**App Name:** Saint_App  
**SQA Engineer:** MD Abdur Rahaman Tutul  
**Workplace:** Softvence  
**Collaborators:** Flutter Developers & Backend Team  

---

## 📖 Project Overview
Saint App is a **social media type application** with features including user authentication, post creation, friend requests, stories, group chats, and admin moderation tools.  

The scope of testing covered:  
- ✅ **UI Testing** (Consistency, responsiveness, usability)  
- ✅ **Functional Manual Testing** (Core features validation)  
- ✅ **Figma Client Requirement Analysis** ([Figma Link](https://www.figma.com/design/Vc9htPc5tmynoaCAvkhwAv/Saint94_FO526A56DCFC7_WpDesign7_?node-id=1-30))  
- ✅ **Retesting** (Verification of fixed bugs)  
- ✅ **Regression Testing** (Ensuring updates didn’t break existing features)  
- ✅ **Unit Testing Support** (Collaboration with devs)  

📊 **Bug Report (Google Sheet):** [Saint App Bug Report](https://docs.google.com/spreadsheets/d/1sxhe-BZBt18ZjdwLDo0YKIu_jV9zmafOZr-17OljO-8/edit?usp=sharing)  

---

## 🧪 Tested Features

### 🔐 Authentication
- Sign up  
- Login  
- OTP Verification & Resend  
- Forgot Password  

### 👥 Social Features
- Create Project  
- Add Friend Request / Follow Request  
- Create & View Posts (Text, Images, Videos)  
- Comment, React, Update Comment  
- Story Creation, Reaction & Comment  
- Private Chat / Messaging  
- Group Creation (Public/Private), Join Request, Add/Remove Members, Block User  

### 🌐 Explore
- Discover content and profiles  

### 👤 Profile
- View/Edit Profile  
- User Network & Connections  
- Like history (posts/videos)  
- Verified Badge & User Levels  

### ⚙️ Settings
- Profile Edit  
- Notifications Control  
- Location  
- About  
- Saved Collections  
- Account Management & Logout  

### 💬 Chat Menu
- Private Messages  
- Group Chats  
- My Groups  

### 👨‍👩‍👦 People Section
- Find People  
- Friend Requests  
- Contacts & Search  

---

## 🐞 Sample Bug Report Format

| Bug ID | Module  | Feature         | Bug Type  | Bug Title | Bug Description | Steps to Reproduce | Actual Result | Expected Result | Issue Labels | Severity  | Attachment | Dev Status | Testers | Tester Comment | Developer Comment | Retesting | Date |
|--------|---------|-----------------|-----------|-----------|-----------------|--------------------|---------------|-----------------|--------------|-----------|------------|------------|---------|----------------|-------------------|-----------|------|
| B001   | Auth    | Signup          | Functional | Invalid Email Accepted | App accepts invalid email format during signup | 1. Go to Signup<br>2. Enter "abc.com" as email<br>3. Submit | Signup successful with invalid email | Validation error should appear | Functional, UI | Critical | Screenshot.png | Open | Tutul | Needs email regex validation | — | Pending | 25-08-2025 |
| B002   | Profile | Profile Edit    | UI        | Overlapping Fields | Profile fields overlap on smaller screens | 1. Open profile edit on 5" device | Input fields overlap | Responsive UI should adjust properly | UI | Major | Screenshot.png | In Progress | Tutul | Verified on Android 10 | Dev fixing CSS | Re-test Required | 25-08-2025 |
| B003   | Chat    | Private Message | Functional | Message Delay | Messages take ~5s to appear in chat | 1. Send a private message<br>2. Observe delay | Message appears after 5 seconds | Message should appear instantly | Performance | Average | Video.mp4 | Fixed | Tutul | Needs regression testing | Optimized API call | Passed | 26-08-2025 |

---

## 🛠️ Tools & Resources
- **Figma** (Requirement analysis & UI validation)  
- **Google Sheet** (Bug tracking & reporting)  
- **Android Studio + Emulator** (App testing)  
- **Real Devices** (Functional validation)  
- **Collaboration** with Flutter & Backend Dev Teams  

---

## 📸 Screenshots

<details>
  <summary>▶ As Show ></summary>

  ### 🖼️ Screenshot 1 – Login Screen
  <img src="screenshots/Screenshot_20250829_095057.png" alt="Login Screen" width="300"/>

  ### 🖼️ Screenshot 2 – Profile view
  <img src="screenshots/Screenshot 2025-08-29 101322.png" alt="OTP Verification" width="300"/>

  ### 🖼️ Screenshot 3 – Profile Page
  <img src="screenshots/Screenshot 2025-08-29 101513.png" alt="Profile Page" width="300"/>

  ### 🖼️ Screenshot 4 – Explore
  <img src="screenshots/Screenshot 2025-08-29 101540.png" alt="Chat Module" width="300"/>

  ### 🖼️ Screenshot 5 – create profile
  <img src="screenshots/Screenshot_20250829_095014.png" alt="Group Management" width="300"/>

  ### 🖼️ Screenshot 6 – Settings Page
  <img src="screenshots/settings.png" alt="Settings Page" width="300"/>

</details>

---

## 👨‍💻 Credits
**SQA Engineer:** MD Abdur Rahaman Tutul  
**Workplace:** Softvence  
**Collaborators:** Flutter Developer Team, Backend Team  

---
