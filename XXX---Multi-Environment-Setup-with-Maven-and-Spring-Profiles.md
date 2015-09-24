We'd like to have 3 different environments:

- development - for running the application locally
- test - to automatically run all unit, integration and feature tests
- production - for running the application in production

Each of these environments might need to have slightly different configurations. For example, if we might want to protect part of our site with a username and password. This is important for our production environment but will complicate testing locally. 

We'd also like to have default Maven goals for each environment. Development and Production should start the web application. Test sho

To accomplish this we need to leverage profiles. Maven and Spring both have the concept of profiles but they aren't related unless we relate themselves

Maven profiles allow you to customize your build process. For example you might want to minify your Javascript in Production for performance reasons but doing it in development makes debugging more difficult. 

- Create development Maven profile
- Set default goal to spring-boot:run
- Set spring.profiles.active to development
- Create application-development.properties
- Create test Maven profile
- Set default goal to verify?
- Set spring.profiles.active to test
- Create application-test.properties
- Create production Maven profile
- Set default goal to spring-boot:run
- Set spring.profiles.active to production
- Create application-production.properties