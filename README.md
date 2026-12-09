# TechConnect
TechConnect is a user-friendly technology-support and training booking application designed primarily for retirement and senior-living communities.

## Project Overview
Many senior adults need assistance using smartphones, tablets, computers, and other devices. Finding reliable technology support and scheduling help can be difficult or confusing.
TechConnect provides a simple way for residents, family members, and facility staff to schedule technology-support appointments and register for live technology-training sessions.

## Existing App Inspiration
TechConnect is inspired by appointment-booking applications such as Tech Coach and Apple Support. The project will adapt the traditional booking process for technology support and education in senior-living communities.

## Intended Users
- Senior adults
- Retirement and senior-living communities
- Facility staff and administrators
- Family members and caregivers
- Technology-support providers

## Initial Features
- Create an account and log in
- Browse available technology-support services
- View available appointment dates and times
- Schedule, reschedule, or cancel appointments
- Register for live technology-training sessions
- Describe a device or technology issue
- Receive appointment confirmations and reminders
- View upcoming appointments
- Allow administrators to manage availability and bookings

## Future Features
- Live chat with a technology-support specialist
- Session recordings
- Downloadable learning materials
- Payment processing
- Technician tracking
- After-hours community support

## Software Development Process
The project will follow the main phases of the Software Development Life Cycle:
  1. Requirement Analysis
  2. Model and Design
  3. Build
  4. Test
  5. Deployment
  6. Maintenance

## Project Goals
- Create a booking process that is simple and accessible
- Help senior adults feel more confident using technology
- Make it easier for senior-living communities to arrange support
- Provide a secure and user-friendly experience
- Design a project that can be completed by a small development team

## Team Members
Team Member + Role

Bailey Nichols - Design/UI Lead | CEO

## Final Project Status
TechConnect is a working React prototype for booking tech support in senior-living communities. The demo covers UC-1 (book an appointment), UC-2 (reschedule it), and rejection of a duplicate request for the same provider and time (REQ-10).

### Run locally
From the folder containing package.json, run:

    npm ci
    npm run dev

Open the localhost link printed in the terminal. Use the seeded demo date, December 1, 2026, and choose Tech Support Specialist 1. Book 9:00 a.m., move it to 9:30 a.m. in My Appointments, then try to book 9:30 a.m. again.

### Testing and limitations
I ran 10 booking-rule tests against commit `135b2bc`: 10 passed, 0 failed. The boundary test accepts an 11:30 a.m. start and rejects a noon start because the provider’s window closes at noon.

The prototype stores requests in the browser. Real sign-in, a shared database, and automated reminders are not implemented.
