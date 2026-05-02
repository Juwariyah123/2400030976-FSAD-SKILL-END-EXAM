# Payment Spring Boot Maven Project

Package structure: `com.klef.fsad.exam`

Database name: `fsadendexam`

## Before Running

Create the database in MySQL:

```sql
CREATE DATABASE fsadendexam;
```

Open `src/main/resources/application.properties` and change this if your MySQL password is different:

```properties
spring.datasource.username=root
spring.datasource.password=root
```

## Run the Project

Open the folder in VS Code / Eclipse / Spring Tool Suite and run:

```bash
mvn spring-boot:run
```

## Postman Testing

### Add Payment

Method: POST

URL:

```text
http://localhost:8080/payment/add
```

Body -> raw -> JSON:

```json
{
  "paymentId": 101,
  "name": "Juwariya",
  "paymentDate": "2026-05-02",
  "status": "SUCCESS",
  "amount": 5000,
  "paymentMode": "UPI",
  "remarks": "Exam payment completed"
}
```

### Get All Payments

Method: GET

URL:

```text
http://localhost:8080/payment/all
```
