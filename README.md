# LifeLine — Emergency Rapid-Response Blood & Plasma Dispatch System

**CS 476 – Software Development and Demonstration**  
**Faculty of Science, University of Regina**  
**README Created by:** Harsh Patel

## Project Overview

**LifeLine** is a web-based blood donation and emergency donor response platform designed to help hospitals and blood banks particularly in smaller cities and remote communities connect quickly with compatible local donors during urgent blood and plasma needs

The platform combines routine blood donation workflows with rapid emergency response capabilities across two primary user roles:

**Hospital / Blood Bank Staff:** Create and broadcast urgent blood or plasma requests, manage appointments and inventory, and track donor responses and audit logs.

**Donors:** Register and manage profiles, view active emergency requests, complete digital pre-screening, book appointments, and track donation history.

## Team Members
**Shubham Rathod**
**Rimjhim Bhatnagar**
**Harsh Patel**
**Heer Patel**
**Aakash Bijani**

## How We Created It

**Requirements & Workflow Planning:** Defined core user journeys and emergency response requirements across donor registration, pre-screening, emergency broadcast matching, appointment scheduling, and staff operations.

**Backend & Database Layer:** Built server routes, models, database connections, schema/migration scripts, and deployment configuration.

**Frontend & Role Portals:** Developed public entry views alongside dedicated pages and stylesheets for **Donors** and **Organizations / Staff**.

**Collaboration & Iteration:** Used Git branches and pull requests on GitHub to integrate frontend templates, backend views, migration scripts, and project documentation.

## Root Directory Tree

cs476/
|--Backend
|--Database
|--docs
|--donor
|--organization
|--img  
|    |--lifeline-logo.png
|--.env
|--gitignore
|--package-lock.json
|--package.json
|-- requirements.txt            # Backend Python dependencies
|--index.html                   # Public landing page
|--login.html                   # sign-in portal
|--donor_signup.html            # sign-up page of donor portal
|--organization_signup.html     # sign-up page of organization  portal
|-- README.md                   # Root project documentation


## Root Files & Folders Explanation

* **`Backend`**: Contains the Django backend application, server routes, configuration, and app modules.
* **`Database`**: Stores database schema definitions, SQL migrations, seed scripts, and verification scripts.
* **`docs`**: Holds project documentation, diagrams, wireframes, and supporting reports.
* **`donor`**: Contains donor-facing pages, stylesheets, and assets for the donor portal.
* **`organization`**: Contains hospital and blood bank staff pages, stylesheets, and assets for the organization portal.
* **`img/`**: Stores shared brand and UI image assets, including `lifeline-logo.png`.
* **`.env`**: Stores local environment variables and secrets.
* **`gitignore` (`.gitignore`)**: Specifies files, build artifacts, and sensitive local files that Git should ignore.
* **`package.json`**: Declares project package metadata, scripts, and dependencies.
* **`package-lock.json`**: Records exact locked dependency versions resolved from `package.json`.
* **`requirements.txt`**: Lists Python packages and dependencies required to run the backend application.
* **`index.html`**: Public landing page introducing LifeLine.
* **`login.html`**: Sign-in portal for accessing user accounts.
* **`donor_signup.html`**: Sign-up page for the donor portal.
* **`organization_signup.html`**: Sign-up page for the organization portal.
* **`README.md`**: Root project documentation.