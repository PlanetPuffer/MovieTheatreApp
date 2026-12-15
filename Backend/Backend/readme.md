## **Movie Ticket Reservation Backend**


This is the backend service for the Movie Ticket Reservation system, built using **Java**, **Spring Boot**, and **MySQL**.

### **Prerequisites**

1. **IntelliJ IDEA** (optional): any IDE or the Maven wrapper works.
2. **MySQL Database**: The project uses MySQL as the database. Ensure that you have MySQL installed and running on your system.
3. **Java Development Kit (JDK)**: Version 17 or higher is required.

### **Setup Instructions**


**1. Clone the Repository**

```bash
git clone https://github.com/PlanetPuffer/MovieTheatreApp.git
cd MovieTheatreApp/Backend/Backend/movie-ticket-reservation
```

**2. Configure the Database**

Create an empty MySQL database named `movie_ticket_reservation`, then provide your credentials through environment variables (see `.env.example`):

```bash
export DB_USERNAME=root
export DB_PASSWORD=<your-database-password>
# optional, defaults to jdbc:mysql://localhost:3306/movie_ticket_reservation
export DB_URL=jdbc:mysql://localhost:3306/movie_ticket_reservation
```

Spring does not load `.env` files: the values in `.env.example` must be exported in your shell (or set in your IDE run configuration).

Warning: `spring.jpa.hibernate.ddl-auto=create` drops and recreates the tables on every start, so existing data is lost.

The application seeds movies, theatres and showtimes on startup.

**3. Build and Run**

```bash
./mvnw spring-boot:run
```

You can also open the project in IntelliJ IDEA and run `MovieTicketReservationApplication`.

**5. Database Schema**

The database schema will be created automatically when the application runs for the first time. Ensure that the specified database (movie_ticket_reservation) exists in MySQL.

**6. Test the APIs**

Once the application is running, you can test the APIs using tools like **Postman** or **curl**. The base URL for all endpoints will be:

```other
http://localhost:8080
```


**Troubleshooting**

• **Database Connection Issues**: Verify that MySQL is running and accessible at the specified URL.

• **Dependency Errors**: Run mvn clean install to resolve any dependency issues.
