# Travlr Getaways | CS 465 Full Stack Development

**Larimar Abreu — Southern New Hampshire University**

## Architecture

Throughout the Travlr Getaways project, I worked with different approaches to frontend development, including Express, HTML, JavaScript, Handlebars, and an Angular single-page application (SPA). The customer-facing website used Express and Handlebars to render pages on the server, while JavaScript supported interactive functionality. In contrast, the Angular administrative application provided a more dynamic experience by allowing administrators to interact with trip information without reloading the entire webpage.

The backend used MongoDB because its NoSQL document-based structure provides flexibility when storing travel information. MongoDB also integrates effectively with Node.js and Mongoose, making it easier to define schemas, validate information, and perform database operations.

## Functionality

JavaScript is a programming language used to implement application logic, whereas JSON is a lightweight data format used to exchange information between systems. Within Travlr Getaways, JSON allowed the frontend and backend to communicate through RESTful API requests, including retrieving, adding, and updating trip information.

Throughout the development process, I refactored static HTML into reusable Handlebars templates and separated application responsibilities using the model-view-controller architecture. I also worked with reusable Angular components for displaying and managing trip information. Reusable UI components reduce code duplication, improve consistency, simplify maintenance, and make future enhancements easier to implement. This process helped me understand that developing functional software is only part of the responsibility of a developer. The organization and maintainability of the code are equally important.

## Testing

Working with RESTful APIs helped me understand how HTTP methods and endpoints support communication within a full stack application. GET requests retrieve information, POST requests create resources, PUT requests update existing resources, and DELETE requests remove resources when supported by the application.

Postman provided a way to evaluate API requests, response data, and HTTP status codes independently of the frontend. Adding authentication introduced another layer of complexity because protected administrative endpoints needed to distinguish between authorized and unauthorized requests. Implementing token-based authentication helped me understand the importance of protecting administrative functionality. Testing a secure application requires evaluating not only successful requests but also invalid credentials, missing authentication tokens, unauthorized access, and incorrect input.

## Reflection

CS 465 has been one of the courses that helped me connect many of the individual concepts I learned throughout my computer science degree. Before this course, I understood programming, databases, and application development as somewhat separate areas. Developing Travlr Getaways helped me understand how these technologies work together to create a complete application.

I have developed skills in full stack development, RESTful API design, database integration, Angular, Express, Node.js, MongoDB, authentication, and software testing. More importantly, I have become more comfortable navigating unfamiliar technologies and troubleshooting problems independently.

As someone who currently works in healthcare and hopes to expand into information technology, I can see how these skills could be applied to improving healthcare systems, administrative workflows, and data management.

As I approach graduation, I recognize that earning my computer science degree does not mark the end of my learning. Instead, it provides me with a foundation that I can continue building upon throughout my career. This course has helped me become a more versatile and confident developer while reinforcing the importance of adaptability, continuous learning, and attention to detail.
