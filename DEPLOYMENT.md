# PythonAnywhere Deployment Guide

This guide will help you deploy your Learning Journal PWA with Flask backend on PythonAnywhere.

## Prerequisites

1. A PythonAnywhere account (free tier works)
2. Your project files uploaded to PythonAnywhere
3. Basic familiarity with PythonAnywhere's web interface

## Step 1: Upload Your Files

1. **Access the Files tab** in your PythonAnywhere dashboard
2. **Create a directory** for your project (e.g., `mysite/`)
3. **Upload all project files** to this directory:
   - `flask_app.py` (main Flask application)
   - `requirements.txt`
   - `templates/` directory (with all HTML files)
   - `static/` directory (with css/, js/, img/ subdirectories)
   - `backend/` directory (with reflections.json)

Your directory structure should look like:
```
mysite/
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
    └── reflections.json (backup/fallback)
```

## Step 2: Install Dependencies

1. **Open a Bash console** in PythonAnywhere
2. **Navigate to your project directory**:
   ```bash
   cd ~/mysite
   ```
3. **Create a virtual environment** (recommended):
   ```bash
   python3.10 -m venv venv
   source venv/bin/activate
   ```
4. **Install requirements**:
   ```bash
   pip install --user -r requirements.txt
   ```

## Step 3: Configure the Web App

1. **Go to the Web tab** in your PythonAnywhere dashboard
2. **Click "Add a new web app"** (or edit existing one)
3. **Choose Python 3.10** (or latest available)
4. **Select "Manual configuration"** (not Flask)
5. **Click Next** and then **Finish**

## Step 4: Set Up WSGI Configuration

1. **Click on the WSGI configuration file link** in the Web tab
2. **Delete all existing content** and replace with:

```python
import sys
import os

# Add your project directory to the path
path = '/home/yourusername/mysite'
if path not in sys.path:
    sys.path.insert(0, path)

# Change to your project directory
os.chdir(path)

# Import your Flask app
from flask_app import app as application
```

**Important**: Replace `yourusername` with your actual PythonAnywhere username!

3. **Save the file**

## Step 5: Configure Static Files

1. **In the Web tab**, scroll down to **Static files**
2. **Add static file mappings**:
   - URL: `/static/`
   - Directory: `/home/yourusername/mysite/static/`
3. **Add additional mappings** (optional, for direct access):
   - URL: `/css/`
   - Directory: `/home/yourusername/mysite/static/css/`
   - URL: `/js/`
   - Directory: `/home/yourusername/mysite/static/js/`
   - URL: `/img/`
   - Directory: `/home/yourusername/mysite/static/img/`

## Step 6: Reload Your Web App

1. **Click the green "Reload" button** in the Web tab
2. **Wait a few seconds** for the app to reload
3. **Visit your website** at `https://yourusername.pythonanywhere.com`

## Step 7: Test Your Application

1. **Visit the home page**: `https://yourusername.pythonanywhere.com/`
2. **Test the journal page**: `https://yourusername.pythonanywhere.com/journal.html`
3. **Try adding a reflection** using the form
4. **Test editing a reflection** (click Edit button)
5. **Test deleting a reflection** (click Delete button)

## Troubleshooting

### Issue: 500 Internal Server Error

**Solution**: Check the error log in the Web tab:
1. Click on "Error log" link
2. Look for Python errors
3. Common issues:
   - Missing dependencies: Run `pip install --user -r requirements.txt`
   - Wrong path in WSGI file: Check your username and directory path
   - JSON file not found: Ensure `backend/reflections.json` exists

### Issue: Static Files Not Loading

**Solution**: 
1. Check static file mappings in Web tab
2. Verify file paths are correct
3. Ensure files are in the `static/` directory

### Issue: CORS Errors

**Solution**: The Flask app includes `flask-cors`, but if you still see CORS errors:
1. Check that `flask-cors` is installed: `pip install --user flask-cors`
2. Verify the CORS configuration in `flask_app.py`

### Issue: Reflections Not Saving

**Solution**:
1. Check file permissions on `backend/reflections.json`
2. Ensure the directory exists: `mkdir -p ~/mysite/static/backend`
3. Check error logs for permission issues

## File Permissions

If you have permission issues, run in Bash console:
```bash
chmod 644 ~/mysite/backend/reflections.json
chmod 755 ~/mysite/backend
```

## Updating Your App

1. **Upload new files** via the Files tab
2. **Reload the web app** in the Web tab
3. **Clear browser cache** if changes don't appear

## API Endpoints

Your Flask app provides these API endpoints:

- `GET /reflections` - Get all journal entries
- `POST /add_reflection` - Add a new entry
- `PUT /reflection/<id>` - Update an entry
- `DELETE /reflection/<id>` - Delete an entry

## Notes

- **Free tier limitations**: Free accounts have some limitations on external requests
- **HTTPS**: PythonAnywhere provides HTTPS by default
- **Database**: Currently using JSON file storage. For production, consider upgrading to a database
- **Backups**: Regularly backup your `reflections.json` file

## Support

If you encounter issues:
1. Check PythonAnywhere's documentation
2. Review error logs in the Web tab
3. Test locally first with: `python flask_app.py`

## Next Steps

- Consider adding user authentication
- Implement a proper database (SQLite, PostgreSQL)
- Add search and filtering features
- Implement pagination for large datasets

