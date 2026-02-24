Welcome to the Personal Habit Tracker wiki!

# Assigned Scenario
A Day in the Life of Leo.
**Morning**
Leo wakes up and glances at his phone to check the time. He remembers that he planned to start his day with meditation but realizes he forgot to set a reminder. “I’ll just do it tomorrow,” he tells himself for the third day in a row.
**Late Morning**
At work, Leo chats with his coworker, Mia, who talks about how she’s successfully developed a habit of journaling every evening. “I keep track of my habits in an app,” she says. Leo nods, thinking it sounds useful but worries it might be too much effort.
**Lunch**
Over lunch, Leo remembers he wanted to cut back on caffeine. “How many cups of coffee have I had this week?” he wonders, trying to count them in his head. He realizes he doesn’t have a clear way to monitor his progress.
**Afternoon**
While scrolling through social media, Leo sees a post about a fitness challenge. “I should start exercising regularly again,” he thinks. He feels motivated for a moment but quickly loses track of what steps to take first.
**Evening**
As Leo winds down for the day, he reflects on his goals: meditating, cutting back on coffee, and exercising regularly. “If I had a way to log my habits and track progress, I could stay motivated,” he resolves, determined to create better routines.



# Business Requirement
The Personal Habit Tracker helps users stay on track with their daily goals by giving them a simple way to log habits, see their progress, and set reminders so they stop forgetting and maintain good routines.

# Use Cases (UC)
* UC1: Manage User Account
    - [FR1: Register User](https://github.com/andrew-7788/personal-habit-tracker/issues/1)
    - [FR2: Log in with credentials](https://github.com/andrew-7788/personal-habit-tracker/issues/2)
    - [FR8: Log out of tracker](https://github.com/andrew-7788/personal-habit-tracker/issues/8)
    - [FR9: Reset user password](https://github.com/andrew-7788/personal-habit-tracker/issues/9)
    - [NFR1: User lockout after 5 failed login attempts](https://github.com/andrew-7788/personal-habit-tracker/issues/12)
    - [NFR2: Password hashing for stored passwords](https://github.com/andrew-7788/personal-habit-tracker/issues/13)
* UC2: Manage Habits
    - [FR3: Create habit](https://github.com/andrew-7788/personal-habit-tracker/issues/3)
    - [FR4: List all habits](https://github.com/andrew-7788/personal-habit-tracker/issues/4)
    - [FR5: Delete a habit](https://github.com/andrew-7788/personal-habit-tracker/issues/5)
    - [FR10: Edit a habit](https://github.com/andrew-7788/personal-habit-tracker/issues/10)
* UC3: Log Daily Habits
    - [FR6: Log a habit entry](https://github.com/andrew-7788/personal-habit-tracker/issues/6)
    - [FR11: List today's pending habits](https://github.com/andrew-7788/personal-habit-tracker/issues/11)
* UC4: View Habit Progress
    - [FR7: View habit progress](https://github.com/andrew-7788/personal-habit-tracker/issues/7)
    - [FR12: View habit log](https://github.com/andrew-7788/personal-habit-tracker/issues/14)
* UC5: Set Habit Reminders
    - [FR13: Create a reminder for a habit](https://github.com/andrew-7788/personal-habit-tracker/issues/15)
    - [FR14: Display reminders after login](https://github.com/andrew-7788/personal-habit-tracker/issues/16)

# Constraints
* The UI will be console-based.
* You have to use dotnet latest version (10 currently)

# Prototype
<img width="999" height="584" alt="proto-draw" src="https://github.com/user-attachments/assets/27ec9bc5-8c1c-4ed4-ad3a-54d105e39483" />

# Prioritization
Prioritization was built by looking at the project's high-level functions and their dependencies. A user account is needed to access the system, and all data and logging are tied to individual accounts, so identity management comes first. Habits come next since the rest of the system revolves around them. Then all other functions like progress views, editing, and reminders are built on top of that core.

#### High Priority
1. UC1: Manage User Account. All system data is linked per user, so user accounts need to come first.
2. UC2: Manage Habits. After the user framework, habits make up the rest of the system.
3. UC3: Log Daily Habits. The app's core function is logging habits.
4. NFR1: Account Lockout. To protect against potential bad actors.
5. NFR2: Password Hashing. An additional layer of identity protection.
6. FR1: Register User
7. FR2: Log in with credentials
8. FR3: Create habit
9. FR4: List all habits
10. FR5: Delete a habit
11. FR6: Log a habit entry
12. FR7: View habit progress
13. FR8: Log out of tracker
14. FR11: List today's pending habits

#### Medium Priority
15. UC4: View Habit Progress
16. FR9: Reset user password
17. FR10: Edit a habit
18. FR12: View habit log

#### Low Priority
19. UC5: Set Habit Reminders
20. FR13: Create a reminder for a habit
21. FR14: Display reminders after login

# Class Diagram
<img width="746" height="532" alt="class-diag" src="https://github.com/user-attachments/assets/1cb58643-c35f-468d-a3c1-6c6d46c3997f" />

# Activity Diagram
<img width="736" height="642" alt="uc1-act" src="https://github.com/user-attachments/assets/a965b138-d319-478d-995e-c7da47a6e556" />
<img width="895" height="592" alt="uc2-act" src="https://github.com/user-attachments/assets/3108f603-f750-461d-8b21-1a915d0ad629" />
<img width="557" height="533" alt="uc3-act" src="https://github.com/user-attachments/assets/b0be0082-ff53-4db9-8896-115f32be8422" />
<img width="417" height="421" alt="uc4-act" src="https://github.com/user-attachments/assets/0ff8b023-c313-4f76-870a-b232aeefbe8d" />
<img width="515" height="430" alt="uc5-act" src="https://github.com/user-attachments/assets/1330d82a-87f8-42b8-b433-61b66a6cc9e6" />

# UI Design
<img width="476" height="205" alt="GUI-1" src="https://github.com/user-attachments/assets/026a837d-8ee4-49c9-a49e-fae4317a8c0c" />
<img width="478" height="382" alt="GUI-2" src="https://github.com/user-attachments/assets/82d0c4f9-815f-44f9-b285-0576c3093f36" />
<img width="462" height="201" alt="GUI-3" src="https://github.com/user-attachments/assets/9dc32543-6547-44c5-935c-2779e3d88003" />
<img width="462" height="301" alt="GUI-4" src="https://github.com/user-attachments/assets/f055724b-50e7-46b3-a9fd-e498926624d3" />
<img width="461" height="186" alt="GUI-5" src="https://github.com/user-attachments/assets/ba64ce15-67a1-4377-aa6b-3119e06526bf" />
<img width="463" height="187" alt="GUI-6" src="https://github.com/user-attachments/assets/7631bf45-18fc-496a-8d6e-596aa172d855" />

# Architecture
<img width="510" height="596" alt="Architecture-FINAL" src="https://github.com/user-attachments/assets/a184d1e2-fc57-483c-998d-3426292cd693" />

