# Development Instructions

## Getting Started

### Prerequisites

- Node.js 20.x or higher
- npm or yarn

### Initial Setup

1. Navigate to the source directory:
   \`\`\`bash
   cd source
   \`\`\`

2. Install dependencies:
   \`\`\`bash
   npm install
   \`\`\`

3. (Optional) Create a `.env` file to customize settings:
   \`\`\`
   PORT=3000
   ADMIN_TOKEN=your-secure-token
   ENCRYPTION_ENABLED=false
   \`\`\`

## Running the Application

### Development Mode

\`\`\`bash
npm run dev
# or
npm start
\`\`\`

The server will start on `http://localhost:3000`

### Production Deployment

\`\`\`bash
npm start
\`\`\`

## Accessing the Application

1. **Chat Client**: Open `http://localhost:3000` in your browser
2. **Admin Dashboard**: Open `http://localhost:3000/admin?token=admin123`

## Multi-Tab Testing

To test real-time chat functionality:

1. Open `http://localhost:3000` in Tab 1
2. Enter nickname: "Alice"
3. Open `http://localhost:3000` in Tab 2
4. Enter nickname: "Bob"
5. Both tabs will show presence updates
6. Messages sent from Tab 1 will appear in Tab 2 and vice versa

## Testing Multi-Room Functionality

1. In Tab 1 (Alice), type: `/create engineering`
2. In Tab 1, type: `/join engineering`
3. In Tab 1, type: "Engineering chat here"
4. Tab 2 (Bob) still in global room, won't see message
5. In Tab 2, type: `/join engineering`
6. Now Tab 2 sees messages in engineering room

## Testing Direct Messages

1. In Tab 1 (Alice), type: `/dm Bob Hi Bob!`
2. In Tab 2 (Bob), you'll see a DM notification

## Admin Dashboard

### Accessing Admin Panel

\`\`\`
http://localhost:3000/admin?token=admin123
\`\`\`

Default credentials:
- Token: `admin123`

### Changing Admin Token

Edit `source/common/config.js`:
\`\`\`javascript
ADMIN_TOKEN: 'your-new-token'
\`\`\`

Or set environment variable:
\`\`\`bash
ADMIN_TOKEN=your-new-token npm start
\`\`\`

### Admin Dashboard Features

- **Online Users**: Real-time count of connected users
- **Total Messages**: Cumulative message count
- **Messages/Min**: Live graph showing message rate
- **Online Users List**: Names of all connected users
- **Recent Messages**: Last 20 messages with timestamps
- **Auto-refresh**: Dashboard updates every 5 seconds

## Logs and Debugging

### Viewing Chat Logs

Chat logs are stored in: `source/server/logs/chat_log.json`

To view last 100 messages via API:
\`\`\`bash
curl "http://localhost:3000/admin/api/logs?token=admin123"
\`\`\`

### Server Logs

Check console output for server logs:
- Connection events
- Message events
- Room creation/joining events
- Disconnection events

### Debugging Tips

1. Open browser DevTools (F12)
2. Check Console tab for client-side logs
3. Check Network tab to see Socket.IO events
4. Check Terminal for server logs

## Running Tests

### E2E Tests

\`\`\`bash
# Terminal 1: Start server
npm start

# Terminal 2: Run tests
npm run test:e2e
\`\`\`

The test suite will:
1. Connect 2 test clients
2. Exchange messages
3. Verify presence updates
4. Check REST API endpoints
5. Validate server health

## Troubleshooting

### Issue: "Port 3000 already in use"

**Solution:**
\`\`\`bash
PORT=3001 npm start
\`\`\`

### Issue: Admin dashboard shows "Unauthorized"

**Solution:**
- Verify token in URL: `?token=admin123`
- Check ADMIN_TOKEN in `config.js`
- Try different token in environment variable

### Issue: Messages not appearing

**Solution:**
1. Check client is in same room
2. Verify Socket.IO connection in DevTools
3. Check server logs for errors
4. Refresh browser page

### Issue: Chat logs not persisting

**Solution:**
1. Verify `source/server/logs/` directory exists:
   \`\`\`bash
   mkdir -p source/server/logs
   \`\`\`
2. Check file permissions
3. Verify disk space available

## Performance Optimization

### For Development

Use nodemon for auto-reload:
\`\`\`bash
npm install --save-dev nodemon
npx nodemon source/server/server.js
\`\`\`

### For Production

1. Set NODE_ENV:
   \`\`\`bash
   NODE_ENV=production npm start
   \`\`\`

2. Use PM2 for process management:
   \`\`\`bash
   npm install -g pm2
   pm2 start source/server/server.js
   \`\`\`

## Security Checklist

Before deploying:

1. Change default admin token
2. Enable HTTPS/WSS in production
3. Add rate limiting for API endpoints
4. Implement message validation
5. Add user authentication
6. Use environment variables for sensitive data

## Database Backup

To backup chat logs:
\`\`\`bash
cp source/server/logs/chat_log.json source/server/logs/chat_log.backup.json
\`\`\`

## Additional Resources

- [Socket.IO Documentation](https://socket.io/docs/)
- [Express.js Guide](https://expressjs.com/)
- [Node.js Documentation](https://nodejs.org/docs/)

## Getting Help

If you encounter issues:

1. Check `INSTRUCTION.md` troubleshooting section
2. Review `README.md` for feature documentation
3. Check server console logs
4. Verify all dependencies are installed: `npm install`
5. Try clearing browser cache and restarting server
