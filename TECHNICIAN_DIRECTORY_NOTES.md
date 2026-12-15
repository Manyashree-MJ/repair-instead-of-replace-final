# Technician directory addition

## Added to the existing site
- New `technicians.html` page linked from the main navigation.
- Search by provider name, repair category, and Bengaluru locality.
- Call, WhatsApp, and Google Maps links for public business listings.
- Technician/business registration demo form.

## Important prototype limitation
The public directory is static sample data. Registration uses this browser's `localStorage` so it appears only on the same browser/device. It is not a secure account system and does not sync to the existing SQLite backend or the admin dashboard. Do not describe this registration form as a production technician login. A real multi-user technician portal requires authenticated API endpoints and a deployed backend with persistent storage.

## Public directory source
Phone numbers and business addresses were taken from public business listings / provider websites checked on 14 December 2026. Listings may change; users should confirm the phone number, service area, charges, and warranty before booking. This project does not employ or endorse the listed businesses.
- https://pro-tek-india.com/
- https://www.bnglr.in/service-centres/
- https://bnglr.in/

## Deploying
This archive contains the updated website source. It has not been pushed to GitHub or deployed to the existing Vercel project. Upload/commit the changed files to the same repository connected to Vercel to publish the new page. The current backend is ASP.NET Core + SQLite; a static Vercel deployment does not automatically host that backend. Existing API functionality must be pointed at a separately hosted backend before claiming that all forms are cloud-persistent.
