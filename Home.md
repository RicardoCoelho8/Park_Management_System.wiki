# Park Management System
## Overview
This repository hosts the Park Management System, a comprehensive solution developed as part of the Software development Laboratory (LABDSOF) in our Master’s Degree program at Instituto Superior de Engenharia do Porto (ISEP). This system is designed to provide an improved customer experience for registered users. The system focuses on known customers and learns from their habits to offer them better service every day. Customers who are registered can avoid the hassle of collecting, paying for, and presenting tickets at the exit. The customers just approach the park entrance and enter the park. Likewise, they just approach the exit and leave the park. For each parking visit the customer will receive PARKY “coins” which can be redeemed to pay future parking visits.


## Team Members
Special thanks to all the team members whose dedication and expertise were crucial to the development of this system:

* Member 1: Daniel Carvalho
* Member 2: Ivo Castro
* Member 3: Nuno Rocha
* Member 4: Ricardo Coelho
* Member 5: Rui Soares

## Documentation
For more information on Park Management System, please refer to our comprehensive documentation included in this repository.

## How to Use and Clone the System
### Prerequisites
Before you begin, ensure you have the following installed:

Git
* Docker (for running microservices)
* Node.js and npm (for the React frontend)
* Java (for springboot microservices)

### Cloning the Repository
`git clone https://github.com/RicardoCoelho8/Park_Management_System.git`

### Navigate to the cloned directory:
`cd ../Park_Management_System`

### Run the Setup and start script for microservices
`SetupAndStart.bat` or `SetupAndStart.sh` (linux users)

### Run the frontend app
`cd FrontOffice` (navigate to frontend dir)  
`npm install` (install dependencies)    
`npm start`  (start the app)   

### Using the System
- **Registered Users:** Log in with your credentials to access the system.
- **New Users:** Sign up to create an account and start using the parking services.
- **Pre-Registered Test Users (Username : Password):**
  1. **Park Manager:** parkmanager@isep.ipp.pt : 123PasswordX#
  2. **Customer Manager:** customermanager@isep.ipp.pt : 123PasswordX#
  3. **User:** leoKim@isep.ipp.pt : 123PasswordX#
  4. **User:** mayaGupta@isep.ipp.pt : 123PasswordX#
  5. **User:** ruiSoares@isep.ipp.pt : 123PasswordX#

**Note:** The frontend app interface is optimized for specific devices: the Customer and Park Manager screens are designed for a tablet view, while the User screen is tailored for mobile devices. For the best user experience, we recommend adjusting your browser window size or using the browser's DevTools to simulate a tablet or mobile screen when accessing these different sections of the application.

## Sprint Documentation

[Sprint A](./Sprint%20A)

[Sprint B](./Sprint%20B)

[Sprint C](./Sprint%20C)