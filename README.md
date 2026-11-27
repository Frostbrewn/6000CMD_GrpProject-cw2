# SecureMarket
### Secure Application Development and Implementation (6000CMD CW2)

SecureMarket is a marketplace web application developed for the 6000CMD Secure Application Development and Implementation coursework. Visitors can browse listings, registered members can manage their own listings, and administrators can manage member accounts and moderate listings.

This repository contains the Express.js backend and the frontend served by the same application.

## Features

### Visitor
- Browse active marketplace listings.
- Search listings and filter by category.
- View listing details.
- Register an account and sign in.

### Member
- View personal listings.
- Create, edit, and remove owned listings.
- Removed listings are soft-deleted: their status changes to `removed` and the document remains in MongoDB.

### Administrator
- View registered accounts.
- Disable or re-enable member accounts.
- View all listings, including removed listings.
- Remove or restore listings.

Administrator accounts are provisioned separately. Public registration always creates a member account.

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript ES modules, Bootstrap 5
- **Backend:** Node.js, Express 5
- **Database:** MongoDB Community Server, Mongoose
- **Sessions:** express-session with connect-mongo
- **Security packages:** Helmet, csrf-sync, bcryptjs, express-rate-limit, express-validator

## Project Structure

```text
6000CMD_GrpProject-cw2/
├── backend/
│   ├── middleware/
│   │   ├── auth.js
│   │   └── csrf.js
│   ├── models/
│   │   ├── Listing.js
│   │   └── User.js
│   ├── routes/
│   │   ├── admin.js
│   │   ├── auth.js
│   │   └── listings.js
│   └── server.js
├── frontend/
│   └── public/
│       ├── css/
│       ├── js/
│       ├── index.html
│       ├── listing.html
│       ├── login.html
│       ├── register.html
│       ├── my-listings.html
│       ├── admin-dashboard.html
│       ├── admin-users.html
│       └── admin-listings.html
├── scripts/
│   └── create-admin.js
├── .gitignore
├── package.json
└── package-lock.json
```

## Requirements

Install the following before running the project:

1. **Node.js and npm:** install a current Node.js LTS release from the [official Node.js download page](https://nodejs.org/en/download/). npm is included with the Node.js installer.
2. **MongoDB Community Server:** this runs the database locally. Download it from the [MongoDB Community Server download page](https://www.mongodb.com/try/download/community).
3. **MongoDB Compass:** this is the graphical interface used to connect to and inspect the database. It does not replace the MongoDB database server. Compass can be selected during the Community Server installation or installed separately using the [official Compass installation guide](https://www.mongodb.com/docs/compass/install/).

The database installation steps below use Windows and the MongoDB MSI installer. For other operating systems, use the official MongoDB installation documentation.

## MongoDB Community Server and Compass Setup (Windows)

### 1. Install MongoDB Community Server

1. Open the [MongoDB Community Server download page](https://www.mongodb.com/try/download/community).
2. Select the current stable release, **Windows** as the platform, and **MSI** as the package.
3. Download and run the MSI installer.
4. Choose the **Complete** installation option unless a custom location is required.
5. In the Service Configuration step, select the option to install MongoDB as a Windows service. The default service configuration is suitable for local development.
6. Select **Install MongoDB Compass** if the option is presented.
7. Complete the installation.

The Windows installer can configure MongoDB to run as a service. Refer to the [official Windows installation guide](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/) for installation options and service management.

### 2. Confirm the MongoDB service is running

1. Press **Win + R**, enter `services.msc`, and press Enter.
2. Find the MongoDB service in the Services window.
3. Confirm that its status is **Running**.
4. If it is stopped, right-click the service and select **Start**.

### 3. Connect MongoDB Compass to the local server

1. Open MongoDB Compass.
2. In the connection screen, enter the following connection string:

   ```text
   mongodb://127.0.0.1:27017
   ```

3. Select **Connect**.

This connection string assumes MongoDB Community Server is running on the same computer with its default local port and no database authentication configured.

### 4. Create the SecureMarket database

1. In Compass, select **Create Database**.
2. Enter the database name:

   ```text
   securemarket
   ```

3. Enter the initial collection name:

   ```text
   users
   ```

4. Select **Create Database**.

The initial `users` collection can remain empty. SecureMarket creates and uses the following collections:

| Collection | Purpose |
|---|---|
| `users` | Member and administrator account records |
| `listings` | Marketplace listing records |
| `sessions` | Server-side login session records managed by connect-mongo |

Mongoose initialises the User and Listing model indexes when the application starts. The session collection is used when sessions are stored.

### 5. Verify the database in Compass

After the application has connected and records have been created, refresh the `securemarket` database in Compass. Expand the database to inspect its collections and documents.

The application defines these indexes:

- `users`: unique index on `email`, preventing duplicate email addresses.
- `listings`: index on `ownerId` and `createdAt` for member listing retrieval.
- `listings`: index on `status` and `createdAt` for public listing retrieval.

No sample member or listing records are inserted automatically. Register a member through the application and create a listing to populate the database.

## Application Setup

### 1. Obtain the project

Clone the repository and change into its root directory:

```bash
git clone https://github.com/Frostbrewn/6000CMD_GrpProject-cw2.git
cd 6000CMD_GrpProject-cw2
```

### 2. Install dependencies

Run this command from the project root, where `package.json` and `package-lock.json` are located:

```bash
npm ci
```

### 3. Configure environment variables

Create a file named `.env` in the project root, alongside `package.json`.

Add the following configuration:

```dotenv
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/securemarket
SESSION_SECRET=replace_with_a_random_secret
```

Generate a random session secret in a terminal using Node.js:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Copy the generated value into `SESSION_SECRET` in the `.env` file.

**Important:** Do not commit the `.env` file or share its values. The repository's `.gitignore` excludes environment files.

The MongoDB URI shown above is for a local MongoDB Community Server installation using the database created in Compass. If MongoDB is running on another host, port, or authenticated deployment, use the connection URI supplied for that deployment.

### 4. Start the application

Start the application normally:

```bash
npm start
```

For development with Node's watch mode:

```bash
npm run dev
```

When the database connection succeeds, the server initialises the model indexes and starts listening on the configured port.

Open the application:

- **Marketplace:** http://localhost:3000/
- **Registration:** http://localhost:3000/register.html
- **Sign in:** http://localhost:3000/login.html

The backend health endpoint can be checked at:

http://localhost:3000/api/health

A successful response returns a JSON status of `ok`.

## Provisioning an Administrator Account

Normal registration only creates accounts with the `member` role. To create an administrator for a local development environment:

1. Confirm that MongoDB is running and the root `.env` file contains a valid `MONGODB_URI`.
2. Temporarily add the following variables to the root `.env` file. Replace the example values with the intended administrator details.

   ```dotenv
   ADMIN_NAME=Project Administrator
   ADMIN_EMAIL=admin@example.com
   ADMIN_PASSWORD=replace_with_a_unique_strong_password
   ```

3. Run the provisioning script from the project root:

   ```bash
   node scripts/create-admin.js
   ```

4. Confirm that the script reports successful creation.
5. Remove `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` from the `.env` file after provisioning. Keep the administrator's credentials private.

The password must be at least 12 characters, must not be a common password, must not contain the email name, and must not exceed bcrypt's 72-byte input limit. The script stops if an account with the same email already exists.

## Application Pages

| Page | URL | Access |
|---|---|---|
| Marketplace | `/` | Visitor, member, administrator |
| Listing details | `/listing.html` | Visitor, member, administrator |
| Registration | `/register.html` | Visitor |
| Sign in | `/login.html` | Visitor |
| My Listings | `/my-listings.html` | Signed-in user |
| Admin dashboard | `/admin-dashboard.html` | Administrator |
| Manage users | `/admin-users.html` | Administrator |
| Manage listings | `/admin-listings.html` | Administrator |
| Privacy notice | `/privacy.html` | Public |
| Security tips | `/security-tips.html` | Public |

The interface restricts access to member and administrator pages according to the signed-in account role. The backend independently enforces authentication and administrator authorisation.

## API Overview

All API routes are served under `/api`. State-changing requests require a valid CSRF token. The frontend obtains the token from `GET /api/csrf-token` and sends it in the `X-CSRF-Token` request header.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Backend health check |
| GET | `/api/csrf-token` | Obtain a CSRF token |
| POST | `/api/auth/register` | Register a member account |
| POST | `/api/auth/login` | Sign in |
| GET | `/api/auth/me` | Get the current authenticated user |
| POST | `/api/auth/logout` | Sign out |
| GET | `/api/listings` | Browse active listings; supports search, category and pagination |
| GET | `/api/listings/:listingId` | Retrieve an active listing |
| GET | `/api/my/listings` | Retrieve listings belonging to the signed-in user |
| POST | `/api/listings` | Create a listing |
| PATCH | `/api/listings/:listingId` | Edit an owned active listing |
| DELETE | `/api/listings/:listingId` | Soft-remove an owned listing |
| GET | `/api/admin/users` | List user accounts (administrator only) |
| PATCH | `/api/admin/users/:userId/status` | Activate or disable a member account |
| GET | `/api/admin/listings` | List all listings (administrator only) |
| PATCH | `/api/admin/listings/:listingId/status` | Remove or restore a listing (administrator only) |

### Current implementation note

The administration interface includes an analytics dashboard and an audit-log view, but the corresponding API endpoints `/api/admin/analytics/summary` and `/api/admin/audit-logs` are **not implemented** in this version. The dashboard therefore cannot retrieve analytics or audit-log data. User management and listing moderation are implemented separately.

## Database Model Summary

### Users

User documents include:

- `name`
- `email` (stored in lowercase and uniquely indexed)
- `passwordHash` (bcrypt hash; excluded from normal query selection and JSON output)
- `role` (`member` or `admin`)
- `status` (`active` or `disabled`)
- `sessionVersion`
- `createdAt` and `updatedAt`

### Listings

Listing documents include:

- `title`
- `description`
- `category` (`Electronics`, `Fashion`, `Home`, `Books`, or `Other`)
- `price`
- `ownerId` (reference to the owning user)
- `status` (`active` or `removed`)
- `createdAt` and `updatedAt`

Removing a listing changes its status to `removed`; it does not permanently delete the document. Administrators can restore removed listings.

## Security Controls

The implementation includes:

- Password hashing with bcryptjs using a work factor of 12.
- Server-side input validation and Mongoose schema validation.
- Role-based authorisation for administrator API routes.
- Ownership checks for member listing updates and removal.
- MongoDB-backed server-side sessions with a two-hour configured lifetime.
- HttpOnly and SameSite session cookies, with the Secure attribute enabled in production.
- Session regeneration at login and session-version checks for invalidation.
- CSRF protection for state-changing API requests.
- Helmet security headers and a Content Security Policy.
- Rate limits on registration and login attempts.
- Safe JSON error responses and restricted request body sizes.

## Troubleshooting

### The application reports a MongoDB connection error

- Confirm that MongoDB Community Server is installed.
- Check that the MongoDB Windows service is running.
- Confirm that Compass can connect to `mongodb://127.0.0.1:27017`.
- Check that `MONGODB_URI` in the root `.env` file points to the correct host, port, and database.
- Restart the Node.js application after changing environment variables.

### The server reports missing environment configuration

Confirm that the root `.env` file exists and contains both `MONGODB_URI` and `SESSION_SECRET`. The file must be in the same directory as `package.json`.

### The application cannot find Bootstrap files

Run `npm ci` again from the project root. Bootstrap is installed as an npm dependency and served locally by Express.

### An administrator page is unavailable

Confirm that the signed-in account has the `admin` role. A normal member account cannot access administrator API routes.

### The admin dashboard reports that an API endpoint was not found

The analytics summary and audit-log retrieval endpoints are not implemented in this project version. The user and listing management pages use separate implemented endpoints.

## External Installation References

- [Node.js downloads](https://nodejs.org/en/download/)
- [MongoDB Community Server downloads](https://www.mongodb.com/try/download/community)
- [MongoDB Community Edition installation on Windows](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/)
- [MongoDB Compass installation](https://www.mongodb.com/docs/compass/install/)
- [MongoDB Compass documentation](https://www.mongodb.com/docs/compass/)

## License

The package metadata currently identifies the project as ISC. Refer to the repository's package metadata for the project licence details.
