1. Overview

This is a small sample web application built with Node.js and Express. It lets a user:

Live site: https://sri-sar-ai-project.onrender.com/Home_Page.html

- Create an account (register)
- Log in with that account
- Generate a paragraph from a topic using Google Gemini
- Update account details in the Settings page

Accounts are stored in an Excel file, and the paragraph feature calls the Gemini API. The project was built as a learning and demonstration project.

2. Technology

| Part | Technology |
|---|---|
| Server | Node.js with Express |
| Templates | EJS (views/) |
| Front-end | Static HTML, CSS, and JavaScript (public/) |
| Sessions | express-session |
| Account storage | XLSX (Excel) file via the xlsx package |
| AI | Google Generative AI (@google/generative-ai) |
| Config | dotenv (.env file) |
| Hosting | Render (Web Service, free plan) |

3. Project Structure

project/
├── web_page.js               Express server and all routes
├── package.json              Dependencies and the start script
├── package-lock.json         Locked package versions
├── .gitignore                Keeps .env and node_modules out of Git
├── Excel/
│   └── Create_Account.xlsx   Account storage
├── public/                   Static pages, CSS, and client scripts
│   ├── Home_Page.html
│   ├── Login_page.html
│   ├── Create_Account.html
│   └── *.css, DataValid.js
└── views/                    EJS templates
    ├── home_page.ejs
    ├── account.ejs
    └── settings.ejs

4. Routes

| Method | Route | Purpose |
|---|---|---|
| GET | /Home_Page.html | Home page |
| GET | / | Redirects to the home page (if the root route is added) |
| POST | /register | Creates an account and appends it to the Excel file |
| POST | /submit | Logs in by checking username and password |
| GET | /account | Shows the account page (login required) |
| POST | /generate | Sends a prompt to Gemini and shows the paragraph |
| GET | /settings | Shows the settings form (login required) |
| POST | /update-settings | Saves changed account details |
| GET | /logout | Ends the session |
| POST | /clear-message | Clears the session message |

Routes marked "login required" redirect to the home page if the user isn't logged in.

5. How It Works

Registration. The form posts to /register. The server reads the Excel file (or creates it with a header row if missing), adds a row with the username, email, phone, combined address, and password, then saves the file.

Login. The form posts to /submit. The server reads every row and looks for one where the username and password match. If found, it stores the user in the session and redirects to /account.

Paragraph generation. The form posts the topic to /generate. The server sends it to the Gemini model and renders the returned text on the account page. If Gemini is busy or unavailable, the user sees an error message instead of a paragraph.

Settings. The server finds the logged-in user's row, updates the changed fields, and rewrites the sheet.

6. Configuration

The app reads these values from a .env file locally, or from environment variables on the host:

| Name | Purpose |
|---|---|
| API_KEY | Google Gemini API key |
| SESSION_SECRET | Secret used to sign session cookies |
| PORT | Port to listen on (optional; defaults to 8080, Render sets this) |

Never store these values in the code or in the wiki.

7. Running Locally

1. Install Node.js 18 or newer.
2. Open the project folder and run npm install.
3. Create .env with API_KEY and SESSION_SECRET.
4. Run npm start.
5. Open http://localhost:8080/Home_Page.html.

8. Deploying on Render

- Type: Web Service
- Build command: npm install
- Start command: npm start
- Environment variables: API_KEY, SESSION_SECRET
- Instance type: Free

Form actions must use relative paths such as /register and /submit. Hard-coded localhost addresses work only on the author's PC and fail on the live site.

Free instances sleep when idle, so the first request can take about a minute.

9. Known Limitations

- Temporary storage. On Render's free plan, the Excel file can reset on restart or redeploy, so accounts aren't permanent.
- Plain-text passwords. Passwords are stored unencrypted in the Excel file. This is acceptable for a demo but not for real users.
- No input checks on the server. Validation happens mostly in the browser, so server-side checks should be added before real use.
- Shared API quota. Everyone who uses the paragraph feature uses the same Gemini key and quota.
- Model names change. Google retires models over time. If generation fails with a "no longer available" error, update the model name in web_page.js.
- Session store. The default session store keeps data in memory, so sessions reset when the server restarts.

10. Possible Improvements

- Hash passwords (for example with bcrypt) before saving them.
- Replace the Excel file with a database such as PostgreSQL.
- Add server-side validation for every form.
- Use a persistent session store.
- Add an AI agent that uses tools, such as reading account data or summarising results.

11. Related Pages

- Setup
- Deployment
- Troubleshooting