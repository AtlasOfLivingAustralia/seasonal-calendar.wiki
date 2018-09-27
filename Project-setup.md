1. Install java 1.8 if you don't already have it
1. Install postgres if you don't have it, version 10
1. Clone seasonal-calendar from GitHub
1. Create an IntelliJ project from existing source

**Run in local DEV environment**
1. Run profile-service
1. Create database using `createdb seasonal-calendars`
1. Run seasonal-calendar-api with `./gradlew run--args "server dev-config.yml"`, you may need to modify settings in `dev-config.yml` 
