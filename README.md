CGPA Calculator

A small static web app to add and view a student's CGPA and download a PDF with the details.

Files
- index.html — main UI
- styles.css — styles
- app.js — logic, localStorage, and PDF generation (uses jsPDF via CDN)

How to use
1. Open `index.html` in a browser.
2. Fill the "Add Student CGPA" form and click "Add CGPA".
3. Switch to "View CGPA" to see the saved record.
4. Click "Download PDF" to save `student-details.pdf`.

Notes
- Data is stored locally in your browser's localStorage under key `student_cgpa_record`.
- This is a static demo. No server required.

Troubleshooting
- If the PDF button doesn't work, ensure you're online (jsPDF is loaded from CDN) or download jsPDF and reference it locally in `index.html`.
