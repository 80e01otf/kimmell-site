---
title: Moving My Music from YouTube to Navidrome
date: 2026-12-28
layout: post
image: /images/posts/Screenshot 2026-12-28 112420.png
image_alt: My very small collection of music that I've uploaded so far
---
For years I've been listening to my music for free on YouTube because it was always the easiest option. Unfortunately, this means that I have to put up with the countless paper cuts, dark patterns and friction pits that YouTube has introduced onto their desktop and mobile apps. After one too many hits of the shuffle playlist button landed me on the same three tracks, I bit the bullet and started looking for an alternative.

I wanted the music I listen to on YouTube in a library of my own, streaming from a rented server. Here’s how it went.

## How I built it

I rented a small Ubuntu server from Vultr. On it, Docker runs Navidrome, a self-hosted music server, and Tailscale gives my devices a private HTTPS connection to it.

My first plan was to download songs directly on the server with yt-dlp, but YouTube blocked its data center IP with bot-protection errors. I moved downloading to my local machine, where a PowerShell script pulls a YouTube playlist, tags the songs, builds a Navidrome playlist and uploads everything with rclone.

My downloaded albums get their own pipeline: I download them with Nicotine+, and a second script converts FLAC files to 320 kbps MP3 with ffmpeg before uploading. In the browser I use Navidrome’s web player, and on Android I use Symfonium (for now), which has an $8 one time purchase requirement. 

## Why I did it

I chose to rent a server over deploying this on a new slice of my homelab for better reliability when I’m away. My library stays online even when my laptop is off, and adding a song is as simple as dropping it into a playlist and running a script.

## Cost and convenience vs. free YouTube

The server costs $5 a month with automatic backups adding $1 a month. Navidrome and Tailscale’s personal plan are free, while Symfonium is a paid app.

Free YouTube obviously wins on price and effort. There’s nothing to set up, the catalog is enormous and discovering music is easy. But it comes with ads, the free mobile app won’t keep playing with the screen off, and videos can disappear.

My server has no ads, supports background and offline playback, and keeps what I’ve saved. The trade-off is that I’m now the administrator: I fix broken tags, remove duplicates, watch disk space and update tools when downloads fail.

## Skills that I learned and refined

- **Linux administration:** deploying a VPS, logging in with SSH keys and keeping sessions alive with tmux.
- **Containers and networking:** running Navidrome in Docker and reaching it privately through Tailscale, including a DNS troubleshooting detour.
- **Scripting:** writing and debugging PowerShell, Bash and a bit of Python for downloads, conversion, retagging and deduplication.
- **Media management:** working with Opus, MP3, FLAC and metadata.
- **Safe file handling:** learning the difference between `rclone sync`, which can delete files on the destination, and `rclone copy`, which doesn’t. That one I learned the hard way, after some albums vanished.

I think this was a great exercise in learning new systems and platforms.