# MindSpace
### A Student Mental Wellness and Daily Habit Tracking Application

---

## 1. Group Members

| No. | Full Name | Matric Number | Assigned Role |
|---|---|---|---|
| 1 | Husna Humaira Binti Noor Ahmad | 2328982 | Introduction & Research |
| 2 | Danishah Nur binti Md Kamal | 2314254 | Features & Technical Design |
| 3 | Nur Syuhada binti Abd Hafid | 2312690 | System Design & Documentation |

## 2. Project Title

MindSpace: A Student Mental Wellness and Daily Habit Tracking Application.

## 3. Introduction

University life can be busy and stressful. Many students face heavy assignments, exams, deadlines, and emotional challenges every day. With so much going on, it is easy for them to ignore how they feel and forget to take care of their mental health.

**MindSpace** is a simple application made to help university students look after their mental wellness and build good daily habits. It gives students a private and easy place to check in with their feelings, stay aware of their emotions, and see how they are doing over time.

Using MindSpace, students can create an account and log in safely to keep their records private. Inside the app, they can record their daily mood with short notes, choose good habit and self-care activities, and view their mood history on a clear progress dashboard. The app also sends daily reminders and motivational messages to help students stay on track and remember to care for themselves.

By turning small daily actions into a simple routine, MindSpace aims to help students understand their feelings better, manage stress, and build healthy habits that support them throughout their studies.

## 4. Objectives

The main objectives of this project are:
1. **To design and develop** a mobile application called MindSpace using Flutter and Firebase that gives university students a safe and private account system to manage their mental wellness records.
2. **To enable daily mood and stress tracking** so students can record their emotions, mood intensity, stress levels, and short notes in real time.
3. **To encourage healthy daily routines** by offering good habit and self-care activities that students can browse, select, and mark as completed.
4. **To help students understand their emotional patterns** by displaying mood and stress history through clear visual charts and progress summaries on a dashboard.
5. **To support consistent self-care habits** by sending daily reminders and motivational messages that encourage students to check in with their feelings and stay on track.
## 5. Target Users

This system is mostly aims for university students who may have experiencing academic pressure, stress and emotional challenges. The MindSpace are providing student a platform to help them in monitoring their mood, feeling and develop a positive habits. Through this application, student can record their daily moods, explore various activities and review their emotional patterns through moos history page. This is to encourage students to become more aware of their emotions, manage everyday stress while balancing their academic and personal responsibilities.

## 6. Features & Functionalities

There are 6 main feature in this application to monitoring users emotional well-being:

**1. User Authentication (Log in page)**<br>
This feature allowing users to create a personal account and securely access the MindSpace application. New users can register using their email address and password while existing users can log in to access their accounts. Users can also reset their passwords and log out when theiy have finished using the application.
   
**2. Daily Mood Tracker**<br>
This page will allow users to record their emotional state everyday. Users can select their mood at real time from multiple option like happy, calm, sad, anxious or stressed. The can also adjust the intensity of their mood and provide a little short explanation or description to express their feeling.
   
**3. Good Habit Activities**<br>
This feature is for users to view multiple activity to encourage them to relax and practice a healthy self-care activity. For example, breathing exercises, relaxation activity and others. Users can browse the available activities and select their preferred activities and mark them as completed after finishing.
   
**4. Mood History and Progress Dashboard**<br>
This page is for users to review their previous mood record and monitor their emotional patterns over time. It will display visual charts and summaries which will allow using to identify their patterns from recorded mood and observe changes in their emotional well-being.
   
**5. Daily Reminders and Motivational Messages (Notification)**<br>
This feature is to remind users to encourage a consistent mood tracking and self-care practices. User can receive notification reminding them to record their mood or complete self-care activities. Users can also receive motivational message to encourage positive thinking and to prioritise their wel-being.
   

## 7. UI Mock-up

Here the link for Figma: https://www.figma.com/design/sDj0txeK7NDgVjkLb4zWrc/MindSpace-Prototype?node-id=1047-383&t=wpIDE9ozwGpdOXMk-1

**1. Login/Register Page**

<img width="312" height="717" alt="Login" src="https://github.com/user-attachments/assets/486cd6ed-4773-44a2-8793-1549934a918d" /> <img width="312" height="717" alt="Register" src="https://github.com/user-attachments/assets/913652d9-7f96-4641-a4e3-bd0f0fce392c" /><br>

**2. Home Dashboard Page**

<img width="312" height="717" alt="Dashboard" src="https://github.com/user-attachments/assets/8254ed17-e1c9-4bdb-959d-5f957d26a610" /><br>

**3. Mood Tracker Page**

<img width="312" height="717" alt="Mood Tracker" src="https://github.com/user-attachments/assets/14c5e452-1977-4436-82a3-1955356b1660" /><br>

**4. Stress Monitor Page**

<img width="312" height="717" alt="Stress-Level Tracker" src="https://github.com/user-attachments/assets/18dc9064-f24a-4299-a078-d9672d11debf" /><br>

**5. Habit Tracker Page**

<img width="312" height="717" alt="Habit Tracker" src="https://github.com/user-attachments/assets/fe4028b0-22f3-478f-8934-03df11ce9171" /><br>

**6. Profile/Settings Page**

<img width="312" height="717" alt="Settings" src="https://github.com/user-attachments/assets/6beb0ebe-9c92-4082-8182-4124a7883aed" /><br>

## 8. Architecture / Technical Design

### 8.1 System Architecture

MindSpase will use a three-layer architecture consisting of the Presentation Layer, Application Logic Layer and Data Layer. The application will be developed using Flutter and Dart, while Firebase will be used for user authentication and data storage.

Figure 8.1: Proposed System Architecture of MindSpace

<img width="1536" height="1024" alt="mindspace-architecture" src="https://github.com/user-attachments/assets/859d7397-883c-4d04-9138-30f815cdccdb" />

The three layers are: 

**1. Presentation Layer**<br>
Handles the user interface, including the Welcome and Login, Home Dashboard, Mood Tracker, Stress Monitor, Habit Tracker, Recommended Activities, Profile and Settings screens.

**2. Application Logic Layer**<br>
Handles the main application functions, including user authentication, mood and stress management, habit tracking, activity recommendations and progress calculation. Flutter's setState() method will be used for basic state management.

**3. Data Layer**<br>
Uses Firebase Authentication to manage user accounts and Cloud Firestore to store user profiles, mood records, stress records and habit progress.

### 8.2 Widget/ Component Structure

The application will be organized into separate Flutter screens and reusable widgets to make development and maintenance easier.

The main component include:
- **Welcome and Login**: Handles user registration and login
- **Home Dashboard**: Displays daily wellness summaries.
- **Mood Tracker**: Allows users to record their daily emotions
- **Stress Monitor**: Allows users to record their stress levels
- **Habit Tracker**: Tracks daily healthy habits and provides wellness activity suggestions
- **Profile and Settings**: Allows users to manage their personal information and settings

### 8.3 State Management

MindSpace will use Flutter's built-in setState() method to manage basic application states. It will update the user interface when users select their moods, adjust stress levels, complete daily habits or update their profile information.

### 8.4 Database and Backend Services

Firebase will be used as the backend platform for MindSpace. Each user's records will be associated with their unique user ID to help protect personal information. The application will integrate two Firebase services:<br>
- **Firebase Authentication**: Manages user registration, login and logout
- **Cloud Firestone**: Stores user profiles, mood records, stress levels and daily habit progress

### 8.5 External Packages and Development Tools

The following technologies and tools will support the development of MindSpace:

| Technology / Tool | Purpose |
|---|---|
| Flutter | Mobile application framework |
| Dart | Programming language |
| Firebase Authentication | User authentication |
| Cloud Firestore | Database storage |
| fl_chart | Displays mood and stress charts |
| flutter_local_notifications | Provides daily reminders |
| Figma | UI/UX design and prototyping |
| GitHub | Source code management and collaboration |

## 9. Data Model

The figure below is the Entity Relationship Diagram for MindSpace application:
<img width="3824" height="2980" alt="ERD" src="https://github.com/user-attachments/assets/53513b61-3309-459e-851b-bb277adfaec2" />

### 9.1 Data Dictionary

This data dictionary documents every table and column in the MindSpace: A Student Mental Wellness and Daily Habit Tracking Application database. Data types follow the generic SQL/MySQL-style types defined in the ERD (lengths and precision such as `VARCHAR(n)` or `DECIMAL(p,s)` can be configured during implementation).

> **Key Legend:** **PK** = Primary Key · **FK** = Foreign Key · **UK** = Unique Key

### Tables
- [`USERS`](#users)
- [`AUTH_SESSION`](#auth_session)
- [`MOOD_TYPE`](#mood_type)
- [`MOOD_ENTRY`](#mood_entry)
- [`SELF_CARE_ACTIVITY`](#self_care_activity)
- [`USER_ACTIVITY_LOG`](#user_activity_log)
- [`PROGRESS_SUMMARY`](#progress_summary)
- [`DAILY_REMINDER`](#daily_reminder)
- [`MOTIVATIONAL_MESSAGE`](#motivational_message)
- [`NOTIFICATION_LOG`](#notification_log)

---

### `USERS`
Stores registered user accounts and credentials used for account creation and login validation.

| Column | Type | Description |
| :--- | :--- | :--- |
| `user_id` | `INT` | **PK.** Unique identifier for each user account. |
| `username` | `VARCHAR` | **UK.** Chosen username entered during registration. |
| `email` | `VARCHAR` | **UK.** Email address used as the validated login identifier. |
| `password_hash` | `VARCHAR` | Hashed password credential (never stored in plain text). |
| `full_name` | `VARCHAR` | User's full display name. |
| `is_verified` | `BOOLEAN` | Indicates whether the user's registration details have been validated. |
| `created_at` | `DATETIME` | Timestamp when the account was created. |

### `AUTH_SESSION`
Tracks active and past user authentication sessions from login through logout.

| Column | Type | Description |
| :--- | :--- | :--- |
| `session_id` | `INT` | **PK.** Unique identifier for each login session. |
| `user_id` | `INT` | **FK** → `USERS.user_id`. User associated with this session. |
| `session_token` | `VARCHAR` | **UK.** Unique token identifying the authenticated session. |
| `login_at` | `DATETIME` | Timestamp recorded upon successful authentication. |
| `logout_at` | `DATETIME` | Nullable. Timestamp recorded when the user logs out. |
| `is_active` | `BOOLEAN` | `true` while the session is active; `false` after logout. |

### `MOOD_TYPE`
Reference catalog of available mood options and their numeric scoring scale.

| Column | Type | Description |
| :--- | :--- | :--- |
| `mood_type_id` | `INT` | **PK.** Unique identifier for each mood category. |
| `mood_name` | `VARCHAR` | **UK.** Display label of the mood (e.g., Happy, Calm, Anxious, Sad). |
| `mood_score` | `INT` | Numeric scale value assigned to the mood (e.g., 1–5) for progress metrics. |
| `description` | `VARCHAR` | Brief description explaining the mood category. |

### `MOOD_ENTRY`
Stores daily mood records submitted by users through the Daily Mood Tracker feature.

| Column | Type | Description |
| :--- | :--- | :--- |
| `mood_entry_id` | `INT` | **PK.** Unique identifier for each daily mood entry. |
| `user_id` | `INT` | **FK** → `USERS.user_id`. User who recorded the mood. |
| `mood_type_id` | `INT` | **FK** → `MOOD_TYPE.mood_type_id`. Mood category selected by the user. |
| `mood_date` | `DATE` | Calendar date the mood entry applies to. |
| `note` | `TEXT` | Optional free-text reflection note for the day. |
| `saved_at` | `DATETIME` | Timestamp when the daily mood entry was saved. |

### `SELF_CARE_ACTIVITY`
Catalog of good habit and self-care activities displayed for users to choose from.

| Column | Type | Description |
| :--- | :--- | :--- |
| `activity_id` | `INT` | **PK.** Unique identifier for each self-care activity. |
| `activity_name` | `VARCHAR` | **UK.** Name of the activity shown to users. |
| `category` | `VARCHAR` | Grouping label (e.g., Mindfulness, Exercise, Rest). |
| `description` | `TEXT` | Details or instructions for performing the activity. |
| `duration_mins` | `INT` | Recommended duration of the activity in minutes. |
| `is_active` | `BOOLEAN` | Indicates whether the activity is currently available for selection. |

### `USER_ACTIVITY_LOG`
Records each self-care or good habit activity selected and saved by a user.

| Column | Type | Description |
| :--- | :--- | :--- |
| `activity_log_id` | `INT` | **PK.** Unique identifier for each saved activity log. |
| `user_id` | `INT` | **FK** → `USERS.user_id`. User who selected the activity. |
| `activity_id` | `INT` | **FK** → `SELF_CARE_ACTIVITY.activity_id`. Selected self-care activity. |
| `activity_date` | `DATE` | Calendar date associated with the activity. |
| `completion_status` | `VARCHAR` | Status of the activity (e.g., Selected, Completed). |
| `reflection_note` | `TEXT` | Optional note written by the user about the activity. |
| `saved_at` | `DATETIME` | Timestamp when the activity log was saved. |

### `PROGRESS_SUMMARY`
Stores periodic summary snapshots displayed on the Mood History and Progress Dashboard.

| Column | Type | Description |
| :--- | :--- | :--- |
| `summary_id` | `INT` | **PK.** Unique identifier for each summary snapshot. |
| `user_id` | `INT` | **FK** → `USERS.user_id`. User whose dashboard metrics are summarized. |
| `period_type` | `VARCHAR` | Summary window type (e.g., Weekly, Monthly). |
| `start_date` | `DATE` | Start date of the reporting period. |
| `end_date` | `DATE` | End date of the reporting period. |
| `avg_mood_score` | `DECIMAL` | Average mood score computed from `MOOD_ENTRY` for the period. |
| `total_mood_entries` | `INT` | Total number of mood entries saved during the period. |
| `total_activities_saved` | `INT` | Total number of self-care activities saved during the period. |
| `generated_at` | `DATETIME` | Timestamp when the summary snapshot was generated. |

### `DAILY_REMINDER`
Stores each user's preferred schedule and toggle settings for daily reminder notifications.

| Column | Type | Description |
| :--- | :--- | :--- |
| `reminder_id` | `INT` | **PK.** Unique identifier for each reminder setting. |
| `user_id` | `INT` | **FK** → `USERS.user_id`. User who owns this reminder configuration. |
| `reminder_time` | `TIME` | Preferred time of day to trigger the reminder notification. |
| `frequency` | `VARCHAR` | Recurrence schedule (e.g., Daily, Weekdays). |
| `is_enabled` | `BOOLEAN` | Indicates whether the reminder is currently turned on. |
| `updated_at` | `DATETIME` | Timestamp when the reminder setting was last modified. |

### `MOTIVATIONAL_MESSAGE`
Library of motivational quotes and habit tips, optionally tailored to specific moods.

| Column | Type | Description |
| :--- | :--- | :--- |
| `message_id` | `INT` | **PK.** Unique identifier for each motivational message. |
| `mood_type_id` | `INT` | **FK** → `MOOD_TYPE.mood_type_id`. Nullable. Target mood category (`NULL` for general messages). |
| `title` | `VARCHAR` | Short title or heading for the message. |
| `message_text` | `TEXT` | Full body content of the motivational message. |
| `category` | `VARCHAR` | Message classification (e.g., Encouragement, Habit Tip). |
| `is_active` | `BOOLEAN` | Indicates whether the message is active for delivery. |

### `NOTIFICATION_LOG`
Logs daily reminders and motivational messages sent to users along with read status.

| Column | Type | Description |
| :--- | :--- | :--- |
| `notification_id` | `INT` | **PK.** Unique identifier for each notification sent. |
| `user_id` | `INT` | **FK** → `USERS.user_id`. User who received the notification. |
| `reminder_id` | `INT` | **FK** → `DAILY_REMINDER.reminder_id`. Nullable. Reminder that triggered this alert, if applicable. |
| `message_id` | `INT` | **FK** → `MOTIVATIONAL_MESSAGE.message_id`. Nullable. Motivational message delivered, if applicable. |
| `notification_type` | `VARCHAR` | Type of notification sent (e.g., Reminder, Motivation). |
| `sent_at` | `DATETIME` | Timestamp when the notification was dispatched. |
| `is_read` | `BOOLEAN` | Indicates whether the user has read the notification. |
## 10. Flowchart / Sequence Diagram

The figure below is the flowchart of the MindSpace application: 
<img width="821" height="1077" alt="Flowchart INFO 4335 drawio" src="https://github.com/user-attachments/assets/211d9766-817d-4c66-8ddf-8b8a12a0bfa3" />

The figure below is the sequence diagram of the MindSpace application:
<img width="736" height="1073" alt="sequence diagram drawio" src="https://github.com/user-attachments/assets/9dcfeaa0-6265-4b73-9eb0-d8ec4d387be4" />


## 11. References

1. Musa, R., Bakar, N., & Zahrin, Z. I. (2025). *Factors contributing to stress among public university students in Malaysia: An empirical study.* Universiti Utara Malaysia. https://doi.org/10.32890/pr2025.7.7

2. Omar Ali, S. R. (2022). *Stressors and psychological well-being among students in a public university in Malaysia.* Voice of Academia. https://doi.org/10.24191/VoA.v18i2.11619

3. Flutter. (n.d.). *Firebase.* Flutter Documentation. https://docs.flutter.dev/data-and-backend/firebase

4. Firebase. (n.d.). *Get started with Firebase Authentication on Flutter.* https://firebase.google.com/docs/auth/flutter/start

5. Flutter. (n.d.). *Persist data with Cloud Firestore.* Flutter Documentation. https://docs.flutter.dev/cookbook/persistence/firestore
