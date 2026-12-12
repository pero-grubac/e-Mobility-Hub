<div align="center">

# 🚗🛵🚴 eMobilityHub

**A rental platform for electric cars, bicycles and scooters: an employee back office, a client web shop and a promotions portal on one Spring Boot API.**

**[Open the live demo](https://emh-launcher.onrender.com)** · **[Code on request](https://pero-grubac.github.io/#contact)** · **[Case study](https://pero-grubac.github.io/projects/e-mobility-hub/)**

<img src="images/demo.gif" alt="eMobilityHub demo: the employee app with the fleet on a map, a vehicle's details with its spot on the map, rides with their routes and the revenue statistics" width="900">

</div>

---

## 🌐 Live demo

**[Open the live demo](https://emh-launcher.onrender.com)**: pick a role and its app opens, already signed in.

| Role | App | Account |
|------|-----|---------|
| Client | Client shop | `demo.client1` to `demo.client5` |
| Operator | Back office | `demo.operator` |
| Manager | Back office | `demo.manager` |
| Admin | Back office | `demo.admin` |
| Manager | Promotions portal | `demo.manager` |

Every demo account uses the password `demo1234`. Rent with the test card **4242 4242 4242 4242**, any future expiry date and any CVV; only test cards are accepted and nothing is charged.

- **The first load can take up to two minutes.** The demo runs on free hosting that sleeps after 15 minutes without visitors; the launcher wakes every service and enables each role as soon as its app answers.
- **Data resets every few hours.** The demo accounts are shared, so others may be trying the same account. Some actions are disabled in the demo (deleting seeded data, changing passwords, uploads), and each app says why.

---

## 📌 What it does

**eMobilityHub** is a web platform for a fictional company that rents electric vehicles in Banja Luka. Employees manage the fleet, manufacturers, clients, faults and prices; clients rent vehicles, ride and download invoices; managers run promotions and announcements that are also published as RSS feeds.

The system is four applications on one MySQL database:

| Application | Stack | Who uses it | What it does |
|-------------|-------|-------------|--------------|
| 🏢 **Employee app** | Angular 17 + Angular Material | Admins, operators, managers | Fleet, manufacturers, clients, employees, faults, rentals, statistics, CSV import |
| 🛒 **Client app** | JSP / Servlets (Model 2), mobile-first | Clients | Ride flow (location, payment, live ride, finish), fault reports, rental history, PDF invoices, profile |
| 🎯 **Promotions app** | JSP + REST client | Managers | Promotions and announcements (create, edit, search) |
| ⚙️ **API** | Spring Boot 3.4, Spring Security, Flyway | The employee and promotions apps | REST API, authentication, statistics, RSS feeds |

The client app talks to the database directly over JDBC, as the original assignment required; the API owns the schema.

---

## 🎬 The apps by role

Each recording shows the main flow of one role; the caption at the bottom names the step.

### 🛒 Client (mobile-first)

<img src="images/emobility-hub-user.gif" alt="Client app on a phone with demo data: sign in, the car list with its map, pick the start point by moving the map, a sample ID card, driver's licence and test card number, the live ride, choosing the drop-off point on the map and the receipt with the route" width="320">

Sign in → pick a car on the list or on the map → move the map to the pick-up point → ID document and driver's licence → card payment → live ride clock and price → finish at a drop-off point chosen on the map → receipt with the route → PDF invoice.

### 🔧 Operator

<img src="images/emobility-hub-operator.gif" alt="Operator: searching rentals and opening one with its route on the map, the fleet map coloured by status with type and status filters, a vehicle's details, reporting a fault and blocking a client" width="900">

Search the rentals and open one with the ride's route on a map → the fleet on a map, filtered by type and status → open a vehicle and see where it is parked → report a fault → block and unblock a client.

### 📊 Manager

<img src="images/emobility-hub-manager.gif" alt="Manager: revenue per day for the current month and for an earlier month, revenue by vehicle type and faults per vehicle, then changing a scooter rental price" width="900">

Revenue per day for a chosen month → revenue by vehicle type and faults per vehicle → set the rental price of any vehicle.

<img src="images/emobility-hub-promotions.gif" alt="Promotions app: an operator is refused, the manager signs in, searches for scooter deals, creates a promotion and publishes an announcement" width="900">

In the promotions app: an operator is refused → the manager signs in → promotions and announcements on one page, one search for both → create a promotion with its dates → publish an announcement, which also appears in the RSS feed.

### 🔑 Admin

<img src="images/emobility-hub-admin.gif" alt="Administrator: the fleet tables, adding a car and clicking the map where it is parked, moving a car by dragging its pin, a CSV import that saves two cars and rejects a row with an unknown manufacturer, and creating an employee" width="900">

Fleet tables with every field and status → add a car and click the map where it is parked → drag a car's pin to move it → import vehicles from CSV (a bad row is rejected with its reason) → create an employee.

---

## ✨ Features by role

**🛒 Client**
- Cars, bicycles and scooters on a list and on a map, with the free ones ready to rent
- Ride flow: choose the pick-up point on a map (or use the device location), show an ID document and driver's licence for cars, pay by card, ride with a live clock and running price, finish at a drop-off point chosen on the map
- A receipt with the route, a PDF invoice for every ride, the rental history and fault reports

**🔧 Operator**
- The whole fleet on an OpenStreetMap map, coloured by status (available, rented, broken) and filtered by type
- Rentals searchable by client or vehicle, each with its route on a map
- Fault reports, marking a vehicle fixed, blocking and unblocking clients

**📊 Manager**
- Everything an operator does, plus the admin's fleet, manufacturer and employee pages
- Revenue per day for any month, revenue by vehicle type, faults per vehicle
- One page to set the rental price of every vehicle
- The promotions app: promotions and announcements on one searchable page, published as public RSS feeds

**🔑 Admin**
- Cars, bicycles and scooters with every field: create, edit, delete, place on the map and drag to move
- CSV bulk import that saves every valid row and reports each invalid one with its row number
- Manufacturers, clients and employee accounts

Every role rule is enforced by the API; the apps only show the matching menus.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Browser
        EMP[Employee<br/>admin · operator · manager]
        CLI[Client]
        MGR[Manager]
        RSS[RSS reader]
    end

    subgraph NGINX["Nginx (local runs)"]
        SPA[Employee app<br/>Angular]
        PROXY[reverse proxy<br/>/api/* → API]
    end

    API[API<br/>Spring Boot]
    USERAPP[Client app<br/>JSP · Tomcat]
    PROMOAPP[Promotions app<br/>JSP · Tomcat]
    DB[(MySQL)]

    EMP --> SPA
    SPA -- "httpOnly cookie<br/>+ CSRF token" --> PROXY --> API
    MGR --> PROMOAPP -- "Bearer token" --> API
    RSS -- "RSS feeds" --> API
    CLI --> USERAPP -- JDBC --> DB
    API -- "JPA · Flyway" --> DB
```

- **One API, several front ends.** The employee and promotions apps share the same REST API, so business rules and role checks live in one place.
- **Same origin for the browser.** Nginx serves the Angular app and proxies its API calls, so the session cookie stays first-party; the live demo does the same with a rewrite rule.
- **Cookie for browsers, Bearer for servers.** Browsers get the session token in an httpOnly, `SameSite=Strict` cookie that scripts cannot read, with CSRF protection on every write; the promotions app calls the API from its server with a Bearer header.
- **The API owns the schema.** Flyway migrations build the database everywhere: locally, in the tests and in CI. Hibernate only validates it.
- **A live demo with its own rules.** Demo accounts for every role, server-side limits on what they can change, rate limits, and a reset of the data every six hours.

---

## 🛠️ Tech stack

- **Back end:** Java 21, Spring Boot 3.4, Spring Security (JWT in a cookie, CSRF), Spring Data JPA and Hibernate, Flyway, springdoc-openapi (Swagger UI), ROME (RSS), OpenCSV
- **Employee app:** Angular 17, Angular Material, Bootstrap, Chart.js and ngx-charts, Leaflet with OpenStreetMap
- **Client and promotions apps:** JSP and Servlets (Model 2), JDBC, iText (PDF invoices), Bootstrap 5, Leaflet, Tomcat 9
- **Database:** MySQL 8
- **Running it:** Docker Compose, Nginx, GitHub Actions

---

## 🧪 Tests

Counted in December 2026:

- **API:** 1,468 tests: unit tests, MockMvc tests of the security rules, and integration tests on MySQL 8 in Testcontainers, including a role matrix of every endpoint for every kind of caller in demo mode
- **Employee app:** 90 tests (Jasmine and Karma in headless Chrome)
- **Client app:** 170 tests, including the JDBC data access on MySQL in Testcontainers and a check that every JSP compiles
- **Promotions app:** 56 tests

CI also runs the database tests on TiDB, a Docker Compose smoke test of the whole stack, and an end-to-end run of the demo stack.

---

## 📬 Code on request

The source code is in a private repository. To see it, ask through the **[contact form on my portfolio](https://pero-grubac.github.io/#contact)**.

More about how it was built: the **[eMobilityHub case study](https://pero-grubac.github.io/projects/e-mobility-hub/)**.
