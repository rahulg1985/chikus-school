# Chiku's School

Grade 1 & 2 learning website — Math, English Language Arts, Science,
Social Studies, and Good Manners & Etiquette. 168 topics total
(18 per subject per grade, plus 12 Etiquette topics per grade),
audited against global curricula (see CURRICULUM.md), including
innovative extra-class topics: coding, mental math, STEM experiments,
data/graphs, world money, digital safety, storytelling, art/music, chess.

Teach first: every topic opens idle with a ▶ Start Lesson button; the
lesson explains aloud (voice) with text, examples and key points, then a
separate ▶ Start Test button begins the test. Optional AI Tutor for a
deeper lesson. Each topic has a 1,000+ question virtual pool generated
on-device from hand-authored templates; every test randomly selects
exactly 50 unique, non-similar, medium/tough questions (plausible
distractors, balanced answer positions, no same answer back-to-back,
next test avoids the previous 50). Score screen after 50: 90%+ (45/50)
marks the topic completed; below 90% prompts a retest.

Single-page app in `index.html` (~1.09 MB, ~320 KB gzipped). Questions
are never stored in a database; localStorage/Firebase hold only small
progress per topic (scores, completed, last-attempt hashes).

AI Tutor Whiteboard: real Gemini-powered tutor (type / speak / homework
photo), complete detailed lessons. Parent pastes their own free Gemini
API key (aistudio.google.com/apikey) once in Settings; stored only in
that device's localStorage, never in code.
