# The Turtle Shelter Project

A web app for a nonprofit that makes and distributes warm vests to people experiencing homelessness. It lets the team manage volunteers, events, donations, and vest distribution in one place, instead of spreadsheets.

Built as a BYU Information Systems project (Dec 2024) and deployed on AWS.

## What it does

- **Public site:** about and impact pages, volunteer sign-up, event requests, and a donation form
- **Accounts:** sign-up and login with bcrypt-hashed passwords and Express sessions
- **Role-based admin pages:** regular admins and a super-admin can manage volunteers, events (upcoming and history), distributions, recipients, and other admins
- **Data:** a 13-table PostgreSQL database covering volunteers, events, production, distribution locations, and vest inventory
- **Reporting:** Tableau dashboards on top of the data to show the program's impact

## Tech stack

| Layer | Tools |
|---|---|
| Server | Node.js, Express, EJS templates |
| Database | PostgreSQL with Knex.js |
| Auth | bcrypt, express-session |
| Hosting | AWS Elastic Beanstalk + RDS |
| Analytics | Tableau |

## Run it locally

```bash
git clone https://github.com/gliza03/turtle-shelter.git
cd turtle-shelter
npm install
```

Set these environment variables (for example in a `.env` file you don't commit):

```
RDS_HOSTNAME=localhost
RDS_PORT=5432
RDS_USERNAME=your_user
RDS_PASSWORD=your_password
RDS_DB_NAME=turtleshelter
SESSION_SECRET=any-long-random-string
```

Then start the server:

```bash
npm start
```

## Author

Gabriel Liza · [gabriellizam.com](https://gabriellizam.com) · [LinkedIn](https://www.linkedin.com/in/gabriellizam)
