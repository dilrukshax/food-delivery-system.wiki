### **Microservice Architecture Overview**

1. **User Service**: Manages user information (e.g., customers, restaurant admins, delivery drivers).
2. **Restaurant Service**: Manages restaurant information (e.g., restaurant details, menu items).
3. **Order Service**: Manages customer orders and order items.
4. **Payment Service**: Manages payment transactions.
5. **Delivery Service**: Manages delivery assignments and tracking.

Each service will have its own **PostgreSQL database**. Below is the architecture and the corresponding SQL code for creating the databases.

### **1. User Service Database Schema**

The **User Service** will store information related to users, including customers, restaurant admins, and delivery drivers.

#### SQL Schema for **User Service**:

```sql
-- Users Table: Stores common user information for customers, restaurant admins, and delivery drivers.
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL, -- store hashed passwords
    phone VARCHAR(20),
    role VARCHAR(20) NOT NULL, -- values: 'customer', 'restaurant_admin', 'delivery_driver'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### **2. Restaurant Service Database Schema**

The **Restaurant Service** will manage restaurant details and menu items. Each restaurant is associated with a user who is the admin.

#### SQL Schema for **Restaurant Service**:

```sql
-- Restaurants Table: Stores restaurant details.
CREATE TABLE restaurants (
    restaurant_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    owner_id INTEGER REFERENCES users(user_id), -- assumes restaurant admin is a user
    address TEXT,
    phone VARCHAR(20),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Menu Items Table: Each restaurant can have multiple menu items.
CREATE TABLE menu_items (
    menu_item_id SERIAL PRIMARY KEY,
    restaurant_id INTEGER REFERENCES restaurants(restaurant_id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price NUMERIC(10, 2) NOT NULL,
    category VARCHAR(50),
    is_available BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### **3. Order Service Database Schema**

The **Order Service** will manage customer orders, including the status of each order and the items within the order.

#### SQL Schema for **Order Service**:

```sql
-- Orders Table: Records orders placed by customers.
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER REFERENCES users(user_id),
    restaurant_id INTEGER REFERENCES restaurants(restaurant_id),
    order_status VARCHAR(50) NOT NULL, -- e.g., 'pending', 'confirmed', 'preparing', 'out_for_delivery', 'delivered', 'cancelled'
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total_amount NUMERIC(10, 2)
);

-- Order Items Table: Details which items are included in each order.
CREATE TABLE order_items (
    order_item_id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES orders(order_id) ON DELETE CASCADE,
    menu_item_id INTEGER REFERENCES menu_items(menu_item_id),
    quantity INTEGER NOT NULL,
    unit_price NUMERIC(10, 2) NOT NULL
);
```

---

### **4. Payment Service Database Schema**

The **Payment Service** will manage payment transactions associated with each order.

#### SQL Schema for **Payment Service**:

```sql
-- Payments Table: Logs payment transactions.
CREATE TABLE payments (
    payment_id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES orders(order_id) ON DELETE CASCADE,
    customer_id INTEGER REFERENCES users(user_id),
    amount NUMERIC(10, 2) NOT NULL,
    payment_method VARCHAR(50), -- e.g., 'PayHere', 'Stripe', 'PayPal'
    payment_status VARCHAR(50) NOT NULL, -- e.g., 'pending', 'completed', 'failed'
    payment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### **5. Delivery Service Database Schema**

The **Delivery Service** will manage delivery assignments and the tracking of delivery statuses.

#### SQL Schema for **Delivery Service**:

```sql
-- Deliveries Table: Manages delivery assignments and status.
CREATE TABLE deliveries (
    delivery_id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES orders(order_id) ON DELETE CASCADE,
    driver_id INTEGER REFERENCES users(user_id), -- user with role 'delivery_driver'
    pickup_time TIMESTAMP,
    delivery_time TIMESTAMP,
    delivery_status VARCHAR(50) NOT NULL, -- e.g., 'assigned', 'picked_up', 'delivered', 'cancelled'
    current_location VARCHAR(255)
);
```

---

### **6. PostgreSQL Databases for Each Microservice**

Since each service should have its own database, you’ll need to create **separate databases** for each service. Here's how you can create each database:

```sql
-- User Service Database
CREATE DATABASE user_service;

-- Restaurant Service Database
CREATE DATABASE restaurant_service;

-- Order Service Database
CREATE DATABASE order_service;

-- Payment Service Database
CREATE DATABASE payment_service;

-- Delivery Service Database
CREATE DATABASE delivery_service;
```

### **Connecting the Microservices to PostgreSQL**

For each service, you’ll need to update the `application.properties` or `application.yml` file to connect to the respective databases. Here’s an example for each service:

#### Example for **User Service**:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/user_service
spring.datasource.username=your-username
spring.datasource.password=your-password
spring.jpa.hibernate.ddl-auto=update
```

#### Example for **Restaurant Service**:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/restaurant_service
spring.datasource.username=your-username
spring.datasource.password=your-password
spring.jpa.hibernate.ddl-auto=update
```

#### Example for **Order Service**:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/order_service
spring.datasource.username=your-username
spring.datasource.password=your-password
spring.jpa.hibernate.ddl-auto=update
```

#### Example for **Payment Service**:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/payment_service
spring.datasource.username=your-username
spring.datasource.password=your-password
spring.jpa.hibernate.ddl-auto=update
```

#### Example for **Delivery Service**:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/delivery_service
spring.datasource.username=your-username
spring.datasource.password=your-password
spring.jpa.hibernate.ddl-auto=update
```

### **Conclusion**

This database architecture will ensure each microservice has its own isolated database, allowing independent scaling and management. Each service will manage its own set of entities and will not depend on the schema of other services. Be sure to modify connection properties and database settings as needed for each microservice's database.