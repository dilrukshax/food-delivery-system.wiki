Welcome to the food-delivery-system wiki!
For this assignment, you need to implement several core **functionalities** for the food ordering and delivery system, broken down into services and their respective tasks:

### 1. **Web/Mobile Interface:**
   - **Function:** Create a **user-friendly interface** where customers can:
     - Browse and search for **restaurants**.
     - View **menus** and select food items.
     - Add food items to their **cart** and **place orders**.
     - View the **order summary** and track their orders.

### 2. **Restaurant Management Service:**
   - **Function:** Allow restaurant owners to manage their menu and orders. The key tasks are:
     - **Restaurant role:**
       - Add, update, and delete **menu items**.
       - Set **restaurant availability** (open or closed).
       - **Manage incoming orders** (view and accept or reject orders).
     - **Admin role:**
       - Manage user accounts (approve, reject, or edit restaurant registrations).
       - Handle **financial transactions** (such as payments and revenue tracking).

### 3. **Order Management Service:**
   - **Function:** This service handles customer orders. The features include:
     - Allow customers to **place orders**.
     - Enable customers to **modify** their orders before confirming.
     - **Track the status** of an order (processing, on the way, delivered, etc.).
   
### 4. **Delivery Management Service:**
   - **Function:** Automate the process of assigning delivery drivers. Tasks here include:
     - **Assign delivery personnel** based on the order location and availability.
     - Allow **real-time tracking** of the delivery process for customers.
     - Notify delivery personnel about **assigned deliveries** and updates.

### 5. **Payment Integration:**
   - **Function:** Integrate a **secure online payment system** to handle order payments. The key aspects are:
     - Provide payment gateways like **PayHere**, **Dialog Genie**, **FriMi**, or global systems like **PayPal** or **Stripe**.
     - Ensure secure transactions between customers and the system.

### 6. **Confirmation and Notification:**
   - **Function:** After a successful order, customers and delivery personnel need to be notified. Tasks include:
     - Send a **confirmation message** (via **SMS** and **email**) to customers about their order status.
     - Notify **delivery personnel** in real time about new assignments and updates.

---

### **Backend Services:**
To achieve these functions, you will be developing several **RESTful web services** (API endpoints), each focused on different aspects of the system:

- **Restaurant Management API**: Handles all operations related to restaurants (adding menus, updating availability, etc.).
- **Order Management API**: Manages customer orders (creating, modifying, tracking).
- **Delivery Management API**: Assigns and tracks deliveries.
- **Payment Integration API**: Facilitates the payment process securely.
- **Notification API**: Sends SMS and email confirmations and notifications.

### **Security & Authentication:**
You will also need to implement security features, such as:
- **Authentication** and **authorization** for users, with three roles:
  - **Customer**: Browse, order food, track deliveries.
  - **Restaurant Admin**: Manage menus, accept orders, handle payments.
  - **Delivery Personnel**: Accept and complete deliveries.

### Additional Notes:
- The system should be **scalable**, **secure**, and **performant**.
- It should be designed using **microservices** principles.
- Docker and Kubernetes will be used to containerize and orchestrate the microservices.
  
By implementing these features, your team will create a **cloud-native food delivery system** similar to services like **PickMe Food** or **UberEats**.