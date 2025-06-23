# Auth Service

The **Auth Service** is responsible for authenticating users in the AIOutlet platform. It supports both traditional (email/password) and social logins (Google, Facebook, Twitter), and issues JWT tokens for secure access to other microservices.

## 🔧 Responsibilities

- Handle user login via local and social credentials
- Issue and validate JWTs
- Secure protected routes using middleware
- Integrate with the User Service to retrieve or create user profiles

## 📚 Documentation

- [Architecture Overview](./Architecture-Overview)
- [API Endpoints](./API-Endpoints)
- [Authentication Flows](./Authentication-Flows)
- [Project Structure](./Project-Structure)
- [Tech Stack & Dependencies](./Tech-Stack-and-Dependencies)
- [Planned Enhancements](./Planned-Enhancements)
