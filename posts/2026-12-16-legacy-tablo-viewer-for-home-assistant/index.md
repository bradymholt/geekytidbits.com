---
title: "Legacy Tablo Viewer: Watch Your Old Tablo DVR in Home Assistant"
---

We have a legacy [Tablo](https://www.tablotv.com) OTA DVR (a DUAL LITE) that records shows from an antenna. It still works great as a DVR, but Tablo isn't developing for the legacy devices anymore, and the apps that go with it are starting to fall apart. Their web app [no longer works in Chrome](https://support.tablotv.com/hc/en-us/articles/4403660352020), and the mobile app couldn't find the box when I was connected over Tailscale instead of home Wi-Fi. The hardware is fine, so I didn't want to replace it just because the software around it was aging out.

So I built my own interface for it, with help from [Claude Code](https://claude.com/product/claude-code) (using Opus), as a Home Assistant add-on: [Legacy Tablo Viewer](https://github.com/bradymholt/ha-legacy-tablo). It shows up in the Home Assistant sidebar, and I can watch live TV, browse the guide, schedule recordings and watch recordings in any browser or in the Home Assistant mobile app, at home or away.

![Guide grid with a show's recording options open](guide.png)

## What it does

### Live TV

The Live TV tab lists every channel with what's on now and what's next, plus a progress bar for the current show. Tap a channel to start watching. The header shows how many tuners are in use and how much disk space is left on the Tablo.

![Live TV channels with what's on now and next](live-tv.png)

### Guide

The Guide tab is a 12-hour grid of every channel. Tap a show that's on now to watch it, or a later show to record that episode. You can also set a series to record new episodes or every airing. Shows that are scheduled to record get a red dot.

### Recordings

The Recordings tab is the library of everything the Tablo has recorded, with thumbnails and a filter. You can play a recording or delete it from its card.

![Recordings library](recordings.png)

## How it works

Legacy Tablos run an unauthenticated JSON API on port 8885 on your local network. To play something, you ask the Tablo to start a session and it hands back an [HLS](https://en.wikipedia.org/wiki/HTTP_Live_Streaming) playlist.

The tricky part was getting that video to play in a browser. Safari plays HLS natively, but Chrome couldn't play the Tablo's stream with its built-in player, so the add-on uses [hls.js](https://github.com/video-dev/hls.js) instead. Chrome also blocks web pages from reaching devices on your home network, which is the reason Tablo's own web app broke.

The add-on avoids both problems by sitting in the middle. The browser never talks to the Tablo directly. The add-on proxies the API calls and the video, rewriting the HLS playlist so every request goes back through Home Assistant. It also keeps the Tablo session alive while you watch and ends it when you close the player, so the tuner is free for the next channel. Because everything flows through Home Assistant, it works over Home Assistant's remote access, Tailscale and HTTPS without any extra setup.

It also handles the Tablo changing IP addresses. If the configured address stops answering, the add-on looks the box up again through Tablo's discovery service.

## Installing it

You need:

- **Home Assistant OS or Supervised.** Add-ons aren't available on Container or Core installs.
- **A legacy network-connected Tablo**, such as a DUAL, DUAL LITE or QUAD. I've tested it on a DUAL LITE running firmware 2.2.60. The 4th-generation and HDMI Tablos use a different, authenticated API and aren't supported.
- **A Tablo guide subscription** if you want program names and the guide. Channels and recordings play without one.

The quickest way to install is this button, which adds the repository to your Home Assistant:

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fbradymholt%2Fha-legacy-tablo)

Or add it by hand:

1. In Home Assistant, go to **Settings > Add-ons > Add-on Store**, open the **⋮** menu and choose **Repositories**.
1. Add `https://github.com/bradymholt/ha-legacy-tablo`.
1. Find **Legacy Tablo Viewer** in the store, click **Install**, then **Start**.
1. Turn on **Show in sidebar**.

A **Tablo** item then shows up in the sidebar.

There's one optional setting, `tablo_host`, for the Tablo's IP address (like `192.168.1.50`). If you leave it empty, the add-on finds the Tablo through Tablo's discovery service, which works as long as Home Assistant and the Tablo share the same internet connection. Giving the Tablo a fixed IP in your router is still the most reliable setup.

Video streams at whatever quality is set in the Tablo's own settings. If remote viewing stutters, lower the live TV quality to 720p there.

## Try it

The code is on GitHub at [bradymholt/ha-legacy-tablo](https://github.com/bradymholt/ha-legacy-tablo). It's an unofficial project and isn't affiliated with Tablo in any way. If you still have a legacy Tablo sitting in your entertainment center, I hope it gives the box a few more good years.
