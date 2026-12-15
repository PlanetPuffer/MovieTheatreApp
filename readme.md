# Movie Ticket App

A movie ticket booking web application with a React frontend and a Spring Boot REST backend.

![Homepage](assets/homepage.png)

## What it does

- Browse movies and theatres, and view showtimes and seat availability
- Reserve seats and book tickets, with credit and debit card payment strategies
- Register and sign in as a user, and view or cancel tickets
- Create notifications for a user

Screenshots: [search page](assets/searchpage.png), [ticket page](assets/ticketpage.png). The design document is in [assets/DesignDoc-Group16-Final.pdf](assets/DesignDoc-Group16-Final.pdf).

## Tech stack

- Frontend: React
- Backend: Java 17+, Spring Boot 3.3, Spring Data JPA, Maven
- Database: MySQL

## Running the backend

Create an empty MySQL database named `movie_ticket_reservation`, then set your credentials in the environment (see [`.env.example`](Backend/Backend/movie-ticket-reservation/.env.example)) and start the server:

```bash
cd Backend/Backend/movie-ticket-reservation
export DB_USERNAME=root
export DB_PASSWORD=<your-password>
./mvnw spring-boot:run
```

Spring does not load `.env` files: the values in `.env.example` must be exported in your shell (or set in your IDE run configuration).

Warning: `spring.jpa.hibernate.ddl-auto=create` drops and recreates the tables on every start, so existing data is lost.

The API listens on `http://localhost:8080` and allows CORS from `http://localhost:3000`. Tables are created and seeded with movies, theatres and showtimes on startup. More detail is in [Backend/Backend/readme.md](Backend/Backend/readme.md).

## API overview

| Resource | Endpoints |
|---|---|
| Movies | `GET /movies/`, `GET /movies/{id}` |
| Theatres | `GET /theatres/`, `GET /theatres/{id}/showtimes` |
| Showtimes | `GET /showtimes/seats/{id}` |
| Seats | `POST /seats/reserve` |
| Tickets | `POST /tickets/`, `GET /tickets/{id}`, `GET /tickets/cancel/{id}` |
| Payments | `POST /payments/` |
| Users | `POST /users/register`, `POST /users/login`, `GET` and `PUT /users/{id}` |
| Notifications | `POST /notifications/` |

## Project structure

```
Backend/Backend/movie-ticket-reservation/   Spring Boot application
Frontend/                                   React client (linked as a submodule reference)
assets/                                     design document and screenshots
```

The React source is referenced as a git submodule pointer that has no `.gitmodules` entry, so it is not checked out with this repository.

## Credits

Group project by a team of four: Frank Ma, Jaskirat Singh, Saba Soghraty and Samin Hazeri.

## License

MIT License, as stated by the original README. The repository does not yet contain a LICENSE file.
