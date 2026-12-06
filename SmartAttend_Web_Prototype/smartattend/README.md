# SmartAttend — Teacher QR Attendance (Prototype)

A responsive browser-based attendance prototype. No ESP32, RFID reader, or student app is required.

## Run it
1. Extract the ZIP.
2. Open `index.html` in a modern browser, or serve the folder locally:
   - Python: `python -m http.server 8000`
   - Open `http://localhost:8000`
3. Use the sample students or add your own from **Students**.
4. Open **QR ID Cards** and print the generated cards.
5. Open **Take Attendance**, start a session, and enable the camera.
6. Scan a QR card. For testing, the manual-token field is also available.

Camera access normally requires HTTPS or localhost. Allow camera permission when prompted.

## Important prototype limitations
- This is a front-end demonstration. Student and attendance data are stored in browser `localStorage` on that device only.
- It has no real teacher authentication, cloud database, multi-device sync, server-side QR validation, or audit-grade corrections.
- Sample QR tokens are demo tokens. Do not use this prototype as an official attendance register or store sensitive student information in it.
- A static QR code can be copied. Teacher supervision is needed; QR scanning alone does not prove the student's physical identity.
- QR libraries are loaded from public CDNs, so internet access is required for QR generation and camera scanning.

## Production upgrade needed
For a real deployment, connect a secure backend (e.g. Supabase or Firebase), add teacher authentication and role-based authorization, store only cryptographically random revocable QR tokens, validate scans on the server, enforce one attendance per student/session with a database unique constraint/transaction, and record an audit trail for manual changes.
