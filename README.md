# BookStore Web Application

A full-stack Java web application for browsing, purchasing, and managing books online. Includes separate customer and admin interfaces.

## Features

- **Customer portal**: browse books, search, add to cart, checkout, order tracking
- **Admin portal**: manage inventory, add/update/delete books, view orders
- **Email notifications**: order confirmation emails (optional, via SMTP)
- **Embedded database**: Apache Derby with pre-seeded book data

## Tech Stack

- Java 17 · Servlets · JSP · JDBC
- Apache Derby · Apache Tomcat 9
- HTML · CSS · JavaScript

## Run Locally

### Prerequisites

- [JDK 17+](https://adoptium.net/)
- [Maven 3.9+](https://maven.apache.org/)
- [Apache Tomcat 9](https://tomcat.apache.org/) (or use Docker)

### Build

```bash
mvn clean package
```

The WAR file is generated at `target/bookstore.war`.

### Deploy to Tomcat

1. Copy `target/bookstore.war` to Tomcat's `webapps/` folder (rename to `ROOT.war` for root URL)
2. Start Tomcat from the project root so the `db/` folder is accessible
3. Open `http://localhost:8080/`

### Docker (recommended for deployment)

```bash
docker build -t bookstore .
docker run -p 8080:8080 bookstore
```

Open `http://localhost:8080/`

## Deploy Live (GitHub + Render)

> **Note:** GitHub Pages only hosts static sites. This Java app needs a server that runs Tomcat.

**Recommended: [Render](https://render.com) (free tier)**

1. Push this repo to GitHub
2. Create a new **Web Service** on Render
3. Connect your GitHub repo
4. Set **Environment** to **Docker**
5. Add environment variables from `.env.example` if you want email notifications
6. Deploy — Render builds from the `Dockerfile` automatically

## Environment Variables

| Variable | Description | Default |
|---|---|---|
| `DB_PATH` | Derby database path | `db/CCIT2` |
| `SMTP_HOST` | SMTP server | `smtp-mail.outlook.com` |
| `SMTP_PORT` | SMTP port | `587` |
| `SENDER_EMAIL` | Sender email address | — |
| `SENDER_PASSWORD` | Sender email password | — |

Copy `.env.example` to `.env` for local development.

## Project Structure

```
src/main/java/com/bookstore/   # Servlets & business logic
src/main/webapp/               # JSP pages, CSS, static assets
db/CCIT2/                      # Apache Derby database
pom.xml                        # Maven build config
Dockerfile                     # Container deployment
```

## Default Access

- Landing page: `/AdminOrCustomer.jsp`
- Admin setup (first run): `/admin-setup.jsp`

---

## تطبيق BookStore

تطبيق ويب Java لإدارة متجر كتب إلكتروني — واجهة للعملاء وواجهة للمسؤول.

### تشغيل محلي

```bash
mvn clean package
docker build -t bookstore .
docker run -p 8080:8080 bookstore
```

### رفع على GitHub

```bash
git init
git add .
git commit -m "Initial commit: BookStore web app"
git remote add origin https://github.com/YOUR_USERNAME/bookstore.git
git push -u origin main
```

### تشغيل لايف

GitHub Pages **لا يدعم** تطبيقات Java. استخدم **Render** أو **Railway** مع Docker — اربط الريبو وفعّل Docker deployment.
