# 🛍️ Dream Shops

Dream Shops is a simple e-commerce application built with **Java** and **Spring Boot**. It provides a foundation for building RESTful APIs and can be extended to include various features such as authentication, database integration, and more.

---

## 🚀 Features

- ✅ Minimal Spring Boot setup
- 🔄 Ready to extend with REST controllers
- 📦 Built with Maven for easy dependency management
- 🧪 Unit testing support

---

## 🛠️ Tech Stack

- **Backend Framework**: Spring Boot
- **Programming Language**: Java
- **Build Tool**: Maven
- **Database**: H2 (default, can be configured)
- **Testing**: JUnit 5

---

## 📂 Project Structure

```text
dream-shops/
├── .mvn/                  # Maven wrapper
├── src/
│   ├── main/java/com/yourorg/dreamshops/
│   │   ├── controller/    # REST API controllers
│   │   ├── model/         # Entity classes
│   │   ├── repository/    # JPA repositories
│   │   ├── service/       # Business logic
│   │   └── DreamShopsApplication.java  # Main application class
├── .gitignore             # Git ignore rules
├── mvnw                   # Maven wrapper script (Unix)
├── mvnw.cmd               # Maven wrapper script (Windows)
├── pom.xml                # Maven project configuration
└── README.md              # Project documentation
```

---

## ⚙️ Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/ines5101998/dream-shops.git
   ```

2. Navigate to the project directory:

   ```bash
   cd dream-shops
   ```

3. Build the project using Maven:

   ```bash
   ./mvnw clean install
   ```

4. Run the application:

   ```bash
   ./mvnw spring-boot:run
   ```

   The application will start on `http://localhost:8080`.

---

## 🔗 API Endpoints

| Method | Endpoint               | Description                 |
|--------|------------------------|-----------------------------|
| GET    | `/api/products`        | Get all products            |
| GET    | `/api/products/{id}`   | Get product by ID           |
| POST   | `/api/products`        | Create a new product        |
| PUT    | `/api/products/{id}`   | Update an existing product  |
| DELETE | `/api/products/{id}`   | Delete a product            |

---

## 🧪 Testing

Unit tests are located in the `src/test/java` directory. To run the tests:

```bash
./mvnw test
```

---

## 📦 Build for Production

To create an optimized production build:

```bash
./mvnw clean package
```

The packaged application will be located in the `target/` directory.

---

## 📄 License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

👩‍💻 **By Ines**  

❤️ Made with love
