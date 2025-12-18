# Complete Setup Tutorial: React + Django with Session Authentication & CSRF Protection
**Date**: 2025-01-27  
**Created By**: Senior Developer Agent & Librarian Agent  
**Purpose**: Step-by-step guide for setting up a new React + Django web application with secure session-based authentication

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Project Structure](#project-structure)
3. [Part 1: Django Backend Setup](#part-1-django-backend-setup)
4. [Part 2: Authentication Setup](#part-2-authentication-setup)
5. [Part 3: React Frontend Setup](#part-3-react-frontend-setup)
6. [Part 4: API Client Configuration](#part-4-api-client-configuration)
7. [Part 5: CORS & Security Configuration](#part-5-cors--security-configuration)
8. [Part 6: Testing the Setup](#part-6-testing-the-setup)
9. [Part 7: Common Issues & Troubleshooting](#part-7-common-issues--troubleshooting)
10. [Part 8: Production Considerations](#part-8-production-considerations)

---

## Prerequisites

Before starting, ensure you have the following installed:

- **Python 3.11+** (verify with `python3 --version`)
- **Node.js 18+** (verify with `node --version`)
- **npm 9+** (verify with `npm --version`)
- **PostgreSQL 14+** (optional, can use SQLite for development)
- **pip** (Python package manager)

---

## Project Structure

We'll create a project with the following structure:

```
my-app/
├── backend/              # Django project
│   ├── myapp/           # Django project directory
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── accounts/        # Authentication app
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│   ├── manage.py
│   └── requirements.txt
└── frontend/            # React app
    ├── src/
    │   ├── services/
    │   │   ├── api.ts
    │   │   └── auth.ts
    │   ├── contexts/
    │   │   └── AuthContext.tsx
    │   ├── components/
    │   │   └── auth/
    │   ├── utils/
    │   │   └── apiConfig.ts
    │   └── App.tsx
    ├── package.json
    └── vite.config.ts
```

---

## Part 1: Django Backend Setup

### Step 1.1: Create Project Directory

```bash
mkdir my-app
cd my-app
```

### Step 1.2: Create Python Virtual Environment

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On Linux/Mac:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate
```

You should see `(venv)` in your terminal prompt.

### Step 1.3: Install Django and Dependencies

```bash
# Install Django and required packages
pip install Django>=4.2,<5.0
pip install djangorestframework>=3.14.0
pip install django-cors-headers>=4.0.0
pip install django-ratelimit>=4.0.0

# Optional: For PostgreSQL
pip install psycopg2-binary>=2.9.0

# Create requirements.txt
pip freeze > backend/requirements.txt
```

### Step 1.4: Create Django Project

```bash
# Create backend directory
mkdir backend
cd backend

# Create Django project (replace 'myapp' with your project name)
django-admin startproject myapp .

# Verify structure
ls -la
# Should see: manage.py, myapp/ directory
```

### Step 1.5: Create Accounts App

```bash
# Create accounts app for authentication
python manage.py startapp accounts

# Verify
ls -la
# Should see: accounts/ directory
```

### Step 1.6: Configure Django Settings

Edit `backend/myapp/settings.py`:

```python
"""
Django settings for myapp project.
"""

from pathlib import Path
import os

# Build paths inside the project like this: BASE_DIR / 'subdir'.
BASE_DIR = Path(__file__).resolve().parent.parent

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = os.environ.get('SECRET_KEY', 'django-insecure-dev-key-change-in-production')

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = os.environ.get('DEBUG', 'True') == 'True'

ALLOWED_HOSTS = ['localhost', '127.0.0.1']

# Application definition
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Third-party apps
    'rest_framework',
    'corsheaders',
    # Local apps
    'accounts',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'corsheaders.middleware.CorsMiddleware',  # Must be before CommonMiddleware
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',  # CSRF protection
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'myapp.urls'

# Database
# For development, SQLite is easiest
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# For PostgreSQL (optional):
# DATABASES = {
#     'default': {
#         'ENGINE': 'django.db.backends.postgresql',
#         'NAME': os.environ.get('DB_NAME', 'myapp'),
#         'USER': os.environ.get('DB_USER', 'postgres'),
#         'PASSWORD': os.environ.get('DB_PASSWORD', ''),
#         'HOST': os.environ.get('DB_HOST', 'localhost'),
#         'PORT': os.environ.get('DB_PORT', '5432'),
#     }
# }

# Custom User Model (we'll create this in Part 2)
AUTH_USER_MODEL = 'accounts.User'

# Password validation
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
        'OPTIONS': {
            'min_length': 8,
        }
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]

# Internationalization
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'UTC'
USE_I18N = True
USE_TZ = True

# Static files
STATIC_URL = 'static/'

# Default primary key field type
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

# Django REST Framework settings
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.SessionAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.IsAuthenticated',
    ],
    'DEFAULT_RENDERER_CLASSES': [
        'rest_framework.renderers.JSONRenderer',
    ],
    'DEFAULT_PARSER_CLASSES': [
        'rest_framework.parsers.JSONParser',
    ],
}

# CORS settings (we'll configure this in Part 5)
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",  # Vite default port
    "http://localhost:3000",  # Alternative React dev port
]

CORS_ALLOW_CREDENTIALS = True

# Session settings (for secure session-based auth)
SESSION_COOKIE_SECURE = not DEBUG  # HTTPS only in production
SESSION_COOKIE_HTTPONLY = True  # Prevent JavaScript access
SESSION_COOKIE_SAMESITE = 'Lax'  # CSRF protection
SESSION_COOKIE_AGE = 86400  # 24 hours
SESSION_SAVE_EVERY_REQUEST = False
SESSION_EXPIRE_AT_BROWSER_CLOSE = True

# CSRF settings
CSRF_COOKIE_SECURE = not DEBUG  # HTTPS only in production
CSRF_COOKIE_HTTPONLY = False  # Must be False for JavaScript to access
CSRF_COOKIE_SAMESITE = 'Lax'
CSRF_TRUSTED_ORIGINS = [
    'http://localhost:5173',
    'http://localhost:3000',
]
```

### Step 1.7: Configure URLs

Edit `backend/myapp/urls.py`:

```python
"""
URL configuration for myapp project.
"""
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/auth/', include('accounts.urls')),
]
```

### Step 1.8: Run Initial Migrations

```bash
# Create migrations for built-in Django apps
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Create superuser (optional, for Django admin)
python manage.py createsuperuser
```

---

## Part 2: Authentication Setup

### Step 2.1: Create Custom User Model

Edit `backend/accounts/models.py`:

```python
"""
Custom User model for authentication.
"""
from django.contrib.auth.models import AbstractUser
from django.db import models


class User(AbstractUser):
    """
    Custom User model extending Django's AbstractUser.
    Adds email field with unique constraint.
    """
    email = models.EmailField(unique=True, blank=True, null=True)
    
    class Meta:
        db_table = 'auth_user'
```

### Step 2.2: Create User Serializers

Create `backend/accounts/serializers.py`:

```python
"""
Serializers for authentication endpoints.
"""
from rest_framework import serializers
from django.contrib.auth import get_user_model
from django.contrib.auth.password_validation import validate_password

User = get_user_model()


class UserRegistrationSerializer(serializers.ModelSerializer):
    """Serializer for user registration."""
    password = serializers.CharField(
        write_only=True,
        required=True,
        validators=[validate_password],
        style={'input_type': 'password'}
    )
    password_confirm = serializers.CharField(
        write_only=True,
        required=True,
        style={'input_type': 'password'}
    )

    class Meta:
        model = User
        fields = ('username', 'email', 'password', 'password_confirm')
        extra_kwargs = {
            'email': {'required': False},
        }

    def validate(self, attrs):
        """Validate that passwords match."""
        if attrs['password'] != attrs['password_confirm']:
            raise serializers.ValidationError({
                'password_confirm': ['Passwords do not match.']
            })
        return attrs

    def validate_password(self, value):
        """Validate password meets requirements."""
        if len(value) < 8:
            raise serializers.ValidationError(
                'Password must be at least 8 characters long.'
            )
        if len(value) > 128:
            raise serializers.ValidationError(
                'Password must be no more than 128 characters long.'
            )
        if not any(c.isalpha() for c in value):
            raise serializers.ValidationError(
                'Password must contain at least one letter.'
            )
        if not any(c.isdigit() for c in value):
            raise serializers.ValidationError(
                'Password must contain at least one number.'
            )
        return value

    def create(self, validated_data):
        """Create and return a new user."""
        validated_data.pop('password_confirm')
        password = validated_data.pop('password')
        user = User.objects.create_user(**validated_data)
        user.set_password(password)
        user.save()
        return user


class UserSerializer(serializers.ModelSerializer):
    """Serializer for user data (read-only, excludes sensitive fields)."""
    
    class Meta:
        model = User
        fields = ('id', 'username', 'email', 'date_joined')
        read_only_fields = ('id', 'username', 'email', 'date_joined')
```

### Step 2.3: Create Authentication Views

Edit `backend/accounts/views.py`:

```python
"""
Authentication views for user registration, login, logout, and current user.
"""
from rest_framework import status, generics
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import AllowAny, IsAuthenticated
from rest_framework.response import Response
from django.contrib.auth import authenticate, login, logout
from django.contrib.auth import get_user_model
from django.views.decorators.csrf import csrf_exempt
from django.utils.decorators import method_decorator
from .serializers import UserRegistrationSerializer, UserSerializer

User = get_user_model()


@method_decorator(csrf_exempt, name='dispatch')
class RegisterView(generics.CreateAPIView):
    """
    User registration endpoint.
    POST /api/auth/register/
    """
    queryset = User.objects.all()
    permission_classes = [AllowAny]
    serializer_class = UserRegistrationSerializer

    def create(self, request, *args, **kwargs):
        """Create a new user and log them in."""
        serializer = self.get_serializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        user = serializer.save()
        
        # Log the user in automatically after registration
        login(request, user)
        
        # Return user data
        user_serializer = UserSerializer(user)
        return Response({
            'data': user_serializer.data,
            'status': 'success'
        }, status=status.HTTP_201_CREATED)


@api_view(['POST'])
@permission_classes([AllowAny])
@csrf_exempt
def login_view(request):
    """
    User login endpoint.
    POST /api/auth/login/
    """
    username = request.data.get('username')
    password = request.data.get('password')

    if not username or not password:
        return Response({
            'error': 'Username and password are required',
            'status': 'error',
            'code': 'VALIDATION_ERROR'
        }, status=status.HTTP_400_BAD_REQUEST)

    user = authenticate(request, username=username, password=password)
    
    if user is None:
        return Response({
            'error': 'Invalid credentials',
            'status': 'error',
            'code': 'AUTHENTICATION_REQUIRED'
        }, status=status.HTTP_401_UNAUTHORIZED)
    
    if not user.is_active:
        return Response({
            'error': 'User account is disabled',
            'status': 'error',
            'code': 'AUTHENTICATION_REQUIRED'
        }, status=status.HTTP_401_UNAUTHORIZED)

    login(request, user)
    
    serializer = UserSerializer(user)
    return Response({
        'data': serializer.data,
        'status': 'success'
    }, status=status.HTTP_200_OK)


@api_view(['POST'])
@permission_classes([IsAuthenticated])
def logout_view(request):
    """
    User logout endpoint.
    POST /api/auth/logout/
    """
    logout(request)
    return Response({
        'message': 'Logged out successfully',
        'status': 'success'
    }, status=status.HTTP_200_OK)


@api_view(['GET'])
@permission_classes([IsAuthenticated])
def current_user_view(request):
    """
    Get current authenticated user.
    GET /api/auth/user/
    """
    serializer = UserSerializer(request.user)
    return Response({
        'data': serializer.data,
        'status': 'success'
    }, status=status.HTTP_200_OK)
```

### Step 2.4: Create Authentication URLs

Create `backend/accounts/urls.py`:

```python
"""
URL configuration for accounts app.
"""
from django.urls import path
from . import views

app_name = 'auth'

urlpatterns = [
    path('register/', views.RegisterView.as_view(), name='register'),
    path('login/', views.login_view, name='login'),
    path('logout/', views.logout_view, name='logout'),
    path('user/', views.current_user_view, name='user'),
]
```

### Step 2.5: Create and Apply Migrations

```bash
# Create migrations for accounts app
python manage.py makemigrations accounts

# Apply migrations
python manage.py migrate
```

### Step 2.6: Test Backend (Optional)

```bash
# Start Django development server
python manage.py runserver

# In another terminal, test the endpoints:
# Register: curl -X POST http://localhost:8000/api/auth/register/ \
#   -H "Content-Type: application/json" \
#   -d '{"username":"testuser","email":"test@example.com","password":"testpass123","password_confirm":"testpass123"}'
```

---

## Part 3: React Frontend Setup

### Step 3.1: Create React App with Vite

```bash
# Navigate to project root
cd ..  # from backend directory

# Create React app with Vite
npm create vite@latest frontend

# When prompted:
# - Select framework: React
# - Select variant: TypeScript

# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Install additional required packages
npm install react-router-dom
```

### Step 3.2: Configure Vite

Edit `frontend/vite.config.ts`:

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true,
      },
    },
  },
})
```

### Step 3.3: Create API Configuration Utility

Create `frontend/src/utils/apiConfig.ts`:

```typescript
/**
 * API Configuration Utility
 * Provides a consistent way to get the API base URL
 */

export function getApiBaseUrl(): string {
  // In browser/Vite environment - use import.meta.env
  try {
    // @ts-ignore - import.meta is available in Vite
    if (import.meta?.env?.VITE_API_BASE_URL) {
      // @ts-ignore
      return import.meta.env.VITE_API_BASE_URL;
    }
  } catch (e) {
    // import.meta not available - fall through to default
  }
  
  // Fallback to default
  return 'http://localhost:8000';
}
```

### Step 3.4: Create API Client

Create `frontend/src/services/api.ts`:

```typescript
/**
 * API Client
 * Base HTTP client for making API requests to the Django backend.
 */

import { getApiBaseUrl } from '../utils/apiConfig';

const API_BASE_URL = getApiBaseUrl();

/**
 * Get CSRF token from cookie
 */
function getCsrfToken(): string | null {
  const name = 'csrftoken';
  const cookies = document.cookie.split(';');
  for (let cookie of cookies) {
    const [key, value] = cookie.trim().split('=');
    if (key === name) {
      return decodeURIComponent(value);
    }
  }
  return null;
}

interface RequestOptions {
  method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';
  body?: any;
  headers?: Record<string, string>;
}

/**
 * Make an API request
 */
async function request<T>(
  endpoint: string,
  options: RequestOptions = {}
): Promise<T> {
  const { method = 'GET', body, headers = {} } = options;

  // Get CSRF token for state-changing requests
  const csrfToken = getCsrfToken();
  const requestHeaders: Record<string, string> = {
    'Content-Type': 'application/json',
    ...headers,
  };

  // Add CSRF token for POST, PUT, PATCH, DELETE requests
  if (csrfToken && ['POST', 'PUT', 'PATCH', 'DELETE'].includes(method || 'GET')) {
    requestHeaders['X-CSRFToken'] = csrfToken;
  }

  const config: RequestInit = {
    method,
    headers: requestHeaders,
    credentials: 'include', // Include cookies for session auth
  };

  if (body) {
    config.body = JSON.stringify(body);
  }

  const response = await fetch(`${API_BASE_URL}${endpoint}`, config);

  // Handle non-JSON responses
  const contentType = response.headers.get('content-type');
  if (!contentType || !contentType.includes('application/json')) {
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return {} as T;
  }

  const data = await response.json();

  // Handle error responses
  if (!response.ok) {
    const errorMessage = data?.error || data?.message || `HTTP error! status: ${response.status}`;
    const error = new Error(errorMessage);
    (error as any).status = response.status;
    (error as any).data = data;
    throw error;
  }

  return data;
}

/**
 * GET request
 */
export async function get<T>(endpoint: string, params?: Record<string, any>): Promise<T> {
  let url = endpoint;
  if (params) {
    const queryParams = new URLSearchParams();
    Object.entries(params).forEach(([key, value]) => {
      if (value !== undefined && value !== null) {
        queryParams.append(key, String(value));
      }
    });
    const queryString = queryParams.toString();
    if (queryString) {
      url = `${endpoint}${endpoint.includes('?') ? '&' : '?'}${queryString}`;
    }
  }
  return request<T>(url, { method: 'GET' });
}

/**
 * POST request
 */
export async function post<T>(endpoint: string, body?: any): Promise<T> {
  return request<T>(endpoint, { method: 'POST', body });
}

/**
 * PUT request
 */
export async function put<T>(endpoint: string, body?: any): Promise<T> {
  return request<T>(endpoint, { method: 'PUT', body });
}

/**
 * PATCH request
 */
export async function patch<T>(endpoint: string, body?: any): Promise<T> {
  return request<T>(endpoint, { method: 'PATCH', body });
}

/**
 * DELETE request
 */
export async function del<T>(endpoint: string): Promise<T> {
  return request<T>(endpoint, { method: 'DELETE' });
}
```

### Step 3.5: Create Authentication Service

Create `frontend/src/services/auth.ts`:

```typescript
/**
 * Authentication Service
 * Handles user authentication API calls.
 */

import { post, get } from './api';

export interface User {
  id: number;
  username: string;
  email: string;
  date_joined: string;
}

export interface AuthResponse {
  data: User;
  status: 'success' | 'error';
}

/**
 * Login user
 */
export async function login(username: string, password: string): Promise<User> {
  const response = await post<AuthResponse>('/api/auth/login/', {
    username,
    password,
  });
  return response.data;
}

/**
 * Register new user
 */
export async function register(data: {
  username: string;
  email?: string;
  password: string;
  password_confirm: string;
}): Promise<User> {
  const response = await post<AuthResponse>('/api/auth/register/', data);
  return response.data;
}

/**
 * Logout user
 */
export async function logout(): Promise<void> {
  await post('/api/auth/logout/');
}

/**
 * Get current authenticated user
 */
export async function getCurrentUser(): Promise<User> {
  const response = await get<AuthResponse>('/api/auth/user/');
  return response.data;
}
```

### Step 3.6: Create Auth Context

Create `frontend/src/contexts/AuthContext.tsx`:

```typescript
/**
 * Authentication Context
 * Provides authentication state and methods throughout the app.
 */

import React, { createContext, useContext, useState, useEffect, useCallback } from 'react';
import * as authService from '../services/auth';
import type { User } from '../services/auth';

interface AuthContextType {
  user: User | null;
  loading: boolean;
  error: string | null;
  login: (username: string, password: string) => Promise<void>;
  register: (data: {
    username: string;
    email?: string;
    password: string;
    password_confirm: string;
  }) => Promise<void>;
  logout: () => Promise<void>;
  loadCurrentUser: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  // Load current user on mount and ensure CSRF token is available
  useEffect(() => {
    // Ensure CSRF cookie is set by making a GET request
    fetch(`${import.meta.env.VITE_API_BASE_URL || 'http://localhost:8000'}/api/auth/user/`, {
      method: 'GET',
      credentials: 'include',
    }).catch(() => {
      // Ignore errors - this is just to get the CSRF cookie
    });
    
    loadCurrentUser();
  }, []);

  const loadCurrentUser = async () => {
    try {
      setLoading(true);
      setError(null);
      const currentUser = await authService.getCurrentUser();
      setUser(currentUser);
    } catch (err: any) {
      // Not authenticated - this is expected for logged out users
      setUser(null);
      setError(null);
    } finally {
      setLoading(false);
    }
  };

  const login = useCallback(async (username: string, password: string) => {
    try {
      setLoading(true);
      setError(null);
      const userData = await authService.login(username, password);
      setUser(userData);
    } catch (err: any) {
      setError(err.message || 'Login failed');
      setUser(null);
      throw err;
    } finally {
      setLoading(false);
    }
  }, []);

  const register = useCallback(async (data: {
    username: string;
    email?: string;
    password: string;
    password_confirm: string;
  }) => {
    try {
      setLoading(true);
      setError(null);
      const userData = await authService.register(data);
      setUser(userData);
    } catch (err: any) {
      setError(err.message || 'Registration failed');
      setUser(null);
      throw err;
    } finally {
      setLoading(false);
    }
  }, []);

  const logout = useCallback(async () => {
    try {
      await authService.logout();
      setUser(null);
      setError(null);
    } catch (err: any) {
      setError(err.message || 'Logout failed');
    }
  }, []);

  return (
    <AuthContext.Provider
      value={{
        user,
        loading,
        error,
        login,
        register,
        logout,
        loadCurrentUser,
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (context === undefined) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
}
```

### Step 3.7: Update App.tsx

Edit `frontend/src/App.tsx`:

```typescript
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider, useAuth } from './contexts/AuthContext';
import './App.css';

// Simple login component (you can enhance this later)
function LoginPage() {
  const { login, error } = useAuth();
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    try {
      await login(username, password);
    } catch (err) {
      // Error handled by context
    }
  };

  return (
    <div style={{ padding: '2rem' }}>
      <h1>Login</h1>
      {error && <p style={{ color: 'red' }}>{error}</p>}
      <form onSubmit={handleSubmit}>
        <div>
          <label>Username:</label>
          <input
            type="text"
            value={username}
            onChange={(e) => setUsername(e.target.value)}
            required
          />
        </div>
        <div>
          <label>Password:</label>
          <input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            required
          />
        </div>
        <button type="submit">Login</button>
      </form>
    </div>
  );
}

// Protected route component
function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { user, loading } = useAuth();

  if (loading) {
    return <div>Loading...</div>;
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  return <>{children}</>;
}

// Dashboard component
function Dashboard() {
  const { user, logout } = useAuth();

  return (
    <div style={{ padding: '2rem' }}>
      <h1>Dashboard</h1>
      <p>Welcome, {user?.username}!</p>
      <button onClick={logout}>Logout</button>
    </div>
  );
}

function AppContent() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route
          path="/"
          element={
            <ProtectedRoute>
              <Dashboard />
            </ProtectedRoute>
          }
        />
        <Route path="*" element={<Navigate to="/" replace />} />
      </Routes>
    </BrowserRouter>
  );
}

function App() {
  return (
    <AuthProvider>
      <AppContent />
    </AuthProvider>
  );
}

export default App;
```

Don't forget to add the import for `useState`:

```typescript
import { useState } from 'react';
```

---

## Part 4: API Client Configuration

The API client is already configured in Part 3. Key points:

1. **CSRF Token Handling**: Automatically extracts CSRF token from cookies
2. **Cookie Credentials**: Uses `credentials: 'include'` to send cookies
3. **Error Handling**: Properly handles API errors
4. **Type Safety**: TypeScript types for all requests

---

## Part 5: CORS & Security Configuration

### Backend CORS Configuration

Already configured in `settings.py` (Part 1, Step 1.6). Key settings:

- `CORS_ALLOWED_ORIGINS`: List of allowed frontend origins
- `CORS_ALLOW_CREDENTIALS = True`: Required for cookies
- `CSRF_TRUSTED_ORIGINS`: Origins allowed for CSRF

### Frontend Configuration

The API client already handles:
- Sending CSRF tokens in headers
- Including credentials (cookies) in requests
- Proper Content-Type headers

---

## Part 6: Testing the Setup

### Step 6.1: Start Backend Server

```bash
cd backend
source venv/bin/activate  # or venv\Scripts\activate on Windows
python manage.py runserver
```

Backend should be running on `http://localhost:8000`

### Step 6.2: Start Frontend Server

```bash
cd frontend
npm run dev
```

Frontend should be running on `http://localhost:5173`

### Step 6.3: Test Authentication Flow

1. Open `http://localhost:5173` in your browser
2. You should be redirected to `/login`
3. Try logging in (create a user first via registration or Django admin)
4. After login, you should see the dashboard
5. Check browser DevTools → Network tab to verify:
   - Cookies are being sent (`sessionid`, `csrftoken`)
   - CSRF token is in request headers (`X-CSRFToken`)
   - Responses include `Set-Cookie` headers

### Step 6.4: Test API Endpoints Directly

```bash
# Register a user
curl -X POST http://localhost:8000/api/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","email":"test@example.com","password":"testpass123","password_confirm":"testpass123"}' \
  -c cookies.txt

# Login
curl -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"testpass123"}' \
  -c cookies.txt

# Get current user (requires session cookie)
curl -X GET http://localhost:8000/api/auth/user/ \
  -b cookies.txt
```

---

## Part 7: Common Issues & Troubleshooting

### Issue 1: CSRF Token Missing

**Symptoms**: 403 Forbidden errors on POST requests

**Solutions**:
1. Ensure `CSRF_TRUSTED_ORIGINS` includes your frontend URL
2. Verify frontend is sending `X-CSRFToken` header
3. Check that CSRF cookie is being set (check browser DevTools)
4. Make sure `credentials: 'include'` is set in fetch requests

### Issue 2: CORS Errors

**Symptoms**: CORS policy errors in browser console

**Solutions**:
1. Verify `CORS_ALLOWED_ORIGINS` includes your frontend URL
2. Ensure `CORS_ALLOW_CREDENTIALS = True` in Django settings
3. Check that `corsheaders.middleware.CorsMiddleware` is before `CommonMiddleware`

### Issue 3: Session Not Persisting

**Symptoms**: User logged out after page refresh

**Solutions**:
1. Check `SESSION_COOKIE_HTTPONLY = True` (should be True)
2. Verify `SESSION_COOKIE_SAMESITE = 'Lax'` (not 'Strict')
3. Ensure cookies are being sent (check Network tab)
4. Check that `credentials: 'include'` is in all API requests

### Issue 4: 401 Unauthorized Errors

**Symptoms**: Authenticated requests return 401

**Solutions**:
1. Verify user is actually logged in (check session cookie)
2. Ensure `AuthenticationMiddleware` is in `MIDDLEWARE`
3. Check that `SessionAuthentication` is in `DEFAULT_AUTHENTICATION_CLASSES`
4. Verify `IsAuthenticated` permission is set correctly

### Issue 5: Frontend Can't Connect to Backend

**Symptoms**: Network errors, connection refused

**Solutions**:
1. Verify backend is running on port 8000
2. Check `VITE_API_BASE_URL` environment variable
3. Verify Vite proxy configuration
4. Check firewall settings

---

## Part 8: Production Considerations

### Security Checklist

- [ ] Change `SECRET_KEY` to a secure random value
- [ ] Set `DEBUG = False`
- [ ] Update `ALLOWED_HOSTS` with your domain
- [ ] Use HTTPS (set `SESSION_COOKIE_SECURE = True`)
- [ ] Configure proper CORS origins for production
- [ ] Use environment variables for sensitive settings
- [ ] Set up proper database (PostgreSQL recommended)
- [ ] Configure static file serving (Nginx, S3, etc.)
- [ ] Set up proper logging
- [ ] Configure rate limiting (already included with django-ratelimit)

### Environment Variables

Create a `.env` file (use `python-decouple` or `django-environ`):

```bash
SECRET_KEY=your-secret-key-here
DEBUG=False
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
DB_NAME=your_db_name
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_HOST=localhost
DB_PORT=5432
```

### Deployment Example (Nginx + Gunicorn)

**Backend (Gunicorn)**:
```bash
pip install gunicorn
gunicorn myapp.wsgi:application --bind 0.0.0.0:8000
```

**Nginx Configuration**:
```nginx
server {
    listen 80;
    server_name yourdomain.com;

    # Frontend (static files)
    location / {
        root /path/to/frontend/dist;
        try_files $uri $uri/ /index.html;
    }

    # Backend API
    location /api {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## Summary

You now have a complete React + Django application with:

✅ **Session-based authentication**  
✅ **CSRF protection**  
✅ **CORS configuration**  
✅ **Secure cookie settings**  
✅ **Type-safe API client**  
✅ **Authentication context**  
✅ **Protected routes**

### Next Steps

1. Enhance the UI (add proper styling, better forms)
2. Add more API endpoints
3. Implement additional features
4. Add tests (Jest for frontend, Django TestCase for backend)
5. Set up CI/CD
6. Deploy to production

---

**Created By**: Senior Developer Agent & Librarian Agent  
**Date**: 2025-01-27  
**Status**: Complete Tutorial

For questions or issues, refer to the troubleshooting section or consult the Django REST Framework and React documentation.

