These documents are outdated.

***


### **Frontend State Management**

All auth state is managed through React Context. This keeps user data and authentication status available throughout the app without prop having to pass props over and over and over.

AuthContext holds and updates:
- user
- token
- isLoading
- functions

Any component wrapped inside **AuthProvider** can access this data through the useAuth hook.

#### **How It Works:**

When the app mounts(loads) for the first time(in a session), AuthContext checks sessionStorage for a saved token and user. If found, it restores the auth state.

Components can call useAuth() to get the current user and token. Because of this, when login or logout happens, all components get the updated state automatically.

#### **Using It in Components:**

```
import { useAuth } from '@/lib/hooks/useAuth';

export function Dashboard() 
{
  const { user, token, isLoading } = useAuth();
  
  if (isLoading) return <div>Loading...</div>;
  if (!user) return <div>Please log in</div>;
  
  return (<div>Welcome {user.full_name}</div>);
}
```

**Storing Data:**

Token and user object are both stored in sessionStorage. Because of this, data persists on page refresh but will still clear when the browser tab closes.



#### **Making API Calls:**

Use the apiClient wrapper to make requests. It automatically adds the token to headers and handles 401 errors:

```
import { apiClient } from '@/lib/api';

// GET request
const data = await apiClient('/accounts', {
  method: 'GET'
});

// POST request
const result = await apiClient('/auth/register', {
  method: 'POST',
  body: { email: 'user@example.com', password: 'pass123' }
});
```

apiClient also clears the session and redirects to login if the token expires.

#### **Protected vs Public Pages:**

Public pages can be accessed by anyone without logging in. For example: /login, /register, soon-to-be /splash.

Protected pages require the user to be logged in. If someone tries to access without a token, apiClient will redirect them to login:

```
import { useAuth } from '@/lib/hooks/useAuth';
import { useRouter } from 'next/navigation';

export default function Dashboard() 
{
  const { user, isLoading } = useAuth();
  const router = useRouter();

  if (isLoading) return <div>Loading...</div>;
  
  if (!user) 
  {
    router.push('/login');
    return null;
  }

  return (<div>Welcome {user.full_name}</div>);
}
```

#### **Key Files:**

- **AuthContext:** frontend/context/AuthContext.tsx
- **useAuth** hook: frontend/lib/hooks/useAuth.ts
- **apiClient** wrapper: frontend/lib/api.ts

***
