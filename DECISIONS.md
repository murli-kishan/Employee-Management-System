# DECISIONS.md

##  MongoDB Connection

The backend started, but MongoDB showed an `Invalid scheme` error.

I checked `index.js` and found that it reads the database URL from environment variables. There was no proper `.env` configuration, so I created `server/.env` with these values:

* `DATABASE_URL=mongodb://localhost:27017`
* `DB_NAME=EMS`
* `PORT=8000`

After that, the backend connected to MongoDB.

##  Starting the Backend

I wasn't sure if Nodemon was installed globally, so I tried `npx nodemon index.js`.

The server started, but the database connection still failed. This helped me understand that starting the backend doesn't mean the database connection is working too.

##  Dashboard Page

The dashboard wasn't opening properly. I checked the route and found a filename capitalization mismatch in the import.

I corrected the import path to match the actual filename. This is important for Docker and Linux because they treat uppercase and lowercase letters differently.

##  Adding an Employee

When I tried to add an employee, the request failed with a 500 error, and nothing appeared in MongoDB.

I checked the browser's Network tab and then looked at the backend route in `server/routes/createEmployee.js`. The catch block was returning a generic error instead of showing the actual problem.

##  Form Was Not Sending Data

The problem was in `ModelDetails.jsx`.

The fetch request wasn't sending the form data to the backend. The inputs were also using `onSubmit` instead of `onChange`.

I fixed the input handlers and added the form data to the request body using `JSON.stringify(values)`. After fixing these issues, the backend could receive the employee details.

##  Dashboard Returned 404

Opening `/dashboard` directly caused a 404 from Nginx.

The problem wasn't necessarily React Router. Nginx was looking for a file or folder named `dashboard`, which didn't exist.

The Nginx configuration needed to return `index.html` for frontend routes so React Router could handle them.

##  Localhost and Ports

During local testing, the backend ran on port `8000` and the React frontend ran on port `5176`.

Both servers needed to be running.

One thing I learned is that `localhost` means the machine making the request. When the frontend runs in a browser, `localhost:8000` points to the user's computer, not automatically to a remote backend.

##  Docker and API Requests

The frontend had several hardcoded `localhost:8000` URLs. These wouldn't work correctly for a deployed application.

I changed the API requests to use `/api` and configured Nginx to forward them to the backend.

## Completed Upgrades (From Initial Local Build to EC2)

- Migrated Jenkins from local Windows (`bat`) to Ubuntu EC2 (`sh`).
- Replaced mutable `latest` image tags with unique Jenkins `BUILD_NUMBER` tags for traceability and rollbacks.
- Automated remote deployment on Instance A using Ansible and a Jinja2 Compose template.

## Things to Improve Later

- Re-enable and tune Trivy vulnerability scanning in the Jenkins pipeline.
- Move environment variables and secrets into AWS Systems Manager Parameter Store or Docker secrets.
- Add HTTPS/TLS termination in front of port `5173` using a domain and Let's Encrypt.
