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
<img width="5288" height="3198" alt="ERD latest" src="https://github.com/user-attachments/assets/4ddd2ab9-6396-484c-8a0a-f47713bad381" />


### 9.1 Data Dictionary

This data dictionary documents every table and column in the MindSpace: A Student Mental Wellness and Daily Habit Tracking Application database. Data types follow the schema defined in the updated ERD, aligned with Firebase Authentication and Cloud Firestore.

> **Key Legend:** **PK** = Primary Key · **FK** = Foreign Key · **UK** = Unique Key

### Tables
- [`USERS`](#users)
- [`USER_SETTINGS`](#user_settings)
- [`MOOD_TYPE`](#mood_type)
- [`MOOD_ENTRY`](#mood_entry)
- [`STRESS_REASON`](#stress_reason)
- [`STRESS_ENTRY`](#stress_entry)
- [`HABIT`](#habit)
- [`USER_HABIT_LOG`](#user_habit_log)
- [`SELF_CARE_ACTIVITY`](#self_care_activity)
- [`USER_ACTIVITY_LOG`](#user_activity_log)
- [`PROGRESS_SUMMARY`](#progress_summary)
- [`MOTIVATIONAL_MESSAGE`](#motivational_message)
- [`NOTIFICATION_LOG`](#notification_log)

---

### `USERS`
Stores registered user profile information linked to Firebase Authentication accounts.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `user_id` | `string` (PK) | Unique identifier for each user account (aligned with Firebase Authentication UID). |
| `username` | `string` (UK) | Unique username entered during registration and supported at login. |
| `email` | `string` (UK) | Unique email address used for authentication and account identification. |
| `full_name` | `string` | User's display name shown on the Home Dashboard and Profile screens. |
| `avatar_url` | `string` | Nullable. URL or storage path of the user's profile avatar image. |
| `created_at` | `datetime` | Timestamp when the user account was created. |

### `USER_SETTINGS`
Stores each user's app preferences and reminder configuration managed on the Profile & Settings screen.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `setting_id` | `string` (PK) | Unique identifier for each user settings record. |
| `user_id` | `string` (FK, UK) | References `USERS.user_id`. Enforces one settings record per user. |
| `notifications_enabled` | `boolean` | Indicates whether progress update notifications are turned on. |
| `daily_reminder_enabled` | `boolean` | Indicates whether daily habit reminder notifications are turned on. |
| `reminder_time` | `time` | Preferred time of day to trigger the daily reminder notification. |
| `language` | `string` | Selected app language preference (e.g., English). |
| `app_theme` | `string` | Selected app color theme preference (e.g., Default: Pink). |
| `updated_at` | `datetime` | Timestamp when the user settings were last updated. |

### `MOOD_TYPE`
Reference catalog of selectable mood options displayed on the Mood Tracker screen.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `mood_type_id` | `string` (PK) | Unique identifier for each mood category. |
| `mood_name` | `string` (UK) | Display label of the mood (e.g., Happy, Worried, Relaxed, Sad, Tired, Excited, Sleepy, Loved, Angry). |
| `icon_name` | `string` | Identifier for the emoji or icon representing the mood. |
| `mood_score` | `int` | Numeric score assigned to the mood for calculating progress metrics. |

### `MOOD_ENTRY`
Stores mood check-ins submitted through the Daily Mood Tracker screen.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `mood_entry_id` | `string` (PK) | Unique identifier for each mood check-in record. |
| `user_id` | `string` (FK) | References `USERS.user_id`. User who logged the mood. |
| `mood_type_id` | `string` (FK) | References `MOOD_TYPE.mood_type_id`. Mood category selected by the user. |
| `mood_date` | `date` | Calendar date the mood check-in applies to. |
| `note` | `string` | Optional reflection note describing the user's feeling. |
| `checked_in_at` | `datetime` | Timestamp when the mood check-in was submitted. |

### `STRESS_REASON`
Reference list of selectable stress reason tags shown on the Stress Tracker screen.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `reason_id` | `string` (PK) | Unique identifier for each stress reason tag. |
| `reason_name` | `string` (UK) | Label of the stress reason (e.g., Study, Workload, Personal, Others). |

### `STRESS_ENTRY`
Stores stress check-ins submitted through the Stress Tracker screen.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `stress_entry_id` | `string` (PK) | Unique identifier for each stress check-in record. |
| `user_id` | `string` (FK) | References `USERS.user_id`. User who logged the stress level. |
| `reason_id` | `string` (FK) | References `STRESS_REASON.reason_id`. Selected reason for the user's stress. |
| `stress_level` | `int` | Numeric stress rating selected on the slider (0 to 10). |
| `stress_category` | `string` | Stress level category based on the rating (e.g., Low, Moderate, High). |
| `stress_date` | `date` | Calendar date the stress check-in applies to. |
| `note` | `string` | Optional additional details describing the stress entry. |
| `checked_in_at` | `datetime` | Timestamp when the stress check-in was saved. |

### `HABIT`
Catalog of daily habits displayed in the Daily Habit Checklist on the Habit Tracker screen.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `habit_id` | `string` (PK) | Unique identifier for each daily habit. |
| `habit_name` | `string` (UK) | Display name of the habit shown to users. |
| `icon_name` | `string` | Identifier for the icon displayed beside the habit. |
| `target_detail` | `string` | Target guideline or example description (e.g., 6-8 glasses, 7-8 hours). |
| `is_active` | `boolean` | Indicates whether the habit is currently active in the checklist. |

### `USER_HABIT_LOG`
Tracks each user's daily completion status for items in the Daily Habit Checklist.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `habit_log_id` | `string` (PK) | Unique identifier for each daily habit log entry. |
| `user_id` | `string` (FK) | References `USERS.user_id`. User tracking the habit. |
| `habit_id` | `string` (FK) | References `HABIT.habit_id`. Habit being tracked. |
| `log_date` | `date` | Calendar date associated with the checklist entry. |
| `is_completed` | `boolean` | `true` when the habit is checked as completed; `false` otherwise. |
| `completed_at` | `datetime` | Nullable. Timestamp when the habit was marked complete. |

### `SELF_CARE_ACTIVITY`
Catalog of recommended self-care and wellness activities, optionally matched to moods and stress levels.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `activity_id` | `string` (PK) | Unique identifier for each self-care activity. |
| `mood_type_id` | `string` (FK) | Nullable. References `MOOD_TYPE.mood_type_id` for mood-based recommendations. |
| `activity_name` | `string` (UK) | Name of the activity shown to users (e.g., 5-minute breathing exercise). |
| `category` | `string` | Grouping label for the activity (e.g., Mindfulness, Exercise, Rest). |
| `duration_mins` | `int` | Recommended duration of the activity in minutes. |
| `target_stress_category` | `string` | Target stress level for recommendations (e.g., Low, Moderate, High). |
| `is_active` | `boolean` | Indicates whether the activity is currently available for recommendation. |

### `USER_ACTIVITY_LOG`
Records each recommended self-care activity selected or completed by a user.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `activity_log_id` | `string` (PK) | Unique identifier for each saved activity log. |
| `user_id` | `string` (FK) | References `USERS.user_id`. User who selected or completed the activity. |
| `activity_id` | `string` (FK) | References `SELF_CARE_ACTIVITY.activity_id`. Selected self-care activity. |
| `activity_date` | `date` | Calendar date associated with the activity. |
| `completion_status` | `string` | Status of the activity (e.g., Selected, Completed). |
| `saved_at` | `datetime` | Timestamp when the activity log was saved. |

### `PROGRESS_SUMMARY`
Stores periodic summary snapshots of mood, stress, habit, and activity metrics for dashboard display and charts.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `summary_id` | `string` (PK) | Unique identifier for each summary snapshot. |
| `user_id` | `string` (FK) | References `USERS.user_id`. User whose wellness metrics are summarized. |
| `period_type` | `string` | Summary window type (e.g., Daily, Weekly, Monthly). |
| `start_date` | `date` | Start date of the reporting period. |
| `end_date` | `date` | End date of the reporting period. |
| `avg_mood_score` | `decimal` | Average mood score computed from `MOOD_ENTRY` during the period. |
| `avg_stress_level` | `decimal` | Average stress level computed from `STRESS_ENTRY` during the period. |
| `total_mood_entries` | `int` | Total number of mood check-ins recorded during the period. |
| `total_stress_entries` | `int` | Total number of stress check-ins recorded during the period. |
| `total_habits_completed` | `int` | Total number of daily habits marked complete during the period. |
| `total_habits_assigned` | `int` | Total number of daily habits assigned during the period. |
| `total_activities_completed` | `int` | Total number of self-care activities completed during the period. |
| `generated_at` | `datetime` | Timestamp when the summary snapshot was generated. |

### `MOTIVATIONAL_MESSAGE`
Library of motivational messages and habit tips, optionally tailored to specific mood categories.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `message_id` | `string` (PK) | Unique identifier for each motivational message. |
| `mood_type_id` | `string` (FK) | Nullable. References `MOOD_TYPE.mood_type_id` (`NULL` for general messages). |
| `title` | `string` | Short title or heading for the message. |
| `message_text` | `string` | Full body content of the motivational message. |
| `category` | `string` | Message classification (e.g., Encouragement, Habit Tip). |
| `is_active` | `boolean` | Indicates whether the message is active for delivery. |

### `NOTIFICATION_LOG`
Logs reminders, progress updates, and motivational messages sent to users along with their read status.

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `notification_id` | `string` (PK) | Unique identifier for each notification dispatched. |
| `user_id` | `string` (FK) | References `USERS.user_id`. User who received the notification. |
| `message_id` | `string` (FK) | Nullable. References `MOTIVATIONAL_MESSAGE.message_id` when a motivational message is delivered. |
| `notification_type` | `string` | Type of notification sent (e.g., Reminder, Motivation, Progress). |
| `sent_at` | `datetime` | Timestamp when the notification was dispatched. |
| `is_read` | `boolean` | Indicates whether the user has read the notification. |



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
