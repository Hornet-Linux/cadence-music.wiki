# AI DJ

The AI DJ plays a nonstop mix picked for you, a bit like Spotify's DJ. It mixes songs you love with a few new ones, and reads a short intro before each song with the music turned down.

Spotify doesn't let other apps use its own DJ, so Cadence has its own. Songs are picked by a small **local LLM running through [Ollama](https://ollama.com)**. Nothing goes to a cloud AI service and there's no API key: your listening history goes only to Ollama on your own computer.

## What you need

- The **desktop app** (or the web player, see below)
- **Spotify** connected (see [[Spotify]]). The DJ builds your taste profile from your Spotify listening and plays from Spotify, so playback needs Premium.
- **Ollama** installed with a model downloaded

### System requirements

These cover Ollama and the default model, `llama3.2:3b`, on top of what Cadence itself uses.

| | Minimum | Recommended |
| --- | --- | --- |
| Memory (RAM) | 8 GB | 16 GB |
| Processor | 64-bit, 4 cores (AVX2 support recommended) | 6+ cores, or Apple Silicon |
| Graphics | Not required, runs on the CPU | Any GPU with 4 GB+ VRAM that Ollama supports |
| Free disk | 3 GB | 5 GB |
| Operating system | Windows 10+, macOS 12+, or Linux | |
| Time to pick a set of songs | ~30–90 s on CPU | a few seconds |

The model only works while the DJ is choosing songs: when you start it, press **Switch it up**, or when the queue runs low. The rest of the time it uses no CPU. Ollama unloads the model from memory after a few idle minutes.

### Which model?

| Model | Download | RAM needed | Good for |
| --- | --- | --- | --- |
| `llama3.2:1b` | ~1.3 GB | 4–8 GB | Very old or low-memory machines. Fastest, but invents more songs, so sets can come out shorter. |
| **`llama3.2:3b`** (default) | ~2 GB | 8 GB | Most computers, including laptops without a GPU. |
| `qwen3:8b` | ~5 GB | 16 GB, or a GPU | Better picks if you have the hardware. |

Any Ollama chat model works. You can change it in **Settings → AI DJ**.

## Setup

1. Install Ollama from [ollama.com/download](https://ollama.com/download). On Windows and macOS it runs in the background after installing.
2. Open a terminal and download the model:
   ```bash
   ollama pull llama3.2:3b
   ```
3. In Cadence, open **Settings → AI DJ**. It should say *Ollama is running and llama3.2:3b is ready*. If not, follow the steps it shows and press **Check again**.
4. If you connected Spotify before the DJ existed, **disconnect and reconnect Spotify** once. The DJ needs two new permissions to read your top artists and recently played songs. Until you reconnect, it works from your liked songs only.

### Web player

The web player talks to Ollama straight from your browser. Ollama blocks websites by default, so allow your Cadence address and restart Ollama:

```bash
OLLAMA_ORIGINS=https://music.example.com ollama serve
```

On Windows, set `OLLAMA_ORIGINS` as a user environment variable and restart Ollama from the tray.

## Using the DJ

- **Start DJ** on Home starts a set. You can type a mood first, like *rainy afternoon*, *workout* or *90s*.
- **Switch it up** keeps the current song and replaces the rest with something different.
- **Stop DJ** stops new picks; what's queued keeps playing.
- **Spoken intros** turns the voice on or off. Intros use your operating system's built-in voices. On Windows, *Natural* voices sound best (Settings → Time & language → Speech).
- Playing something else yourself turns the DJ off.

## How it works

1. Cadence builds a short taste profile: your top artists and genres, the songs you've had on repeat, and what you've played recently.
2. It sends that, plus the time of day and your mood, to Ollama. The model replies with songs and an intro for each.
3. Each song is checked against Spotify search. Songs the model made up are dropped, and so are duplicates and songs already played this session.
4. The songs are queued, and each intro is spoken as its song starts.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| "The DJ needs Ollama running" | Start Ollama (it's in the tray or menu bar), then **Check again** in Settings → AI DJ. Check the address there is `http://localhost:11434`. |
| "The DJ's model isn't downloaded yet" | Run the `ollama pull …` command shown, or pick an installed model in Settings. |
| Picking songs takes minutes | Your computer is running the model on the CPU with little free memory. Close other apps, or switch to `llama3.2:1b`. |
| "None of the DJ's picks were found on Spotify" | Small models sometimes invent songs. Try again, or use a bigger model if your hardware allows. |
| "Play or like a few songs on Spotify first" | The DJ has nothing to go on yet. Like some songs on Spotify, or reconnect Spotify so it can read your listening history. |
| No voice | Check that **Spoken intros** is on, and that your system has a text-to-speech voice installed. |
