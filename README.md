# MedBD – A Smart Telemedicine and Digital Healthcare Management Platform

[![Flutter](https://img.shields.io/badge/Flutter-3.47.5-02569B?logo=flutter)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.13.4-0175C2?logo=dart)](https://dart.dev)
[![Supabase](https://img.shields.io/badge/Backend-Supabase-3ECF8E?logo=supabase)](https://supabase.com)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL_15+-4169E1?logo=postgresql)](https://postgresql.org)
[![State Management](https://img.shields.io/badge/State-Riverpod_2.x-blue)](https://riverpod.dev)
[![Navigation](https://img.shields.io/badge/Routing-GoRouter_14.x-blueviolet)](https://pub.dev/packages/go_router)
[![Design](https://img.shields.io/badge/UI-Material_3-7C4DFF)](https://m3.material.io)

---

## 📌 Project Overview

**MedBD** is an enterprise-grade, cross-platform telemedicine and digital healthcare management platform engineered to resolve healthcare accessibility challenges in Bangladesh. Built with **Flutter** and powered by **Supabase (PostgreSQL 15+)**, MedBD bridges the divide between patients and certified medical specialists through real-time teleconsultations, deterministic concurrency-safe appointment scheduling, cryptographic prescription authoring, and Row Level Security (RLS) governed electronic medical records.

Developed as a **Computer Science & Engineering (CSE) Software Engineering** academic project, MedBD emphasizes rigorous software architecture, security-by-design, mathematical concurrency guarantees, and full traceability adhering to **IEEE Std 830-1998 / ISO/IEC/IEEE 29148:2018**.

---

## 🚀 Key Highlights & Architectural Features

### 1. Multi-Role Ecosystem
- **👤 Patient Portal:** Doctor directory search by specialization, fee, rating; slot-based booking; video consultation; digital prescription viewer; longitudinal EMR timeline.
- **👨‍⚕️ Doctor Portal:** Professional credential submission (BMDC number and certificate upload); recurring schedule configuration; patient appointment agenda; in-call clinical notes; digital prescription authoring.
- **🛡️ Administrator Console:** Doctor credential review queue; document inspection viewer; BMDC verification and approval/rejection state machine; medical specialization taxonomy management; platform operational telemetry.

### 2. Double-Booking Prevention (Kernel-Level Concurrency Lock)
Unlike typical apps that validate slot availability only on the client or application server (vulnerable to Time-of-Check to Time-of-Use / TOCTOU race conditions), MedBD enforces atomic conflict prevention at the database engine level using a **PostgreSQL GiST Exclusion Constraint** on `appointment_interval` (`tstzrange`):
```sql
EXCLUDE USING gist (
    doctor_id WITH =,
    appointment_interval WITH &&
) WHERE (status <> 'cancelled');
```
Concurrent overlapping booking requests are rejected with a deterministic PostgreSQL exclusion violation error (`409 Conflict`), making double-booking mathematically impossible.

### 3. Healthcare Privacy & Row Level Security (RLS)
- **Zero Client Trust:** Supabase `service_role` credentials are never bundled in client binaries. All PostgREST queries run as the authenticated JWT principal (`auth.uid()`).
- **Clinical Care Scoping:** Doctors can only query medical records for patients with whom they have an active or past confirmed appointment (`doctor_has_appointment_with()`).
- **Administrative Privacy Boundary:** Platform administrators oversee accounts and approve doctor credentials, but are blocked by RLS from reading private doctor-patient consultation notes.
- **Private Storage:** Medical reports and BMDC credentials reside in private S3-compatible storage buckets accessible strictly through short-lived signed URLs (TTL: 300s).

### 4. Interactive Live Telemedicine Room
- Real-time video/audio consultation interface with toggleable microphone, camera, and camera flip controls.
- Active session duration timer and in-call sliding EMR drawer to inspect patient diagnostic tests and past medical history simultaneously.
- Direct transition into the digital prescription writing module.

### 5. Vector Digital Prescriptions
- Doctor-issued structured prescription system capturing diagnosis, medication items (dosage, frequency, duration, timing), and clinical advice.
- Direct client-side generation of standardized, printable, tamper-evident vector PDFs with doctor BMDC registration, credentials, and digital verification seal.

### 6. Official Downloadable EMR Reports (PDF Engine)
- Dedicated cross-platform PDF generation engine (`PdfGeneratorService`) enabling users to download, preview, and print clinical EMR records as official healthcare documents.
- Includes complete patient demographic profiles, attending clinician/hospital identification, clinical summary, detailed biological investigation tables (with abnormal flag alerts), and prescribed follow-ups.

### 7. Dynamic Homepage Specialization Categories
- Redesigned homepage featuring a prominent **"Browse by Specialization"** section showcasing all 20 medical categories (Cardiology, Neurology, Pediatrics, Dermatology, Orthopedics, etc.).
- Interactive category routing (`/patient/category/:categoryName`) displaying verified specialists with ratings, experience, consultation fees, and instant appointment booking.

### 8. AI Healthcare Chatbot & Multimodal Medical Image Understanding
- **Multimodal Medical Vision Engine:** Enables patients to upload photographs (JPG, JPEG, PNG, WEBP, up to 5MB) directly inside the chat interface to receive instant, safe medical image analysis:
  1. **🔬 Skin Conditions (HAM10000 / ISIC Aligned):** Surface observation of cutaneous erythema, rashes, acne, hives, and contact dermatitis with clinical uncertainty notices and safe skincare precautions.
  2. **🩹 First Aid & Minor Injuries:** Evaluation of superficial abrasions, cuts, burns, and localized contusions with step-by-step wound cleansing and infection monitoring protocols.
  3. **📄 Medical Document Understanding (OCR):** Parsing of clinical pathology lab reports (Complete Blood Count, Fasting Blood Glucose, Platelets) and physician prescriptions with parameter explanations.
  4. **🫁 Medical Imaging (Chest X-Rays):** Structural review of thoracic radiographs in PA/AP projections with strict disclaimers highlighting the limits of consumer displays compared to calibrated DICOM viewers.
- **Pre-Flight Preview & Interactive Controls:** Real-time thumbnail preview bar, file size validation (<5MB), format verification, cancel/replace controls, and category guidance selector (`Auto-Detect`, `Skin Rash`, `Minor Cut`, `Lab Report`, `Chest X-Ray`).
- **Instant Demonstration Test Cases:** Built-in test samples for instant 1-click evaluation of skin conditions, wounds, lab reports, radiographs, and emergency cases without requiring external files.
- **Emergency Trauma Detection:** Identifies critical visual red flags (uncontrolled hemorrhage, severe third-degree burns, compound fractures) and triggers immediate Bangladesh National Emergency (999) alerts.
- **Specialist Routing & Directory Action Buttons:** Seamlessly recommends verified doctors from `MockData.doctors` and renders prominent `[ Find <Specialist> Specialists ]` action buttons that route directly to category pages and appointment booking.

---

## 🛠️ Technology Stack

| Layer | Technology | Rationale |
| :--- | :--- | :--- |
| **Frontend Framework** | **Flutter 3.47.5** (Dart 3.13.4) | Single codebase delivering native 60fps performance across Android, iOS, Web, and Desktop. |
| **State Management** | **Flutter Riverpod 2.6.1** | Compile-safe, declarative state management decoupled from the widget tree; seamless async states (`AsyncValue`). |
| **Navigation** | **GoRouter 14.8.1** | Declarative route trees, deep linking, nested `ShellRoute` bottom bars, and role-based redirect guards. |
| **Design System** | **Material 3** | Adaptive healthcare color palette (`#1565C0` Medical Blue), high-contrast accessibility compliance, responsive typography. |
| **Backend as a Service** | **Supabase** | Managed PostgreSQL, GoTrue Auth, Realtime WebSocket CDC, and S3-compatible private Object Storage. |
| **Database** | **PostgreSQL 15+** | Relational schema with UUID primary keys, `btree_gist` exclusion constraints, triggers, and fine-grained RLS policies. |

---

## 📂 Project Structure

MedBD follows a **Feature-First Layered Architecture**:

```
d:\MedBD\
├── docs/
│   └── SRS.md                                  # IEEE Std 830-1998 compliant specification
├── supabase/
│   └── migrations/                             # Sequential PostgreSQL schema migrations
│       ├── 001_extensions.sql                  # btree_gist, pgcrypto, pg_trgm
│       ├── 002_enums.sql                       # 9 domain enum types
│       ├── 003_tables.sql                      # 13 relational tables & GiST exclusion
│       ├── 004_indexes.sql                     # 18 performance indexes
│       ├── 005_functions_triggers.sql          # Triggers, ratings aggregator, booking RPC
│       ├── 006_rls_policies.sql                # 30 Row Level Security policies
│       ├── 007_storage_policies.sql            # 4 storage buckets & access rules
│       └── 008_seed_data.sql                   # 20 medical specialization taxonomies
├── lib/
│   ├── app/
│   │   ├── app.dart                            # Root MaterialApp
│   │   ├── router/
│   │   │   └── app_router.dart                 # GoRouter route hierarchy & ShellRoutes
│   │   └── theme/
│   │       ├── app_colors.dart                 # Medical color tokens
│   │       └── app_theme.dart                  # Material 3 light/dark theme definitions
│   ├── core/
│   │   ├── constants/                          # App & route constants
│   │   ├── errors/                             # AppExceptions & Failure types
│   │   ├── models/                             # Domain models & entities
│   │   ├── services/                           # Mock database & Supabase client wrapper
│   │   └── widgets/                            # Reusable UI widgets (DoctorCard, StatusChip)
│   ├── features/
│   │   ├── authentication/                     # Splash, Login, Registration, Verification Pending
│   │   ├── patient/                            # Dashboard, Doctor Directory, Slot Booking, EMR, Prescriptions
│   │   ├── doctor/                             # Doctor Dashboard, Agenda, Schedule, Prescription Authoring
│   │   ├── admin/                              # Analytics, Verification Queue, Credential Review
│   │   └── consultations/                      # Synchronous Teleconsultation Room
│   └── main.dart                               # Application entrypoint
└── pubspec.yaml                                # Verified, mutually-compatible dependencies
```
 
---

## 💻 Getting Started

### Prerequisites
- **Flutter SDK:** Version `3.24.0` or higher (tested on `3.47.5`)
- **Dart SDK:** Version `3.5.0` or higher
- **Browser / Device:** Google Chrome, Microsoft Edge, Windows Desktop, or an Android/iOS emulator

### 1. Clone the Repository
```bash
git clone https://github.com/moi-nulislam/MedBD.git
cd MedBD
```

### 2. Install Dependencies
```bash
flutter pub get
```

### 3. Verify Code Integrity
```bash
flutter analyze
```
*(Should report: `No issues found!`)*

### 4. Run the Application
To run on your preferred device or browser:

```bash
# Run in Google Chrome
flutter run -d chrome

# Run in Microsoft Edge
flutter run -d edge

# Run on Windows Desktop
flutter run -d windows
```

### 5. Instant Interactive Demo Mode
The login screen features **one-click demo profiles** for evaluation and project defense:
- Tap **👤 Patient** to enter the Patient Dashboard.
- Tap **👨‍⚕️ Doctor** to enter the Doctor Portal.
- Tap **🛡️ Admin** to enter the Administrative Console.

---

## 🗄️ Database Setup (Supabase)

To link MedBD to your own live Supabase PostgreSQL backend:

1. Create a free project at [supabase.com](https://supabase.com).
2. Open the **SQL Editor** in your Supabase project dashboard.
3. Execute the SQL migration scripts in order from `supabase/migrations/`:
   - `001_extensions.sql` — Enables `btree_gist`, `pgcrypto`, and `pg_trgm`.
   - `002_enums.sql` — Instantiates system enum types.
   - `003_tables.sql` — Creates tables with foreign keys and the GiST exclusion constraint.
   - `004_indexes.sql` — Builds B-tree and GiST performance indexes.
   - `005_functions_triggers.sql` — Sets up triggers and the `book_appointment()` RPC.
   - `006_rls_policies.sql` — Activates Row Level Security across all tables.
   - `007_storage_policies.sql` — Configures private storage buckets.
   - `008_seed_data.sql` — Populates 20 medical specializations.
4. Pass your Supabase project credentials in your environment configuration:
   ```bash
   flutter run --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_ANON_KEY=YOUR_ANON_KEY
   ```

---

## 📑 Formal Academic Specifications

MedBD includes complete software engineering deliverables located in the repository:
- **[Software Requirements Specification (SRS)](docs/SRS.md)** — Formatted in accordance with **IEEE Std 830-1998** / **ISO/IEC/IEEE 29148:2018**, containing uniquely identifiable functional (`FR-xxx`) and non-functional (`NFR-xxx`) requirements, external interface requirements, and a Requirements Traceability Matrix (RTM).
- **System Analysis & UML Models** — Detailed in the project engineering logs, covering Use Case Diagrams, Activity Diagrams, Sequence Diagrams (including Race Condition Defense), Domain Class Diagrams, Component & Deployment Diagrams, and Data Flow Diagrams (DFD Level 0 & Level 1).
- **Relational Entity-Relationship Diagram (ERD)** — 13 normalized entities with explicit cardinality and integrity rules.

---

## 🔒 Security & Medical Ethics Compliance

- **No AI Clinical Substitution:** MedBD strictly positions itself as a clinical communication facilitator. Diagnostic authority and prescription signing rest entirely with human medical practitioners.
- **Data Minimization:** Historical medical records and clinical consultation notes are strictly segregated.
- **Audit Logging:** Doctor registration reviews, status modifications, and cancellations are tracked with timestamps and responsible entity IDs.

---

## 👨‍💻 Author & Academic Context

- **Developer:** CSE Student Software Engineering Capstone
- **Repository:** [https://github.com/moi-nulislam/MedBD.git](https://github.com/moi-nulislam/MedBD.git)
- **Institution:** Department of Computer Science & Engineering
- **Project Title:** MedBD – A Smart Telemedicine and Digital Healthcare Management Platform

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
#   b u s _ t r a c k i n g 
 
 #   b u s _ t r a c k i n g 
 
 #   M e d B D 
 
 #   M e d B D 
 
 #   M e d B D 
 
 #   M e d B D 
 
 