## DEVELOPMENT STRATEGY

As per the requirement of the project, We have chosen the **Spiral** as a strategy of developing the project. 

We considered Simplified Waterfall SDLC at first, but decided against it later on;   
**Why:** A simplified Waterfall model can be suitable for our book stores with well-defined requirements and limited changes expected during the project. It follows a linear sequence of phases (requirements, design, implementation, testing, deployment) but eliminates some of the documentation overhead typically associated with traditional Waterfall. This can result in a more straightforward and efficient development process.
But for beginners such as ourselves factors such as the project's complexity, implementation challenges, limited timeline, and the degree of flexibility was a major issue. 

So, we decided on Spiral SDLC;   
**Why:** Because the Spiral Software Development Life Cycle (SDLC) is a flexible and iterative approach to software development that combines elements of other SDLC models, such as the Waterfall model and the iterative development model. Spiral-SDLC model starts with a small set of requirement and goes through each development phase for those set of requirements. This provides us with enough flexibility to evaluate certain decision during development cycle and find appropriate alternatives. So given our constraints the appropriate strategy is spiral model.

![Spiral-SDLC](https://github.com/haiderCho/CSE327-Project-BSMS/blob/main/Documents/Strategy%20%26%20Design%20Pattern/SDLC-Spiral-Model.jpg)

## ARCHITECTURAL DESIGN PATTERN

As per the requirement of the project, We have chosen the **Event-Driven Architecture** as the architecture of developing the project.  

**Why:** An event-driven architecture can be beneficial for handling various events in a book store, such as order placements, inventory updates, and user interactions. Events can trigger specific actions, and the system can react in real-time to events like new book arrivals or user reviews. This approach allows for asynchronous processing, which can enhance system responsiveness.


