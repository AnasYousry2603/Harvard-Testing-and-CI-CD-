# Testing & CI/CD Project

A comprehensive learning project demonstrating various testing methodologies including unit testing, integration testing with Django, and end-to-end browser testing with Selenium.

## Project Overview

This project contains multiple testing examples and two Django airline applications showcasing:
- **Unit Testing**: Basic assertion and function testing
- **Django Testing**: Application testing with models, views, and database interactions
- **Selenium Testing**: End-to-end browser automation and UI testing
- **Containerization**: Docker setup for consistent environments

## Project Structure

```
Testing_CI_CD/
├── assert0.py              # Basic assertion examples
├── assert1.py              # Advanced assertion examples
├── prime.py                # Prime number function for testing
├── tests0.py               # Unit tests for prime function
├── tests0.sh               # Shell script for running tests
│
├── airline0/               # Django airline app (basic setup)
│   ├── db.sqlite3
│   ├── manage.py
│   ├── airline/            # Main Django project
│   ├── flights/            # Flights app (models, views, templates)
│   └── users/              # Users app (authentication, models)
│
├── airline1/               # Django airline app (with Docker)
│   ├── Dockerfile          # Docker configuration
│   ├── docker-compose.yml  # Docker Compose setup
│   ├── requirements.txt    # Python dependencies
│   ├── db.sqlite3
│   ├── manage.py
│   ├── airline/            # Main Django project
│   ├── flights/            # Flights app
│   └── users/              # Users app
│
└── Selenium/               # End-to-end browser testing
    ├── counter.html        # Test HTML page
    └── tests.py            # Selenium test suite
```

## Components

### Basic Testing (Root Level)
- **prime.py**: Utility function to check if a number is prime
- **tests0.py**: Unit tests for the prime function
- **assert0.py, assert1.py**: Assertion examples and testing patterns

### Django Airline Applications

#### airline0/
Basic Django setup with:
- **Flights App**: Manage flight information
- **Users App**: User authentication and profiles
- SQLite database for data persistence
- HTML templates for flights and user pages

#### airline1/
Production-ready setup with:
- Docker containerization
- Docker Compose for environment orchestration
- PostgreSQL support (via psycopg2)
- Same apps and functionality as airline0


### Selenium Testing
End-to-end browser testing with:
- **counter.html**: A simple counter web application
- **tests.py**: Selenium tests that:
  - Verify page title
  - Test increase button functionality
  - Test decrease button functionality


## Django Applications Details

### Flights App
- **Models**: Flight, Passenger
- **Views**: Index (list flights), Flight detail view
- **URLs**: Flight listing and detail routes
- **Templates**: index.html, flight.html

### Users App
- **Models**: User profiles
- **Views**: User registration, login, user profile
- **URLs**: User authentication routes
- **Templates**: login.html, user.html, layout.html

## Docker Configuration (airline1)

The `Dockerfile` sets up a containerized Django environment with:
- Python dependencies from requirements.txt
- Port 8000 exposed for the Django application
- Proper working directory configuration

The `docker-compose.yml` includes:
- Web service running the Django application
- Database service (can be configured for PostgreSQL)
- Volume mounting for code persistence
- Port mapping and environment variables

## Testing Best Practices

1. **Unit Tests**: Keep tests small and focused on single functions
2. **Django Tests**: Test models, views, and URLs separately
3. **Integration Tests**: Test multiple components working together
4. **Selenium Tests**: Test user workflows and UI interactions
5. **Continuous Integration**: Automate test runs on code commits

## Dependencies

### Testing
- Selenium (for browser testing)
- unittest (Python standard library)

### Database
- SQLite (default, included)
- PostgreSQL (via psycopg2)

## File Descriptions

| File | Purpose |
|------|---------|
| `assert0.py` | Basic assertion and testing patterns |
| `assert1.py` | Advanced assertion examples |
| `prime.py` | Prime number checking utility |
| `tests0.py` | Unit tests for prime function |
| `tests0.sh` | Shell script runner for tests |
| `airline0/` | Django app - basic setup |
| `airline1/` | Django app - Docker enabled |
| `Selenium/tests.py` | Selenium browser automation tests |

## Notes

- **airline0** and **airline1** have similar structures but different configurations (airline1 includes Docker support)
- Both airline apps share the same migrations and models
- Selenium tests require a WebDriver (ChromeDriver) to be installed and available
- Django migrations are included for both apps
- The counter.html is a simple demo page for Selenium testing