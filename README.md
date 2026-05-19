# EduFlow Institute Management System

A starter project for a smart education institute management system with role-based pages, analytics, attendance tracking, task management, voice-assisted grade entry, and multi-language support (English & Arabic with RTL layout).

## Features included

- Admin dashboard with key metrics
- Assistant voice-enabled grade entry page
- Teacher lecture management panel
- Student and parent overview pages
- **Language Toggle (EN/AR)** with RTL support
- Tailwind CSS design
- Sample data for quick prototyping
- Smart validation for grade input
- Multi-language translations

## Multi-Language Support

### Language Toggle Button
A language toggle button is available in the navigation bar to switch between:
- **EN** (English) - LTR layout
- **العربية** (Arabic) - RTL layout

### Features
- Toggle button in the navigation bar (top right/left depending on direction)
- Language preference is saved to `localStorage`
- HTML `dir` attribute automatically updates for RTL support
- All UI text is translated
- Voice recognition respects the selected language

### Translations
All UI text is translated through the `lib/i18n.ts` module, including:
- Page titles and descriptions
- Form labels and placeholders
- Button text
- Error messages
- System feedback

## Getting started

1. Install dependencies:

```bash
npm install
```

2. Run the development server:

```bash
npm run dev
```

3. Open `http://localhost:3000` in your browser.

4. Click the language toggle button in the top navigation to switch between English and Arabic.

## Project Structure

```
app/
  ├── layout.tsx           # Root layout with LanguageProvider
  ├── page.tsx             # Home page with role selection
  ├── admin/page.tsx       # Admin dashboard
  ├── assistant/page.tsx   # Assistant workspace
  ├── teacher/page.tsx     # Teacher panel
  ├── student/page.tsx     # Student dashboard
  ├── parent/page.tsx      # Parent portal
  ├── grade-entry/page.tsx # Smart grade entry
  └── globals.css          # Global styles

components/
  ├── LanguageToggle.tsx   # Language toggle button
  ├── Navigation.tsx       # Navigation bar with toggle
  ├── VoiceGradeEntry.tsx # Voice-enabled grade input
  ├── RoleCard.tsx         # Role selection card
  └── MetricCard.tsx       # Metric display card

contexts/
  └── LanguageContext.tsx  # Language state management

lib/
  ├── i18n.ts             # Translations and i18n utilities
  └── data.ts             # Sample data
```

## Notes

- Voice grade entry uses the browser SpeechRecognition API.
- Voice language auto-adjusts based on selected language (en-US / ar-SA).
- This scaffold is ready for backend integration with Firebase, Supabase, or PostgreSQL.
- Add real authentication and database persistence for production use.
