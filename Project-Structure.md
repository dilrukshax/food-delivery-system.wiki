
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
##  Project Structure

```
food-ordering-system/
├── backend/                          # Backend microservices
│   ├── api-gateway/                  # API Gateway service (Port 8080)
│   │   ├── src/main/java/com/foodordering/apigateway/
│   │   │   ├── config/              # Security, CORS, Swagger configs
│   │   │   ├── filter/              # JWT and header filters
│   │   │   └── util/                # JWT utilities
│   │   ├── src/main/resources/
│   │   │   ├── application.properties
│   │   │   └── application-docker.properties
│   │   ├── Dockerfile
│   │   └── pom.xml
│   │
│   ├── user-service/                # User management service (Port 8081)
│   │   ├── src/main/java/com/foodordering/userservice/
│   │   │   ├── config/              # Security, JWT, Azure configs
│   │   │   ├── controller/          # REST controllers
│   │   │   ├── dto/                 # Data Transfer Objects
│   │   │   ├── entity/              # JPA entities
│   │   │   ├── repository/          # Data repositories
│   │   │   ├── service/             # Business logic
│   │   │   └── util/                # Utilities
│   │   ├── src/main/resources/
│   │   ├── Dockerfile
│   │   └── pom.xml
│   │
│   ├── restaurant-service/          # Restaurant management (Port 8082)
│   │   ├── src/main/java/com/foodordering/restaurantservice/
│   │   │   ├── config/              # Security, Azure Storage
│   │   │   ├── controller/          # Restaurant & Menu controllers
│   │   │   ├── dto/                 # Request/Response DTOs
│   │   │   ├── entity/              # Restaurant & MenuItem entities
│   │   │   ├── service/             # Business logic
│   │   │   └── repository/          # Data access layer
│   │   └── ...
│   │
│   ├── order-service/               # Order processing (Port 8083)
│   │   ├── src/main/java/com/foodordering/orderservice/
│   │   │   ├── config/              # Security, Kafka configuration
│   │   │   ├── controller/          # Order management
│   │   │   ├── dto/                 # Order DTOs and events
│   │   │   ├── entity/              # Order & OrderItem entities
│   │   │   ├── service/             # Order processing logic
│   │   │   └── repository/          # Order data access
│   │   └── ...
│   │
│   ├── payment-service/             # Payment processing (Port 8084)
│   │   ├── src/main/java/com/foodordering/paymentservice/
│   │   │   ├── config/              # Stripe configuration
│   │   │   ├── controller/          # Payment endpoints
│   │   │   ├── dto/                 # Payment DTOs
│   │   │   ├── entity/              # Payment entity
│   │   │   ├── service/             # Stripe integration
│   │   │   └── repository/          # Payment data access
│   │   └── ...
│   │
│   ├── delivery-service/            # Delivery management (Port 8085)
│   │   ├── src/main/java/com/foodordering/deliveryservice/
│   │   │   ├── config/              # Security configuration
│   │   │   ├── controller/          # Delivery management
│   │   │   ├── dto/                 # Delivery DTOs
│   │   │   ├── entity/              # Delivery entity
│   │   │   ├── service/             # Delivery logic
│   │   │   └── repository/          # Delivery data access
│   │   └── ...
│   │
│   ├── notification-service/        # Real-time notifications (Port 8086)
│   │   ├── src/main/java/com/foodordering/notificationservice/
│   │   │   ├── config/              # Kafka, WebSocket configs
│   │   │   ├── controller/          # Notification endpoints
│   │   │   ├── dto/                 # Notification DTOs and events
│   │   │   ├── entity/              # Notification entity
│   │   │   ├── kafka/               # Kafka consumers
│   │   │   ├── service/             # Notification logic
│   │   │   └── repository/          # Notification data access
│   │   └── ...
│   │
│   └── service-registry/            # Eureka service registry (Port 8761)
│       ├── src/main/java/com/foodordering/service_registry/
│       ├── src/main/resources/
│       │   ├── application.properties
│       │   └── application.yml
│       ├── Dockerfile
│       └── pom.xml
│
├── frontend/                        # Angular frontend application
│   ├── src/app/
│   │   ├── core/                    # Core functionality
│   │   │   ├── guards/              # Route guards (auth, admin, role-based)
│   │   │   ├── interceptors/        # HTTP interceptors
│   │   │   ├── models/              # TypeScript interfaces
│   │   │   │   ├── auth.model.ts
│   │   │   │   ├── user.ts
│   │   │   │   ├── restaurant.model.ts
│   │   │   │   ├── menu-item.model.ts
│   │   │   │   ├── order.model.ts
│   │   │   │   ├── delivery.model.ts
│   │   │   │   └── payment.ts
│   │   │   └── services/            # Angular services
│   │   │       ├── auth.service.ts
│   │   │       ├── user.service.ts
│   │   │       ├── restaurant.service.ts
│   │   │       ├── order.service.ts
│   │   │       ├── payment.service.ts
│   │   │       ├── delivery.service.ts
│   │   │       ├── admin.service.ts
│   │   │       └── cart.service.ts
│   │   │
│   │   ├── features/                # Feature modules
│   │   │   ├── auth/                # Authentication module
│   │   │   │   ├── login/
│   │   │   │   ├── register/
│   │   │   │   └── auth-routing.module.ts
│   │   │   │
│   │   │   ├── admin/               # Admin dashboard
│   │   │   │   ├── admin-dashboard/
│   │   │   │   ├── user-list/
│   │   │   │   ├── user-details/
│   │   │   │   └── user-edit/
│   │   │   │
│   │   │   ├── restaurant/          # Restaurant features
│   │   │   │   ├── restaurant-list/
│   │   │   │   ├── restaurant-detail/
│   │   │   │   └── menu/
│   │   │   │
│   │   │   ├── restaurant-admin/    # Restaurant admin panel
│   │   │   │   ├── dashboard/
│   │   │   │   ├── restaurant-form/
│   │   │   │   ├── menu-manage/
│   │   │   │   ├── menu-item-form/
│   │   │   │   ├── order-manage/
│   │   │   │   └── profile/
│   │   │   │
│   │   │   ├── order/               # Order management
│   │   │   │   ├── cart/
│   │   │   │   ├── order-place/
│   │   │   │   ├── order-track/
│   │   │   │   └── order-history/
│   │   │   │
│   │   │   ├── delivery-driver/     # Driver interface
│   │   │   │   ├── delivery-list/
│   │   │   │   └── current-delivery/
│   │   │   │
│   │   │   ├── user/                # User profile
│   │   │   │   └── profile/
│   │   │   │
│   │   │   └── home/                # Home module
│   │   │       └── home/
│   │   │
│   │   ├── shared/                  # Shared components
│   │   │   ├── components/
│   │   │   │   ├── header/
│   │   │   │   ├── footer/
│   │   │   │   ├── loading-spinner/
│   │   │   │   └── alert/
│   │   │   └── shared.module.ts
│   │   │
│   │   ├── app.component.ts
│   │   ├── app.config.ts
│   │   ├── app.module.ts
│   │   └── app.routes.ts
│   │
│   ├── environments/
│   │   ├── environment.ts
│   │   └── environment.prod.ts
│   │
│   ├── nginx/
│   │   └── nginx.conf
│   │
│   ├── Dockerfile
│   ├── package.json
│   ├── angular.json
│   └── tsconfig.json
│
├── kubernetes/                      # Kubernetes deployment configs
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secrets.yaml
│   ├── ingress.yaml
│   ├── api-gateway/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── user-service/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   ├── restaurant-service/
│   ├── order-service/
│   ├── payment-service/
│   ├── delivery-service/
│   ├── notification-service/
│   ├── postgres/
│   │   ├── postgres-deployment.yaml
│   │   ├── postgres-service.yaml
│   │   ├── postgres-pvc.yaml
│   │   └── postgres-initdb-configmap.yaml
│   └── frontend/
│
├── docker-compose.yml               # Docker Compose setup
├── init-db.sql                      # Database initialization
├── deploy.sh                        # Deployment script
└── README.md                        # This file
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

