---
name: captions
description: List MovieBoard AI's caption styles, or apply one to a video ("/captions" alone lists them; "/captions wordbox" applies Word Box). Use when the user asks what caption styles there are, or to caption a video in a style (karaoke, one word, word box, pop and the rest).
argument-hint: "[style] [video name or id]"
---

# /captions

Arguments: `$ARGUMENTS`

## No style given: list them

Call `list_caption_styles` and show each style's name, id and one line of what it looks like, as a short list. Then ask which one the user wants and for which video.

## A style given: apply it

1. **Match the style** to an `id` from `list_caption_styles` (the user may type the name, like "word box" or "one word"). If it doesn't match one, say so and show the list. Never invent a style.
2. **Find the video.** If the user named one, find it with `list_videos`; if not, ask which (offer their latest few). If they want a new video from a file, use the `make-a-reel` skill and pass `captions` to `start_video` (or to `make_and_post` when they asked to make and post it).
3. **Apply it**, by where the video is (`video_status`):
   - **A Crafted video waiting to be checked:** `set_caption_style` with `videoId` and `captions`. Free. Reply "Captioning with <name>…", then show the result (`get_storyboard`, or the link). When the user is happy, `render_video`: it returns the price; tell the user and wait for their yes before calling it with `confirm: true`.
   - **Still being made:** wait until it's ready to check, then as above.
   - **Already finished:** captions on a finished video are changed in MovieBoard AI: give the user the link from the tool's answer. Don't start a new video unless they ask (that costs credits: say how many and wait for yes).
   - **Flash:** a Flash video finishes on its own, so its caption style is set when it starts (`captions` on `start_video` or `make_and_post`).

Change only the captions the user asked for. A style is used only on the video they named; to make it the default for every video, they set it in their brand kit in MovieBoard AI.
