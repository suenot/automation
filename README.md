# automation-workspace

Command-line tools for your own social network accounts (submodules): they publish finished videos and, on LinkedIn, X, Instagram, Pinterest, TikTok, Threads and Facebook, read and send direct messages; on YouTube, they read and answer the comments on your channel.

| Submodule | What it does |
|---|---|
| facebook-automation | Messenger messages with a local HTTP API; publishes a Reel |
| inbox-automation | Shared core of the message services: accounts, journal, HTTP API, CLI |
| instagram-automation | Instagram direct messages with a local HTTP API; publishes Reels, photos and carousels |
| linkedin-automation | LinkedIn messages: reads, sends, serves them on a local HTTP API |
| metadata-automation | Drafts titles, captions and tags for every platform from one brief |
| pinterest-automation | Pinterest direct messages with a local HTTP API; publishes video Pins |
| threads-automation | Threads direct messages with a local HTTP API; publishes a video on Threads |
| tiktok-automation | TikTok direct messages with a local HTTP API; publishes videos through TikTok Studio |
| x-automation | X direct messages with a local HTTP API; feed, search, replies and video posts |
| youtube-automation | Reads and answers the comments on your channel, with a local HTTP API; prepares metadata and uploads through YouTube Studio |
| automation-site | Next.js site, https://automation.suenot.com |

Clone: `git clone --recurse-submodules <url>`. Update all: `git submodule update --remote`.
