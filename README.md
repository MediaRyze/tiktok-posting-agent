# TikTok Posting Agent

Seven skills for normal TikTok posts, made for small businesses and creators who film with a phone. Your AI assistant finds ideas in your daily work, writes scripts, photo posts and captions, plans the weeks, looks at your numbers and checks a post before it goes out.

This plugin is independent of TikTok. TikTok does not make, sponsor or endorse it.

"Agent" means that the skills lead you through the whole job, from the idea to the finished post. It does not film, does not answer comments, and publishes nothing without your yes.

## How to start

1. Install the plugin.
2. Tell your AI assistant what you do, for whom, and what customers often ask. That is enough for a first list.
3. Paste two or three earlier posts that sound like you, so that new texts match your way of speaking.
4. Optional: set up an MCP connector for TikTok in your AI app. The assistant can then read your posts and, if the connector allows it, send a finished post after your approval.

## What you can ask

- "What should I post on TikTok? I run a small bakery."
- "Write a TikTok script about how we repair a cracked screen."
- "Turn this checklist into a TikTok photo carousel."
- "Write a caption and hashtags for this finished video."
- "Plan our TikTok posts for two weeks. We have four hours a week."
- "Which of my TikToks worked, and what should I stop?"
- "Check this post and schedule it for Friday at 17:00."

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `tiktok-video-ideas` | Ideas from your work | 10 to 15 ideas with opening line, effort and what is shown |
| `tiktok-video-script` | A script for one video | Shots with seconds, spoken words, text on screen and a filming list |
| `tiktok-photo-carousel` | A photo post | Image order, text for each image, title and long caption |
| `tiktok-caption-writer` | Text for a finished video | Up to three captions, cover text and hashtags |
| `tiktok-posting-plan` | A calendar | Posts and filming days that fit your hours |
| `tiktok-results-review` | A look at your numbers | What to repeat, change or stop, with posts as proof |
| `tiktok-publish-check` | A last check, then posting | A repair list, a full preview, and posting after your yes |

## What data each skill uses

| Data | Skills |
|---|---|
| Your answers, texts, transcripts and facts | All seven |
| Earlier posts that sound like you | `tiktok-video-script`, `tiktok-photo-carousel`, `tiktok-caption-writer` |
| List of past and scheduled posts | `tiktok-posting-plan`, `tiktok-publish-check` |
| Numbers for each post, from a connector, TikTok Studio or pasted | `tiktok-results-review`, `tiktok-posting-plan` |
| Video or photos, often at a public web address | `tiktok-publish-check` |

## Stay in control

The plugin consists of text instructions. It has no connector, no script and no hook. The connector you set up decides what the assistant can read or send.

Only `tiktok-publish-check` can send something. It shows you the account, the full text, the media, who can see the post, the disclosure settings and the time. Then it waits for your yes to exactly this preview. If your connector offers it, the post can also go to your TikTok inbox as a draft, and you post it yourself in the app. This is an instruction and not a technical lock, so check the permissions of your connector.

You are responsible for the rights to music, pictures and film, and for the consent of people you show. The skills ask about this but cannot check it. They also cannot say how many people will see a post.

## If something does not work

- **The file is not accepted:** many connectors need a public web address and cannot use a file from the chat. Ask for the finished text and upload the video in the app.
- **The post is not visible:** TikTok may still be working on it, it may wait as a draft in your inbox, or it may be set to "only you". Ask the assistant to look before you send it again.
- **Watch time is missing:** the export from TikTok Studio does not always contain it. Paste it from the analytics of the single post.
- **The texts do not sound like you:** paste more of your earlier posts.

## Privacy and support

The plugin does not collect or keep any data. Leave out names and contact data of customers. Details are in [PRIVACY.md](PRIVACY.md). Questions and problems are welcome in the Issues tab of this repository. Issues are public.

## License

MIT. See the LICENSE file.
