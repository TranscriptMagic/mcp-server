# TranscriptMagic MCP Server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants generate transcripts from **YouTube, TikTok, Instagram, Facebook, LinkedIn, Rumble, and X (Twitter)** videos, **Twitch and Kick** clips, and **Spotify and Apple Podcasts** episodes.

- **Hosted:** `https://mcp.transcriptmagic.com/mcp`
- **Transport:** Streamable HTTP (and legacy SSE)
- **Auth:** OAuth 2.0 (Sign in with Google)
- **Pricing:** 1 credit per video or clip transcript. Podcasts (Plus & Pro plans) are 10 credits per audio-hour. New accounts get free credits — see [transcriptmagic.com](https://transcriptmagic.com/).
- **Overview:** [TranscriptMagic MCP server page](https://transcriptmagic.com/mcp/)

No installation required. Connect it to Claude Desktop, Cursor, Windsurf, Cline, or any MCP-compatible client using the URL above.

---

## What it does

| Tool | Description | Cost |
|------|-------------|------|
| `transcribe` | Transcript from any supported link: YouTube (videos, Shorts, clips), TikTok, Instagram, Facebook, X, LinkedIn, Rumble, Twitch and Kick clips, Spotify and Apple Podcasts episodes. Works out the platform from the link (share links and pasted share text are fine). The header has the title, creator, date and views; YouTube takes a caption `language`. Timestamps, plain text or SRT; long transcripts come in parts (`max_chars` / `offset`). Long videos and episodes return a `job_id` after ~45 s. | 1 credit a video; podcasts 10 credits / audio-hour (Plus & Pro) |
| `transcribe_many` | Up to 10 links in one call, run in parallel. | 1 credit a video |
| `list_videos` | The newest videos of a YouTube channel, TikTok profile or Instagram profile, with dates, lengths and views. | Free |
| `creator_alerts` | Follow a creator (paid plans: Starter 3, Plus 10, Pro 30): each new video is transcribed, saved and emailed to you. | 1 credit per new video |
| `get_job_status` | The transcript of a long video or podcast episode once it's ready, or its progress. | Free |
| `list_saved_transcripts` | Searches saved transcripts by words, link or platform, with the text around each match. Paid plans. | Free |
| `get_saved_transcript` | One saved transcript in full, by id or link. Paid plans. | Free |
| `get_credit_balance` | Credits left, plan, and when the next credits arrive. | Free |
| `get_upgrade_link` | A checkout link for a plan or a credit pack, for the signed-in account. | Free |

Every result ends with the credits used and left. Errors say whether to retry and what to do next (`[code: … · retry: yes|no · not charged]`, also in `structuredContent.error`). Failures, and the same link again in the same conversation, are free.

**Prompts:** `twitter_thread`, `linkedin_post`, `blog_post`, `reddit_post`, `instagram_caption`, `youtube_description`, `email_newsletter`, `faq` — each takes a `url` and turns its transcript into that format.

Public videos only. Does not work on private, age-restricted, or login-walled videos. Twitch and Kick clips without captions are transcribed with AI automatically, at the same 1-credit price.

---

## Quickstart

### Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{
  "mcpServers": {
    "transcript-magic": {
      "url": "https://mcp.transcriptmagic.com/mcp"
    }
  }
}
```

Restart Claude Desktop. The first tool call will open a browser window to sign in with Google.

### Cursor

Settings → MCP → **Add new MCP Server** → paste `https://mcp.transcriptmagic.com/mcp`. Cursor will prompt for OAuth on first use.

### Windsurf

Settings → Cascade → MCP Servers → Add. Use the same URL.

### Cline (VS Code)

Open the Cline panel → MCP Servers → **Add Remote Server** → paste the URL above.

### Any other MCP client

Point it at `https://mcp.transcriptmagic.com/mcp` (streamable HTTP). For older clients that only support SSE, use `https://mcp.transcriptmagic.com/sse`.

---

## Example prompts

> "Transcribe this video and pull out the three main takeaways: https://www.youtube.com/watch?v=…"

> "Get the TikTok transcript at vm.tiktok.com/… and turn it into a Twitter thread."

> "Transcribe this Twitch clip and write a YouTube Shorts caption for it: https://clips.twitch.tv/…"

> "Find the video I transcribed last month where they talked about pricing."

> "Transcribe the last 5 videos from youtube.com/@mkbhd and list the products he reviewed."

> "Follow @nasa on Instagram and email me a transcript of every new Reel."

> "Get this video's Spanish captions: https://www.youtube.com/watch?v=…"

> "Transcribe these five TikToks and compare their hooks: …"

> "How many credits do I have left?"

---

## Pricing & credits

Credits are tied to your TranscriptMagic account. Sign in once via OAuth from your MCP client, then top up at [transcriptmagic.com/dashboard/account](https://transcriptmagic.com/dashboard/account/) when you run low. New accounts come with free credits to try the server.

`list_videos`, `get_job_status`, `list_saved_transcripts`, `get_saved_transcript`, `get_credit_balance` and `get_upgrade_link` are free and never consume credits. Creator alerts use 1 credit per new video transcribed.

---

## Privacy

- The server only accesses videos you explicitly send via tool calls.
- We store transcripts in your account history so you can list them later. Delete from the dashboard at any time.
- OAuth scope is limited to identifying your TranscriptMagic account — no Google Drive, Gmail, or other Google data is read.

Full policy: [transcriptmagic.com/privacy](https://transcriptmagic.com/privacy/)

---

## Links

- **Website:** [transcriptmagic.com](https://transcriptmagic.com/)
- **MCP server overview:** [transcriptmagic.com/mcp](https://transcriptmagic.com/mcp/)
- **Web app:** [YouTube](https://transcriptmagic.com/youtube/), [TikTok](https://transcriptmagic.com/tiktok/), [Instagram](https://transcriptmagic.com/instagram-video-to-text/), [Facebook](https://transcriptmagic.com/facebook/), [podcasts](https://transcriptmagic.com/podcast-transcript/)
- **REST API:** [overview and pricing](https://transcriptmagic.com/api/), [docs.transcriptmagic.com](https://docs.transcriptmagic.com)
- **MCP per-platform pages:** [/youtube-transcript-mcp](https://transcriptmagic.com/youtube-transcript-mcp/), [/tiktok-transcript-mcp](https://transcriptmagic.com/tiktok-transcript-mcp/), [/instagram-transcript-mcp](https://transcriptmagic.com/instagram-transcript-mcp/), [/facebook-transcript-mcp](https://transcriptmagic.com/facebook-transcript-mcp/)

---

## License

[MIT](LICENSE)
