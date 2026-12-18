# Outstretch plugins for Claude

Plugins for [Claude Code](https://claude.com/claude-code) from Outstretch, the team behind [MovieBoard AI](https://movieboard.ai).

| Plugin | What it does |
|---|---|
| [**movieboard**](plugins/movieboard) | Turn a recording of you talking into a finished reel without leaving Claude. Pick a Template, a caption style and scene effects, check the storyboard line by line, then post to your Instagram and YouTube. |

## Install

In Claude Code:

```
/plugin marketplace add outstretch/plugins
/plugin install movieboard@outstretch
```

The first time a MovieBoard tool runs, Claude asks you to sign in with your MovieBoard AI account. You don't need an API key.

To get updates later, run `/plugin marketplace update outstretch`.

## Try it

```
Make a reel from ~/Videos/talk.mp4 in the Halo template
```

```
/movieboard:captions kinetic
```

```
Put "Lights out" on the line where I say "six seconds"
```

```
Post it to my Instagram tomorrow at 7 pm
```

Before anything costs credits, Claude shows you the price. It never posts unless you say yes.

## What's in this repository

```
.claude-plugin/marketplace.json   the marketplace (name: outstretch)
plugins/movieboard/               the MovieBoard AI plugin
  .claude-plugin/plugin.json      name, version, icon
  .mcp.json                       connects Claude to https://mcp.movieboard.ai
  skills/                         make-a-reel, templates, captions, post-and-schedule
```

The plugin is a thin layer. Your videos are edited and rendered on MovieBoard AI's servers, under your own account. Nothing heavy runs on your computer.

## Links

- What the plugin can do: [plugins/movieboard/README.md](plugins/movieboard/README.md)
- MovieBoard AI in Claude: https://movieboard.ai/mcp
- Pricing: https://movieboard.ai/pricing
- Privacy: https://movieboard.ai/privacy · Terms: https://movieboard.ai/terms
- Help and feedback: https://movieboard.ai/contact, or open an issue in this repository

## License

The plugin files in this repository are released under the [MIT License](LICENSE). MovieBoard AI itself is a hosted service, and your use of it is covered by its [terms](https://movieboard.ai/terms).
