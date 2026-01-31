# insta-fetch

**Instagram data extraction CLI with anti-detection features. Fetch profiles, posts, stories, reels, and followers. No API key required.**

[![npm version](https://img.shields.io/npm/v/insta-fetch-cli.svg)](https://www.npmjs.com/package/insta-fetch-cli)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Features

- 📊 **Profile extraction** - Bio, stats, links, metadata
- 📸 **Posts scraping** - Images, videos, captions, engagement
- 📖 **Stories** - Download stories with metadata
- 🎬 **Reels** - Fetch reels with view counts
- 🔍 **Hashtag search** - Top and recent posts
- 👥 **Followers/Following** - List extraction (auth required)
- 🛡️ **Anti-detection** - Rotating user agents, rate limiting
- 📁 **Multiple formats** - JSON, JSONL, CSV, table

## Installation

```bash
npm install -g insta-fetch-cli
```

## Quick Start

```bash
# Get profile info
insta-fetch profile username

# Fetch posts
insta-fetch posts username -n 50 -o json

# Fetch stories (requires auth)
insta-fetch stories username --download ./media

# Fetch reels
insta-fetch reels username -n 20

# Search hashtag
insta-fetch hashtag travel --top -n 100
```

## Authentication

Some features require authentication:

```bash
# Set session ID from browser
insta-fetch auth --session-id "your-session-id"

# Check auth status
insta-fetch auth --status

# Clear credentials
insta-fetch auth --clear
```

### Getting Your Session ID

1. Open Instagram in your browser
2. Open DevTools (F12) → Application → Cookies
3. Find `sessionid` cookie
4. Copy the value

## Commands

### `profile <username>`

Get profile information.

```bash
insta-fetch profile mkbhd
insta-fetch profile username --json
insta-fetch profile username --save profile.json
```

**Returns:** Bio, followers, following, posts count, profile pic, external links.

### `posts <username>`

Fetch user's posts.

```bash
insta-fetch posts username
insta-fetch posts username -n 100          # Limit to 100 posts
insta-fetch posts username --all           # Fetch all posts
insta-fetch posts username -o csv          # CSV output
```

**Options:**
- `-n, --limit <number>` - Number of posts (default: 12)
- `--all` - Fetch all available posts
- `-o, --output <format>` - json, jsonl, csv, table
- `--save <file>` - Save to file

### `stories <username>`

Fetch current stories.

```bash
insta-fetch stories username
insta-fetch stories username --download ./media
```

**Options:**
- `--download <dir>` - Download media to directory
- `-o, --output <format>` - Output format

### `reels <username>`

Fetch user's reels.

```bash
insta-fetch reels username
insta-fetch reels username -n 50
```

### `hashtag <tag>`

Search posts by hashtag.

```bash
insta-fetch hashtag travel
insta-fetch hashtag coding --top -n 100
insta-fetch hashtag food --recent
```

**Options:**
- `--top` - Top posts only
- `--recent` - Recent posts
- `-n, --limit <number>` - Number of posts

### `followers <username>`

Get followers list (requires auth).

```bash
insta-fetch followers username -n 500
insta-fetch followers username --all
```

### `following <username>`

Get following list (requires auth).

```bash
insta-fetch following username -n 500
```

## Output Formats

```bash
# JSON (default)
insta-fetch profile username

# JSONL (one object per line)
insta-fetch posts username -o jsonl

# CSV (spreadsheet-friendly)
insta-fetch posts username -o csv

# Table (terminal display)
insta-fetch profile username -o table

# Save to file
insta-fetch posts username --save posts.json
```

## Example Output

```json
{
  "username": "mkbhd",
  "fullName": "Marques Brownlee",
  "bio": "MKBHD | Quality Tech Videos | YouTuber",
  "followers": 4500000,
  "following": 350,
  "postsCount": 2800,
  "isVerified": true,
  "profilePic": "https://...",
  "externalUrl": "https://youtube.com/MKBHD"
}
```

## Anti-Detection Features

Built-in protections to avoid rate limits:

- **Random delays** - 1-3s between requests (configurable)
- **User agent rotation** - Mimics real browsers
- **Rate limiting** - 100 req/min default
- **Session management** - Persistent cookie storage

```bash
# Adjust rate limiting
insta-fetch config --rate-limit 50

# Set custom delay
insta-fetch posts username --delay 5000
```

## Batch Processing

```bash
# Multiple usernames
echo "user1
user2
user3" | xargs -I {} insta-fetch profile {}

# Export to single file
for user in user1 user2 user3; do
  insta-fetch posts $user --save "${user}-posts.json"
done
```

## Use Cases

- **Market research** - Track competitor content
- **Influencer analysis** - Engagement metrics
- **Content backup** - Archive your posts
- **Trend monitoring** - Hashtag tracking
- **OSINT research** - Profile investigation

## Security & Privacy

- Credentials stored locally (never transmitted)
- No data sent to third parties
- Rate limiting respects platform guidelines
- For research/personal use only

## Why insta-fetch?

| Feature | insta-fetch | Official API |
|---------|-------------|--------------|
| API Key Required | ❌ No | ✅ Yes |
| Stories Access | ✅ Yes | ❌ Limited |
| Reels Support | ✅ Yes | ❌ Limited |
| Rate Limits | Built-in | Strict |
| Setup Time | 1 minute | Hours |

## ⚠️ Disclaimer

This tool is for educational and research purposes. Respect Instagram's Terms of Service and use responsibly. The authors are not responsible for misuse.

---

**Built by [LXGIC Studios](https://lxgicstudios.com)**

🔗 [GitHub](https://github.com/lxgicstudios/insta-fetch) · [Twitter](https://x.com/lxgicstudios) · [npm](https://www.npmjs.com/package/insta-fetch-cli)
