nOS v15 (Local Web App)

What this is
- A clean, local web app for generating student schedules from an .xlsx workbook.
- The engine runs an optimization stage, then an automatic repair stage to reduce unfulfilled requests.

Start
1) Install dependencies:
   npm install
2) Start the server:
   npm start
3) Open in your browser:
   http://localhost:8787

How to use
- Run tab: Upload an .xlsx file and click “Generate schedule”.
- Results tab: Review Student schedules, Unfulfilled, and Sections. Click any student row to open their schedule.
- Student drawer: Click “Try to fix” to attempt a targeted low-disruption repair for that student.
- Unfulfilled tab: Click “Try to fix everything” to run a conservative repair pass across all remaining misses.
- Dashboard tab: KPIs for the latest run.

Templates
Requests can be provided either as a request-list column inside Students (e.g., RequestedCourseCodes),
or as a StudentRequests sheet containing one row per request.

Exports
Use the top-right buttons to export schedules, misses, and sections as CSV.
