# How To Setup and Use Coursify:
### To install client app:
- Go to [releases folder](https://git.uwaterloo.ca/i29gill/cs346/-/tree/main/releases?ref_type=heads) and find the latest version that is aligned with the [release notes](https://git.uwaterloo.ca/i29gill/cs346/-/wikis/Release-Notes). Then, choose between default packaged app (Uses cloud microservce) or the backup packaged app (Uses local server).
  - DEFAULT: Version requires the microservice to be running on Heroku (By default this is up and running)
    - If Cloud server is down or requires a restart for marking, reach out to Paul Oh (pg2oh@uwaterloo.ca).
  - BACKUP: Version requires local server to be running (Mentioned below)
- DMG(Mac) or MSI(Windows) run the respective executable to install the app.

### To run local server (In case server is down):
- Open and run Gradle coursify-project -> Tasks -> build -> build
- Open and run Gradle coursify-project -> KtorJwtAuth -> Tasks -> application -> run

### How To Use Coursify:
Users will be prompted with a login page and can login or create a new user. To learn how to use the app, users can follow the help dialog found in the app by clicking the sidebar -> settings button -> help window as shown below.
![Pasted_Graphic](uploads/f034e8ca15aee1863d1752a3b4a29aa9/Pasted_Graphic.png)