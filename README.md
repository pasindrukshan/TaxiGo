#  TaxiGo – Online Taxi Booking Platform

TaxiGo is a web-based taxi booking platform built with **Spring Boot** and **Thymeleaf**. Customers can browse the fleet, create an account and book rides, while administrators manage bookings, users, taxis and customer messages from a dedicated dashboard.

---

##  Features

### For customers
- Modern, responsive landing page with a video hero section
- Browse the taxi fleet and available services
- User registration and login
- Book a ride by choosing pickup and drop-off details
- FAQ, About and Contact pages
- Send messages to the support team through the contact form

### For administrators
- Session-protected admin dashboard
- Overview statistics (total, pending and approved bookings)
- Manage bookings, users, taxis and contact messages

### Technical highlights
- Server-side rendering with **Thymeleaf** and reusable layout fragments
- Clean MVC structure (controllers, models, services)
- Lightweight file-based data storage, so no database setup is needed
- Styling with **Tailwind CSS** and icons from **Font Awesome**
- Hot reload during development with **Spring Boot DevTools**

---

##  Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 17+ |
| Framework | Spring Boot 4.0.6 (Spring MVC) |
| Template engine | Thymeleaf |
| Styling | Tailwind CSS (CDN), custom CSS |
| Icons and fonts | Font Awesome 6, Google Fonts (Inter, Plus Jakarta Sans, Space Grotesk) |
| Build tool | Maven |
| Server | Embedded Apache Tomcat |
| Storage | File-based (`data/` folder) |

---

##  Project Structure

```
TaxiGo
├── assets/                          # Project assets
├── data/                            # File-based data storage
├── src
│   ├── main
│   │   ├── java/com/taxi/taxibookingplatform
│   │   │   ├── controller/          # AdminController, BookingController,
│   │   │   │                        # HomeController, UserController, ...
│   │   │   ├── model/               # Domain models
│   │   │   ├── service/             # Business logic and file handlers
│   │   │   └── TaxiBookingPlatformApplication.java
│   │   └── resources
│   │       ├── static/assets/       # Static files (e.g. hero.mp4)
│   │       ├── templates/           # Thymeleaf pages
│   │       │   ├── admin/
│   │       │   ├── fragments/       # layout.html (shared head, navbar, footer)
│   │       │   └── User/
│   │       └── application.properties
│   └── test
└── pom.xml
```

---

##  Getting Started

### Prerequisites

- **JDK 17** or newer
- **Maven** 3.9+ (or use the Maven wrapper if it's included in the project)
- An internet connection, because Tailwind CSS, Font Awesome and Google Fonts are loaded from CDNs
- Any IDE (IntelliJ IDEA recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/pasindrukshan/TaxiGo.git
   cd TaxiGo
   ```

2. **Run the application**
   ```bash
   mvn spring-boot:run
   ```
   Or, if the Maven wrapper is present:
   ```bash
   ./mvnw spring-boot:run        # macOS / Linux
   .\mvnw spring-boot:run        # Windows PowerShell
   ```

3. **Open the app** in your browser:
   ```
   http://localhost:8080/
   ```

### Running from IntelliJ IDEA

1. Open the project folder (**File → Open**) and let Maven finish importing.
2. Open `TaxiBookingPlatformApplication.java`.
3. Click the green **Run** button next to the `main` method.

> **Tip:** The spinning icon in the Run panel is normal. It spins for as long as the app is running.

---

##  Main Routes

| URL | Description |
|-----|-------------|
| `/` | Home page |
| `/about` | About us |
| `/services` | Services offered |
| `/taxis` | Taxi fleet |
| `/faq` | Frequently asked questions |
| `/contact` | Contact form |
| `/book-ride` | Book a ride (login required) |
| `/user/login` | Customer login |
| `/admin/dashboard` | Admin dashboard (admin login required) |

---

##  Configuration

Application settings live in `src/main/resources/application.properties`. For example, to change the port:

```properties
server.port=8081
```

> **Note:** If you add `server.servlet.context-path=/taxi`, every URL gets that prefix (for example `http://localhost:8080/taxi/`). Use `th:href="@{/...}"` in templates so links keep working.

---

##  Troubleshooting

| Problem | Fix |
|---------|-----|
| `Error resolving template [index]` | Make sure `index.html` is directly inside `src/main/resources/templates/`, then do a clean rebuild. |
| 404 on `localhost:8080` | Check `application.properties` for a `server.servlet.context-path` line. |
| Page loads but has no styling | Check your internet connection. Tailwind and Font Awesome load from CDNs. Also make sure the page is wrapped in `fragments/layout.html`. |
| Port 8080 already in use | Stop the other process, or set `server.port=8081`. |
| IDE keeps spinning and never starts | Reload Maven (**Maven panel → Reload All Maven Projects**), or run `mvn spring-boot:run` from a terminal. |

---

##  Roadmap

- [ ] Replace file storage with a database (MySQL or PostgreSQL) using Spring Data JPA
- [ ] Add Spring Security with password hashing
- [ ] Online payment integration
- [ ] Live driver tracking and ride status updates
- [ ] Email notifications for booking confirmations

---

##  Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

##  Author

**Pasindu Rukshan**
GitHub: [@pasindrukshan](https://github.com/pasindrukshan)

---

## 📄 License

This project is for educational purposes. Add a license of your choice (for example MIT) if you plan to share it publicly.
