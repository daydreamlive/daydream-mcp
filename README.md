<p align="center">
  <img src="assets/daydream-logo-512.png" alt="Daydream" width="96" height="96">
</p>

# Daydream MCP server

Music and sound for whatever your agent is making, in the chat:

- **Songs from words:** an original instrumental, up to two minutes, in the genre, mood, tempo and key you ask for, or
  a loop that repeats without a gap for a game level. Every song is made as five stems (drums, bass, guitar, keys,
  other) that add up to the mix exactly, so one part can be made again with the other four unchanged, and undone.
- **Sound effects:** describe a sound with no music in it ("footsteps on gravel") and get one take up to 30 seconds.
- **A video scored:** give it a video up to a minute long and get music to what happens, sound effects for what is
  seen, or both, timed to its cuts, with the video back as an MP4.
- **A plan first:** see what a song will be (the description the model hears, which parts play, length, tempo, key,
  chords) before anything is made or counted.
- **A game character's audio:** describe one character (and add a picture or sprite sheet) and get its kit: a theme as
  calm, alert and combat loops on one chord chart, three takes of a sound for each animation, grunts and cries in one
  voice (never words), and spawn, victory and defeat stings, all sounding like one character in one world, with
  `daydream-audio.json` naming the animation of every file.

Royalty-free for commercial games, videos, streams and apps, on every account.

This is a hosted server. There is nothing to install or run: point your client at the address below and sign in.

```
https://gen.daydream.live/mcp
```

- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 with dynamic client registration (your client opens a Daydream sign-in page), or a Daydream
  API key sent as `Authorization: Bearer <key>`
- **Registry name:** `live.daydream.gen/music` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=live.daydream.gen)
- **Docs:** [gen.daydream.live/docs#mcp](https://gen.daydream.live/docs#mcp)

This repository holds the listing and client settings only. The server itself is not open source, and no code or
credentials live here.

## Add it to your client

| Client | How |
|---|---|
| Claude (claude.ai, desktop, phone) | Customize → Connectors → Add custom connector, and paste `https://gen.daydream.live/mcp` |
| Claude Code | `claude mcp add --transport http daydream https://gen.daydream.live/mcp`, then `/mcp` in a session to sign in |
| ChatGPT | Add the [Daydream app](https://chatgpt.com/plugins/plugin_asdk_app_6ada33e71edc8191a47e362e40f5aba0) from the app directory |
| Grok | Plugins → New Connector → Custom: name it Daydream, paste `https://gen.daydream.live/mcp`, then sign in when Grok asks |
| Cursor | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=daydream&config=eyJ1cmwiOiJodHRwczovL2dlbi5kYXlkcmVhbS5saXZlL21jcCJ9), or copy [`clients/cursor.json`](clients/cursor.json) into `~/.cursor/mcp.json` |
| VS Code | [Add to VS Code](vscode:mcp/install?%7B%22name%22%3A%22daydream%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fgen.daydream.live%2Fmcp%22%7D), or copy [`clients/vscode.json`](clients/vscode.json) into `.vscode/mcp.json` |
| Windsurf | Copy [`clients/windsurf.json`](clients/windsurf.json) into `~/.codeium/windsurf/mcp_config.json` |
| Goose | Add the extension in [`clients/goose.yaml`](clients/goose.yaml) to `~/.config/goose/config.yaml` |
| Cline | Ask Cline to install it from this repository; it follows [`llms-install.md`](llms-install.md) |
| Clients that only run local servers | Bridge it with `npx -y mcp-remote https://gen.daydream.live/mcp`, as in [`clients/claude-desktop.json`](clients/claude-desktop.json) |

The first time a tool runs, your client asks you to sign in to Daydream (or make a free account).

### With an API key instead

Where a client can't do OAuth, make a key on your [Daydream account page](https://labs.daydream.live/account/#api-keys)
and send it as a header. In Cursor, for example:

```json
{
  "mcpServers": {
    "daydream": {
      "url": "https://gen.daydream.live/mcp",
      "headers": { "Authorization": "Bearer ${env:DAYDREAM_API_KEY}" }
    }
  }
}
```

A key can do anything on its account. Keep it in your environment, not in a file you commit.

## Tools

| Tool | What it does |
|---|---|
| `plan_song` | How a song would be made, without making or counting it: the description the model will hear, which of the five parts play, the length, tempo, key, loop and chord chart. Send a `prompt` (up to 400 characters) or a `picture`. Optional settings include `duration`, `loop`, `bpm`, `key`, `chords` and a `reference` track. Both song tools accept flat keys like `Bb minor`, played as `A# minor`. Returns a `plan_id` (kept an hour) |
| `create_song` | Make a song or sound effect from up to 400 characters, optionally with `chords`, a `picture` or a `reference` track. To make a saved plan, send its `plan_id` with only an optional `seed` or `variations`. Optional: `duration` in seconds (2 to 120), `loop`, `bpm` (40 to 200), `key` (like `"F# minor"`), `variations` (1 or 2; each version counts as a song), `seed`, `like` (one of your songs, for the next theme in its tempo and key), or your own `cue` sheet with `duration` (the music in words and each sound with the second it lands on, like a door slam at 1.9: up to 12 sounds, made and put together in one call). Returns it queued; it takes about a minute |
| `score_video` | Make the sound for a video up to a minute long and 200 MB: `music`, `sound_effects` or `both`, timed to what happens on screen. Pass a link (`video_url`) or, in ChatGPT, the attached file. Returns the video with its sound as an MP4, and the audio |
| `upload_video` | For clients that send a file from your computer: a place to put the video first, then `score_video` with its key |
| `get_song` | Where a song stands, and once it's done, each version's MP3 and WAV links and its five stems as FLAC; for a cue sheet song, its sounds too, each as a WAV and together as one FLAC (`sounds_url`) |
| `redo_stem` | Make one stem of a finished song again (new drums, say) with the other four exactly as they are. Counts as one song |
| `undo_stem` | Put back the part from before the last `redo_stem`. Costs nothing |
| `list_songs` | Your songs, newest first |
| `get_songs_left` | Songs made and left, and when the free count starts again |
| `create_kit` | Make a game character's audio from a description: a theme as three loops (calm, alert, combat: the same tempo, key, bars, chords and instruments, so a game can fade between them on the bar), 3 takes of a sound for each animation slot (footstep, attack, hit, death…), non-speech vocal sounds in one voice, and spawn, victory and defeat stings. Optional: `style`, `preset` (`humanoid`, `creature`, `small_creature`, `mech`), your project's own `slots` with their animation names and lengths, `takes` (1 to 4), `theme`, `theme_bars`, `stings`, `key`, `bpm`, `seed`, `like` (a kit of yours, for the next character in the same game) and a `picture` (a sprite sheet works). Takes a few minutes. Signed in only, and not in ChatGPT |
| `get_kit` | Where a kit stands; once it's done, every file with the path to save it at (`theme/combat.wav`, `sounds/footstep_1.wav`, `stings/victory.wav`) and its link, and `daydream-audio.json`, which maps each file to its slot, animation and event, with the theme's loop points |
| `redo_kit_part` | Make one part of a finished kit again: `theme_calm`, `theme_alert`, `theme_combat`, `stings`, or one slot (with new `words` if you like). Counts as one song |

In Claude and ChatGPT the song plays in the chat with its stems. Grok answers with links to the mix and stems. In
Claude Code, Cursor or VS Code there's no player: the agent downloads the files you ask for into your project. The kit
tools are listed once you're signed in, in every client but ChatGPT.

### Try asking

- "Make a 60-second looping theme for the forest level and save the stems in `assets/music/forest`."
- "A tense boss fight with taiko drums and brass, 150 bpm, in D minor. Two versions."
- "Soft piano for a podcast intro, 20 seconds." Then: "Make the keys again, warmer."
- "Score this trailer with music and sound effects: https://example.com/trailer.mp4"
- "Footsteps on wet stone, then a heavy door closing."
- "Make every sound for the goblin rogue in my Godot project, a small raspy goblin with a dagger in a cozy pixel-art RPG, and save the kit under `assets/audio/goblin`."
- "A 20-second trap sting: a heavy door slam at 1.9 seconds, footsteps on gravel from 4 to 9."
- "Plan a lo-fi study loop first and show me what it'll play before you make it."

### A Remotion video

For a [Remotion](https://www.remotion.dev) project, add the
[daydream-remotion](https://github.com/daydreamlive/daydream-remotion) skill to Claude Code. It reads the
composition's cuts, sends one cue sheet through this server's `create_song` with a sound on each cut, and lays the
WAV under the composition from frame 0. Each sound lands within a millisecond of its frame.

```
/plugin marketplace add daydreamlive/daydream-remotion
/plugin install daydream-remotion@daydream
```

Then: "add a soundtrack to the Launch composition, warm synth pop, a whoosh on each transition".

## Pricing

Signed in to Daydream, an account gets 5 free songs its first week, then 2 every week, through the MCP server, the
[generator](https://gen.daydream.live) and Studio. After that a song is 5 credits ($0.05) from credit packs that start
at $3 (60 songs) and never expire, with no subscription. A second version counts as a second song. A sound effect costs the same as a song. A cue sheet counts as 2 songs
with sounds, however many, and 1 without. Scoring a video is 30
credits for music or sound effects, 35 for both, and an account's first video is free. A character kit counts as 3
songs for its theme, 1 for its stings and 1 for every 8 sounds: a default kit is 7 (35 credits), what doesn't render is
given back, and redoing one part is one song. Kits take a Daydream account and a credit pack: free songs don't cover
one. The
[HTTP API](https://gen.daydream.live/docs) draws on the same credits. See [pricing](https://daydream.live/pricing), in
US dollars.

An agent with no account can pay per song over HTTP 402 instead: $0.05 a song in USDC, or 10 for $0.50 in USDC or by
card through Link. See [Music for agents](https://daydream.live/for-agents).

## What you can do with the music

Every song is royalty-free for commercial games, videos, streams and apps, on every plan, Free included, and it's
yours. Daydream makes instrumental music only: words asking for vocals or lyrics are dropped, and artist names are
removed from prompts before the song is made.

## Links

- [Docs](https://gen.daydream.live/docs#mcp) · [OpenAPI](https://gen.daydream.live/openapi.json) · [llms.txt](https://gen.daydream.live/llms.txt)
- [Server card](https://gen.daydream.live/.well-known/mcp.json)
- [Privacy policy](https://daydream.live/privacy-policy) · [Terms](https://daydream.live/terms) · [Help](https://daydream.live/learn)

## Licence

The files in this repository are under the [MIT licence](LICENSE). The hosted server and the music it makes are
covered by Daydream's [terms](https://daydream.live/terms).
