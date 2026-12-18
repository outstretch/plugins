---
name: make-a-reel
description: Make a reel with MovieBoard AI from a video file of the user talking - upload it, pick a Template, make it as Crafted, check the storyboard together, render it and, only if the user asks, post it. Use when the user asks to make, edit or turn a recording into a reel, short, or Instagram or YouTube video with MovieBoard AI.
---

# Make a reel

MovieBoard AI edits a recording of someone talking into a reel. Two kinds:

- **Flash**: quickest. Cuts, captions, clean sound, always in the Story Template. Finishes on its own.
- **Crafted**: graphics in the Template the user picks. Waits for the user to check its storyboard, then is made (rendered).

Everything that spends AI credits asks first: the tool's first call returns the price. **Tell the user the price and wait for their yes** before calling again with `confirm: true`. Never answer a question meant for the user yourself.

## Steps

1. **Account.** `get_account`: their plan, credits left and length limit. A Free plan can't use these tools: give them the link the tool returns.
2. **The file.** You need the file's name, its exact size in bytes and its length in seconds (for example `ffprobe -v error -show_entries format=duration -of csv=p=0 FILE` and `stat`). The plan's length limit is in `get_account`.
3. **Flash or Crafted.** Ask, unless the user already said. If they want a particular look, it's Crafted.
4. **The Template.** For Crafted, follow the `templates` skill: `list_templates`, offer two or three that fit with their sample links, and let the user choose (or a Recipe). Never pick one for them from their profile. If they don't choose, leave `template` out (their Settings default, else Auto).
5. **Price.** `start_video` with the file details, `type`, the user's `template` or `recipe`, and `captions` if they picked a caption style (`list_caption_styles`, or the `captions` skill). It answers with the price and the Template it will use. Show both and wait for yes.
6. **Upload rights.** If the answer has `uploadRights`, show those exact words and ask. Only on their clear yes, call again with `rightsConfirmed: true`.
7. **Upload.** Call `start_video` again with `confirm: true`. PUT each part of the file to its link (the answer says how, with byte ranges); `get_upload_links` gives more links. Then `finish_upload`.
8. **Wait.** `video_status` every minute or two. Flash ends at done: go to step 11.
9. **Check the storyboard (Crafted).** When `video_status` says it's ready to check, call `get_storyboard` and show the user the Template and each line: its words and its Graphic. Ask what they'd like changed. Make only those changes with `change_scene` (a line's Graphic or layout, or the whole Template) or `set_caption_style` (the captions), then show the result. The user can also open the link and edit it in MovieBoard AI.
10. **Render.** `render_video` returns the price; on the user's yes, call it with `confirm: true`. Then `video_status` until done.
11. **Done.** `get_download` gives a link to the finished video. If the user wants it posted, follow the `post-and-schedule` skill. Don't post unless they ask.

## Shortcut

If the user's own message asks to make a recording into a reel **and post it** ("make this a reel and post it"), `make_and_post` does it all as Flash with no price step: their instruction is the yes. It posts the caption option with the top Virality score to their connected accounts, now or at the best time, as they said. Follow it with `post_status`. Don't use it for anything else.

## Good to know

- Long videos (talks, podcasts, streams over 2 minutes): `start_clips` (AutoClip) finds the best clips, `make_clips` makes the ones the user picks.
- A failed video: `retry_video` tries again from the same upload.
- The "Made with MovieBoard AI" end card: change it (`set_made_with_card`) only when the user asks.
