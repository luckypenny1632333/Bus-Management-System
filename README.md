# Bus Management System

## Introduction
A comprehensive web-based bus management system built with Node.js, Express, and MySQL. This system provides a systematic approach towards the management of buses, passengers, conductors, drivers, and ticket transactions.

The Bus Management System allows administrators to access all information and perform CRUD operations on all entities. It enables conductors to manage their assigned drivers and passenger lists, while passengers can update or cancel their tickets.

## Features

### Core Entities
- **Drivers**: Manage driver information and assignments
- **Conductors**: Handle conductor data and driver assignments
- **Buses**: Track bus information, capacity, routes, and conductor assignments
- **Passengers**: Manage passenger records and ticket bookings
- **Transactions**: Handle ticket bookings, cancellations, and transaction history

### Key Functionality
- Complete CRUD operations for all entities
- Search and filter capabilities
- Real-time database connectivity
- Responsive web interface
- Transaction management with unique ticket IDs
- Route management (from/to destinations)
- Capacity tracking and reservation management

## Technology Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MySQL** - Database management
- **EJS** - Template engine
- **Body-parser** - Request parsing
- **Method-override** - HTTP method support

### Frontend
- **EJS Templates** - Server-side rendering
- **Express EJS Layouts** - Template layouts
- **CSS** - Styling and responsive design

### Database
- **MySQL** - Primary database
- **Remote MySQL** - Cloud database hosting
- **Connection pooling** - Database connection management

## Project Structure

```
Bus-Management-System/
├── database/
│   └── index.js          # Database connection configuration
├── routes/
│   ├── drivers.js        # Driver management routes
│   ├── conductors.js     # Conductor management routes
│   ├── buses.js          # Bus management routes
│   ├── passanger.js      # Passenger management routes
│   ├── transact.js       # Transaction management routes
│   └── login.js          # Authentication routes
├── views/
│   ├── drivers/          # Driver-related templates
│   ├── conductors/       # Conductor-related templates
│   ├── buses/            # Bus-related templates
│   ├── passangers/       # Passenger-related templates
│   ├── transacts/        # Transaction-related templates
│   ├── login/            # Authentication templates
│   ├── layouts/          # Template layouts
│   └── partials/         # Reusable template components
├── public/               # Static assets (CSS, images, JS)
├── server.js             # Main application entry point
├── package.json          # Dependencies and scripts
└── DataBase_structure.md # Database schema documentation
```

## Database Schema

The system uses a relational database with the following main tables:

- **driver** - Driver information (ID, name)
- **conductor** - Conductor information (ID, name, driver assignment)
- **bus** - Bus details (ID, name, conductor, capacity, reserved seats, route)
- **passanger** - Passenger information (ID, name)
- **transact** - Transaction records (ID, ticket ID, passenger, bus, ticket count, timestamp)

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MySQL database
- npm or yarn package manager

### Environment Variables
Create a `.env` file in the root directory with the following variables:
```
DATABASE_USER=your_database_username
DATABASE_PASSWORD=your_database_password
PORT=3001
```

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Bus-Management-System
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up the database**
   - Create a MySQL database named `busmanagement`
   - Run the SQL scripts from `DataBase_structure.md` to create tables

4. **Configure environment variables**
   - Update `.env` file with your database credentials

5. **Start the application**
   ```bash
   # Development mode
   npm run devStart
   
   # Production mode
   npm start
   ```

6. **Access the application**
   - Open your browser and navigate to `http://localhost:3001`

## Usage

### Admin Portal
- Access the admin login at `/login/admin`
- Manage all system entities (drivers, conductors, buses, passengers, transactions)
- View and modify system data
- Monitor transaction history

### Key Operations
- **Driver Management**: Add, edit, delete, and search drivers
- **Conductor Management**: Manage conductors and their driver assignments
- **Bus Management**: Track bus information, capacity, and routes
- **Passenger Management**: Handle passenger records and bookings
- **Transaction Management**: Process ticket bookings and cancellations

## API Endpoints

### Drivers
- `GET /drivers` - List all drivers
- `GET /drivers/add` - Add driver form
- `POST /drivers/add` - Create new driver
- `GET /drivers/:id` - View driver details
- `GET /drivers/:id/edit` - Edit driver form
- `PUT /drivers/:id` - Update driver
- `DELETE /drivers/:id` - Delete driver

### Buses
- `GET /buses` - List all buses
- `GET /buses/add` - Add bus form
- `POST /buses/add` - Create new bus
- `GET /buses/:id` - View bus details
- `GET /buses/:id/edit` - Edit bus form
- `PUT /buses/:id` - Update bus
- `DELETE /buses/:id` - Delete bus

### Similar patterns for conductors, passengers, and transactions

## Development

### Scripts
- `npm start` - Start the application in production mode
- `npm run devStart` - Start with nodemon for development
- `npm test` - Run tests (currently not implemented)

### Database Connection
The application uses a remote MySQL database with automatic connection pooling and health checks every 5 seconds.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the ISC License.

## Support

For support and questions, please refer to the project documentation or create an issue in the repository.

