# pop-twitter
Simple Java Impl

## Components

- [pop-twitter/](pop-twitter/): Spring Boot backend with user, post and feed controllers. From that directory run `./gradlew bootRun` or `gradlew.bat bootRun` on Windows. Review its local application configuration for database settings.
- [pop-twitter-app/](pop-twitter-app/): Angular client with login, feed, user posts and create-post views. From that directory install dependencies (`npm ci`) and start the development server (`npm start`). The backend must run separately for API operations.
