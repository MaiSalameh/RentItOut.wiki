Welcome to the RentItOut wiki!

# **Introduction**
RentItOut was developed with a strong emphasis on creating a well-structured, maintainable, and scalable application by utilizing the Model-View-Controller (MVC) architecture. Leveraging the MVC pattern ensures a clear separation of concerns, facilitating easier maintenance and future scalability. The system is designed to manage all aspects of item rental and delivery, employing RESTful APIs for seamless client-server communication and adhering to web standards for effortless integration with external services.

To enhance functionality and provide a dynamic user experience, RentItOut integrates external APIs, such as fetching nearby pickup locations, enabling users to interact with location-based services seamlessly.

For database management, the project combines the strengths of Sequelize ORM—allowing straightforward model definitions and associations—with the flexibility of raw SQL queries. This approach offers both ease of use and precise control over data handling, ensuring high performance where needed. This documentation provides an in-depth look into the project structure, design decisions, and how Sequelize and SQL are utilized to maintain an optimized, robust codebase.

#  Project Structure

![image](https://github.com/user-attachments/assets/ba2790ea-8d26-4fd0-8f75-ce806665a619)

The RentItOut project is organized into a modular file structure to ensure clarity, maintainability, and scalability. Below is an overview of the main directories and files:

•	controllers/: This folder contains all the controllers for handling the application's business logic. Each controller is responsible for a specific set of functionalities, such as managing items, handling deliveries, or processing rentals.

•	db_associations/: Defines associations and relationships between different models. This helps in establishing clear connections among various data entities, enhancing the consistency and integrity of data operations.
•	middleware/: Contains middleware functions used for request validation, authentication, and other preprocessing tasks to ensure data integrity and security throughout the application.

•	models/: Holds the Sequelize models and raw SQL queries that define the application's database schema. This setup combines ORM and raw SQL for optimized data handling, allowing both easy model management and performance-oriented custom queries.

•	routers/: This directory contains route definitions that map HTTP requests to their corresponding controller functions. By organizing routes here, we ensure that API endpoints are structured, organized, and easy to expand.

•	utils/: A utility folder for helper functions and modules that support various parts of the application, reducing redundancy and improving code reuse.

•	.env: Environment configuration file used to store sensitive information and environment-specific settings, such as API keys and database credentials. This file is excluded from version control for security.

•	.gitignore: Specifies files and directories to be ignored by Git, including node_modules, .env, and other unnecessary files.

•	app.js: The main entry point of the application, where the Express server is set up, middleware is applied, and routes are initialized.

•	package.json and package-lock.json: These files define the project’s dependencies, scripts, and metadata, ensuring consistent development and deployment environments.

This structure facilitates a clean, organized, and scalable codebase, supporting both ease of development and future expansion of RentItOut.

# Database Design
![image](https://scontent.fjrs2-2.fna.fbcdn.net/v/t1.15752-9/462562006_876492844594278_1163457507881196526_n.png?_nc_cat=106&ccb=1-7&_nc_sid=9f807c&_nc_ohc=qOQOiWkTVoUQ7kNvgFcL-Me&_nc_zt=23&_nc_ht=scontent.fjrs2-2.fna&oh=03_Q7cD1QEtUpAr04M0IzUEqqoOdk9F26_H5_rV4btRf1K01k_Aqg&oe=6755507B)