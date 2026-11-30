# Vibe Checker

Vibe Checker is a fun quiz app: create a quiz about yourself, share the link, and see how well your friends know your vibe.

**Live demo:** https://vibee-checker.netlify.app/

## How it works

1. Register with a username and password (minimum 4 characters) and log in.
2. Create a quiz: add your own questions and answers.
3. Share the quiz link with friends.
4. Friends take the quiz, and the app calculates a vibe match score for each attempt.
5. Every account gets a referral code, and referrals are tracked.

## Tech stack

- Node.js and Express server (`server.js`)
- Static frontend in `public/` (`index.html`, `admin.html`)
- Data is stored in a local JSON file (`vibecheck_data.json`); passwords are SHA-256 hashed
- Firebase hosting config included (`firebase.json`)

## Run it locally

```bash
npm install
node server.js
```

Open http://127.0.0.1:3000 in a browser.

Note: this is a demo project. Data lives in a local JSON file, so it is not a production database setup.

## Author

Krishna Jaiswal - [GitHub](https://github.com/krishnajais466) · [LinkedIn](https://www.linkedin.com/in/krishna-jaiswal-it/) · [Portfolio](https://portfolio-vasai.netlify.app/)
