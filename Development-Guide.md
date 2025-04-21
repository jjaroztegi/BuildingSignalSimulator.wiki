# Development Guide

🇪🇸 [Ver en español](Development-Guide.es)

## Development Environment Setup

### Prerequisites

1. **Java Development Kit**

    - Version: JDK 1.8.0_131
    - Set JAVA_HOME environment variable
    - Add Java bin directory to PATH

2. **Apache Tomcat**

    - Version: 9.0.89
    - Configure Tomcat environment variables
    - Set up deployment directory

3. **Database**

    - MS Access database
    - JDBC drivers
    - Database management tools

4. **IDE Recommendations**
    - Eclipse
    - IntelliJ IDEA
    - Visual Studio Code with Java extensions

### Repository Setup

1. **Clone Repository**

    ```bash
    git clone https://github.com/jjaroztegi/BuildingSignalSimulator.git
    cd BuildingSignalSimulator
    ```

2. **Project Structure**
    ```
    BuildingSignalSimulator/
    ├── src/                    # Java source files
    ├── webapp/                 # Web application files
    ├── database/              # Database files
    ├── doc/                   # Documentation
    ├── lib/                   # Dependencies
    ├── tools/                 # Build tools
    └── tests/                 # Test files
    ```

## Build Process

### Manual Build (Windows University Environment)

1. **Using build_uni.bat**

    ```batch
    build_uni.bat
    ```

    This script:

    - Sets environment variables
    - Compiles Java files
    - Deploys to Tomcat

2. **Manual Steps if Needed**

    ```batch
    # Compile Java files
    javac -cp "lib/*" src/com/signalapp/**/*.java

    # Create WAR file
    jar -cvf BuildingSignalSimulator.war .

    # Deploy to Tomcat
    copy BuildingSignalSimulator.war %TOMCAT_HOME%/webapps/
    ```

### Manual Build (Linux/Mac)

1. **Using build.sh**

    ```bash
    chmod +x build.sh
    ./build.sh
    ```

2. **Manual Steps if Needed**

    ```bash
    # Compile Java files
    javac -cp "lib/*" src/com/signalapp/**/*.java

    # Create WAR file
    jar -cvf BuildingSignalSimulator.war .

    # Deploy to Tomcat
    cp BuildingSignalSimulator.war $TOMCAT_HOME/webapps/
    ```

### Docker Build

1. **Build Image**

    ```bash
    docker build -t building-signal-simulator .
    ```

2. **Run Container**
    ```bash
    docker compose up -d
    ```

## Testing

### Unit Tests

1. **Java Tests**

    ```bash
    # Run all tests
    java -cp "lib/*:test" org.junit.runner.JUnitCore com.signalapp.tests.AllTests

    # Run specific test
    java -cp "lib/*:test" org.junit.runner.JUnitCore com.signalapp.tests.ComponentTest
    ```

2. **Test Categories**
    - Component Tests
    - Signal Calculation Tests
    - Database Tests
    - Integration Tests

### Manual Testing

1. **Frontend Testing**

    - Test all UI components
    - Verify responsive design
    - Check theme switching
    - Validate form inputs

2. **Backend Testing**

    - Test API endpoints
    - Verify database operations
    - Check error handling
    - Validate calculations

3. **Integration Testing**
    - End-to-end workflows
    - Component interactions
    - Data persistence
    - Error scenarios

## Development Workflow

### 1. Code Style

#### Java Code Style

-   Use camelCase for methods and variables
-   Use PascalCase for class names
-   Follow Java naming conventions
-   Include JavaDoc comments

Example:

```java
/**
 * Calculates signal level for a specific floor.
 *
 * @param floor Floor number
 * @param components List of components
 * @return Calculated signal level
 */
public double calculateSignalLevel(int floor, List<Component> components) {
    // Implementation
}
```

#### JavaScript Code Style

-   Use ES6+ features
-   Follow modular design
-   Use consistent naming
-   Add JSDoc comments

Example:

```javascript
/**
 * Updates signal level display for a floor
 * @param {number} floor - Floor number
 * @param {number} level - Signal level
 */
function updateSignalLevel(floor, level) {
    // Implementation
}
```

### 2. Version Control

#### Branch Strategy

-   main: Production code
-   develop: Development code
-   feature/\*: New features
-   bugfix/\*: Bug fixes
-   release/\*: Release preparation

#### Commit Messages

```
type(scope): description

[optional body]

[optional footer]
```

Types:

-   feat: New feature
-   fix: Bug fix
-   docs: Documentation
-   style: Formatting
-   refactor: Code restructuring
-   test: Adding tests
-   chore: Maintenance

### 3. Documentation

#### Code Documentation

-   Add method documentation
-   Include usage examples
-   Document complex algorithms
-   Explain business logic

#### Wiki Updates

-   Keep documentation current
-   Add new features
-   Update examples
-   Include troubleshooting

### 4. Database Changes

1. **Schema Updates**

    - Create update scripts
    - Test migrations
    - Backup data
    - Document changes

2. **Data Management**
    - Maintain test data
    - Create seed data
    - Handle migrations
    - Validate integrity

## Deployment

### 1. Manual Deployment

1. **Preparation**

    - Build application
    - Run tests
    - Update documentation
    - Check dependencies

2. **Deployment Steps**

    ```bash
    # Build WAR file
    ./build.sh

    # Deploy to Tomcat
    cp BuildingSignalSimulator.war $TOMCAT_HOME/webapps/

    # Restart Tomcat
    $TOMCAT_HOME/bin/shutdown.sh
    $TOMCAT_HOME/bin/startup.sh
    ```

### 2. Docker Deployment

1. **Build and Deploy**

    ```bash
    # Build image
    docker build -t building-signal-simulator .

    # Run container
    docker compose up -d
    ```

2. **Monitoring**
    - Check logs
    - Monitor resources
    - Verify functionality
    - Test endpoints

## Troubleshooting

### Common Issues

1. **Build Failures**

    - Check Java version
    - Verify dependencies
    - Check compilation errors
    - Review build logs

2. **Database Issues**

    - Check connection
    - Verify credentials
    - Test queries
    - Check permissions

3. **Deployment Problems**
    - Check server status
    - Review logs
    - Verify configurations
    - Test connectivity

### Debug Tools

1. **Java Debugging**

    - IDE debugger
    - Log statements
    - JVM tools
    - Stack traces

2. **Frontend Debugging**
    - Browser DevTools
    - Console logs
    - Network monitor
    - Performance tools

## Best Practices

1. **Code Quality**

    - Write clean code
    - Add unit tests
    - Document changes
    - Review code

2. **Security**

    - Validate input
    - Sanitize data
    - Use prepared statements
    - Handle errors

3. **Performance**

    - Optimize queries
    - Cache data
    - Minimize requests
    - Profile code

4. **Maintenance**
    - Regular updates
    - Code cleanup
    - Documentation
    - Testing
