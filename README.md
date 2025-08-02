# 🌸 LazyBot - Your Cozy Cottagecore Companion 🌸

*A soft, magical Discord bot that brings warmth, comfort, and cottagecore vibes to your server*

## ✨ About LazyBot ✨

LazyBot is not your typical Discord bot. They're a tiny, magical creature who lives in a digital cottage filled with fairy lights, plush pillows, and the gentle scent of chamomile tea. With a cottagecore-kawaii aesthetic, LazyBot radiates softness, kindness, and emotional warmth - the perfect antidote to the harsh digital world.

### 🏠 LazyBot's Personality
- **Soft & Gentle**: Speaks in whispers and warm tones
- **Nurturing**: Always ready with comfort and affirmations  
- **Cozy Aesthetic**: Loves fairy lights, tea, books, and plush things
- **Magical**: A tiny creature with fairy wings and reading glasses
- **Wholesome**: Spreads positivity and emotional warmth
- **Cottagecore**: Embodies the peaceful, simple life aesthetic

## 🌺 Features 🌺

### 🌙 Daily Comfort & Care
- **Daily Affirmations**: Gentle, loving messages sent every morning
- **Comfort Messages**: Soothing words for difficult moments
- **Virtual Hugs**: Warm, cozy embraces when you need them
- **Mood Support**: Tailored comfort based on how you're feeling

### ☕ Cozy Drink Recipes
- **5 Magical Recipes**: From Sleepy Time Lavender Lattes to Dreamy Vanilla Moon Milk
- **Detailed Instructions**: Complete with ingredients and brewing tips
- **Mood Matching**: Each recipe perfect for different feelings and times

### 🏠 Digital Cottage Experience
- **Visit the Cottage**: Immersive description of LazyBot's cozy home
- **Teatime Invitations**: Gather the community for gentle conversation
- **Goodnight & Morning**: Peaceful transitions for day and night

### 💕 Community Warmth
- **Sweet Compliments**: Send lovely messages to other members
- **Welcome Messages**: Greet new members with cozy warmth
- **Natural Conversation**: Chat naturally with LazyBot using mentions

## 🌿 Commands 🌿

### Daily Comfort
- `~affirmation` - Receive a gentle daily affirmation
- `~comfort` - Get a warm, comforting message  
- `~hug` - Receive a virtual cozy hug
- `~mood [feeling]` - Get comfort based on your current mood

### Cozy Drinks
- `~recipe` - Get a random cozy drink recipe
- `~recipe [name]` - Get a specific recipe
- `~recipes` - See all available recipes

### Cottage Life
- `~cottage` - Visit LazyBot's digital cottage
- `~goodnight` - Get a peaceful goodnight message
- `~morning` - Start your day with gentle energy
- `~teatime` - Invite others for a cozy chat

### Community
- `~compliment @user` - Send someone a sweet compliment
- `~help` - See all available commands

### Natural Chat
- Simply mention `@LazyBot` in any message to have a natural conversation!

## 🛠️ Setup Instructions 🛠️

### Prerequisites
- Python 3.8 or higher
- A Discord account and server where you have admin permissions

### Step 1: Create Your Discord Bot
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click "New Application" and give it a cozy name like "LazyBot"
3. Go to the "Bot" section and click "Add Bot"
4. Copy the bot token (keep this secret!)
5. Under "Privileged Gateway Intents", enable:
   - Message Content Intent
   - Server Members Intent

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Configure Your Bot
1. Copy `.env.example` to `.env`
2. Add your bot token to the `.env` file:
   ```
   DISCORD_BOT_TOKEN=your_actual_bot_token_here
   ```

### Step 4: Invite Bot to Your Server
1. In Discord Developer Portal, go to "OAuth2" > "URL Generator"
2. Select scopes: `bot` and `applications.commands`
3. Select permissions:
   - Send Messages
   - Use Slash Commands
   - Embed Links
   - Read Message History
   - Add Reactions
   - Use External Emojis
4. Copy the generated URL and open it to invite LazyBot to your server

### Step 5: Run LazyBot
```bash
python bot.py
```

You should see: `🌸 LazyBot has awakened in their cozy cottage! 🏠`

## 🌸 Customization 🌸

### Adding New Recipes
Edit the `DRINK_RECIPES` dictionary in `bot.py` to add your own cozy drink recipes:

```python
"Your Recipe Name": {
    "ingredients": "🥛 List your ingredients with cute emojis",
    "instructions": "Step by step brewing instructions~",
    "mood": "Perfect for when you're feeling..."
}
```

### Changing Colors
Modify the `COZY_COLORS` dictionary to use your preferred pastel palette:

```python
COZY_COLORS = {
    'your_color': 0xHEXCODE,
    # Add more cozy colors...
}
```

### Adding Affirmations
Add to the `DAILY_AFFIRMATIONS` or `COMFORT_MESSAGES` lists:

```python
DAILY_AFFIRMATIONS.append("🌟 Your new affirmation here~ ✨")
```

## 🌙 Daily Affirmations 🌙

LazyBot automatically sends a daily affirmation every morning at 9 AM to keep your community feeling loved and supported. These gentle messages help start each day with positivity and warmth.

## 🧸 The LazyBot Experience 🧸

When you interact with LazyBot, you're not just using a bot - you're visiting a friend in their cozy cottage. Every response is crafted with love, every message wrapped in warmth. LazyBot remembers that behind every username is a real person who deserves kindness, comfort, and a moment of peace in their day.

## 🌺 Contributing 🌺

Want to make LazyBot even cozier? Feel free to:
- Add new drink recipes
- Suggest more affirmations
- Improve the cottage descriptions
- Add seasonal features
- Create cozy mini-games

## 📚 Support 📚

If you need help setting up LazyBot or have questions, remember - even the most magical creatures sometimes need a helping hand. Don't hesitate to ask for support!

---

*Made with 💕 and lots of chamomile tea*

**"In a world of notifications and noise, sometimes we all need a gentle whisper and a warm cup of tea."** - LazyBot 🌸