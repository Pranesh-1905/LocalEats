# LocalEats Backend

LocalEats is a FastAPI backend for a food delivery app. I kept the code split by feature so the project stays easy to read and easy to grow later.

The app starts from `app/main.py`. That file should create the FastAPI app and connect all the feature routes. From there, each feature folder handles one part of the product. `User/` is for signup, login, profile, and role access. `Restaurant/` is for adding, updating, and deleting restaurants. `Menu/` is for menu items and categories. `Order/` is for placing orders, updating them, cancelling them, and tracking the order status. `Payment/` is for payment logic and gateway handling. `RealtimeNotification/` is for live status updates and socket-based notifications. `DB/DbConnect.py` is the place for database session creation and deletion. `utils/` is for helper code that can be shared across all the features (userService,restaurant service ....).
    
The usual flow is simple. A request comes into the controller file inside the feature folder, like `UserController.py` or `OrderController.py`. The controller takes the request and passes the work to the service. The service file contains the main business logic like adding a user deleting the user and filtering users ect... If data needs to be saved or fetched, the service talks to the model and the database layer. The schema file handles request and response validation in swagger UI. For payments, For live updates, the notification layer is connected through the Scoket.py file. and it is conned to the conneroller for live updates

The current repo is set up with deployment in mind, so files like `requirements.txt`, `Dockerfile`, and `app/main.py` are kept as the base setup for the app. 

