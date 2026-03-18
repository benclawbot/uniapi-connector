# 🔗 UniAPI Connector

Universal Social Media API Connector for OpenClaw. Based on [LiuLucian/uniapi](https://github.com/LiuLucian/uniapi).

## Supported Platforms

- Twitter/X
- Instagram
- TikTok
- Facebook
- LinkedIn

## Features

- Cookie-based auth (no developer approval needed)
- Browser automation via Playwright
- Unified API for all platforms
- Post, like, comment, DM, and more

## Setup

```bash
# Clone the main uniapi repo
git clone https://github.com/LiuLucian/uniapi.git
cd uniapi
pip install -r requirements.txt

# Add your cookies (see QUICK_START.md)
nano backend/platforms_auth.json

# Start
./start.sh
```

## Usage

```python
from instagram_sdk import InstagramAPI
from twitter_sdk import TwitterAPI

# Post to Instagram
insta = InstagramAPI()
insta.send_dm("username", "Hello!")

# Post to Twitter
twitter = TwitterAPI()
twitter.send_tweet("Hello from UniAPI! 🚀")
```

## OpenClaw Skill

Copy `SKILL.md` to your OpenClaw skills folder to enable this skill.

## License

MIT - See [LiuLucian/uniapi](https://github.com/LiuLucian/uniapi)
