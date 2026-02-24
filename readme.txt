HRM-POLOSOFT LOCAL DEPLOYMENT GUIDE
===================================

This guide explains how to deploy and run the project on a local server (instead of Render).

STEP 1: PREREQUISITES
---------------------
1. Install Node.js (18 or higher, recommended 20 LTS):
   https://nodejs.org/
2. Ensure npm is available:
   npm -v
3. Get PostgreSQL connection details (local or hosted).

STEP 2: OPEN PROJECT
--------------------
Open terminal in:
C:\Users\USER\OneDrive\Desktop\hrm-polosoft-main

STEP 3: INSTALL DEPENDENCIES
----------------------------
Run:
npm install

STEP 4: CONFIGURE .ENV
----------------------
Create/update .env in project root.

Option A (recommended):
DATABASE_URL=postgresql://<user>:<password>@<host>:5432/<database>

Option B (separate fields):
PGHOST=<host>
PGPORT=5432
PGDATABASE=<database>
PGUSER=<user>
PGPASSWORD=<password>

Common values:
NODE_ENV=production
PORT=10001
PGSSL=true   (only if your DB requires SSL)

Admin login (optional override):
ADMIN_USERNAME=admin
ADMIN_PASSWORD=admin@108
ADMIN_SESSION_SECRET=<strong-random-secret>

STEP 5: START APPLICATION
-------------------------
Run:
npm start

If successful, server starts on configured PORT.

STEP 6: VERIFY APPLICATION
--------------------------
Open in browser:
1. Main form:
   http://localhost:10001/
2. Health check:
   http://localhost:10001/api/health
3. Admin login:
   http://localhost:10001/admin/login

STEP 7: LOCAL NETWORK ACCESS (OPTIONAL)
---------------------------------------
If you want access from another machine in same network:
1. Find host machine IP (e.g., 192.168.x.x)
2. Open firewall for your app port (10001)
3. Access from other device:
   http://<host-ip>:10001/

STEP 8: RUN IN BACKGROUND (OPTIONAL)
------------------------------------
Install PM2 globally:
npm install -g pm2

Start app:
pm2 start server.js --name hrm-polosoft

Check status:
pm2 status

Save startup config:
pm2 save

STEP 9: TROUBLESHOOTING
-----------------------
1. Error: Missing PostgreSQL config
   - Add DATABASE_URL or PGHOST/PGPORT/PGDATABASE/PGUSER/PGPASSWORD in .env

2. Error: Database connection failed
   - Verify host, user, password, port
   - If required by provider, set PGSSL=true

3. App not opening in browser
   - Confirm server started without crash
   - Check correct PORT in .env and URL
   - Check local firewall rules

4. Port already in use
   - Change PORT in .env (e.g., PORT=10002)

NOTES
-----
- The project uses Express + PostgreSQL.
- Required database tables are created automatically on server startup.
- Keep .env private and never commit secrets.
