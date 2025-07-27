
### **1. Project Structure Update**

You already have the following folder structure:

```
food-delivery-system/
├── backend/                  # All microservices go here
│   ├── restaurant-service/   # Restaurant Service
│   ├── order-service/       # Order Service
│   ├── delivery-service/    # Delivery Service
│   ├── payment-service/     # Payment Service
│   ├── notification-service/# Notification Service
│   ├── user-service/        # User Service
├── frontend/                # Angular frontend
└── README.md                # Project documentation
```

Now, you will add the **API Gateway** service in the backend folder:
```
food-delivery-system/
├── backend/
│   ├── api-gateway/          # API Gateway (new)
│   ├── restaurant-service/
│   ├── order-service/
│   ├── ...
```


### **2. Dockerizing the API Gateway**

If you want to deploy the API Gateway using Docker:

1. Create a **Dockerfile** in the `api-gateway` folder:

```dockerfile
FROM openjdk:17-jdk-slim
COPY target/api-gateway-0.0.1-SNAPSHOT.jar api-gateway.jar
ENTRYPOINT ["java", "-jar", "api-gateway.jar"]
```

2. Build and run the Docker container:

```bash
docker build -t api-gateway .
docker run -p 8080:8080 api-gateway
```

---

