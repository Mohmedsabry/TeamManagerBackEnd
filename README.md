# Team Manager server

The Ktor server for the [Team Manager](https://github.com/Mohmedsabry/TeamManger) Android app.

## What it does

- Accounts, with passwords hashed by BCrypt
- Password reset with a code sent by email
- Teams, members, join requests, tasks and notifications
- Live chat over WebSocket

## Built with

Kotlin, Ktor (Netty), Koin, MySQL with Ktorm, MongoDB with KMongo, BCrypt, JavaMail

## Run it

You need MySQL with a database named `team_manager`, and MongoDB, both running on your computer.

Password reset emails need two environment variables:

| Name | Value |
|---|---|
| `MAIL_USERNAME` | The Gmail address that sends the codes |
| `MAIL_PASSWORD` | A Gmail app password for that address |

Then start the server:

```
./gradlew run
```

It runs on port 8080.

## Note

This is a learning project for local use. It is not ready for production.
