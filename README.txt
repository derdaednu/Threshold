THRESHOLD — deployment-ready project files

FILES
- index.html: website interface
- server.js: Node.js API and server
- package.json: start script
- render.yaml: Render deployment blueprint (includes a persistent disk declaration)

LOCAL TEST
1. Install Node.js 20 or newer.
2. Open a terminal in this folder.
3. Run: npm start
4. Visit http://localhost:8080

RENDER
1. Upload all four files to a GitHub repository.
2. In Render, create a new Blueprint from that repository, or create a Web Service.
3. If creating a Web Service manually:
   - Build command: npm install
   - Start command: npm start
   - Health check path: /health
   - Environment: NODE_ENV=production
   - Add a persistent disk mounted at /var/data.
   - Set DATA_DIR=/var/data.
4. Deploy.

IMPORTANT
This is an improved prototype, not a fully audited production social network. It includes password hashing, HTTP-only session cookies, friend-gated DMs, host-only room scheduling, member search, and persistent-file configuration. Before inviting the public, add rate limiting, account recovery, moderation/report/block tools, backups, and a proper managed database. Render persistent disks are not available on every free plan; verify current plan eligibility before choosing the disk-based deployment. Never publish your local threshold-data.json file or commit real user data to GitHub.
