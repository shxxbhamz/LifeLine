# Organization Portal (`organization/`) — LifeLine

**CS 476 – Software Development and Demonstration**  
**Faculty of Science, University of Regina**  
**README Created by:** Harsh Patel

---

## Overview

Thedirectory contains the complete frontend workspace for Hospital and Blood Bank Staff** in LifeLine. This portal enables authorized facility staff to monitor real-time blood and plasma stock levels, dispatch urgent emergency broadcast requests to compatible local donors, manage scheduled donor appointments, review system audit logs, and update facility profile details.

## How It Was Created

**Staff Workflow & UI Design:** Structured around core hospital and blood bank operations—dashboard monitoring, rapid emergency dispatch, inventory threshold tracking, appointment handling, and accountability logging.

**Modular Page & Partial Architecture:** Separated each staff workflow into a dedicated HTML page  and extracted reusable modal UI into partials/emergency_create_modal.html.

* **Styling & Brand Integration:** Styled consistently through css/style.css and paired with shared brand assets in img/lifeline-logo.png, linking back to root authentication routes .

## Organization Directory Tree

organization/
|-- css/
│   |-- style.css                     # Organization portal stylesheet
|-- img/
│   |-- lifeline-logo.png             # LifeLine brand logo asset
|-- partials/
│   |-- emergency_create_modal.html   # Reusable modal for creating emergency requests
|-- appointment.html                  # Donor appointment management view
|-- audit_log.html                    # System and staff activity audit log
|-- edit_org_profile.html             # Hospital / blood bank profile editor
|-- emergency.html                    # Emergency blood & plasma dispatch view
|-- index.html                        # Organization main dashboard overview
|-- inventory.html                    # Blood & plasma stock inventory manager
|-- README.md                         # Organization folder documentation

## Detailed Files & Folders Explanation


**partials/emergency_create_modal.html (Create Emergency Request Modal):**  
  A modular HTML partial containing the modal dialog form used to create and broadcast a new emergency request—specifying required blood group, component type (whole blood or plasma), units needed, urgency level, and hospital location.

**css/style.css (Organization Stylesheet):**  
  Contains all layout rules, responsive grids, navigation sidebar/header styles, status badges, table designs, and modal styling specific to the organization portal.

**img/lifeline-logo.png (Brand Logo Asset):**  
  Local copy of the LifeLine logo rendered in the organization portal's navigation bar and headers.

**index.html (Organization Dashboard Overview):**  
  Serves as the primary landing view after staff sign in. Displays high-level operational summaries, quick-access navigation to emergency dispatch, inventory counters, upcoming appointments, and recent facility alerts.

**emergency.html (Emergency Rapid-Response Dispatch):**  
  Provides the interface for hospital and blood bank staff to view active urgent requests, track donor responses in real time, and trigger new emergency blood or plasma broadcasts.

**inventory.html (Blood & Plasma Stock Inventory):**  
  Allows staff to monitor current blood and plasma unit counts across blood types (A+, A-, B+, B-, AB+, AB-, O+, O-), update stock quantities, and identify low-stock thresholds that require urgent replenishment.

**appointment.html (Donor Appointment Management):**  
  Displays scheduled donor visits for both routine donations and emergency responses, allowing staff to review donor details, verify arrival/completion status, and manage daily appointment slots.

**audit_log.html (System & Staff Audit Log):**  
  Maintains a chronological record of critical actions taken within the organization portal—such as emergency broadcasts created, inventory updates, and appointment status changes—for traceability and accountability.

**edit_org_profile.html (Organization Profile Management):**  
  Enables staff to view and update their hospital or blood bank's official profile information, including facility name, contact details, address/coordinates, and operating information.

**README.md (Folder Documentation):**  
  Documents the purpose, structure, creation process, and file-by-file breakdown of the organization/ directory.