# AI DJ

The AI DJ plays a nonstop mix picked for you, a bit like Spotify's DJ. It mixes songs you love with a few new ones, and reads a short intro before each song with the music turned down.

Spotify doesn't let other apps use its own DJ (DJ X), so Cadence has its own. Songs are picked by a small **LLM running through [Ollama](https://ollama.com)**, normally on your own Cadence server. Nothing goes to a cloud AI service and there's no API key: your listening history goes only to your own Ollama.

There are two ways to run it:

- **On the server (recommended):** the Cadence server calls Ollama's API for you, so phones, browsers and desktop apps all get the DJ without installing anything. See [Running Ollama on the server](#running-ollama-on-the-server).
- **On your own computer:** the desktop app talks to Ollama on `localhost`. See [Setup on your own computer](#setup-on-your-own-computer).

## What you need

- The **desktop app** (or the web player, see below)
- **Spotify** connected (see [[Spotify]]). The DJ builds your taste profile from your Spotify listening and plays from Spotify, so playback needs Premium.
- **Ollama** with a model downloaded: bundled with the server (see below), or installed on your own computer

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

## Running Ollama on the server

The Cadence server includes an optional Ollama container. The server calls Ollama's native HTTP API itself, so no app needs Ollama, a key, or a fast computer.

### Turn it on

Answer yes to "Run the AI DJ on this server?" in `setup.sh`, or set this in `deploy/.env`:

```
COMPOSE_PROFILES=https,ollama-gpu   # or "ollama" without an NVIDIA GPU
OLLAMA_URL=http://ollama:11434
OLLAMA_MODEL=llama3.2:3b            # optional; this is the default
```

Then run `docker compose up -d`. On start the server:

1. adds **Ollama (this server)** as an AI provider and makes it the default (unless you already chose one),
2. waits for the container to answer, then downloads the model with Ollama's `/api/pull` in the background (`docker compose logs -f server` shows when it's ready).

After that the admin panel's **AI providers** page owns the provider: change its model or turn it off there. Ollama is only on the Docker network and publishes no port, so only the Cadence server can reach it. `ollama-gpu` needs an NVIDIA GPU and the NVIDIA Container Toolkit. Models live in the `ollama-models` volume. To fetch another model by hand: `docker compose exec ollama ollama pull <model>`.

To use an Ollama you already run elsewhere, add a provider of kind **Ollama** on the admin page (for example `http://gpu-box:11434`) and press **Test**. See [[Admin Panel]].

### How the server uses the API

1. The app sends your taste profile (top artists, genres, top and recent tracks) and an optional mood to `POST /api/dj/picks`.
2. The server builds the prompt itself, so the endpoint can't be used to run arbitrary prompts on your hardware.
3. It calls Ollama's `POST /api/chat` with `stream: false` and a JSON schema in `format`, so the model has to reply with songs and an intro for each. Models that "think" at length (Qwen3, DeepSeek-R1, gpt-oss) are told to skip or shorten it to keep picks fast.
4. The reply is cleaned and bounded: at most 25 picks, artist and title cut to 200 characters, intro to 400, control characters removed.
5. The app checks each pick against Spotify or Jellyfin. Songs the model made up are dropped.

The admin page's **Test** button and `POST /api/llm/status` use Ollama's `/api/tags` to list installed models. A missing model gives "Model isn't installed. Run: ollama pull ...".

### Limits and errors

- 20 pick requests per person per 10 minutes, one at a time. Admins and the other limits are described in [docs/AI_DJ.md](https://github.com/Hornet-Linux/cadence-music/blob/main/docs/AI_DJ.md).
- Ordinary users see a short fixed message if Ollama fails; admins see the full error, and details go to the server log.
- The server never follows redirects from a provider.

### Other providers

Ollama is one of three supported kinds. `openai-compatible` (OpenAI, LM Studio, llama.cpp, vLLM, OpenRouter, Groq and others) and `anthropic` work the same way through the admin panel. Your own computers can also share a local Ollama with your phone through the server.

## Setup on your own computer

1. Install Ollama from [ollama.com/download](https://ollama.com/download). On Windows and macOS it runs in the background after installing.
2. Open a terminal and download the model:
   ```bash
   ollama pull llama3.2:3b
   ```
3. In Cadence, open **Settings → AI DJ**. It should say *Ollama is running and llama3.2:3b is ready*. If not, follow the steps it shows and press **Check again**.
4. If you connected Spotify before the DJ existed, **disconnect and reconnect Spotify** once. The DJ needs two new permissions to read your top artists and recently played songs. Until you reconnect, it works from your liked songs only.

### Web player

If you don't use the server's Ollama, the web player talks to a local Ollama straight from your browser. Ollama blocks websites by default, so allow your Cadence address and restart Ollama:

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
2. It sends that, plus the time of day and your mood, to Ollama (through the server, or directly from the desktop app). The model replies with songs and an intro for each.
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
