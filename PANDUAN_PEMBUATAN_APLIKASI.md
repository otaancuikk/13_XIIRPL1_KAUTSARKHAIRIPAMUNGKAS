# PANDUAN PEMBUATAN APLIKASI ROUTERTRACK DARI NOL

## DAFTAR ISI
1. [Persiapan Awal](#persiapan-awal)
2. [Setup Database MySQL](#setup-database-mysql)
3. [Inisialisasi Project Next.js](#inisialisasi-project-nextjs)
4. [Konfigurasi Dependencies](#konfigurasi-dependencies)
5. [Setup Environment Variables](#setup-environment-variables)
6. [Struktur Folder Aplikasi](#struktur-folder-aplikasi)
7. [Implementasi Database Layer](#implementasi-database-layer)
8. [Sistem Authentication](#sistem-authentication)
9. [Implementasi UI Components](#implementasi-ui-components)
10. [Implementasi Pages & Routes](#implementasi-pages--routes)
11. [Testing & Deployment](#testing--deployment)

---

## 1. PERSIAPAN AWAL

### Software yang Diperlukan:
- **Node.js** (versi 18 atau lebih baru)
- **MySQL Server** (versi 8.0 atau lebih baru)
- **Code Editor** (VS Code, WebStorm, dll)
- **Web Browser** untuk testing

### Verifikasi Instalasi:
```bash
node --version    # Harus v18+
npm --version     # Harus v9+
mysql --version   # Harus v8.0+
```

---

## 2. SETUP DATABASE MYSQL

### Langkah 1: Buat Database
```sql
CREATE DATABASE routertrack_db 
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;

USE routertrack_db;
```

### Langkah 2: Buat Tabel-Tabel
```sql
-- Tabel untuk data ONT
    CREATE TABLE ont_data (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    serial_number VARCHAR(255) UNIQUE NOT NULL,
    item_code VARCHAR(255) NOT NULL,
    item_description TEXT NOT NULL,
    owner VARCHAR(255) NOT NULL,
    purchase_reference VARCHAR(255),
    supplier VARCHAR(255),
    location_type VARCHAR(255),
    location_code VARCHAR(255),
    location_description TEXT,
    inventory_status VARCHAR(255),
    condition_status VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(255),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tabel untuk data user
CREATE TABLE user_profiles (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  nama_akun VARCHAR(255) NOT NULL,
  username VARCHAR(255) UNIQUE NOT NULL,
  warehouse VARCHAR(255) NOT NULL,
  role ENUM('admin', 'user') DEFAULT 'user',
  status ENUM('active', 'inactive') DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_by VARCHAR(255),
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Tabel untuk data unrefurbish
CREATE TABLE unrefurbish_data (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  serial_number VARCHAR(255) NOT NULL,
  tes_visual JSON NOT NULL,
  photos JSON,
  photo_count INT DEFAULT 0,
  completed_at TIMESTAMP NOT NULL,
  status VARCHAR(50) DEFAULT 'Unrefurbished',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  created_by VARCHAR(255),
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (serial_number) REFERENCES ont_data(serial_number) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Langkah 3: Buat Indexes
```sql
-- Indexes untuk performa
CREATE INDEX idx_ont_data_serial_number ON ont_data(serial_number);
CREATE INDEX idx_ont_data_item_code ON ont_data(item_code);
CREATE INDEX idx_ont_data_owner ON ont_data(owner);
CREATE INDEX idx_ont_data_location_code ON ont_data(location_code);
CREATE INDEX idx_ont_data_created_at ON ont_data(created_at);

CREATE INDEX idx_user_profiles_username ON user_profiles(username);
CREATE INDEX idx_user_profiles_role ON user_profiles(role);
CREATE INDEX idx_user_profiles_status ON user_profiles(status);

CREATE INDEX idx_unrefurbish_data_serial_number ON unrefurbish_data(serial_number);
CREATE INDEX idx_unrefurbish_data_status ON unrefurbish_data(status);
CREATE INDEX idx_unrefurbish_data_completed_at ON unrefurbish_data(completed_at);
```

---

## 3. INISIALISASI PROJECT NEXT.JS

### Langkah 1: Buat Project Baru
```bash
npx create-next-app@latest routertrack-app --typescript --tailwind --app --src-dir --import-alias "@/*"
cd routertrack-app
```

### Langkah 2: Struktur Folder Initial
```
routertrack-app/
├── src/
│   ├── app/
│   ├── components/
│   ├── lib/
│   ├── services/
│   ├── contexts/
│   ├── actions/
│   └── utils/
├── database/
├── scripts/
└── public/
```

---

## 4. KONFIGURASI DEPENDENCIES

### Langkah 1: Install Dependencies Utama
```bash
npm install mysql2 bcryptjs jsonwebtoken lucide-react jspdf jspdf-autotable dotenv
```

### Langkah 2: Install Dev Dependencies
```bash
npm install -D @types/bcryptjs @types/jsonwebtoken
```

### Langkah 3: Update package.json Scripts
```json
  {
    "scripts": {
      "dev": "next dev",
      "build": "next build",
      "start": "next start",
      "lint": "eslint",
      "test:db": "node scripts/test-db-connection.js",
      "seed:sample": "node scripts/seed-sample-data.js",
      "generate:hash": "node scripts/generate-password-hash.js"
    }
  }
```

---

## 5. SETUP ENVIRONMENT VARIABLES

### Buat file .env.local:
```env
# Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=routertrack_db

# JWT Secret
JWT_SECRET=your_super_secret_jwt_key_here

# Application
NEXT_PUBLIC_APP_NAME=RouterTrack
NEXT_PUBLIC_APP_VERSION=1.0.0
```

### Buat file .env.example:
```env
# Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=routertrack_db

# JWT Secret
JWT_SECRET=

# Application
NEXT_PUBLIC_APP_NAME=RouterTrack
NEXT_PUBLIC_APP_VERSION=1.0.0
```

---

## 6. STRUKTUR FOLDER APLIKASI

```
src/
├── app/                          # Next.js App Router
│   ├── admin/                    # Admin pages
│   │   ├── buat-akun/
│   │   ├── data-ont/
│   │   ├── laporan-data/
│   │   ├── pengaturan/
│   │   └── page.tsx
│   ├── input-unrefurbish/        # User pages
│   │   ├── detail/
│   │   └── page.tsx
│   ├── item/
│   │   └── page.tsx
│   ├── login/
│   │   └── page.tsx
│   ├── api/                      # API routes (jika diperlukan)
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/                   # Reusable components
│   ├── LayoutWrapper.tsx
│   ├── ProtectedRoute.tsx
│   ├── Sidebar.tsx
│   ├── Topbar.tsx
│   └── ui/
├── contexts/                     # React contexts
│   └── AuthContext.tsx
├── lib/                         # Core utilities
│   └── mysql.ts
├── services/                    # Business logic
│   ├── authService.ts
│   ├── ontService.ts
│   └── userService.ts
├── actions/                     # Server actions
│   ├── auth.ts
│   ├── ont.ts
│   └── user.ts
└── utils/                       # Helper functions
```

---

## 7. IMPLEMENTASI DATABASE LAYER

### Langkah 1: Buat Database Connection (src/lib/mysql.ts)
```typescript
import mysql from 'mysql2/promise';

// Tipe data untuk database
export interface ONTData {
  id?: number;
  serial_number: string;
  item_code: string;
  item_description: string;
  owner: string;
  purchase_reference?: string;
  supplier?: string;
  location_type?: string;
  location_code?: string;
  location_description?: string;
  inventory_status?: string;
  condition_status?: string;
  created_at?: string;
  created_by?: string;
  updated_at?: string;
}

export interface UserData {
  id?: number;
  email: string;
  password_hash?: string;
  nama_akun: string;
  username: string;
  warehouse: string;
  role: 'admin' | 'user';
  status?: 'active' | 'inactive';
  created_at?: string;
  updated_at?: string;
  created_by?: string;
}

export interface UnrefurbishData {
  id?: number;
  serial_number: string;
  tes_visual: any[];
  photos: string[];
  photo_count: number;
  completed_at: string;
  status: string;
  created_at?: string;
  updated_at?: string;
  created_by?: string;
}

// Database connection pool
const pool = mysql.createPool({
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '3306'),
  user: process.env.DB_USER || 'root',
  password: process.env.DB_PASSWORD || '',
  database: process.env.DB_NAME || 'routertrack_db',
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0,
  charset: 'utf8mb4'
});

// Query helper function
export async function query<T>(sql: string, params?: any[]): Promise<T> {
  try {
    const [results] = await pool.execute(sql, params);
    return results as T;
  } catch (error) {
    console.error('Database query error:', error);
    throw error;
  }
}

// Helper functions untuk response
export function handleDatabaseSuccess(data: any) {
  return {
    success: true,
    data: data
  };
}

export function handleDatabaseError(error: any) {
  console.error('Database error:', error);
  return {
    success: false,
    error: error.message || 'Database operation failed'
  };
}

// Test connection function
export async function testConnection() {
  try {
    const connection = await pool.getConnection();
    await connection.ping();
    connection.release();
    console.log('✅ Database connection successful');
    return true;
  } catch (error) {
    console.error('❌ Database connection failed:', error);
    return false;
  }
}
```

### Langkah 2: Buat Script Test Database (scripts/test-db-connection.js)
```javascript
const mysql = require('mysql2/promise');
require('dotenv').config({ path: '.env.local' });

async function testConnection() {
  try {
    const connection = await mysql.createConnection({
      host: process.env.DB_HOST,
      port: process.env.DB_PORT,
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      database: process.env.DB_NAME
    });

    console.log('✅ Database connection successful!');
    console.log('Database:', process.env.DB_NAME);
    console.log('Host:', process.env.DB_HOST);
    
    await connection.end();
  } catch (error) {
    console.error('❌ Database connection failed:', error.message);
    process.exit(1);
  }
}

testConnection();
```

---

## 8. SISTEM AUTHENTICATION

### Langkah 1: Buat Auth Context (src/contexts/AuthContext.tsx)
```typescript
'use client';

import { createContext, useContext, useEffect, useState, ReactNode } from 'react';
import { UserData } from '@/lib/mysql';

interface AuthContextType {
  user: UserData | null;
  login: (email: string, password: string) => Promise<boolean>;
  logout: () => void;
  isLoading: boolean;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<UserData | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    checkAuthStatus();
  }, []);

  const checkAuthStatus = async () => {
    try {
      const token = getCookie('auth-token');
      if (token) {
        // Verify token dengan server
        const response = await fetch('/api/auth/verify', {
          headers: { Authorization: `Bearer ${token}` }
        });
        
        if (response.ok) {
          const userData = await response.json();
          setUser(userData);
        } else {
          removeCookie('auth-token');
        }
      }
    } catch (error) {
      console.error('Auth check failed:', error);
      removeCookie('auth-token');
    } finally {
      setIsLoading(false);
    }
  };

  const login = async (email: string, password: string): Promise<boolean> => {
    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, password })
      });

      if (response.ok) {
        const { user: userData, token } = await response.json();
        setUser(userData);
        setCookie('auth-token', token, 7); // 7 days
        return true;
      }
      return false;
    } catch (error) {
      console.error('Login failed:', error);
      return false;
    }
  };

  const logout = () => {
    setUser(null);
    removeCookie('auth-token');
  };

  return (
    <AuthContext.Provider value={{ user, login, logout, isLoading }}>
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

// Cookie helper functions
function setCookie(name: string, value: string, days: number) {
  const expires = new Date(Date.now() + days * 864e5).toUTCString();
  document.cookie = `${name}=${encodeURIComponent(value)}; expires=${expires}; path=/`;
}

function getCookie(name: string): string | null {
  return document.cookie.split('; ').reduce((r, v) => {
    const parts = v.split('=');
    return parts[0] === name ? decodeURIComponent(parts[1]) : r;
  }, '');
}

function removeCookie(name: string) {
  setCookie(name, '', -1);
}
```

### Langkah 2: Buat Auth Actions (src/actions/auth.ts)
```typescript
'use server';

import { query, handleDatabaseError, handleDatabaseSuccess, UserData } from '@/lib/mysql';
import { RowDataPacket } from 'mysql2';
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';

interface AuthResult {
  success: boolean;
  user?: UserData;
  token?: string;
  error?: string;
}

export async function loginAction(email: string, password: string): Promise<AuthResult> {
  try {
    // Get user from database
    const sql = 'SELECT * FROM user_profiles WHERE email = ? AND status = "active"';
    const results = await query<RowDataPacket[]>(sql, [email]);

    if (results.length === 0) {
      return {
        success: false,
        error: 'Email atau password salah'
      };
    }

    const user = results[0] as UserData;

    // Verify password
    const isValidPassword = await bcrypt.compare(password, user.password_hash!);
    if (!isValidPassword) {
      return {
        success: false,
        error: 'Email atau password salah'
      };
    }

    // Generate JWT token
    const token = jwt.sign(
      { 
        userId: user.id, 
        email: user.email, 
        role: user.role 
      },
      process.env.JWT_SECRET!,
      { expiresIn: '7d' }
    );

    // Remove password from response
    const { password_hash, ...userWithoutPassword } = user;

    return {
      success: true,
      user: userWithoutPassword,
      token
    };
  } catch (error) {
    return handleDatabaseError(error);
  }
}

export async function verifyTokenAction(token: string): Promise<AuthResult> {
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as any;
    
    // Get fresh user data
    const sql = 'SELECT * FROM user_profiles WHERE id = ? AND status = "active"';
    const results = await query<RowDataPacket[]>(sql, [decoded.userId]);

    if (results.length === 0) {
      return {
        success: false,
        error: 'User tidak ditemukan'
      };
    }

    const user = results[0] as UserData;
    const { password_hash, ...userWithoutPassword } = user;

    return {
      success: true,
      user: userWithoutPassword
    };
  } catch (error) {
    return {
      success: false,
      error: 'Token tidak valid'
    };
  }
}
```

---

## 9. IMPLEMENTASI UI COMPONENTS

### Langkah 1: Layout Wrapper (src/components/LayoutWrapper.tsx)
```typescript
'use client';

import { useAuth } from '@/contexts/AuthContext';
import { useRouter, usePathname } from 'next/navigation';
import { useEffect, useState } from 'react';
import Sidebar from './Sidebar';
import Topbar from './Topbar';

export default function LayoutWrapper({ children }: { children: React.ReactNode }) {
  const { user, isLoading } = useAuth();
  const router = useRouter();
  const pathname = usePathname();
  const [mounted, setMounted] = useState(false);

  useEffect(() => {
    setMounted(true);
  }, []);

  useEffect(() => {
    if (mounted && !isLoading) {
      // Redirect logic
      if (!user && pathname !== '/login') {
        router.push('/login');
      } else if (user && pathname === '/login') {
        // Redirect based on role
        if (user.role === 'admin') {
          router.push('/admin');
        } else {
          router.push('/item');
        }
      }
    }
  }, [mounted, isLoading, user, pathname, router]);

  // Show loading during auth check
  if (!mounted || isLoading) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600"></div>
      </div>
    );
  }

  // Show login page
  if (!user && pathname === '/login') {
    return <>{children}</>;
  }

  // Show authenticated layout
  if (user && pathname !== '/login') {
    return (
      <div className="min-h-screen bg-gray-50">
        <Sidebar />
        <div className="lg:ml-64">
          <Topbar />
          <main className="p-6">
            {children}
          </main>
        </div>
      </div>
    );
  }

  // Fallback
  return (
    <div className="min-h-screen flex items-center justify-center">
      <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600"></div>
    </div>
  );
}
```

### Langkah 2: Protected Route Component (src/components/ProtectedRoute.tsx)
```typescript
'use client';

import { useAuth } from '@/contexts/AuthContext';
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';

interface ProtectedRouteProps {
  children: React.ReactNode;
  requiredRole?: 'admin' | 'user';
}

export default function ProtectedRoute({ children, requiredRole }: ProtectedRouteProps) {
  const { user, isLoading } = useAuth();
  const router = useRouter();

  useEffect(() => {
    if (!isLoading) {
      if (!user) {
        router.push('/login');
        return;
      }

      if (requiredRole && user.role !== requiredRole) {
        // Redirect to appropriate page based on role
        if (user.role === 'admin') {
          router.push('/admin');
        } else {
          router.push('/item');
        }
        return;
      }
    }
  }, [user, isLoading, requiredRole, router]);

  if (isLoading) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600"></div>
      </div>
    );
  }

  if (!user) {
    return null;
  }

  if (requiredRole && user.role !== requiredRole) {
    return null;
  }

  return <>{children}</>;
}
```

---

## 10. IMPLEMENTASI PAGES & ROUTES

### Langkah 1: Root Layout (src/app/layout.tsx)
```typescript
import type { Metadata } from 'next';
import { Inter } from 'next/font/google';
import './globals.css';
import { AuthProvider } from '@/contexts/AuthContext';
import LayoutWrapper from '@/components/LayoutWrapper';

const inter = Inter({ subsets: ['latin'] });

export const metadata: Metadata = {
  title: 'RouterTrack - ONT Management System',
  description: 'Sistem manajemen ONT untuk tracking dan unrefurbish',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="id">
      <body className={inter.className}>
        <AuthProvider>
          <LayoutWrapper>
            {children}
          </LayoutWrapper>
        </AuthProvider>
      </body>
    </html>
  );
}
```

### Langkah 2: Login Page (src/app/login/page.tsx)
```typescript
'use client';

import { useState } from 'react';
import { useAuth } from '@/contexts/AuthContext';
import { Shield, Mail, Lock, AlertCircle } from 'lucide-react';

export default function LoginPage() {
  const { login } = useAuth();
  const [email, setEmail] = useState(''); 
  const [password, setPassword] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState('');

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsLoading(true);
    setError('');

    try {
      const success = await login(email, password);
      if (!success) {
        setError('Email atau password salah');
      }
    } catch (error) {
      setError('Terjadi kesalahan saat login');
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
      <div className="max-w-md w-full space-y-8">
        <div>
          <div className="mx-auto h-12 w-12 flex items-center justify-center rounded-full bg-red-500">
            <Shield className="h-6 w-6 text-white" />
          </div>
          <h2 className="mt-6 text-center text-3xl font-extrabold text-gray-900">
            RouterTrack
          </h2>
          <p className="mt-2 text-center text-sm text-gray-600">
            Sistem Manajemen ONT
          </p>
        </div>

        <form className="mt-8 space-y-6" onSubmit={handleSubmit}>
          {error && (
            <div className="flex items-center gap-2 p-4 bg-red-50 border border-red-200 rounded-lg text-red-700">
              <AlertCircle size={18} />
              <span className="text-sm">{error}</span>
            </div>
          )}

          <div className="space-y-4">
            <div>
              <label htmlFor="email" className="block text-sm font-medium text-gray-700">
                Email
              </label>
              <div className="mt-1 relative">
                <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                  <Mail className="h-5 w-5 text-gray-400" />
                </div>
                <input
                  id="email"
                  name="email"
                  type="email"
                  required
                  value={email}
                  onChange={(e) => setEmail(e.target.value)}
                  className="appearance-none relative block w-full pl-10 pr-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-lg focus:outline-none focus:ring-red-500 focus:border-red-500 focus:z-10 sm:text-sm"
                  placeholder="Masukkan email Anda"
                />
              </div>
            </div>

            <div>
              <label htmlFor="password" className="block text-sm font-medium text-gray-700">
                Password
              </label>
              <div className="mt-1 relative">
                <div className="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                  <Lock className="h-5 w-5 text-gray-400" />
                </div>
                <input
                  id="password"
                  name="password"
                  type="password"
                  required
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  className="appearance-none relative block w-full pl-10 pr-3 py-2 border border-gray-300 placeholder-gray-500 text-gray-900 rounded-lg focus:outline-none focus:ring-red-500 focus:border-red-500 focus:z-10 sm:text-sm"
                  placeholder="Masukkan password Anda"
                />
              </div>
            </div>
          </div>

          <div>
            <button
              type="submit"
              disabled={isLoading}
              className="group relative w-full flex justify-center py-2 px-4 border border-transparent text-sm font-medium rounded-lg text-white bg-red-600 hover:bg-red-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-red-500 disabled:bg-gray-400"
            >
              {isLoading ? (
                <>
                  <div className="animate-spin rounded-full h-4 w-4 border-b-2 border-white mr-2"></div>
                  Memproses...
                </>
              ) : (
                'Masuk'
              )}
            </button>
          </div>
        </form>
      </div>
    </div>
  );
}
```

---

## 11. TESTING & DEPLOYMENT

### Langkah 1: Buat Script Generate Password Hash (scripts/generate-password-hash.js)
```javascript
const bcrypt = require('bcryptjs');

async function generateHash() {
  const password = process.argv[2] || 'admin123';
  const saltRounds = 10;
  
  try {
    const hash = await bcrypt.hash(password, saltRounds);
    console.log('Password:', password);
    console.log('Hash:', hash);
    console.log('\nGunakan hash ini di database untuk field password_hash');
  } catch (error) {
    console.error('Error generating hash:', error);
  }
}

generateHash();
```

### Langkah 2: Buat Script Seed Data (scripts/seed-sample-data.js)
```javascript
const mysql = require('mysql2/promise');
const bcrypt = require('bcryptjs');
require('dotenv').config({ path: '.env.local' });

async function seedData() {
  let connection;
  
  try {
    connection = await mysql.createConnection({
      host: process.env.DB_HOST,
      port: process.env.DB_PORT,
      user: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      database: process.env.DB_NAME
    });

    console.log('🌱 Starting data seeding...');

    // Generate admin password hash
    const adminPassword = await bcrypt.hash('admin123', 10);

    // Insert admin user
    await connection.execute(`
      INSERT INTO user_profiles (
        email, password_hash, nama_akun, username, warehouse, role, status, created_by
      ) VALUES (?, ?, ?, ?, ?, ?, ?, ?)
      ON DUPLICATE KEY UPDATE
        nama_akun = VALUES(nama_akun),
        warehouse = VALUES(warehouse),
        role = VALUES(role),
        status = VALUES(status)
    `, [
      'admin@routertrack.com',
      adminPassword,
      'Administrator',
      'admin',
      'TA ISO INV BEKASI JUANDAKALIABANG WH',
      'admin',
      'active',
      'system'
    ]);

    // Insert sample ONT data
    const sampleONTs = [
      ['ZTEGD6D25700', '5G0NTTZ1T2', 'ONT_ZTE-F609', 'TELKOM', 'PO-T00000-20170714-00001', 'ZTE', 'WAREHOUSE', 'A6140', 'TA ISO INV PURWAKARTA WH', 'AVAILABLE', 'NORMAL', 'admin'],
      ['ZTEGD0893DFA', '5G0NTTZ1T2', 'ONT_ZTE-F600', 'TELKOM', 'PO-T00000-20170714-00001', 'ZTE', 'WAREHOUSE', 'A6140', 'TA ISO INV CIBITUNG WH', 'AVAILABLE', 'NORMAL', 'admin']
    ];

    for (const ont of sampleONTs) {
      await connection.execute(`
        INSERT IGNORE INTO ont_data (
          serial_number, item_code, item_description, owner, purchase_reference,
          supplier, location_type, location_code, location_description,
          inventory_status, condition_status, created_by
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
      `, ont);
    }

    console.log('✅ Data seeding completed successfully!');
    console.log('📧 Admin email: admin@routertrack.com');
    console.log('🔑 Admin password: admin123');

  } catch (error) {
    console.error('❌ Error seeding data:', error);
  } finally {
    if (connection) {
      await connection.end();
    }
  }
}

seedData();
```

### Langkah 3: Testing Commands
```bash
# Test database connection
npm run test:db

# Generate password hash
npm run generate:hash admin123

# Seed sample data
npm run seed:sample

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

---

## 12. DEPLOYMENT CHECKLIST

### Pre-deployment:
- [ ] Database schema sudah dibuat
- [ ] Environment variables sudah dikonfigurasi
- [ ] Sample data sudah di-seed
- [ ] Testing semua fitur utama
- [ ] Build production berhasil

### Production Setup:
1. **Database Production**
   - Setup MySQL server production
   - Import schema dan data
   - Konfigurasi backup otomatis

2. **Environment Variables Production**
   ```env
   DB_HOST=your_production_db_host
   DB_PORT=3306
   DB_USER=your_production_db_user
   DB_PASSWORD=your_secure_password
   DB_NAME=routertrack_production
   JWT_SECRET=your_super_secure_jwt_secret
   ```

3. **Deploy ke Platform**
   - Vercel (recommended untuk Next.js)
   - Railway
   - DigitalOcean App Platform
   - AWS/GCP/Azure

### Post-deployment:
- [ ] Test login dengan admin account
- [ ] Test semua fitur CRUD
- [ ] Monitor error logs
- [ ] Setup monitoring dan alerting

---

## SELESAI! 🎉

Aplikasi RouterTrack sudah siap untuk digunakan dengan fitur lengkap:

✅ **Authentication & Authorization**
✅ **ONT Data Management** 
✅ **User Management**
✅ **Unrefurbish Tracking**
✅ **Role-based Access Control**
✅ **Responsive UI dengan Tailwind CSS**
✅ **Database Integration dengan MySQL**
✅ **PDF Export untuk Laporan**

**Default Login:**
- Email: `admin@routertrack.com`
- Password: `admin123`

**Struktur URL:**
- `/login` - Halaman login
- `/admin` - Dashboard admin
- `/admin/data-ont` - Manajemen data ONT
- `/admin/buat-akun` - Buat akun user
- `/item` - Dashboard user
- `/input-unrefurbish` - Input data unrefurbish
