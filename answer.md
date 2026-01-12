# Web Application Fundamentals

## Q1. Role of Frontend (FE)

Frontend is the part of a web application that users can see and use in their browser.  
It focuses on how the website looks and how users interact with it.

### User Interface
Frontend is responsible for the design and layout of the website.  
It includes buttons, forms, text, images, colors, and navigation menus.  
HTML, CSS, and JavaScript are mainly used to build the user interface.

### User Interaction
Frontend handles user actions like clicking buttons, filling forms, and moving between pages.  
It gives quick feedback to users, such as showing error messages or success messages.  
JavaScript helps make the website interactive and responsive.

### Communication with Backend
Frontend sends requests to the backend to get or send data.  
It uses APIs to communicate with the backend, usually in JSON format.  
For example, when a user logs in, frontend sends the login details to the backend and shows the response.

---

## Q2. Role of Backend (BE)

Backend is the part of a web application that works behind the scenes.  
Users do not see it directly, but it controls how the application works.

### Server-Side Processing
Backend processes requests sent by the frontend.  
It applies logic, performs calculations, and decides what response to send back.  
For example, checking whether login details are correct.

### Database Handling
Backend connects to databases to store and manage data.  
It can create, read, update, and delete data from the database.  
Examples of databases are MySQL, MongoDB, and PostgreSQL.

### Security and Authentication
Backend is responsible for security of the application.  
It handles user authentication, authorization, and data protection.  
For example, it checks usernames and passwords and controls access to protected pages.

---

## Q3. Business Logic

Business Logic is the set of rules that decide how an application should behave.  
It defines what actions are allowed and what actions are not allowed.  
Business logic usually runs on the backend.

### Real-World Examples

1. E-commerce Website  
   A discount is applied only if the total cart value is more than a certain amount.  
   A user cannot place an order if the product is out of stock.

2. Banking Application  
   A user cannot withdraw money if the account balance is low.  
   Daily transaction limits are applied for security.

3. Online Examination System  
   The exam is auto-submitted when time is over.  
   A student is not allowed to attempt the exam more than once.

---

## Q4. Client–Server Model

The Client–Server Model is a way of communication where one side requests a service and the other side provides it.

### Client
The client is the user’s device or browser.  
It sends requests and shows responses to the user.  
Example: Chrome browser or a mobile app.

### Server
The server receives requests from the client.  
It processes the request and sends a response back.  
Example: A Node.js or Java server.

### Communication Process
First, the client sends a request to the server.  
Then, the server processes the request.  
Finally, the server sends a response back to the client.

---

## Q5. Three-Tier Architecture

Three-Tier Architecture divides a web application into three layers.  
Each layer has a separate responsibility.

### Presentation Layer
This is the frontend layer.  
It handles user interface and user interaction.  
Example: HTML, CSS, React.

### Application (Business) Layer
This layer contains the business logic.  
It processes user requests and applies rules.  
Example: Node.js, Java Spring.

### Data Layer
This layer manages data storage.  
It stores and retrieves data from databases.  
Example: MySQL, MongoDB.

### Why Three-Tier Architecture is Used
It makes applications easy to manage and maintain.  
It improves security and scalability.  
Each layer can be updated without affecting the others.

---

## Q6. JavaScript as a Backend Language

JavaScript is widely used as a backend language using Node.js.

### Performance
Node.js uses a non-blocking and event-driven model.  
It can handle many requests at the same time.  
This makes applications fast and efficient.

### Ecosystem
JavaScript has a large ecosystem with npm.  
Many libraries and tools are available for backend development.

### Popular Backend Frameworks
Express.js is simple and widely used.  
NestJS is used for large and structured applications.  
Fastify is known for high performance.
