
# Development Documentation

## Overview

Personal Habit Tracker is a console-based .NET application for creating habits, logging daily activity, viewing progress, and managing reminders.

## Technology

- C#
- .NET console application
- Text file storage

## Run Locally

Download or clone the repository to your computer:
git clone https://github.com/andrew-7788/personal-habit-tracker.git

Move into the project directory:
`cd personal-habit-tracker`

Build the application:
`dotnet build`

Start the application:
`dotnet run`

## Project Files

- `Program.cs` application startup
- `ConsoleUI.cs` menus and user interaction
- `AuthManager.cs` login, register, reset password
- `HabitManager.cs` habits, entries, reminders
- `Reporter.cs` progress and habit history
- `DataManager.cs` object/file conversion
- `FileSaver.cs` file read/write operations
- `Domain.cs` core models

## Architecture

This project uses a simple layered structure:

- UI layer: `ConsoleUI.cs`
- logic layer: `AuthManager.cs`, `HabitManager.cs`, `Reporter.cs`
- data layer: `DataManager.cs`, `FileSaver.cs`

## Data Storage

Application data is stored in local text files.  
The main files include user, habit, entry, schedule, and reminder data.

## Version

v1.0.0


# Deployment Documentation
## Download the files

1. Open the project releases page:
   https://github.com/andrew-7788/personal-habit-tracker/releases

2. Download the most recent `.zip` file

3. Unpack the zip into a folder (for example: Desktop or Documents)

## System Requirements

This application requires the .NET runtime to be installed.

If you do not have it, download it here:
https://dotnet.microsoft.com/en-us/download/dotnet/10.0

## Start the program

1. Open a terminal or command prompt
2. Navigate to the program location.
3. Run the application with this command:
`dotnet HabitTracker.dll`


# User Documentation

## Overview
The Personal Habit Tracker is a console-based application that allows users to:

Create and manage habits  
Log daily habit activity  
Track progress over time  
Set reminders for habits  
  
## Getting Started

1. Launch the application
2. You will see the **Account Menu**
<img width="545" height="225" alt="image" src="https://github.com/user-attachments/assets/4228a8ed-b5c6-4dbd-8fce-404278869dec" />





---
## Creating an Account
1. Select `2) Register`
2. Enter:
   - Username
   - Password
   - Secret Word (used for password recovery)
3. You will see: `Account created`
---

## Logging In

1. Select `1) Login`
2. Enter your username and password
3. On success, you will be taken to the **Main Dashboard**  
  
## Main Dashboard
<img width="548" height="457" alt="image" src="https://github.com/user-attachments/assets/a5c15de2-6f6d-4c81-aa0c-d76da6472169" />

## Managing Habits
<img width="547" height="247" alt="image" src="https://github.com/user-attachments/assets/a8807b2a-a459-451a-8327-95a997b4e314" />

### List Habits
Displays all your habits.


### Create Habit
1. Select `Create Habit`
2. Enter:
   - Habit Name (e.g., "Exercise")
   - Frequency Type (default: daily)
   - Target Per Period (e.g., 1)

### Edit Habit
1. Select `Edit Habit`
2. Enter Habit ID
3. Update fields as prompted

### Delete Habit
1. Select `Delete Habit`
2. Enter Habit ID
3. Confirm with `Y`
  
## Logging Daily Habits
<img width="550" height="297" alt="image" src="https://github.com/user-attachments/assets/f31ecd12-ed53-4cfa-a6e6-a72ea9c42773" />

You will see all active habits:

Exercise [0/1] Status: Pending
To log:

1. Press `L`
2. Enter:
   - Habit ID
   - Value (e.g., 1)

---

## Viewing Progress

Go to: `3) View Progress`

### Progress Summary
Shows:
- Daily progress
- Weekly progress
- Monthly progress

### Habit Log
Shows historical entries for each habit

---

## Reminders

Go to: `4) Set Reminders`

### View Reminders
Shows all reminders with:
- Habit name
- Time
- Status (Enabled/Disabled)

### Create Reminder
1. Select `Create Reminder`
2. Enter:
   - Habit ID
   - Time (HH:mm, e.g., 08:30)

### Enable/Disable Reminder
1. Select option
2. Enter Reminder ID

---

## Account Management

Go to: `5) Account Menu`

### Logout
Logs out the current user

### Reset Password
From main Account Menu:
1. Enter username
2. Enter secret word
3. Enter new password

---

## Example Workflow

1. Register account  
2. Login  
3. Create habit: "Drink Water", target 8  
4. Log entries throughout the day  
5. View progress summary  

---

## Troubleshooting

**Login fails**
- Check username/password
- After multiple failures, account may lock

**No habits showing**
- Create a habit first under "Manage Habits"

---

## Exit
At any menu, press:
[X] Exit
to close the application.