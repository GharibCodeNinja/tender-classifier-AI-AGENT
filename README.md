# Internship Portal (React + Vite)

A front-end prototype of a university internship platform for GUC's SCAD office (Student Career and Alumni Development). It has a separate dashboard for each role: companies register and post jobs, students browse internships and upload documents, PRO students get extra features, faculty review reports, and the SCAD office approves companies and sends email notifications.

Built as a Software Engineering team project at the German University in Cairo (2025).

## Stack
- React 19, React Router 7, Vite 6
- Tailwind CSS, Lucide icons
- EmailJS for notification emails from the SCAD dashboard
- Mock data in JSON (no backend)

## Pages
| Page | Role |
|---|---|
| `LandingPage` | Pick a role |
| `RegisterCompany`, `CompanyJobs` | Company |
| `StudentDashboard`, `UploadDocuments` | Student |
| `ProDashboard` | PRO student |
| `FacultyDashboard` | Faculty |
| `ScadDashboard` | SCAD office |

## Run it
```bash
cd seproject
npm install
npm run dev
```
