# Getting Started

This page takes you from nothing to listening to music in Cadence. It assumes you have never run a server before. Every step says what to type, what you should see, and what to do if you don't see it.

**The short version:** run the server (one command), claim it (one code), then listen in a browser or an app.

## What Cadence is, in one minute

Cadence has two halves:

- **The server.** A small program that runs on a computer that is always on, usually a rented Linux machine on the internet (a "VPS"). It keeps your accounts, your listening history, your liked songs and playlists, and, if you want, streams music files you store on it. You run it yourself; nobody else sees your data.
- **The apps.** The web player (in any browser), the desktop app (Windows and macOS) and the iOS app (iPhone and iPad). They all talk to your server, so your library and history are the same everywhere.

Music can come from three places, mixed in one library and one queue:

| Source | Needs |
| --- | --- |
| Music files on your server (MP3, FLAC, M4A, …) | A folder of files on the server |
| Spotify | A Spotify account (Premium to play songs) and a free Spotify developer app |
| Apple Music | An Apple Music subscription, and an Apple Developer Program membership ($99/year) for the server's key |

You do **not** need music files. A server with no music folder still works as the home for your accounts, Spotify and Apple Music.

## Which path is yours?

- **"I want to try the app right now, no server."** Install the [[Desktop App]] and click **Skip setup** in the wizard. You can play files from your computer under **Local Files**, and connect Spotify directly (you still need a Spotify developer app, see [[Spotify]]). Come back here when you want sync across devices.
- **"I want the full thing."** Keep reading.

## What you need

1. **A Linux machine with a public IP address.** The cheapest VPS from any provider (Hetzner, DigitalOcean, Linode, Vultr, OVH, …) is more than enough: 1 CPU, 1 GB of RAM and a few GB of disk. Pick **Ubuntu** or **Debian** when asked for an operating system; the installer is tested on those. A home server behind your router also works if you can forward ports 80 and 443 to it, but a VPS is simpler.
2. **A domain name**, or a subdomain of one you already own, e.g. `music.example.com`. Domains cost a few dollars a year from registrars such as Namecheap, Cloudflare or Porkbun.
3. **A DNS "A record"** that points that name at your server's IP address. In your registrar's DNS panel, add a record of type **A**, name `music` (or `@` for the bare domain), value = the server's IPv4 address. It can take a few minutes to spread. Check from your own computer with `ping music.example.com`; it should answer from the server's IP.
4. **Ports 80 and 443 open.** Most VPS providers have a firewall page; allow TCP 80 and TCP 443 (and UDP 443 if offered). The installer needs them to get a free HTTPS certificate.
5. **A way to type commands on the server.** On Windows, open PowerShell or Windows Terminal; on macOS or Linux, open Terminal. Then connect with SSH:

```bash
ssh root@YOUR.SERVER.IP
```

Your provider gives you the password or sets up a key when you create the machine. If you log in as a user other than `root`, that user needs `sudo`.

## 1. Run the server

Once you're logged in to the server, paste this one line and press Enter:

```bash
curl -fsSL https://raw.githubusercontent.com/Hornet-Linux/cadence-music/main/deploy/install.sh | bash
```

What it does, in order (it tells you as it goes):

1. Checks you're on Linux and installs `git` and `curl` if they're missing.
2. Asks **"Install Docker now using Docker's official script?"** if Docker isn't installed. Docker is the program that runs Cadence in a self-contained box. Answer **y** (or just press Enter). This takes a minute or two.
3. Downloads Cadence into `~/cadence-music` (your home folder).
4. Starts the **setup wizard**, which asks a few questions. Pressing Enter accepts the suggested default, shown in square brackets like `[8787]`.

The questions, and what a first-time setup should answer:

| Question | Answer |
| --- | --- |
| **Domain** | Your name from step 2, e.g. `music.example.com`. |
| **Do you already run a web server (Caddy, nginx, Traefik) on this machine?** | **n** on a fresh machine. Cadence then runs its own web server and gets the HTTPS certificate for you. (The wizard suggests **y** only if something already uses ports 80 or 443.) |
| **Local port for the reverse proxy to reach** | Press Enter for `8787`. |
| **Do you keep music files on this server?** | **n** unless you've already copied music onto the server. You can turn this on later by re-running the wizard. |
| **Create a local admin account from this file instead?** | **n**. You'll create the admin in a moment with a one-time code, which is safer than typing a password into a file. |
| **Let people create their own accounts?** | **n** for now. You can open sign-up later from the admin panel. |
| **Sign in with an OIDC provider such as Authentik?** | **n** unless you already run one. See [[Single Sign-On (OIDC)\|Single-Sign-On-OIDC]] later. |
| **Share a Spotify app ID with everyone who uses this server?** | **n** for now; see [[Spotify]] later. |
| **Set up Apple Music now?** | **n** for now; see [[Apple Music]] later. |
| **Build and start the server now?** | **y** (Enter). |

The build takes a few minutes the first time (it compiles the server and the web player). Then the wizard waits for the server to answer and prints something like:

```
  First-run setup code: k3Jd9...Qx — enter it in the app to create the admin account
  Open https://music.example.com/app (or the desktop app) and enter that code to create your admin account.

Done.
  Web player:  https://music.example.com/app
  Admin panel: https://music.example.com/admin
```

**Copy the setup code somewhere.** It's the only way to create the first account. (Lost it already? See [[Troubleshooting]]; it's easy to get back.)

Want to know exactly what the installer and the wizard do, or do it by hand? See [[Self-Hosting]].

## 2. Claim your server

1. On your own computer, open **`https://music.example.com/app`** in a browser. Give it a minute after the install finishes; the first visit to a new domain can take a few seconds while the HTTPS certificate is fetched.
2. The web player opens with the setup wizard. On the **Connect your server** step you'll see a notice: *This is a new server. Create its admin account with the one-time setup code…*
3. Fill in the **Setup code**, pick an **Admin username** (letters, numbers, `.`, `-`, `_`, `@`) and a **password of at least 10 characters**, repeat it, and click **Create admin account**.

You're now signed in as the server's administrator. The code can't be used again, so nobody who stumbles on your server before you can take it over.

**If the page doesn't load:** see [[Troubleshooting]] → *HTTPS doesn't work*. The usual causes are the DNS record not being ready yet or the firewall blocking ports 80/443.

## 3. Listen

Pick any (or all) of these; they all share the same account:

- **Browser:** `https://music.example.com/app`. See [[Web Player]].
- **Windows:** download and run [Cadence-Setup.exe](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-Setup.exe). See [[Desktop App]].
- **Mac:** download [Cadence-mac-arm64.dmg](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-arm64.dmg) (Apple Silicon: M1, M2, M3, M4…) or [Cadence-mac-x64.dmg](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence-mac-x64.dmg) (Intel). The first launch needs **right-click → Open**; see [[Desktop App]].
- **iPhone / iPad:** [Cadence.ipa](https://github.com/Hornet-Linux/cadence-music/releases/latest/download/Cadence.ipa), sideloaded with a free Apple ID. See [[iOS App]].

In each app, the first-run wizard asks for your server address (`music.example.com`), then your username and password. Everything else in the wizard can be skipped.

## 4. Add music

- **Your own files:** copy them to the server (for example with `scp` or `rsync` into `/srv/music`), re-run `~/cadence-music/deploy/setup.sh` and answer **y** to *Do you keep music files on this server?*, then let it start the server again. Details in [[Self-Hosting]] → *Music files*. Then click **Rescan library** in the admin panel or in **Settings → Server** in an app.
- **Spotify:** [[Spotify]] walks through creating the (free) developer app that Spotify requires.
- **Apple Music:** [[Apple Music]] explains the key your server needs.

## 5. Invite people

Open `https://music.example.com/admin`, sign in with your admin account, and either **Add person** on the **People** tab or open sign-up on the **Sign-up** tab. See [[Admin Panel]] and [[Accounts and Sign-in]].

## Where to next

- Everyday use: [[Library and Playback]], [[Liked Songs and Playlists]], [[Listening History]]
- Keeping the server healthy, updating, backups: [[Self-Hosting]]
- Every setting: [[Configuration]]
- Something's wrong: [[Troubleshooting]], [[Known Issues]]
