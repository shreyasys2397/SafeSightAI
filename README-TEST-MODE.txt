SecureSight AI - GitHub Pages test build

This build runs in LOCAL TEST MODE. It does not read or write Appwrite yet.
Student records and scan logs are saved in the browser's localStorage on the device/browser used for testing. They are not shared with other users and clearing browser site data will remove them.

Deploy these four files to the root of your GitHub Pages repository:
- index.html
- style.css
- app.js
- config.js

Open the published https:// URL. Camera access requires HTTPS and browser permission.

To test:
1. Open Students and add a student.
2. Click Use laptop camera, allow camera access, then Capture face.
3. Enter USN and name, then Save student.
4. Open Gate verification, start camera, and click Scan face.

Face recognition uses the face-api model files from jsDelivr. Internet access is required to load them.

This is only a temporary demonstration mode. Do not use real student details, biometric data, visitor records, or operational security data. Appwrite integration and proper authentication/permissions must be completed before real deployment.
