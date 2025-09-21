# API Setup Instructions

## Setting Up Your Own MockAPI Endpoint

To complete this lab, you need to create your own API endpoint. The current code uses a placeholder endpoint that may not work for you.

### Option 1: Using MockAPI.io (Recommended)

1. Go to [https://mockapi.io/](https://mockapi.io/)
2. Sign up for a free account
3. Create a new project
4. Create a new resource called "users" with the following fields:
   - `name` (String)
   - `jobTitle` (String) 
   - `companyName` (String)
5. Copy your API endpoint URL
6. Replace the `API_URL` constant in `src/App.js` with your endpoint

Example:
```javascript
const API_URL = 'https://your-project-id.mockapi.io/api/users'
```

### Option 2: Using JSON Server (Local Development)

1. Install JSON Server globally:
   ```bash
   npm install -g json-server
   ```

2. Create a `db.json` file in your project root:
   ```json
   {
     "users": []
   }
   ```

3. Start the JSON server:
   ```bash
   json-server --watch db.json --port 3001
   ```

4. Update the API_URL in `src/App.js`:
   ```javascript
   const API_URL = 'http://localhost:3001/users'
   ```

## Testing Your API

Once you've set up your API endpoint:

1. Run the React application:
   ```bash
   npm start
   ```

2. Try adding a new user using the form
3. Verify the user appears in the list
4. Test the delete functionality
5. Test the update functionality

## Troubleshooting

- Make sure your API endpoint is accessible (try opening it in a browser)
- Check the browser's Network tab for any failed requests
- Ensure your API supports CORS if you're using a local JSON server
- Verify the field names in your API match the ones used in the code (`name`, `jobTitle`, `companyName`)

## CRUD Operations Implemented

- **CREATE (POST)**: Add new users via the form
- **READ (GET)**: Display all users from the API
- **UPDATE (PUT)**: Update existing users via individual forms
- **DELETE (DELETE)**: Remove users with the delete button

All operations automatically refresh the user list after completion.
