## Lakshay Anand

Final-year B.Tech IT student at ABES Engineering College, Ghaziabad (2027 batch). I build full-stack web apps and carry them to a live deployment: database schema and row-level security, the UI, auth email, backups.

### TuitionDesk: fee management for tuition teachers

[Repo](https://github.com/itslakshay03/tuitiondesk) · [Live app](https://itslakshay03.github.io/tuitiondesk/)

A private tuition teacher works out every month, on paper, who has paid, who is short and which parent to nudge. TuitionDesk replaces that notebook: students, month-by-month fee collection, part payments, WhatsApp reminders carrying the teacher's own UPI QR, printable receipts, CSV export, backup and restore.

It is multi-tenant. Every teacher signs up with their own email and password, and Postgres row-level security means a teacher can only read or write their own rows. The part I had to get right: a payment row can never point at another teacher's student, enforced with a composite foreign key on `(student_id, owner_id)` as well as the policies, so guessing an id gets you nothing.

The front end is plain HTML, CSS and JavaScript with no build step, talking to Supabase's HTTP API directly. `tests/security.js` is a dependency-free suite that runs in CI on every push and drives the app's own files through the attacks that had to be fixed (a CSV cell that could become a live formula in Excel, a reset link that could open someone else's session, third-party script origins); any failure fails the build.

### LectraAI: lecture intelligence

[Repo](https://github.com/itslakshay03/Lectra_Intelligence_Platform) · [Live app](https://lectraai-utxq.onrender.com/)

Turns a long YouTube computer-science lecture into timestamped study notes, quizzes, flashcards and a printable study guide, with each topic tied to a real timestamp inside the video. FastAPI and React, Gemini for note generation, headless Chromium for the PDF. It is also the subject of a research paper I first-authored, on locating a topic inside a lecture: topic-interval localisation against explanation-onset recovery.

### Dead2Deal

[Repo](https://github.com/itslakshay03/dead2deal-platform) · React dashboard for turning dead stock into live deals.

### Toolbox

JavaScript, React, Python, FastAPI, Node.js, MySQL, PostgreSQL and Supabase, Git.

**Looking for:** a six-month SDE internship starting January 2027.
