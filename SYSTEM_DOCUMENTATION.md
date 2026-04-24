# 📋 **Hosting Platform - Complete System Documentation**

---

## **3.3 System Analysis**

### **Platform Overview**
Your **Hosting Platform** is a school project that provides a simplified static website hosting solution. It eliminates the complexity of DNS, custom domains, and SSL certificates by using path-based routing instead of subdomain-based hosting.

### **Core Problems Solved**
- ✅ **Easy file uploads** — Users upload folder-based websites without technical setup
- ✅ **Live preview** — Instant access to hosted sites via unique URLs
- ✅ **No DNS complexity** — Path-based proxy routing instead of subdomain management
- ✅ **User isolation** — Each upload gets a unique site ID for independent management
- ✅ **Authentication** — Firebase ensures secure user accounts and authorization

### **Key Constraints**
- Vercel deployment has filesystem write limitations (temporary file storage)
- Static hosting only (no backend processing)
- Path-based URLs instead of custom domains

---

## **3.4 System Architecture**

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
│  ┌──────────────────┐      ┌──────────────────┐                 │
│  │  Login/Register  │      │  File Upload UI  │                 │
│  │   (Firebase)     │      │   (Dropzone)     │                 │
│  └──────────────────┘      └──────────────────┘                 │
│           │                        │                             │
│           ├────────────┬───────────┤                             │
└─────────────────────────────────────────────────────────────────┘
                         │
           ┌─────────────────────────────┐
           │   NEXT.JS API ROUTES        │
           │  (Backend/Server Layer)     │
           ├─────────────────────────────┤
           │ • /api/auth (Firebase)      │
           │ • /api/upload (File Handler)│
           │ • /api/proxy/{siteId}       │
           │ • /api/sites (List)         │
           └─────────────────────────────┘
                  │
        ┌─────────┴──────────┐
        │                    │
   ┌────▼─────┐      ┌──────▼──────┐
   │ FIREBASE  │      │   FILE      │
   │ • Auth    │      │ STORAGE     │
   │ • Storage │      │ (Vercel/    │
   └──────────┘      │  Cloud)     │
                     └─────────────┘
           │
        ┌──▼───────────────────────┐
        │   STATIC ASSETS SERVED    │
        │  Via Proxy Route:         │
        │  /api/proxy/{siteId}      │
        └─────────���────────────────┘
           │
        ┌──▼───────────────────────┐
        │   PUBLIC URL              │
        │  https://app.com/api/     │
        │  proxy/{siteId}/index.html│
        └──────────────────────────┘
```

### **Architecture Explanation**
| Component | Role | Technology |
|-----------|------|-----------|
| **Frontend** | User interface for auth & uploads | React 19 + Next.js 16 |
| **API Routes** | Backend logic & file serving | Next.js API Routes |
| **Authentication** | User login/registration | Firebase Auth |
| **Storage** | Uploaded files & assets | Firebase Storage / Cloud |
| **Proxy Route** | Serves hosted websites | `/api/proxy/{siteId}` |
| **Styling** | UI components | Tailwind CSS 4 |

---

## **3.5 System Design**

### **Input → Process → Output**

```
INPUT PHASE
────────────────────────────────────────────────────────────
1. User Registration/Login
   ├─ Email + Password → Firebase Auth
   └─ Returns: Auth token + User ID

2. File Upload
   ├─ User selects folder (HTML, CSS, JS)
   ├─ Files → FormData
   └─ Sent to: /api/upload endpoint


PROCESS PHASE
────────────────────────────────────────────────────────────
1. Authentication Verification
   ├─ Extract Firebase token from request
   ├─ Verify token with Firebase Admin SDK
   └─ Confirm user identity

2. File Processing
   ├─ Parse FormData
   ├─ Validate file types (HTML, CSS, JS, images, etc.)
   ├─ Check file size limits
   └─ Organize files in storage structure

3. Storage & Indexing
   ├─ Create unique Site ID (UUID or timestamp-based)
   ├─ Store files in Firebase Storage
   ├─ Save metadata in database:
   │  ├─ siteId
   │  ├─ userId
   │  ├─ uploadDate
   │  ├─ fileCount
   │  └─ indexFile (usually index.html)
   └─ Generate public URL

4. Proxy Configuration
   ├─ Map siteId → file location
   ├─ Set up routing rules
   └─ Cache file mappings


OUTPUT PHASE
────────────────────────────────────────────────────────────
1. Upload Response
   ├─ HTTP 201 Created
   ├─ Response body:
   │  {
   │    "success": true,
   │    "siteId": "abc123xyz",
   │    "url": "https://app.com/api/proxy/abc123xyz",
   │    "previewUrl": "https://app.com/api/proxy/abc123xyz/index.html"
   │  }
   └─ User redirected to dashboard

2. Live Preview
   ├─ When user visits /api/proxy/{siteId}
   ├─ Route fetches files from storage
   ├─ Serves index.html with assets
   └─ Browser renders live website

3. User Dashboard
   ├─ Lists all user's uploads
   ├─ Shows site URLs
   ├─ Allows delete/manage operations
   └─ Copy link functionality
```

---

## **3.6 Database Design**

### **Data Model**

```typescript
// USERS TABLE
interface User {
  uid: string;              // Firebase UID (primary key)
  email: string;            // User's email
  displayName: string;      // User's profile name
  createdAt: timestamp;     // Account creation date
  lastLogin: timestamp;     // Last login time
  photoURL?: string;        // Profile picture (optional)
}

// SITES TABLE
interface Site {
  siteId: string;           // Unique identifier (primary key)
  userId: string;           // Foreign key → Users.uid
  title: string;            // Website name (e.g., "My Portfolio")
  description?: string;     // Optional description
  uploadDate: timestamp;    // When site was uploaded
  indexFile: string;        // Main file (usually "index.html")
  totalFiles: number;       // Count of uploaded files
  fileSize: number;         // Total size in bytes
  isPublic: boolean;        // Access control flag
  storageLocation: string;  // Path in Firebase Storage
  createdAt: timestamp;
  updatedAt: timestamp;
}

// SITE_FILES TABLE
interface SiteFile {
  fileId: string;           // Primary key
  siteId: string;           // Foreign key → Sites.siteId
  fileName: string;         // File name (e.g., "style.css")
  filePath: string;         // Relative path in upload
  fileType: string;         // MIME type (text/html, text/css)
  fileSize: number;         // Size in bytes
  uploadedAt: timestamp;
  storageUrl: string;       // URL in Firebase Storage
}

// UPLOAD_STATS TABLE (Analytics)
interface UploadStats {
  statsId: string;
  siteId: string;           // Foreign key
  viewCount: number;        // Times accessed
  lastViewed: timestamp;
  totalBandwidth: number;   // Data served (bytes)
  uniqueVisitors: number;
}
```

### **Table Relationships**
```
Users (1) ──────→ (Many) Sites
           └──────→ (Many) UploadStats

Sites (1) ──────→ (Many) SiteFiles
      └──────→ (Many) UploadStats
```

### **Schema Explanation**
| Table | Purpose | Key Fields |
|-------|---------|-----------|
| **Users** | Authentication & user profile | uid, email, displayName |
| **Sites** | Metadata for each upload | siteId, userId, storageLocation |
| **SiteFiles** | Individual file tracking | fileId, siteId, filePath, fileSize |
| **UploadStats** | Analytics & usage tracking | siteId, viewCount, lastViewed |

---

## **3.7 System Flow**

### **Step-by-Step User Journey**

```
STEP 1: USER REGISTRATION
─────────────────────────────────────────────────────────
1. User visits https://your-app.com
2. Clicks "Sign Up"
3. Enters: Email, Password, Display Name
4. Frontend sends to Firebase Authentication
5. Firebase validates & creates user
6. User account created with unique UID
7. Redirect to Dashboard

┌─────────────────────────────────────────────────────────┐
│ REQUEST:                                                │
│ POST /auth/signup                                       │
│ { email, password, displayName }                        │
│                                                         │
│ RESPONSE (201):                                         │
│ { uid, email, token, message: "Account created" }      │
└─────────────────────────────────────────────────────────┘


STEP 2: USER LOGIN
─────────────────────────────────────────────────────────
1. User enters Email & Password
2. Firebase validates credentials
3. Returns authentication token
4. Token stored in browser (localStorage/cookie)
5. User can now access protected routes
6. Dashboard loads with user's previous uploads

┌─────────────────────────────────────────────────────────┐
│ REQUEST:                                                │
│ POST /auth/login                                        │
│ { email, password }                                     │
│                                                         │
│ RESPONSE (200):                                         │
│ { uid, token, email, message: "Login successful" }     │
└─────────────────────────────────────────────────────────┘


STEP 3: FILE SELECTION
─────────────────────────────────────────────────────────
1. User clicks "Upload Website" button
2. File picker opens (directory selection)
3. User selects folder containing:
   ├─ index.html (required)
   ├─ styles.css (optional)
   ├─ script.js (optional)
   └─ images/ (optional assets)
4. All files queued for upload

Files Selected:
├─ index.html (2.5 KB)
├─ style.css (4.1 KB)
├─ script.js (8.3 KB)
└─ assets/
   ├─ logo.png (45 KB)
   └─ bg.jpg (120 KB)


STEP 4: FILE UPLOAD & VALIDATION
─────────────────────────────────────────────────────────
1. Frontend packages files into FormData
2. Retrieves auth token from storage
3. Sends POST request with files

┌─────────────────────────────────────────────────────────┐
│ REQUEST:                                                │
│ POST /api/upload                                        │
│ Headers: { Authorization: "Bearer {token}" }           │
│ Body: FormData                                          │
│   ├─ file: index.html                                   │
│   ├─ file: style.css                                    │
│   ├─ file: script.js                                    │
│   └─ files: [asset files...]                           │
│                                                         │
│ SERVER VALIDATION:                                      │
│ ✓ Token verified with Firebase                         │
│ ✓ File types validated (whitelist)                     │
│ ✓ Total size < 50MB limit                              │
│ ✓ index.html exists                                     │
│ ✓ No malicious files detected                          │
└─────────────────────────────────────────────────────────┘


STEP 5: FILE STORAGE & INDEXING
─────────────────────────────────────────────────────────
1. Backend receives validated files
2. Generates unique siteId (e.g., "site_abc123xyz")
3. Creates directory in Firebase Storage:
   gs://bucket/sites/site_abc123xyz/
4. Uploads each file while preserving directory structure:
   gs://bucket/sites/site_abc123xyz/index.html
   gs://bucket/sites/site_abc123xyz/style.css
   gs://bucket/sites/site_abc123xyz/script.js
   gs://bucket/sites/site_abc123xyz/assets/logo.png
   gs://bucket/sites/site_abc123xyz/assets/bg.jpg

5. Saves metadata to database (Sites table):
   {
     siteId: "site_abc123xyz",
     userId: "user_123",
     title: "My Portfolio",
     indexFile: "index.html",
     totalFiles: 5,
     fileSize: 179.9,
     storageLocation: "gs://bucket/sites/site_abc123xyz",
     uploadDate: "2026-04-24T10:30:00Z"
   }


STEP 6: RESPONSE & PREVIEW URL GENERATION
───────────────────────────────────���─────────────────────
1. Backend returns success response with siteId
2. Frontend receives response

┌─────────────────────────────────────────────────────────┐
│ RESPONSE (201 Created):                                 │
│ {                                                       │
│   "success": true,                                      │
│   "siteId": "site_abc123xyz",                           │
│   "url": "https://app.com/api/proxy/site_abc123xyz",   │
│   "message": "Site uploaded successfully!"             │
│ }                                                       │
└─────────────────────────────────────────────────────────┘

3. Frontend shows preview URL to user
4. User can copy link or view immediately


STEP 7: LIVE PREVIEW (SERVING FILES)
─────────────────────────────────────────────────────────
1. User (or anyone) visits:
   https://app.com/api/proxy/site_abc123xyz

2. Next.js proxy route handler receives request:
   `/api/proxy/[siteId]/[[...filePath]].ts`

3. Server logic:
   ├─ Extract siteId: "site_abc123xyz"
   ├─ Query database for site metadata
   ├─ Verify site exists & is public
   ├─ If no filePath provided → serve index.html
   ├─ Construct file path in Firebase Storage
   ├─ Fetch file from storage
   ├─ Determine MIME type (text/html, text/css, etc.)
   ├─ Set response headers (Content-Type, Cache-Control)
   └─ Stream file content to browser

4. Browser receives index.html
5. Browser parses HTML and discovers referenced assets:
   ├─ <link rel="stylesheet" href="style.css">
   ├─ <script src="script.js"></script>
   └─ <img src="assets/logo.png">

6. Browser makes additional requests:
   ├─ GET /api/proxy/site_abc123xyz/style.css
   ├─ GET /api/proxy/site_abc123xyz/script.js
   └─ GET /api/proxy/site_abc123xyz/assets/logo.png

7. Proxy handles each request same as Step 3
8. All assets loaded & website renders live


STEP 8: DASHBOARD VIEW
─────────────────────────────────────────────────────────
1. User returns to dashboard
2. Frontend queries: GET /api/sites
3. Backend fetches all sites by userId
4. Returns list with metadata:

┌─────────────────────────────────────────────────────────┐
│ RESPONSE:                                               │
│ {                                                       │
│   "sites": [                                            │
│     {                                                   │
│       "siteId": "site_abc123xyz",                       │
│       "title": "My Portfolio",                          │
│       "uploadDate": "2026-04-24T10:30:00Z",            │
│       "totalFiles": 5,                                  │
│       "fileSize": 179.9,                                │
│       "url": "https://app.com/api/proxy/site_abc123xyz",│
│       "viewCount": 42,                                  │
│       "lastViewed": "2026-04-24T15:45:00Z"             │
│     }                                                   │
│   ]                                                     │
│ }                                                       │
└─────────────────────────────────────────────────────────┘

5. Dashboard displays all uploads with:
   ├─ Site title & thumbnail preview
   ├─ Public shareable link
   ├─ Upload date
   ├─ File count & size
   ├─ View statistics
   └─ Delete button


STEP 9: SHARING & ACCESS
─────────────────────────────────────────────────────────
1. User clicks "Copy Link"
2. Link copied: https://app.com/api/proxy/site_abc123xyz
3. User shares with anyone (no login required to view)
4. Public user visits link
5. Proxy route serves website same as Step 7
6. View count incremented in database
```

---

## **3.8 System Testing**

### **Test Cases & Practical Examples**

```javascript
// TEST 1: USER REGISTRATION
describe('User Registration', () => {
  test('should create new account with valid email', async () => {
    const response = await fetch('/api/auth/signup', {
      method: 'POST',
      body: JSON.stringify({
        email: 'user@example.com',
        password: 'SecurePass123!',
        displayName: 'John Doe'
      })
    });
    
    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty('uid');
    expect(response.body).toHaveProperty('token');
  });

  test('should reject duplicate email', async () => {
    const response = await fetch('/api/auth/signup', {
      method: 'POST',
      body: JSON.stringify({
        email: 'existing@example.com',
        password: 'Pass123!',
        displayName: 'Another User'
      })
    });
    
    expect(response.status).toBe(400);
    expect(response.body.error).toContain('already exists');
  });
});


// TEST 2: FILE UPLOAD
describe('File Upload', () => {
  test('should upload valid website folder', async () => {
    const formData = new FormData();
    formData.append('files', htmlFile);
    formData.append('files', cssFile);
    formData.append('files', jsFile);
    
    const response = await fetch('/api/upload', {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${token}` },
      body: formData
    });
    
    expect(response.status).toBe(201);
    expect(response.body.siteId).toMatch(/^site_[a-z0-9]+$/);
    expect(response.body.url).toContain('/api/proxy/');
  });

  test('should reject files without index.html', async () => {
    const formData = new FormData();
    formData.append('files', cssFile);  // No index.html
    
    const response = await fetch('/api/upload', {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${token}` },
      body: formData
    });
    
    expect(response.status).toBe(400);
    expect(response.body.error).toContain('index.html required');
  });

  test('should reject files exceeding size limit', async () => {
    const largeFile = createFile(60 * 1024 * 1024); // 60MB
    const formData = new FormData();
    formData.append('files', largeFile);
    
    const response = await fetch('/api/upload', {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${token}` },
      body: formData
    });
    
    expect(response.status).toBe(413);
    expect(response.body.error).toContain('exceeds limit');
  });
});


// TEST 3: PROXY ROUTE (FILE SERVING)
describe('Proxy Route', () => {
  test('should serve index.html for root request', async () => {
    const response = await fetch(
      '/api/proxy/site_abc123xyz'
    );
    
    expect(response.status).toBe(200);
    expect(response.headers['content-type']).toContain('text/html');
    expect(response.body).toContain('<html>');
  });

  test('should serve CSS files with correct MIME type', async () => {
    const response = await fetch(
      '/api/proxy/site_abc123xyz/style.css'
    );
    
    expect(response.status).toBe(200);
    expect(response.headers['content-type']).toContain('text/css');
  });

  test('should serve images with proper headers', async () => {
    const response = await fetch(
      '/api/proxy/site_abc123xyz/assets/logo.png'
    );
    
    expect(response.status).toBe(200);
    expect(response.headers['content-type']).toContain('image/png');
  });

  test('should return 404 for non-existent site', async () => {
    const response = await fetch(
      '/api/proxy/site_nonexistent'
    );
    
    expect(response.status).toBe(404);
    expect(response.body.error).toContain('Site not found');
  });
});


// TEST 4: DASHBOARD & SITE LISTING
describe('User Dashboard', () => {
  test('should list all user uploads', async () => {
    const response = await fetch('/api/sites', {
      headers: { 'Authorization': `Bearer ${token}` }
    });
    
    expect(response.status).toBe(200);
    expect(Array.isArray(response.body.sites)).toBe(true);
    expect(response.body.sites[0]).toHaveProperty('siteId');
    expect(response.body.sites[0]).toHaveProperty('uploadDate');
  });

  test('should update view count on site access', async () => {
    // First view
    await fetch('/api/proxy/site_abc123xyz');
    
    // Check stats
    const response = await fetch(
      '/api/sites/site_abc123xyz/stats',
      { headers: { 'Authorization': `Bearer ${token}` } }
    );
    
    expect(response.body.viewCount).toBeGreaterThan(0);
  });
});


// TEST 5: AUTHENTICATION
describe('Authentication', () => {
  test('should reject requests without token', async () => {
    const response = await fetch('/api/upload', {
      method: 'POST',
      body: formData
      // No Authorization header
    });
    
    expect(response.status).toBe(401);
    expect(response.body.error).toContain('Unauthorized');
  });

  test('should reject invalid tokens', async () => {
    const response = await fetch('/api/sites', {
      headers: { 'Authorization': 'Bearer invalid_token_xyz' }
    });
    
    expect(response.status).toBe(401);
    expect(response.body.error).toContain('Invalid token');
  });
});


// TEST 6: INTEGRATION TEST (Complete Flow)
describe('Complete User Journey', () => {
  test('should execute full upload and preview flow', async () => {
    // 1. Register user
    const signupRes = await fetch('/api/auth/signup', {
      method: 'POST',
      body: JSON.stringify({
        email: 'test@example.com',
        password: 'Test123!',
        displayName: 'Test User'
      })
    });
    const token = signupRes.body.token;

    // 2. Upload site
    const formData = new FormData();
    formData.append('files', htmlFile);
    formData.append('files', cssFile);
    
    const uploadRes = await fetch('/api/upload', {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${token}` },
      body: formData
    });
    const { siteId, url } = uploadRes.body;

    // 3. Access preview
    const previewRes = await fetch(url);
    expect(previewRes.status).toBe(200);
    expect(previewRes.body).toContain('<html>');

    // 4. Verify in dashboard
    const dashRes = await fetch('/api/sites', {
      headers: { 'Authorization': `Bearer ${token}` }
    });
    const uploadedSite = dashRes.body.sites.find(s => s.siteId === siteId);
    expect(uploadedSite).toBeDefined();
    expect(uploadedSite.viewCount).toBeGreaterThan(0);
  });
});
```

### **Manual Testing Checklist**

```markdown
## Manual Testing Workflow

### Browser Testing
- [ ] Test on Chrome, Firefox, Safari
- [ ] Test responsive design (mobile, tablet, desktop)
- [ ] Verify file upload with drag & drop
- [ ] Test preview link sharing
- [ ] Verify asset loading (images, stylesheets, scripts)

### Performance Testing
- [ ] Upload large file (40+ MB) - should warn or reject
- [ ] Upload 100+ files in single upload
- [ ] Measure page load time for proxy route
- [ ] Check caching headers on static assets

### Security Testing
- [ ] Attempt SQL injection in login form
- [ ] Try uploading .php/.exe files - should reject
- [ ] Attempt access other user's sites (auth check)
- [ ] Test CORS headers on proxy route
- [ ] Verify sensitive data not exposed in responses

### Edge Cases
- [ ] Upload files with special characters in name
- [ ] Upload nested folders (assets/images/subfolder)
- [ ] Login with uppercase/lowercase email variations
- [ ] Delete site and verify storage cleanup
- [ ] Refresh page during file upload
```

---

## **Summary Table**

| Section | Key Points |
|---------|-----------|
| **3.3 Analysis** | Path-based hosting, no DNS needed, static files only |
| **3.4 Architecture** | React frontend → Next.js API → Firebase storage → Proxy route |
| **3.5 Design** | Input: Upload folder \| Process: Validate & store \| Output: Share URL |
| **3.6 Database** | Users, Sites, SiteFiles, UploadStats tables with relationships |
| **3.7 Flow** | 9 clear steps from signup → file upload → live preview → sharing |
| **3.8 Testing** | Unit tests for auth, upload, proxy; integration tests; manual checks |

---

**Generated:** 2026-04-24  
**Project:** Hosting Platform (School Project)  
**Repository:** https://github.com/abdullateef36/Hosting-Platform  
**Language Composition:** TypeScript 98.4% | JavaScript 1.5% | CSS 0.1%

---

This documentation provides a complete roadmap for understanding, implementing, and testing your Hosting Platform system! 🚀