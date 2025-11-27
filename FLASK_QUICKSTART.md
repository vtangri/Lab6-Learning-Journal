# Flask Backend Quick Start Guide

This guide will help you run the Learning Journal PWA with Flask backend locally.

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

## Installation

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Verify file structure**:
   ```
   .
   ├── flask_app.py
   ├── requirements.txt
   ├── templates/
   │   ├── index.html
   │   ├── journal.html
   │   ├── about.html
   │   └── projects.html
   ├── static/
   │   ├── css/
   │   ├── js/
   │   ├── img/
   │   ├── manifest.json
   │   └── backend/
   │       └── reflections.json
   └── backend/
       └── reflections.json
   ```

## Running the Application

1. **Start the Flask server**:
   ```bash
   python flask_app.py
   ```

2. **Open your browser** and navigate to:
   ```
   http://localhost:5000
   ```

3. **Test the API endpoints**:
   - View all reflections: `http://localhost:5000/reflections`
   - Journal page: `http://localhost:5000/journal.html`

## API Endpoints

### GET /reflections
Get all journal entries.

**Response**:
```json
{
  "success": true,
  "reflections": [...],
  "count": 5
}
```

### POST /add_reflection
Add a new journal entry.

**Request Body**:
```json
{
  "weekOfJournal": 15,
  "journalName": "Learning Flask",
  "journalDate": "2024-11-25",
  "taskName": "Built Flask backend",
  "taskDescription": "Created a Flask application with REST API endpoints for managing journal entries...",
  "technologies": ["Python", "Flask", "JSON"]
}
```

**Response**:
```json
{
  "success": true,
  "message": "Reflection added successfully",
  "reflection": {...},
  "totalReflections": 6
}
```

### PUT /reflection/<id>
Update an existing journal entry.

**Request Body**: Same as POST, but all fields are optional (only include fields to update).

**Response**:
```json
{
  "success": true,
  "message": "Reflection updated successfully",
  "reflection": {...}
}
```

### DELETE /reflection/<id>
Delete a journal entry.

**Response**:
```json
{
  "success": true,
  "message": "Reflection deleted successfully",
  "totalReflections": 5
}
```

## Features

✅ **Create reflections** - Add new journal entries via the form
✅ **Read reflections** - View all entries on the journal page
✅ **Update reflections** - Edit existing entries (click Edit button)
✅ **Delete reflections** - Remove entries (click Delete button)

## Troubleshooting

### Port Already in Use
If port 5000 is already in use, modify `flask_app.py`:
```python
app.run(debug=True, host='0.0.0.0', port=5001)  # Change port
```

### Module Not Found
Ensure you're in the project directory and dependencies are installed:
```bash
pip install -r requirements.txt
```

### JSON File Not Found
Ensure `static/backend/reflections.json` exists. If not, create it:
```bash
mkdir -p static/backend
echo "[]" > static/backend/reflections.json
```

### CORS Errors
The app includes `flask-cors` for CORS support. If you see CORS errors:
1. Check that `flask-cors` is installed: `pip install flask-cors`
2. Verify the CORS configuration in `flask_app.py`

## Development Tips

- **Debug mode**: The app runs in debug mode by default (auto-reload on changes)
- **JSON file location**: Reflections are stored in `static/backend/reflections.json`
- **API testing**: Use tools like Postman or curl to test API endpoints
- **Browser console**: Check browser console for JavaScript errors

## Next Steps

1. **Deploy to PythonAnywhere** - See `DEPLOYMENT.md`
2. **Add authentication** - Secure your API endpoints
3. **Database integration** - Replace JSON file with a database
4. **Add more features** - Search, filtering, pagination, etc.

