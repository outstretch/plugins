---
name: post-and-schedule
description: Post or schedule a finished MovieBoard AI video to the user's connected Instagram and YouTube - pick a caption option by its Virality score, choose the cover, show exactly what goes where and when, and post only on the user's yes. Also move, send now or cancel a scheduled post. Use when the user asks to post, publish, upload to Instagram or YouTube, schedule, or change a scheduled post.
---

# Post and schedule

MovieBoard AI posts finished videos to the user's **own** Instagram and YouTube accounts, connected in MovieBoard AI's Settings. You can't connect or disconnect accounts from Claude: send the user to the Settings link the tools give.

**Post only what the user asked to post.** Before anything goes out, show the exact caption or title and description, the accounts and the time, and wait for their clear yes. Never post a video they didn't ask to post.

## Steps

1. **Finished?** The video must be done (`video_status`). Not done yet: wait, or make it first (`make-a-reel` skill).
2. **Caption options.** `get_post_options`. The first time they are still being written: call again in about a minute. Each option has an angle, a **Virality score** (0-100, how likely people keep watching and share) with why, the Instagram caption with hashtags, and the YouTube title, description and tags. It also lists the accounts it can post to.
   - If the video is about something by name (a game, show, event or person), pass it as `subject`, only as the user says it. If the footage isn't the user's own, pass `credit` for its maker.
   - `newOptions: true` only when the user asks for different ones (a few per video).
3. **Show and let them pick.** Show each option with its Virality score. Show the thumbnails (designed covers) with their own Virality scores too; `bestCover` is the one that goes with the post unless the user picks another. They can change any words.
   - Covers: `thumbnails` shows or makes them; `edit_cover` changes one's words or look. A built scene behind a cover costs a credit: say so and wait for yes. Cover words must be true to the video.
4. **Where and when.** Instagram, YouTube or both, and now or later. Later is 10 minutes to 14 days ahead: use their time zone and give `postAt` with its offset (for example `2026-12-18T19:00:00+05:30`). For YouTube, the privacy (public, unlisted or private).
5. **Show exactly what will be posted.** Call `post_video` without `confirm`. It answers with what goes to which account and when. Show the user exactly that and ask.
6. **Post on yes.** Only after their clear yes, call `post_video` again with the same details and `confirm: true`.
7. **Follow it.** `post_status` shows each post: scheduled, posting, live with its link, or why it failed. Give the user the links once live.

## Change a scheduled post

`post_status` gives each post's `postId`. `change_post` with:

- `move` and a new `postAt` (at least 10 minutes ahead),
- `post_now`, or
- `cancel` (ask the user first).

Only before it starts going out.

## Carousels

If the user's account has carousels, `post_carousel` works the same way: show the exact caption, account and time first, then `confirm: true` on their yes.
