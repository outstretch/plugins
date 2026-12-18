# MovieBoard AI for Claude Code

<img src=".claude-plugin/icon.png" alt="MovieBoard AI" width="72" align="right">

Edit talking videos into reels by talking to Claude. MovieBoard AI cuts the pauses and mistakes and adds captions, graphics, zooms, sound and music, in the look you pick. You can check every line before it's made, then post the result to your own Instagram and YouTube.

```
/plugin marketplace add outstretch/plugins
/plugin install movieboard@outstretch
```

You sign in once with your MovieBoard AI account. You don't need an API key.

## What you can ask for

| Ask Claude… | What happens |
|---|---|
| "Make a reel from `talk.mp4`" | Uploads it, asks which Template you want, and shows the storyboard before anything is made |
| "What templates are there?" | Lists every Template with a sample video and what it needs (you on camera, only your voice, footage, a screen recording) |
| "Use the Kinetic captions" | Sets the caption style |
| "Change line 3 to a counter" | Changes one line's Graphic |
| "Put Face lock on 'stop'" | Adds a scene effect where you say that word |
| "Find the best clips in this podcast" | AutoClip picks and edits the strongest moments of a long video |
| "Post it tomorrow at 7 pm" | Shows the exact caption, cover, accounts and time, and waits for your yes |

### Skills

| Skill | Use it to |
|---|---|
| `/movieboard:make-a-reel` | Go from a recording to a finished reel, checking the storyboard together |
| `/movieboard:templates` | Choose a Template, a Recipe for your line of work, or a Graphic for a line |
| `/movieboard:captions [style]` | List the caption styles, or apply one |
| `/movieboard:post-and-schedule` | Post or schedule to Instagram and YouTube, and move or cancel a scheduled post |

You don't have to type these. Claude picks the right skill from what you ask.

## The looks

**Templates** set the whole video's look. If you don't pick one, Claude uses the default from your Settings, or Auto, which picks from what you say.

- **You talking on camera:** Clean, Punch, News, Explainer, Essay, Ranking, Reaction, Demo, Split, List, Billboard, Stack, Halo
- **Only your voice:** Faceless
- **Footage or a screen recording with your voice:** Story, Tutorial
- **No talking (clips cut to music, with your words as text):** Montage, Cinematic, Steps, Headline, Product, Meme, Versus

**Recipes** are starting points for a line of work: Clinic, Coach, Real estate, Business and Creator, plus no-talking ones such as Property tour, Clinic tour, How-to steps, Product showcase, Before and after, and Meme.

**Graphics** are what each line of the storyboard shows. There are 25, including Counter, Checklist, Search bar, Button, Chat, Notifications, Number race, Words landing and Too much. Each shows only words you actually said.

**Caption styles** (18): Bold, Minimal, Shadow, Cyber, Serif, Karaoke, Outline, Spotlight, Word Box, Pill, Underline, Marker, Pop, One Word, Glow, Paper, Key bar and Kinetic.

**Scene effects** (4) take over the whole frame for one line:

| Effect | What it does | Best on |
|---|---|---|
| Lights out | The room goes dark and you stay lit, with the number glowing above your head | A number, a deadline, a secret |
| Word behind | A cinematic grade and one huge word behind your head | The line's key number or noun |
| Face lock | Viewfinder brackets lock onto your face and the camera punches in | The stressed word of a hook |
| Speed surge | The camera rushes into your face and lands on the word | A payoff or punchline |

The lists above were current at the time of writing. Ask Claude "what templates are there?" for the live list.

## Credits and safety

- Making and rendering videos uses MovieBoard AI credits from your account, the same as in the app ([pricing](https://movieboard.ai/pricing)). Claude tells you the price first.
- Looking around is free: listing templates, reading a storyboard and changing lines before you render.
- Claude only posts what you ask it to post, and only to your own connected accounts. It shows you exactly what will go where before it posts.
- Brand kits (colours, fonts, logo) are only saved after you confirm them.
- A few Templates (Reaction, Split, Versus) need a second clip. You upload that in the MovieBoard AI app.

## How it works

The plugin connects Claude to MovieBoard AI's MCP server at `https://mcp.movieboard.ai`, and adds the four skills above. All editing and rendering happens on MovieBoard AI's servers, under your account. Your videos stay in your MovieBoard AI library, where you can also open and edit them in the web editor.

[Privacy](https://movieboard.ai/privacy) · [Terms](https://movieboard.ai/terms) · [Help](https://movieboard.ai/contact)
