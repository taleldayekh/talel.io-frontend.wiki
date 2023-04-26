# Authentication Context

# Admin Authentication

## Authentication Flows

```mermaid
sequenceDiagram
    autonumber
    actor Talel
    Talel->>Login View: https://www.talel.io/login <br/> Failed automated access token refresh
    Login View->>+useAuth Hook: useEffect
    useAuth Hook-->useAuth Hook: refreshAccessToken()
    useAuth Hook-->>-Login View: Could not refresh access token and authenticate user
    Talel->>Login View: https://www.talel.io/login <br/> Successful automated access token refresh
    Login View->>useAuth Hook: useEffect
    useAuth Hook-->useAuth Hook: refreshAccessToken()
    Login View->>Admin View: Redirect to admin view.
    Talel->>Login View: https://www.talel.io/login <br/> Successful login
    Login View->>useAuth Hook: Login credentials
    useAuth Hook-->useAuth Hook: login()
    Login View->>Admin View: Redirect to admin view
```

### Failed Automated Access Token Refresh

1. User visits login view.
2. useEffect calls method in useAuth.
3. Refreshing access token and authenticating user.
4. Authentication failed, user stays on login view.

### Successful Automated Access Token Refresh

5. User visits login view.
6. useEffect calls method in useAuth.
7. Refreshing access token and authenticating user.
8. Authentication successful, user redirected to admin view.

### Successful Login

9. User visits login view.
10. User provides login credentials.
11. Authenticating user.
12. Authentication successful, user redirected to admin view.

## Protected Components

The React Higher-Order Components (HOCs) pattern is utilized for protecting admin only components from general access. In principal, it works by passing the protected component as an argument to the HOC which in turn extends the protected component with authentication logic.

```JSX
// HOC with authentication logic
const withRouteGuard = (ProtectedComponent) => (props) => {
  // Authentication logic
  return <ProtectedComponent {...props}/>
}

const adminComponent = (props) => {
  return <h1>Content Not Meant for General Access</h1>
}

export default protectedRoute = withRouteGuard(adminComponent)
```

> ⚠️ Components intended to be accessed only by authorized users needs to be passed as an argument to the [`withRouteGuard`](https://github.com/taleldayekh/talel.io-frontend/blob/develop/HOCs/withRouteGuard.tsx) HOC. This concerns all components for the admin routes in the app pages directory.
