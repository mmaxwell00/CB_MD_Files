# Daily Email Digest

Automated daily email digest that categorizes your Gmail into prioritized lists.

## How It Works

The email digest script (`email-digest.js`) runs automatically every day at **8:00 AM** and:

1. **Fetches** emails from the last 24 hours via Gmail API
2. **Separates** them into two categories:
   - 📩 **Internal emails** (@cloudbees.com)
   - 📬 **External emails** (all others)
3. **Prioritizes** each category:
   - 🎯 **Direct** (sent only to you) - **Priority**
   - 👥 **Multi-Recipient** (CC'd or sent to lists)
4. **Saves** the digest to: `email-digest-YYYY-MM-DD.txt`

## Today's Digest

```bash
cat ~/Claude/nanoclaw/email-digest-$(date +%Y-%m-%d).txt
```

Or simply open the file in your favorite text editor.

## Manual Run

To generate the digest immediately (doesn't wait for 8 AM):

```bash
cd ~/Claude/nanoclaw
node email-digest.js
```

## Schedule Management

### View Status
```bash
launchctl list | grep emaildigest
```

### Disable Daily Run
```bash
launchctl unload ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
```

### Re-enable Daily Run
```bash
launchctl load ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
```

### Change Schedule Time

Edit the plist file to change the hour (currently 8 AM):

```bash
nano ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
```

Change the `Hour` value (0-23 for midnight to 11 PM), then reload:

```bash
launchctl unload ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
launchctl load ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
```

## Logs

Check if the script is running properly:

```bash
# Standard output
tail -f ~/Claude/nanoclaw/logs/email-digest.log

# Errors (if any)
tail -f ~/Claude/nanoclaw/logs/email-digest-error.log
```

## Switching to Slack/Telegram Later

When you're ready to receive the digest via Slack or Telegram instead of a file:

1. **Set up the messaging channel** in nanoclaw:
   - For Telegram: Follow instructions in `.claude/skills/add-telegram/SKILL.md`
   - For Slack: Follow instructions in `.claude/skills/add-slack/SKILL.md`

2. **Create a nanoclaw scheduled task** that sends the digest:
   - Start nanoclaw: `npm start`
   - From your messaging channel, tell the agent:
     ```
     @Andy every day at 8am, check my Gmail for emails from the last 24 hours.
     Create two lists: internal (@cloudbees.com) and external emails.
     Prioritize each list by direct emails first, then multi-recipient.
     Send me the formatted digest.
     ```

3. **Disable the file-based script**:
   ```bash
   launchctl unload ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
   ```

## Gmail Authorization

If Gmail access stops working (token expired):

```bash
# Remove old credentials
rm ~/.gmail-mcp/credentials.json

# Re-authorize
npx -y @gongrzhe/server-gmail-autoauth-mcp auth
```

A browser window will open - sign in and grant access.

## Troubleshooting

### Script not running
1. Check if launch agent is loaded: `launchctl list | grep emaildigest`
2. Check logs: `tail ~/Claude/nanoclaw/logs/email-digest-error.log`

### No emails in digest
- Verifies Gmail authorization is still valid
- Check if you have emails from the last 24 hours

### "Module not found" errors
```bash
cd ~/Claude/nanoclaw
npm install
```

## File Locations

- **Script**: `~/Claude/nanoclaw/email-digest.js`
- **Daily digests**: `~/Claude/nanoclaw/email-digest-YYYY-MM-DD.txt`
- **Launch agent**: `~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist`
- **Logs**: `~/Claude/nanoclaw/logs/`
- **Gmail credentials**: `~/.gmail-mcp/credentials.json`
