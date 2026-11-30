# Donor Portal (donor/) — LifeLine

**CS 476 – Software Development and Demonstration**  
**Faculty of Science, University of Regina**  
**README Created by:** Heer Patel

## Overview
The donor/ directory contains the complete frontend workspace for **Blood & Plasma Donors  in LifeLine. This portal enables registered donors to view incoming emergency blood and plasma requests matching their blood group, complete digital pre-screening questionnaires to confirm eligibility, schedule or manage donation appointments, track past donations and milestone badges, and update their donor profile and availability details.

## How It Was Created

**Donor Workflow & UI Design:**Structured around core donor journeys dashboard overview, urgent emergency request alerts, digital health pre-screening, appointment scheduling, donation history tracking, and profile management.

**Modular Page Architecture:** Separated each donor activity into a dedicated HTML page  for clean navigation and maintainability.

**Styling & Visual Assets:** Styled consistently through css/styles.css and paired with donor-specific graphics, logos, and milestone badges in image/, linking back to root authentication routes.

## Donor Directory Tree
donor/
| css/
|   |-- styles.css                    # Donor portal stylesheet
|-- image/
|      |-- 30.png                     # 30-donation milestone badge graphic
|      |-- 60.png                     # 60-donation milestone badge graphic
|      |-- 90+.png                    # 90+ donation milestone badge graphic
|      |-- logo.png                   # LifeLine brand logo asset
|      |-- welcomedonor.png           # Donor dashboard welcome banner/illustration
|-- active_requests.html              # Active emergency blood & plasma requests view
|-- book_an_appointment.html          # Routine & emergency appointment booking page
|-- edit_dor_profile.html             # Donor profile, blood group & availability editor
|-- emergency_screening.html          # Digital pre-screening eligibility questionnaire
|-- history.html                      # Past donations & milestone history log
|-- index.html                        # Donor main dashboard overview
|-- README.md                         # Donor folder documentation


## Detailed Files & Folders Explanation

**css/styles.css (Donor Stylesheet):**  
  Contains all layout rules, responsive grids, navigation header/sidebar styles, emergency alert cards, form layouts, badge displays, and table styles specific to the donor portal.

**image/ (Donor Visuals & Milestone Badges):**  
  Stores donor portal graphics, including  logo.png  (LifeLine brand mark),  welcomedonor.png (welcome visual on the donor dashboard), and milestone badge icons  recognizing donor contribution tiers.

**index.html  (Donor Dashboard Overview):**  
  Serves as the primary landing view after a donor signs in. Displays a personalized welcome overview, active emergency alerts matching the donor's blood type, upcoming appointments, donation stats, and milestone badges.

**active_requests.html  (Active Emergency Requests):**  
  Lists urgent blood and plasma requests broadcast by nearby hospitals and blood banks, showing required blood group, component type, urgency level, facility location, and actions to accept or respond.

**emergency_screening.html  (Digital Pre-Screening Questionnaire):**  
  Provides the interactive health, medication, and travel eligibility questionnaire that donors complete prior to confirming an emergency response or donation visit.

**book_an_appointment.html(Appointment Booking & Scheduling):**  
  Allows donors to select a participating hospital or blood bank, choose a date and time slot, and schedule, reschedule, or manage routine and emergency donation appointments.

** history.html  (Donation History & Milestones):**  
  Displays a chronological record of the donor's completed blood and plasma donations, participating facilities, dates, and earned milestone achievements.

** edit_dor_profile.html  (Donor Profile Management):**  
  Enables donors to view and update their personal contact information, residential address/location, verified blood or plasma group, and active availability status.

** README.md  (Folder Documentation):**  
  Documents the purpose, structure, creation process, and file-by-file breakdown of the donor/ directory.