# express-start framework
This tutorial will explain how to develop a simple application as a REST API service. Before going further, we have to understand that this framework divides the whole application into three layers, which are `services`, `controllers`, and `interfaces`.

## Application core
    .
    ├─ src                         # Source files
    |   ├─ main                    # Main application
    |   |   |─ application         # Application core
    |   |   |   |─ controllers     # Application controllers
    |   |   |   |─ services        # Application services
    .   .   .   .
    |   |   |─ protocols           # Protocol-based interface to application core
    |   |   |   |─ express         # Express protocol
    |   |   |   └─ ...             # Any compatible protocols (depends on requirements)

Service layer of the framework should consist of generic operation, such as CRUD and transaction database, with all query and data defined as the function parameters. Meanwhile, the controller layer of the framework should consist of functions with a specific operation. Every logic of data operation should be defined completely in the controller function so that whenever all operation requirements are fulfilled, data operation can be done by calling service layer function. The interface layer serves as the data filter and transformation from any specific protocol data to the controller layer, and return the response via the protocol itself.

## Endpoint routing
    .
    ├─ src                         # Source files
    |   ├─ main                    # Main application
    |   |   |─ application         # Application core
    .   .   .   .
    |   |   |─ protocols           # Protocol-based interface to application core
    |   |   |   |─ express         # Express protocol
    |   |   |   |   |─ interfaces  # Express interface
    |   |   |   |   |─ routers     # Express routers
    .   .   .   .   .

All routing configurations are located in `src/main/protocols/express` directory. This directory consists of interface and router folder, which `src/main/protocols/express/routers` folder contains endpoint configuration files, and `src/main/protocols/express/interfaces` folder contains collection of data transformation and filtering functions.

## Express (or other servers) initialization
    .
    ├─ src                         # Source files
    |   ├─ main                    # Main application
    |   |   |─ application         # Application core
    .   .   .   .
    |   |   |─ system              # Protocol-based interface to application core
    |   |   |   |─ express         # Express system configuration
    .   .   .   .   .
The configuration for express server and routings can be found in `src/main/system/express` directory. The `server.js` file in `src/main/system/express` directory is invoked when the main program (`src/index.js`) is running.

## Example flow
See the `src/main/protocols/express/routers/index.js`, `src/main/protocols/express/interfaces/WelcomeInterface.js`, `src/main/application/controllers/WelcomeController.js`, `src/main/application/services/WelcomeService.js` files. Those configurations would result in endpoint with method `GET`, and url `localhost:3000/`. The response is an object with message "Welcome!".