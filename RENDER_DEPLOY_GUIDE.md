# 🌸 Deploy LazyBot to Render - Complete Guide 🌸

## Files to Upload to GitHub

Upload ONLY these files to your GitHub repository:

### ✅ Required Files:
1. `cloud_bot.py` - Main bot file
2. `requirements.txt` - Python dependencies  
3. `render.yaml` - Render configuration
4. `README.md` - Documentation
5. `.env.example` - Example environment file

### ❌ DO NOT Upload:
- `.env` (contains your secret bot token!)
- `__pycache__` folder
- `.zencoder` folder
- Any `.bat` files
- `bot.py` (we're using `cloud_bot.py` instead)

## Step-by-Step Deployment

### 1. GitHub Setup
1. Go to https://github.com
2. Create account (free)
3. Click "New repository"
4. Name: `LazyBot`
5. Make it Public
6. Add README file
7. Create repository

### 2. Upload Files
1. Click "uploading an existing file"
2. Drag and drop the 5 required files above
3. Commit message: "🌸 Initial LazyBot deployment"
4. Click "Commit changes"

### 3. Deploy to Render
1. Go to https://render.com
2. Sign up with GitHub (free)
3. Click "New +" → "Web Service"
4. Connect your LazyBot repository
5. Settings:
   - **Name**: LazyBot
   - **Environment**: Python 3
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python cloud_bot.py`

### 4. Add Bot Token
1. In Render dashboard → Environment
2. Add variable:
   - **Key**: `DISCORD_BOT_TOKEN`
   - **Value**: Your bot token from Discord
3. Click "Save Changes"

### 5. Deploy!
- Render will automatically build and deploy
- Check logs for "🌸 LazyBot has awakened in their cozy cottage!"
- LazyBot should appear online in Discord

## 🎉 Success!
Your LazyBot is now running 24/7 for free on Render!

## Troubleshooting
- **Build failed**: Check if all required files are uploaded
- **Bot offline**: Verify bot token is correct in Environment variables
- **Commands not working**: Check bot permissions in Discord server

## Updating Your Bot
1. Make changes to files locally
2. Upload updated files to GitHub
3. Render automatically redeploys!

---
Made with 💕 and chamomile tea 🌸