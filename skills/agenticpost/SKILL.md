---
name: agenticpost
description: Schedule, change or check Instagram reels and YouTube videos and Shorts through AgenticPost. Use when the person asks to post, schedule or queue a reel, Short or video on Instagram or YouTube, to see what is scheduled or why a post failed, or to change posting times, days off or a pause.
---

# Post to Instagram and YouTube with AgenticPost

AgenticPost publishes reels to the person's Instagram accounts, and videos and Shorts to their YouTube channels, at the times they set. You reach it through the `agenticpost` MCP server at `https://agenticpost.app/mcp`. The first call asks the person to sign in and pick what this connection may do.

The server's own instructions name your channels, your permission and whether your posts wait for approval. Follow them over anything here.

## Post a video

1. **Upload it.** Call `media_upload`.
   - For a public https link to an MP4 or MOV, pass `url`.
   - For a local file, call it without `url`. You get a one-time `curl -T` command. Run it, and its answer has the `media_id`.
2. **Schedule it.** Call `post_create` with:
   - the `media_id`;
   - the `caption`;
   - `when`: `"next_free_slot"`, an exact ISO 8601 time with an offset, or `"draft"`;
   - an `idempotency_key`, so a retry never posts twice.

   With one channel, leave out `channel`. Don't check the time first: a taken or paused slot is refused with the next free one.
3. **Tell the person** when it goes out and whether it waits for their approval. The result says which.

## YouTube

- The caption is the video's description. Pass `title` (1 to 100 characters, no `<` or `>`) for the title; without it, the caption's first line is the title, cut to 100 characters.
- YouTube decides the format: a vertical or square video of up to 3 minutes becomes a Short, anything else a regular video. `posts_list` reports which (`youtube_kind`) and the link.
- Files can be up to 1 GB. A video over 15 minutes needs a verified channel; on an unverified one the post fails its check with the fix.

## Check and change posts

- `posts_list` shows posts with their status, live link or exact error. Pass `needs_attention: true` for failed posts and posts about to miss their slot.
- `post_update` changes a caption, video or time, re-encodes the audio (`convert_audio: true`), or cancels a post.

## Change posting times

- `accounts_list` shows each channel's times per weekday, minimum gap, time zone, weekly goal and pause.
- `channel_update` changes only what you send. Its result has `previous`: send those values back to undo the change.

## Rules

- No tool approves a post. The person approves in the web app at `https://agenticpost.app/approvals`.
- When a call fails, follow its `fix`.
- Test-mode connections run every check but post nothing. Say so when you report a test post.
