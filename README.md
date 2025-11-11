# 🛍️ E-Commerce Microservices - Product Service

A RESTful microservice for managing product catalog, built with Spring Boot 3 and containerized with Docker. Part of a microservices architecture demonstration.
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-brightgreen)
![Docker](https://img.shields.io/badge/Docker-Ready-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 🚀 Features

- ✅ Complete CRUD operations for products
- ✅ RESTful API design
- ✅ H2 in-memory database
- ✅ Docker containerization
- ✅ Spring Data JPA
- ✅ Input validation
- ✅ CORS enabled for frontend integration

## 🛠️ Tech Stack

- **Java 21**
- **Spring Boot 3.2.x**
- **Spring Data JPA**
- **H2 Database**
- **Maven**
- **Docker**
- **Lombok**

## 📋 Prerequisites

- Java 21 or higher
- Maven 3.6+
- Docker Desktop (optional, for containerization)
- IntelliJ IDEA or any Java IDE

## 🏃 Running Locally

### Without Docker

1. Clone the repository:
```bash
git clone https://github.com/Gabriel-AlvarezDePablo/product-service.git
cd product-service
```

2. Build the project:
```bash
./mvnw clean package
```

3. Run the application:
```bash
./mvnw spring-boot:run
```

The service will start on `http://localhost:8081`

### With Docker

1. Build the Docker image:
```bash
docker build -t product-service:1.0 .
```

2. Run the container:
```bash
docker run -p 8081:8081 --name product-service-container product-service:1.0
```

## 🧪 API Tester (Frontend)

You can test the Product Service API easily using the included **Product Tester** web page.

1. Make sure the backend is running on `http://localhost:8081`
2. Open the file [`product-tester.html`](./product-tester.html) in your browser

It provides a friendly interface to:
- Create, update, delete, and list products
- See real-time API responses
- Test your endpoints without using Postman or curl

> 💡 Tip: You can modify the `API_URL` constant in the HTML file if your backend runs on a different port or host.

## 📡 API Endpoints

| Method | Endpoint             | Description          |
|--------|----------------------|----------------------|
| GET    | `/api/products`      | Get all products     |
| GET    | `/api/products/{id}` | Get product by ID    |
| POST   | `/api/products`      | Create a new product |
| PUT    | `/api/products/{id}` | Update a product     |
| DELETE | `/api/products/{id}` | Delete a product     |

### Example Requests

**Create a Product:**
```bash
curl -X POST http://localhost:8081/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop","description":"Gaming laptop","price":1200.00,"stock":10}'
```

**Get All Products:**
```bash
curl http://localhost:8081/api/products
```

**Update a Product:**
```bash
curl -X PUT http://localhost:8081/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop Pro","description":"High-end gaming laptop","price":1500.00,"stock":5}'
```

**Delete a Product:**
```bash
curl -X DELETE http://localhost:8081/api/products/1
```

## 🗄️ Database

The service uses H2 in-memory database. You can access the H2 console at:
```
http://localhost:8081/h2-console
```

**Connection details:**
- JDBC URL: `jdbc:h2:mem:productdb`
- Username: `sa`
- Password: _(leave empty)_

## 🏗️ Project Structure
```
product-service/
├── src/
│   ├── main/
│   │   ├── java/com/portfolio/product_service/
│   │   │   ├── config/          # Configuration classes
│   │   │   ├── controller/      # REST controllers
│   │   │   ├── model/           # Entity classes
│   │   │   ├── repository/      # Data access layer
│   │   │   ├── service/         # Business logic
│   │   │   └── ProductServiceApplication.java
│   │   └── resources/
│   │       └── application.properties
├── Dockerfile
├── pom.xml
└── README.md
```

## 🔮 Future Enhancements

- [ ] Add Order Service (microservice #2)
- [ ] Implement API Gateway
- [ ] Add service discovery (Eureka)
- [ ] Implement PostgreSQL for production
- [ ] Add authentication/authorization
- [ ] Add comprehensive testing (JUnit, Mockito)
- [ ] Implement circuit breaker pattern
- [ ] Add API documentation (Swagger/OpenAPI)

## 📝 Learning Objectives

This project demonstrates:
- Microservices architecture principles
- RESTful API design
- Spring Boot application development
- Docker containerization
- Database integration with JPA
- CORS configuration
- Maven dependency management

## 🤝 Contributing

This is a learning project, but suggestions are welcome! Feel free to open an issue or submit a pull request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Gabriel Álvarez de Pablo**
- GitHub: [@Gabriel-AlvarezDePablo](https://github.com/Gabriel-AlvarezDePablo)
- LinkedIn: [gabriel-alvarezdepablo](https://linkedin.com/in/gabriel-alvarezdepablo)

---

⭐ If you found this project helpful, please consider giving it a star!
