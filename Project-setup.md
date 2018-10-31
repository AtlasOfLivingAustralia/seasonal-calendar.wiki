1. Install java 1.8 if you don't already have it
1. Install postgres if you don't have it, version 10
1. Clone seasonal-calendar from GitHub
1. Create an IntelliJ project from existing source

### Run applications in local DEV environment
**1. Run profile-service**

Run profile-service locally or modify `profileServiceBaseUrl` value in dev-config.yml to point to a dev instance.

**2. Run seasonal-calendar-api**
1. Create database using `createdb seasonal-calendars`
1. Create a local.properties file in your seasonal-calendar-api folder, with the contents:
```
flywayUrl=jdbc:postgresql:seasonal-calendars
flywayUsername=[username]
flywayPassword=[password]
flywayBaselineOnMigrate=false
flywayOutOfOrder=false
```
3. Run seasonal-calendar-api with `./gradlew run --args "server dev-config.yml"`, you may need to modify settings in `dev-config.yml` 

**3. Run seasonal-calendar-ui**

Change to seasonal-calendar-ui folder
1. nvm install --lts
1. nvm use --lts
1. npm install -g @angular/cli
1. npm install
1. ng serve
Note: you may need to edit `src/environments/environment.ts` to change the url for your seasonal-calendar-api