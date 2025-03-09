# Learnrithm AI Backend

## Project Overview

This backend project, **Learnrithm AI**, is structured into dedicated services, each responsible for a distinct part of the overall functionality. The current tasks are:

- **Payment Service** – Managed by @Zhouzhou Zoe  
- **Streak Service** – Managed by @Viplavi Wade  
- **AI Service** – Managed by @iayvob  

### Notes for the Team

- **Communication:** Any issues should be reported to @iayvob.
- **Documentation:** Submit a weekly progress document by every Thursday midnight.
- **Configuration:** Previous setups and configurations can be found in the GitHub repository named *Learnrithm-backend*.
- **Code Quality:** Write clear, scalable code with strict type consistency.

---

## Contributing

_First off, thank you so much for taking the time to contribute. All contributions are more than welcome!_

### How Can I Contribute?

If you have an awesome new feature that you want to implement or you found a bug that you would like to fix, here are some instructions to guide you through the process:

1. **Create an issue** to explain and discuss the details.
2. **Fork the repository.**
3. **Clone the repository** and set it up (refer to the manual installation section in `README.md`).
4. **Implement the necessary changes.**
5. **Create tests** to keep the code coverage high.
6. **Send a pull request.**

### Guidelines

#### Git Commit Messages

- **Subject Line:** Limit to 72 characters and capitalize the first letter.
- **Tense:** Use the present tense (e.g., "Add feature" instead of "Added feature").
- **Formatting:** Separate the subject from the body with a blank line.
- **References:** Reference issues and pull requests in the body as needed.

#### Coding Style Guide

- **ESLint:** We follow ESLint rules based on Airbnb's JS style guide.
- **Additional Plugins:** Prettier and Jest plugins are used to maintain consistent code formatting and testing standards.
- **Compliance:** Ensure that your code adheres to these style guidelines before pushing changes.

---

## Architectural Components: Services, Controllers, and Routing Functions

### What is a Service?

In our backend application, a **service** is a module that encapsulates the business logic for a specific domain. For instance:

- **Payment Service:** Handles operations related to payment processing.
- **Streak Service:** Manages user streaks or engagement metrics.
- **AI Service:** Deals with functionalities that involve artificial intelligence.

Services are designed to be independent and modular so that each can operate on its own, focusing solely on its particular business logic without being entangled with how the logic is triggered or presented.

### What is a Controller?

A **controller** acts as the intermediary between the client and the business logic. Its primary responsibilities include:

- **Handling Requests:** Receiving HTTP requests from clients.
- **Processing Data:** Validating and processing input data.
- **Calling Services:** Delegating tasks to the appropriate service functions.
- **Sending Responses:** Returning the final result or response back to the client.

By keeping the controller separate from the service logic, the application remains modular, making it easier to manage and test.

### What are Routing Functions?

**Routing functions** are used to map HTTP endpoints (URLs) to specific controller functions. They serve the following roles:

- **Mapping:** Direct incoming HTTP requests (GET, POST, PUT, DELETE, etc.) to the correct controller functions.
- **Organization:** Keep the URL endpoints and HTTP methods clearly organized, ensuring that each request is handled by the correct controller.
- **Abstraction:** Allow developers to focus on business logic within services and controllers without worrying about the intricacies of HTTP handling.

### Summary of Architecture

- **Services** contain the core business logic.
- **Controllers** act as the entry point for HTTP requests and communicate with services.
- **Route functions** bind URL endpoints to the corresponding controller functions.

This separation of concerns results in a codebase that is clean, maintainable, and scalable.