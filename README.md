# User Management Panel

Sign up, sign in, and manage who is who: names, roles, active or not. A React panel on an Express API with PostgreSQL, deployed on AWS.

<p align="center">
  <img src="docs/dashboard.png" alt="Dashboard with six users, their roles and status" width="860">
</p>

```
React  ──HTTP + JWT──▶  Express API  ──SQL──▶  PostgreSQL
S3 + CloudFront         EC2                    RDS
```

<p align="center">
  <img src="docs/login.png" alt="Sign in page" width="640">
</p>

## Run it

You need Node.js 18 or newer and PostgreSQL with an empty database called `user_management`.

```bash
git clone https://github.com/enwsbayar/user-management-panel.git
cd user-management-panel

cd backend
npm install
cp .env.example .env      # your database password and a JWT secret go here
npm run dev               # http://localhost:5000

cd ../frontend            # in a second terminal
npm install
npm start                 # http://localhost:3000
```

The `users` table is created on the first start. New accounts are normal users. To make the first admin, change `role` to `admin` in the database.

## API

| Method | Endpoint | What it does | Needs a token |
|---|---|---|---|
| POST | `/api/auth/register` | New account | no |
| POST | `/api/auth/login` | Returns a JWT | no |
| GET | `/api/users` | All users | yes |
| GET | `/api/users/:id` | One user | yes |
| PUT | `/api/users/:id` | Update | yes |
| DELETE | `/api/users/:id` | Delete | yes |

<details>
<summary><b>How it is deployed on AWS</b></summary>

1. **RDS**: a PostgreSQL database. Its endpoint goes into the backend's `.env`.
2. **EC2**: the API, kept alive by pm2.

   ```bash
   sudo apt update && sudo apt install nodejs npm -y
   git clone https://github.com/enwsbayar/user-management-panel.git
   cd user-management-panel/backend
   npm install
   npm install -g pm2
   pm2 start src/app.js --name "api"
   pm2 startup
   ```

3. **S3 + CloudFront**: `npm run build` in `frontend/` with `REACT_APP_API_URL` set to the API's address, then upload the `build/` folder to the bucket and point CloudFront at it.

</details>

Built with React 18, Express, Sequelize and JWT.
