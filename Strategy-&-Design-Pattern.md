## DEVELOPMENT STRATEGY

As per the requirement of the project, We have chosen the **Spiral** as a strategy of developing the project. 

We considered Simplified Waterfall SDLC at first, but decided against it later on;   
**Why:** A simplified Waterfall model can be suitable for our book stores with well-defined requirements and limited changes expected during the project. It follows a linear sequence of phases (requirements, design, implementation, testing, deployment) but eliminates some of the documentation overhead typically associated with traditional Waterfall. This can result in a more straightforward and efficient development process.
But for beginners such as ourselves factors such as the project's complexity, implementation challenges, limited timeline, and the degree of flexibility was a major issue. 

So, we decided on Spiral SDLC;   
**Why:** Because the Spiral Software Development Life Cycle (SDLC) is a flexible and iterative approach to software development that combines elements of other SDLC models, such as the Waterfall model and the iterative development model. Spiral-SDLC model starts with a small set of requirement and goes through each development phase for those set of requirements. This provides us with enough flexibility to evaluate certain decision during development cycle and find appropriate alternatives. So given our constraints the appropriate strategy is spiral model.

![Spiral-SDLC](https://github.com/haiderCho/CSE327-Project-BSMS/blob/main/Documents/Strategy%20%26%20Design%20Pattern/SDLC-Spiral-Model.jpg)

## ARCHITECTURAL DESIGN PATTERN

As per the requirement of the project, We have chosen the **Layered (3-Tier) Architecture** as the architecture of developing the project.  

**Why:**   

**Simplicity:** The Layered architecture is straightforward and easy to understand, making it an excellent choice for smaller projects where complexity needs to be kept to a minimum. It divides the application into distinct layers, typically including a presentation layer, business logic layer, and data access layer.  

**Separation of Concerns:** This architecture enforces a clear separation of concerns, which is valuable for maintainability and code organization. In your mini SQL book store project, you can have separate layers for user interface components (presentation), book store functionality (business logic), and database operations (data access).  

**Modularity:** The Layered architecture promotes modularity, allowing you to develop and maintain different parts of the application independently. For instance, you can update the user interface or database access code without affecting the core business logic.  

**Efficient Data Management:** Given that your project involves a book store and likely includes a database to manage books, customers, orders, etc., having a dedicated data access layer is beneficial. This layer can handle all interactions with the SQL database, providing a clean and efficient way to read and write data.  

**Scalability Potential:** While a mini book store project may not require extensive scalability, the Layered architecture can be easily adapted to accommodate future growth if your project expands. You can add more layers or microservices as needed to scale the application.  

**Testing and Debugging:** The separation of layers simplifies testing and debugging. You can test the business logic independently of the presentation layer and the data access layer. This isolation makes it easier to identify and fix issues.  

**Maintainability:** For a small project, maintainability is crucial. The Layered architecture's clear structure and separation make it easier to maintain and update over time.  

**Technology Agnostic:** The Layered architecture is technology agnostic, meaning you can implement it with various programming languages and technologies, including SQL databases.

![LayeredArchitecture](https://github.com/haiderCho/CSE327-Project-BSMS/assets/117144478/e8876a3b-fee0-422d-b820-472f18c59619)
