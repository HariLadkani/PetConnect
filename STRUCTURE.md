# Project Structure Guide

## Professional Software Engineering Directory Layout

```
PetConnect/
├── src/
│   ├── server/                 # Backend application
│   │   ├── index.js           # Server entry point
│   │   ├── config/            # Configuration files
│   │   │   └── config.js      # App configuration
│   │   ├── routes/            # API routes
│   │   │   ├── auth.js        # Authentication routes
│   │   │   ├── pets.js        # Pet routes
│   │   │   ├── chat.js        # Chat routes
│   │   │   ├── saved.js       # Saved items routes
│   │   │   ├── db.js          # Database routes
│   │   │   └── utils.js       # Route utilities
│   │   ├── middleware/        # Express middleware
│   │   │   ├── auth.js        # Authentication middleware
│   │   │   └── petAuth.js     # Pet-specific auth
│   │   ├── handlers/          # WebSocket & event handlers
│   │   │   ├── socket.js      # Socket.io setup
│   │   │   ├── register.js    # Socket registration
│   │   │   ├── privateMessage.js
│   │   │   ├── getHistory.js
│   │   │   └── disconnect.js
│   │   ├── services/          # Business logic
│   │   │   └── database.js    # Database service
│   │   └── utils/             # Utility functions
│   │
│   └── client/                # Frontend application
│       ├── pages/             # HTML pages
│       │   ├── index.html
│       │   ├── login.html
│       │   ├── signup.html
│       │   ├── chat.html
│       │   ├── map.html
│       │   └── pet.html
│       ├── styles/            # CSS files
│       │   └── main.css
│       ├── assets/            # Images, fonts, vendor libs
│       │   ├── axios.min.js
│       │   ├── leaflet/
│       │   └── images/
│       ├── utils/             # Frontend utilities
│       ├── index.js           # Main app logic
│       ├── login.js           # Login logic
│       ├── signup.js          # Signup logic
│       ├── chat.js            # Chat logic
│       ├── map.js             # Map logic
│       ├── pet.js             # Pet logic
│       └── logout.js          # Logout logic
│
├── public/                    # Static files served by Express
├── database/                  # Database files
│   └── create_users_table.sql # SQL migrations
├── tests/                     # Test files
│   └── db-connection.test.js  # Database connection tests
├── docs/                      # Documentation
│   └── architecture.md        # Project architecture
├── logs/                      # Application logs
├── .env.example               # Environment template
├── .gitignore                 # Git ignore rules
├── package.json               # NPM dependencies
└── README.md                  # Project documentation
```

## Directory Purpose Guide

### `/src/server`
- **config/**: Centralized configuration management
- **routes/**: API endpoint definitions
- **middleware/**: Request processing functions
- **handlers/**: Event handlers (WebSocket, database events)
- **services/**: Business logic and data operations
- **utils/**: Shared utility functions

### `/src/client`
- **pages/**: HTML templates
- **styles/**: CSS stylesheets
- **assets/**: Third-party libraries and images
- **utils/**: Frontend helper functions

### `/database`
- SQL migrations and schema definitions
- Database setup scripts

### `/tests`
- Unit tests
- Integration tests
- End-to-end tests

### `/docs`
- API documentation
- Architecture diagrams
- Setup instructions

## Best Practices Applied

1. **Separation of Concerns**: Backend and frontend separated
2. **Modular Routes**: Each route has its own file
3. **Middleware Organization**: All middleware in dedicated folder
4. **Service Layer**: Business logic separated from routes
5. **Configuration**: Centralized config management
6. **Documentation**: Dedicated docs folder
7. **Testing**: Separate test directory
8. **Logging**: Dedicated logs folder
9. **Static Files**: Clear public folder for serving
10. **Version Control**: Proper .gitignore rules
