# Patient Portal Documents

A simple single-user healthcare patient portal application for managing PDF documents. Users can upload, view, download, and delete PDF files through a clean web interface.

## Project Overview

This full-stack application provides a document management system where users can:
- **Upload PDF files with validation** (PDF-only, max 10MB)
- **View all uploaded documents** in a table format with metadata
- **Download files** directly to their device
- **Delete files** from both the database and filesystem

### Tech Stack

**Frontend:**
- React 18 with Vite for fast development and building
- Axios for HTTP requests
- react-hot-toast for user notifications
- Modern CSS with custom styling

**Backend:**
- Node.js with Express.js framework
- Multer middleware for file upload handling
- SQLite database (better-sqlite3) for metadata storage
- CORS enabled for cross-origin requests

**Storage:**
- Local filesystem (`backend/uploads/`) for PDF files
- SQLite database (`backend/documents.db`) for file metadata

## Prerequisites

Before running the application, ensure you have:
- **Node.js** version 18 or higher installed
- **npm** (Node Package Manager) - comes with Node.js
- A modern web browser (Chrome, Firefox, Edge, Safari)

## How to Run Locally

### Step 1: Clone or Navigate to Project Directory

cd E:\FULLSTACKPROJECT### Step 2: Set Up Backend

1. Navigate to the backend directory:
cd backend2. Initialize npm (if package.json doesn't exist):
npm init -y3. Install backend dependencies:
npm install express cors multer better-sqlite34. Start the backend server:
node server.jsYou should see:

Step 2: Set Up Backend
1. Navigate to the backedn directory:
cd backendnd will automatically create:
- `backend/uploads/` folder for storing PDF files
- `backend/documents.db` SQLite database file

Keep this terminal window open - the backend server needs to keep running.

### Step 3: Set Up Frontend

1. Open a new terminal window and navigate to the frontend directory:
cd E:\FULLSTACKPROJECT\frontend2. Install frontend dependencies:
npm install3. Start the development server:
npm run devYou should see:

2.initialize npm (if package.json doesn't exist):

npm init -y: Access the Application

1. Open your web browser
2. Navigate to `http://localhost:5173`
3. You should see the Patient Portal Documents interface

### Running Both Services

You need **two terminal windows** running simultaneously:
- **Terminal 1:** Backend server (`node server.js` in `backend/` folder)
- **Terminal 2:** Frontend dev server (`npm run dev` in `frontend/` folder)

## Example API Calls

### Using cURL

#### 1. Upload a PDF File

curl -X POST http://localhost:4000/documents/upload \
  -F "file=@path/to/your/document.pdf"**Success Response (201 Created):**
{
  "id": 1,
  "filename": "document.pdf",
  "filepath": "backend/uploads/1765294781139-document.pdf",
  "filesize": 262400,
  "created_at": "2025-12-09T21:09:41.000Z"
}**Error Response (400 Bad Request):**
{
  "error": "Only PDF files are allowed"
}#### 2. List All Documents

curl http://localhost:4000/documents**Success Response (200 OK):**
[
  {
    "id": 1,
    "filename": "document.pdf",
    "filepath": "backend/uploads/1765294781139-document.pdf",
    "filesize": 262400,
    "created_at": "2025-12-09T21:09:41.000Z"
  },
  {
    "id": 2,
    "filename": "report.pdf",
    "filepath": "backend/uploads/1765294781145-report.pdf",
    "filesize": 512000,
    "created_at": "2025-12-09T21:10:15.000Z"
  }
]#### 3. Download a File

curl -OJ http://localhost:4000/documents/1The `-O` flag saves the file with its original name, and `-J` uses the filename from the Content-Disposition header.

**Success:** File downloads to your current directory

**Error Response (404 Not Found):**
{
  "error": "Document not found"
}#### 4. Delete a File

curl -X DELETE http://localhost:4000/documents/1**Success Response (200 OK):**on
{
  "message": "Deleted"
}**Error Response (404 Not Found):**
{
  "error": "Document not found"
}### Using Postman

#### 1. Upload a PDF File

- **Method:** `POST`
- **URL:** `http://localhost:4000/documents/upload`
- **Body:** Select `form-data`
- **Key:** `file` (type: File)
- **Value:** Click "Select Files" and choose a PDF file
- Click **Send**

#### 2. List All Documents

- **Method:** `GET`
- **URL:** `http://localhost:4000/documents`
- Click **Send**

#### 3. Download a File

- **Method:** `GET`
- **URL:** `http://localhost:4000/documents/1` (replace `1` with actual document ID)
- Click **Send**
- In Postman, click "Save Response" → "Save to a file" to download the PDF

#### 4. Delete a File

- **Method:** `DELETE`
- **URL:** `http://localhost:4000/documents/1` (replace `1` with actual document ID)
- Click **Send**

## Project Structure


3.install backend dependencies:
npm install express cors multer better-sqlite3ion
- ✅ View all uploaded documents with metadata
- ✅ Download files directly from the browser
- ✅ Delete files (removes from both database and filesystem)
- ✅ User-friendly error messages and notifications
- ✅ Responsive UI with modern design
- ✅ File size validation (max 10MB)
- ✅ File type validation (PDF only)

## Troubleshooting

### Backend won't start
- Ensure port 4000 is not already in use
- Check that all dependencies are installed: `npm install`
- Verify Node.js version: `node --version` (should be 18+)

### Frontend won't start
- Ensure port 5173 is not already in use
- Check that all dependencies are installed: `npm install`
- Verify the backend is running on port 4000

### Files not uploading
- Check that `backend/uploads/` folder exists and is writable
- Verify file is a PDF and under 10MB
- Check browser console for errors

### CORS errors
- Ensure backend CORS middleware is enabled (should be in `server.js`)
- Verify backend is running on `http://localhost:4000`

## License

This project is created for educational/assignment purposes.

4. start the backend server:
node server.js

you should see:
Backend listening on http://localhost:4000

The backend will automatically create:
->backend/uploads/ folder for storing PDF files
->backend/documents.db SQLite database file
Keep this terminal window open - the backend server needs to keep running.

Step 3: Set Up Frontend
1.Open a new terminal window and navigate to the frontend directory:
cd E:\FULLSTACKPROJECT\frontend

2.Install frontend dependencies
npm install

3.Start the development server:
npm run dev

You should see:
VITE v5.x.x  ready in xxx ms

➜  Local:   http://localhost:5173/


Step 4: Access the Application
1.Open your web browser
2.Navigate to http://localhost:5173
3.You should see the Patient Portal Documents interface

Running Both Services
You need two terminal windows running simultaneously:
->Terminal 1: Backend server (node server.js in backend/ folder)
->Terminal 2: Frontend dev server (npm run dev in frontend/ folder)

Example API Calls
Using cURL
1. Upload a PDF File
curl -X POST http
