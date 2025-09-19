# e-commerce_Application

This is a **e-commerce web application** developed. Users can log in using **Auth0 (OIDC)**, make product purchases, and view their orders securely.

## **Tech Stack**

- **Front-End:** React + Vite + Tailwind CSS
- **Back-End:** Spring Boot
- **Database:** MySQL
- **Authentication:** Auth0 (OIDC)
- **Security:** Spring Security + JWT validation

---

## **Setup Instructions**

## Front-End Setup
- The application's frontend is developed with React and Vite. Before running it, make sure to create a .env file in the frontend project’s root directory with the required environment variables.

```
domain={import.meta.env.VITE_AUTH0_DOMAIN}
clientId={import.meta.env.VITE_AUTH0_CLIENT_ID}
```

## Back-End Setup

Create the MySQL database

```sql
DB_USERNAME=your_db_username
DB_PASSWORD=your_db_password
AUTH0_ISSUER_URI=https://<your-auth0-domain>/
AUTH0_AUDIENCE=<your-auth0-audience>

```



