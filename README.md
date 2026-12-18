# Gym Management

A Windows desktop application for managing a gym, built as an internship project ("projet stage"). It provides a modern single-window interface for members, subscriptions, payments, activities, staff and attendance. The interface is in French.

This project is mainly a user interface prototype: most screens are laid out and navigable, while the data logic is only partly implemented (see "Current state" below).

## Features

- Main window with a side menu that switches between screens: Home, Dashboard, Registration, Members, Payments, Staff, Activities and Subscriptions
- Member registration form: personal information, contact details, parent information for members under 18, membership type and duration, registration fee and dates
- Unique member ID with QR code generation (QRCoder), regenerated on demand
- Member photo capture from the webcam (OpenCvSharp), saved as a PNG file
- Dashboard with general and monthly statistics panels and charts (sample data)
- Screens and dialogs for members list, payments ("payer now", edit payment), subscriptions, activities and staff members, each with an edit form
- Login form that checks the user's login and password against the `admin` table of the SQL Server database and greets the user by role and name
- Custom toast notifications (success, error, info, warning)
- Borderless window with rounded corners and Bunifu / XanderUI controls

## Tech Stack

- C# / Windows Forms, .NET Framework 4.7.2
- Microsoft SQL Server (`databaseGym`)
- QRCoder 1.3.9 and MessagingToolkit.QRCode 1.3.0
- OpenCvSharp3 (webcam capture)
- Bunifu UI 1.52 and XanderUI
- System.Windows.Forms.DataVisualization (charts)

## Project Structure

```
projet stage.sln
projet stage/
  Program.cs              Entry point and SQL Server connection
  formaccuille.cs         Main window with side menu
  login form.cs           Login form
  accuell.cs              Home screen
  Dashbored.cs            Dashboard and charts
  userRegistration.cs     Member registration with QR code and photo
  takepic.cs              Webcam capture
  UserlistClient.cs       Members list
  paiment.cs, payer now.cs, modifier paiment.cs      Payments
  Userabonement.cs, Abonement.cs, modifier abonement.cs   Subscriptions
  userActivity.cs, activity.cs, modifier activity.cs      Activities
  userStaffmember.cs, modifier staff member.cs            Staff
  pointage.cs, point.cs   Attendance
  msg.cs                  Toast notifications
```

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.7.2
- The Bunifu UI and XanderUI assemblies referenced by the project
- A webcam (for the photo capture)
- Microsoft SQL Server (for the login form)

### Setup

1. Open `projet stage.sln` in Visual Studio and restore the NuGet packages.
2. Add the Bunifu UI and XanderUI assemblies if Visual Studio cannot resolve them.
3. Set your SQL Server connection string in `projet stage/Program.cs`. The login form expects an `admin` table with `Login`, `Passworld`, `Role_admin` and `Nom` columns.
4. The webcam capture saves photos to a hard-coded folder in `takepic.cs`; change that path to a folder on your machine.
5. Build and run the project.

## Current State

- The application starts directly on the main window; the login form is implemented but not used as the startup form.
- Dashboard figures and charts use sample values.
- Saving members, payments, subscriptions, activities and staff to the database is not implemented yet.
