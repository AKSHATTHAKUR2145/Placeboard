# PlaceBoard – Placement Poster Studio

\<p align="center">   \<strong>From student data to placement-ready posters in minutes.\</strong> \</p>

\<p align="center">   A smart, Canva-inspired poster creation and placement management platform built for the Placement Cell of IIPS, Devi Ahilya Vishwavidyalaya (DAVV), Indore. \</p>

---

## About the Project

**PlaceBoard** is a web-based Placement Poster Studio designed to simplify and streamline the poster creation and placement communication workflow of college placement cells.

Traditionally, creating placement posters involved several disconnected activities: collecting student photographs, requesting information through Google Forms, managing spreadsheets, removing photo backgrounds using separate AI tools, arranging student profiles manually, finding company logos, and designing the final poster using platforms such as Canva.

Many useful design capabilities were also locked behind premium subscriptions.

This process was repetitive, time-consuming and dependent on multiple external tools.

PlaceBoard was developed to bring these activities into one unified platform.

Instead of repeatedly managing photos, spreadsheets, design tools and individual editing tasks, placement coordinators can import student information, process photographs, customize placement details and generate professional placement posters through a single application.

The objective is simple:

**Automate repetitive placement-cell tasks and make professional poster creation faster, easier and more accessible.**

---

## The Problem We Wanted to Solve

The project addresses several practical challenges faced during campus placement activities:

- Manually collecting and organizing student information.
- Downloading and processing individual student photographs.
- Removing image backgrounds using separate tools.
- Creating placement posters from scratch for every company.
- Repeatedly arranging student photographs and profile details.
- Updating posters when students receive additional placement offers.
- Managing company logos, design elements, package information and institutional branding.
- Maintaining separate spreadsheets and placement records.
- Depending on premium design-tool features for routine work.

PlaceBoard brings these workflows together in one application.

---

## Core Features

### 1. Placement Poster Studio

The primary module of PlaceBoard.

Create professional placement announcement posters using student information and customizable design templates.

**Features include:**

- Import student data directly from Google Sheets.
- Add and manage individual student profiles.
- Upload and process student photographs.
- AI-assisted photo background removal.
- Dynamic student photo grids.
- Predefined layouts for different student counts.
- Support for multiple students and company selections.
- Company logo management.
- Batch-wise company and placement information.
- Customizable student names and details.
- Package visibility controls.
- Role and designation information.
- AI-assisted role matching and icon generation.
- Customizable institutional headings and congratulatory messages.
- Editable taglines and text elements.
- Font selection and font combinations.
- Customizable colours, layouts and design elements.
- Additional components and object-level editing.
- Dark and light themes.
- PNG and PDF export.

### 2. Smart Placement Layouts

Reduce repetitive poster-design work through predefined layouts.

- Ready-to-use layouts for common student counts.
- Dynamic photo grid arrangement.
- Flexible student card positioning.
- Company-wise poster customization.
- Package display options.
- Support for placement upgrades and additional offers.

When a student receives another placement offer, the poster can be updated to communicate the new achievement without rebuilding the entire design from scratch.

### 3. Event / Session Poster Studio

A dedicated workspace for designing institutional events and professional sessions.

**Features include:**

- Event and session poster creation.
- Editable text and typography.
- Custom colours and design combinations.
- Speaker and event information.
- Reusable design elements.
- Customizable layouts and components.
- Canva-inspired template importing and analysis.
- AI-assisted design improvements.
- PNG and PDF export.

The objective is to provide a dedicated event-poster workflow without depending on a separate design application.

### 4. Final Placement Poster

A dedicated workspace for preparing comprehensive batch-wise final placement posters.

This module is intended to bring together:

- Student placement information.
- Recruiter and company logos.
- Placement statistics.
- Package information.
- Course-wise placement details.
- Student achievements and highlights.
- Institutional branding.

**Development status:** Under active development. The workspace and its editable poster-design foundation are present, with further data integration and analytics improvements planned.

### 5. Placement Record Ledger

A centralized placement record and analytics module.

The goal is to maintain structured placement information instead of repeatedly creating and updating separate spreadsheets.

Planned and implemented module capabilities include:

- Batch-wise placement records.
- Student and company information.
- Enrollment-number-based identification.
- Course-wise organization.
- Package information.
- Placement statistics.
- Duplicate detection during imports.
- Placement record synchronization.
- Analytics for final placement reporting.
- Exportable placement information.

The ledger is designed to reduce repetitive data entry and help maintain a consistent placement database.

### 6. AI-Powered Design Assistance

PlaceBoard incorporates AI-assisted functionality to reduce repetitive design tasks.

AI capabilities include:

- Automated placement poster arrangement.
- Layout improvement suggestions.
- Role-based icon matching.
- Poster content and layout analysis.
- Design enhancement assistance.
- Canva-inspired template analysis.

AI assistance is intended to improve the workflow while retaining user control over the final design.

### 7. Canva-Inspired Editing Experience

PlaceBoard aims to provide an intuitive editing experience with:

- Object selection and manipulation.
- Text editing.
- Font customization.
- Shapes and design components.
- Layer management.
- Reusable elements.
- Copy, paste and duplicate operations.
- Undo and redo.
- Keyboard shortcuts.
- Alignment and positioning controls.
- Multi-element selection and grouping.

### 8. Export and Download

Generate and share finished posters through:

- High-resolution PNG export.
- PDF export.
- Customizable poster content.
- Consistent typography and layout rendering.

---

## Authentication and Data Persistence

PlaceBoard uses Firebase-based authentication and data infrastructure.

### Google Authentication

Users sign in using their Google accounts.

Authentication helps associate projects and saved data with a persistent user identity, making it possible to retrieve previously saved work instead of repeatedly entering the same information.

### Role-Based Access Control

The application includes an access-control system with a designated administrator and authenticated users.

The intended access model includes:

- Administrative user management.
- Project management.
- User access control.
- Authenticated editing workflows.

Administrative privileges are intended to be verified through trusted server-side authorization rather than relying only on frontend checks.

### Firebase Firestore

Firestore is used as the cloud database layer for application data and project persistence.

The project includes Firebase configuration and Firestore integration.

### Cloud Storage

Cloud Storage is part of the planned asset-persistence architecture for student photographs, company logos and uploaded files. Its complete deployment and integration should be configured separately.

---

## Technology Stack

The following technologies and libraries are present in the supplied project.

### Frontend

| Technology       | Purpose                                 |
| ---------------- | --------------------------------------- |
| React 19         | Component-based user interface          |
| Vite 8           | Development server and build tooling    |
| JavaScript / JSX | Frontend application logic              |
| TypeScript       | Typed utilities and application modules |
| Tailwind CSS 4   | Utility-first styling                   |
| CSS3             | Custom layouts, themes and animations   |
| Lucide React     | Icons and interface elements            |

### Backend and API

| Technology | Purpose                                      |
| ---------- | -------------------------------------------- |
| Node.js    | JavaScript runtime                           |
| Express.js | Backend API server                           |
| TypeScript | Server-side utility and authentication logic |
| esbuild    | Server bundling                              |
| dotenv     | Environment-variable configuration           |

### AI Integration

| Technology        | Purpose                                  |
| ----------------- | ---------------------------------------- |
| Google Gemini API | AI-assisted poster and layout operations |
| `@google/genai`   | Google GenAI SDK integration             |

### Database and Authentication

| Technology              | Purpose                          |
| ----------------------- | -------------------------------- |
| Firebase Authentication | Google sign-in                   |
| Firebase Firestore      | Cloud database and project data  |
| Firebase JavaScript SDK | Firebase application integration |

### Export and Data Processing

| Library        | Purpose                       |
| -------------- | ----------------------------- |
| jsPDF          | PDF generation                |
| XLSX (SheetJS) | Spreadsheet import and export |
| QRCode         | QR code generation            |

### Typography

The project includes the following Fontsource font packages:

- Alex Brush
- Barlow Condensed
- Dancing Script
- Great Vibes
- JetBrains Mono
- Montserrat
- Oswald
- Plus Jakarta Sans
- Yellowtail

These fonts support customizable poster typography and visual combinations.

### Testing

The project includes test files for:

- Editor state management.
- Authentication environment validation.
- Role-based access logic.
- Automatic layout arrangement.
- Placement ledger calculations.
- Poster improvement utilities.

---

## Project Architecture

```text
PlaceBoard/
│
├── server/
│   └── firebaseAuth.ts
│
├── src/
│   ├── components/
│   │   ├── LandingPage.jsx
│   │   ├── AuthGate.jsx
│   │   ├── ModeHub.jsx
│   │   ├── Studio.jsx
│   │   ├── Sidebar.jsx
│   │   ├── ActionToolbar.jsx
│   │   ├── FloatingToolbar.jsx
│   │   ├── PosterPreview.jsx
│   │   ├── CandidateModal.jsx
│   │   ├── LogoCropModal.jsx
│   │   └── workspaces/
│   │       ├── PlacementLedgerWorkspace.jsx
│   │       ├── EventPosterWorkspace.jsx
│   │       ├── FinalPlacementWorkspace.jsx
│   │       ├── BlankCanvasWorkspace.jsx
│   │       ├── WorkspaceShell.jsx
│   │       ├── CanvaTemplateImporter.jsx
│   │       └── TransformableLayer.jsx
│   │
│   ├── context/
│   │   └── AuthContext.jsx
│   │
│   ├── editor/
│   │   ├── EditorContext.jsx
│   │   ├── SharedCanvasLayer.jsx
│   │   ├── SharedFloatingToolbar.jsx
│   │   ├── SharedInspector.jsx
│   │   ├── SelectionContextToolbar.jsx
│   │   ├── SignatureModal.jsx
│   │   ├── editorState.ts
│   │   ├── editorTypes.ts
│   │   ├── finalPlacementTemplate.ts
│   │   └── useEditorShortcuts.js
│   │
│   ├── firebase/
│   │   ├── config.js
│   │   └── errorHandler.js
│   │
│   ├── utils/
│   │   ├── autoArrange.ts
│   │   ├── bgRemove.js
│   │   ├── placementLedger.ts
│   │   ├── placementLedgerStore.ts
│   │   ├── batchRecordSync.ts
│   │   ├── posterImprover.ts
│   │   └── rbac.ts
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
│
├── server.ts
├── vite.config.ts
├── tsconfig.json
├── firestore.rules
├── package.json
└── README.md
```

*The structure above highlights the major application modules; supporting styles, utilities and test files are also included.*

---

## Getting Started

### Prerequisites

Install the following:

- Node.js
- npm
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/PlaceBoard.git
cd PlaceBoard
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env.local` file in the project root.

Example:

```env
# Firebase Web Configuration
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_DATABASE_ID=(default)

# Gemini API – Server-side only
GEMINI_API_KEY=
```

Add your actual Firebase Web App configuration values through Firebase Console.

**Security:** Never commit `.env.local` or expose your Gemini API key through a `VITE_` environment variable.

### 4. Run the Development Server

```bash
npm run dev
```

Open the local URL displayed in the terminal.

### 5. Build the Project

```bash
npm run build
```

### 6. Run TypeScript Checks

```bash
npm run lint
```

---

## Deployment Architecture

The intended production architecture separates the frontend, backend and Firebase services.

| Service                   | Responsibility                       |
| ------------------------- | ------------------------------------ |
| Vercel                    | React + Vite frontend hosting        |
| Firebase Authentication   | Google sign-in                       |
| Firebase Firestore        | Cloud database                       |
| Firebase Cloud Storage    | Uploaded assets                      |
| Node.js / Express backend | Protected API and Gemini integration |

The Express backend requires its own deployment or migration into serverless functions. Deploying the Vite frontend alone does not automatically deploy `server.ts`.

---

## Project Goals

PlaceBoard aims to:

1. Reduce the time required to create placement announcement posters.
2. Minimize repetitive manual design tasks.
3. Simplify student information and photo management.
4. Bring AI-assisted design capabilities into the placement workflow.
5. Provide reusable templates and editing tools.
6. Maintain accessible and persistent project data.
7. Simplify batch-wise placement reporting.
8. Build a unified digital workspace for institutional placement activities.

---

## Future Enhancements

- Complete batch-wise placement analytics.
- Advanced placement dashboard.
- Real-time collaborative poster editing.
- Expanded AI design assistance.
- Improved reusable component library.
- Advanced template management.
- More automated placement reporting.
- Complete Cloud Storage asset management.
- Further improvements to Final Placement Poster.
- Enhanced mobile editing experience.

---

## Built For

**Placement Cell – International Institute of Professional Studies (IIPS)**
**Devi Ahilya Vishwavidyalaya (DAVV), Indore**

Developed as a practical solution to simplify institutional placement communication, poster creation and placement management workflows.

---

\<p align="center">   \<strong>PlaceBoard – Placement Poster Studio\</strong>   \<br/>   Making placement communication smarter, faster and more efficient. \</p>
