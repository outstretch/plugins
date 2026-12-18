---
name: templates
description: Help the user choose how a MovieBoard AI video looks - a Template (the whole video's look, like Clean, Punch, List or Stack), a Recipe (a starting point for a line of work, like Clinic or Coach) or a Graphic for one line of the storyboard. Use when the user asks what looks, styles, templates or graphics MovieBoard has, which one suits their video, or wants a line's graphic changed.
---

# Choosing a Template, Recipe or Graphic

MovieBoard AI uses three words. Use them exactly:

- **Template**: the whole video's look and motion (Clean, Punch, News, Explainer, List, Stack, Billboard and the rest). **Auto** picks the Template that suits what is said.
- **Recipe**: a starting point for a line of work (Clinic, Coach, Real estate, Business, Creator, and the no-talking ones). A Recipe brings its Template, caption look, music and stock clips.
- **Graphic**: what one line of a Crafted video's storyboard shows (a Keyword card, a Counter, a Checklist, a Quote and so on).

## Always start from the live list

Call `list_templates`. It is built from MovieBoard AI itself, so it is always current. Never name a Template, Recipe or Graphic that isn't in it.

For each Template it gives: `id` (what the tools take), `name` (what the user sees), `description`, `bestFor`, `needs` (someone talking on camera, only a voice, footage with a voice-over, a screen recording, or no talking at all), and a `sample` video link. Templates with `onlyInMovieBoard` need a second clip uploaded in MovieBoard AI, so they can't be made from Claude yet: send the user to the website for those.

## Helping the user choose

1. Ask what they filmed if you don't know: them talking to camera, only their voice, footage they talk over, a screen recording, or clips with no talking. Offer only Templates whose `needs` fits.
2. Offer two or three that fit what the video says, with each one's name, one line of description and its `sample` link, so they can see it. Say Auto is there if they'd rather not choose.
3. **The user picks.** Never pick a Template for them from their profile, their job or their line of work. If they don't choose, leave `template` out: MovieBoard AI uses their Settings default, else Auto.
4. A Recipe is the same: offer it when their line of work matches one, but only use it if they say so.

Rules the tools enforce, so say them up front:

- **Flash** is always the **Story** Template (the footage full screen with captions). To use any other Template or a Recipe, the video must be **Crafted**.
- A video from a script (`start_script_video`): AI Voice always uses Auto; Animated takes Auto or a Template made for a voice alone (Faceless).
- AutoClip (`start_clips`): the Template chosen there is the one its clips use when made as Crafted.
- On a storyboard, `change_scene` switches only between Templates of the same kind (talking Templates among themselves; the no-talking ones among themselves).

## Changing a line's Graphic

After `get_storyboard`, each line shows its Graphic (`name`, `description`, and `shows`: what it says now). When the user wants a line changed:

1. Pick the Graphic from `list_templates`' `graphics` that fits what the line says, and fill its `fields`.
2. **Words come from the line.** Never add a claim, number, name or result the user didn't say.
3. Call `change_scene` with `videoId`, `sceneId` and `graphic` (for example `{ "name": "keyword", "words": ["Save", "time"] }`). Change only what the user asked.
4. Show the changed line. If the tool refuses, it says which field is wrong: fix that one and try again.

Layout per line: `split` (Graphic and speaker), `graphic` (Graphic only), `full` (Speaker only).
