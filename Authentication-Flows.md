# Authentication Flows

## Local Auth (Email/Password)

1. User sends POST `/auth/login`
2. Auth Service validates credentials
3. JWT issued if valid

## Social Auth (OAuth)

1. User initiates OAuth via `/auth/{provider}`
2. Redirect to provider's consent screen
3. On callback, token exchanged and user info retrieved
4. User profile created or updated via User Service
5. JWT issued for session

## JWT Validation

- JWT is issued and signed in Auth Service
- All protected routes validate token via middleware
- Can be offloaded to API Gateway for global enforcement
