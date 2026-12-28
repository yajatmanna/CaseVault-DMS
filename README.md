https://yajatmanna.github.io/CaseVault-DMS
CaseVault — Secure Digital Document Management System & Asset Register

COMEDKARES Innovation Hub · Rapid Prototyping for Engineering RNS Institute of Technology · CSE Semester 1

CaseVault is an integrated MVP prototype for law enforcement agencies, courts, legal departments, and investigative teams. It combines a centralized legal document management system (DMS) with a police equipment/asset lifecycle tracker and an automatic activity audit log in a single, responsive web and mobile app.

Features

Dual Mobile & Web View: Seamlessly switch between a full-width desktop layout and a mobile app frame (430px) with the header toggle.

Case Register: Create, view, edit, and delete cases with status tracking (Open, Under investigation, Closed) and case summaries.

Document Management & Version History:

File documents under specific cases with legal categories (Police report, Investigation record, Witness statement, Charge sheet, Court filing, Evidence record, Forensic report, Legal notice, Judgment, Other).

Add revised versions without overwriting original records—every prior version stays preserved.

Time-Limited Summary Sharing: Generate copyable case summaries with device-tracked expiry (24 hours, 7 days, 30 days).

Live Document Search: Instant filtering by case reference, document title, or intake notes.

Police Asset Lifecycle Tracker:

Register and manage field equipment (Field radio, Camera kit, etc.).

Track status transitions (Available, In maintenance, Retired, Lost), maintenance notes, and optional GPS location stamping.

Activity Audit Log: Real-time timestamped history of every case, document, and asset action, persisted locally via localStorage (with a Reset demo option).

Team CaseVault

Name

Role

USN

Shubhvachan Singh

Team Lead

1RN26CS569-T

Prajwal T Sathish

Member

1RN26CS228-T

Pranamya Acharya

Member

1RN26CS235-T

Subhro Deep Dutta

Member

Pending

Vishal Kumar

Member

1RN26CS505-T

Yajat Manna

Member

1RN26CS578-T

Repository Structure

casevault/
├── index.html                   # Complete single-file CaseVault web & mobile app
├── casevault_pitch_deck.html    # 13-slide COMEDKARES Idea Pitch Deck
├── casevault_speaker_notes.md   # Slide-by-slide speaker's notes
└── README.md                    # Project documentation

How to Run Locally

Clone or download this repository.

Open index.html in any modern web browser (Chrome, Edge, Safari, Firefox).

No build step, server, or extra installation is required. All demo data persists in your browser's localStorage.

Live Demo (GitHub Pages)

To host this repository live for free:

Go to Settings → Pages.

Under Build and deployment, select branch main and folder / (root).

Click Save and open your generated link: https://<YOUR-USERNAME>.github.io/<REPO-NAME>/
