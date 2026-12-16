# Chiku's School

Grade 1 & 2 practice website — Math, English Language Arts, Science, Social Studies.
12 skills per subject per grade (96 skills), SmartScore-style progress, stars, instant feedback.
Single-page app in `index.html`; progress syncs via Firebase Realtime Database + localStorage.

AI Tutor Whiteboard: real Gemini-powered tutor (type / speak / homework photo),
complete detailed lessons (8-12 sections, labeled flow diagram, questions only
at the end, word-by-word highlight + auto-scroll synced with the voice, related
follow-up lessons bundled in one call). Parent pastes their own
free Gemini API key (aistudio.google.com/apikey) once in Settings; it is
stored only in that device's localStorage and sent directly to Google — never in code.
