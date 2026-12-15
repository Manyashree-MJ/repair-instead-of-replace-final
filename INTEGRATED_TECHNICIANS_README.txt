INTEGRATED TECHNICIAN DIRECTORY

This package combines the existing Repair Instead of Replace project with the Find Technicians page and electrical shop records. The main navigation links to technicians.html. The directory supports search, service filter, area filter, call, WhatsApp, Google Maps, and local demo registration. Electrical-shop ratings/review counts are listing snapshots and can change; verify with each business.

DEPLOY: Extract this ZIP. Open the extracted "repair instead of replace" folder in VS Code. Test index.html. Commit and push the project files to the SAME GitHub repository connected to your existing Vercel project. Vercel will redeploy. Do not upload the ZIP file itself as the website source.

LIMITATIONS: Registration is browser-local demo storage, not a shared login/database. Existing ASP.NET Core backend is included as source but Vercel static hosting does not host it automatically.

REPAIR FORM STATIC-HOST FALLBACK: If the ASP.NET backend is not running or is not deployed, submitting a valid repair request now saves a clearly-labelled demo ticket in this browser's local storage and displays its ticket ID. This is local to that browser/device only; it does not notify a technician, send email, or sync to the admin dashboard/shared database. For real multi-user requests, deploy the ASP.NET backend and configure the frontend API URL/CORS.
