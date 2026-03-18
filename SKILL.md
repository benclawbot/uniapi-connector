---
name: uniapi-connector
description: |
  Universal Social Media API for automated posting. Supports Twitter, Instagram, TikTok, Facebook, LinkedIn.
  Use when:
  (1) User wants to post to social media automatically
  (2) User wants to manage multiple social platforms from one interface
  (3) User mentions social media, posting, Instagram, Twitter, TikTok, LinkedIn, Facebook automation
  NOT for: Official API integrations (use platform-specific skills)
---

# UniAPI Connector

Universal Social Media API - automated posting without official API limitations.

## What is UniAPI?

- **Cookie-based auth** - No developer approval needed
- **Browser automation** - Uses Playwright to bypass API limits
- **5 platforms** - Twitter, Instagram, TikTok, Facebook, LinkedIn
- **Unified interface** - Same code for all platforms

## Setup (One-time on your machine)

```bash
# Clone the repo
git clone https://github.com/LiuLucian/uniapi.git
cd uniapi

# Install dependencies
pip3 install -r requirements.txt

# Add your cookies (see QUICK_START.md)
nano backend/platforms_auth.json
```

### Getting Cookies

See `QUICK_START.md` in the repo. Basic idea:
- Instagram: Export sessionid from browser cookies
- Twitter: Export auth_token and ct0

## Starting UniAPI

```bash
cd uniapi
./start.sh
```

Services:
- Main API: http://localhost:8000
- Twitter bridge: http://localhost:5001
- Instagram bridge: http://localhost:5002
- TikTok bridge: http://localhost:5003
- Facebook bridge: http://localhost:5004
- LinkedIn bridge: http://localhost:5005

## Usage Examples

### Post to Instagram
```python
from instagram_sdk import InstagramAPI

insta = InstagramAPI()
insta.send_dm("username", "Hello from UniAPI!")
insta.like_post("https://www.instagram.com/p/ABC123/")
insta.comment("https://www.instagram.com/p/ABC123/", "Great post!")
```

### Post to Twitter
```python
from twitter_sdk import TwitterAPI

twitter = TwitterAPI()
twitter.send_tweet("Hello from UniAPI! 🚀")
twitter.like_tweet("https://twitter.com/user/status/123")
twitter.retweet("https://twitter.com/user/status/123")
```

### Post to Multiple Platforms
```python
from instagram_sdk import InstagramAPI
from twitter_sdk import TwitterAPI
from tiktok_sdk import TikTokAPI

content = "Check out my new post! 📱"

insta = InstagramAPI()
twitter = TwitterAPI()

# Post everywhere
insta.send_dm("follower", content)
twitter.send_tweet(content)
```

## API Endpoints

```
# Get user info
GET /api/v1/instagram/users/{username}
GET /api/v1/twitter/users/{username}

# Like post
POST /api/v1/instagram/posts/like
POST /api/v1/twitter/posts/like

# Send DM
POST /api/v1/instagram/dm/send
POST /api/v1/twitter/dm/send

# Post tweet
POST /api/v1/twitter/tweets
```

## Important Notes

- **Cookie expiry**: Typically 30-90 days. Re-login and update `platforms_auth.json`
- **Rate limits**: Use delays between operations (5-10 seconds recommended)
- **Terms of Service**: May violate platform ToS. Use for personal/educational purposes only
- **Dedicated accounts**: Use test accounts, not your main accounts

## Integration with OpenClaw

Once UniAPI is running on your machine, you can:
1. Call the REST API from OpenClaw skills
2. Use the Python SDK directly in scripts
3. Set up webhooks for automation

Example OpenClaw skill to post:
```javascript
// In a skill, call UniAPI
const response = await fetch('http://localhost:8000/api/v1/twitter/tweets', {
  method: 'POST',
  body: JSON.stringify({ text: 'Hello from OpenClaw!' })
});
```

## Files in Repo

- `instagram_sdk.py`, `twitter_sdk.py`, `tiktok_sdk.py`, `facebook_sdk.py`, `linkedin_sdk.py`
- `backend/` - FastAPI server and bridge servers
- `QUICK_START.md` - Setup guide
- `example_usage.py` - More examples
