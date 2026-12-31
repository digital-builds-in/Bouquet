# A Bouquet For You 💐

An interactive 3D flower bouquet for the browser — one HTML file, no build step.

**Live site:** https://digital-builds-in.github.io/Bouquet/

![A Bouquet For You: the finished 3D bouquet](screenshot.jpg)

**What you see**
- A cinematic opening: the camera follows a butterfly as it spirals up, shedding the dust the bouquet is built from
- A calm, minimal finished scene: the bouquet, one butterfly and (optionally) a name in translucent glass lettering behind it
- **Snap** — the butterflies absorb the bouquet (they grow, more arrive); tap again and they let it bloom
- **Mood** — four colour moods · **Spin** — slow turn · **Loop** — records a seamless 15-second loop video
- Drag to look around, pinch to zoom, tap a flower to bloom it, tap the air to call the butterfly
- Every ambient motion repeats every 15 s, so the animation (and the recorded video) loops seamlessly with no jumps

**Private link (Share button)**
1. Type his/her name and a secret message (e.g. *I love you*) → *Create private link*.
2. Send the link by the share sheet, WhatsApp or copy it — it opens straight in the browser, nothing to download. (If you opened the page from a file, paste your GitHub Pages address once; it is remembered. Without one, *Save as file* creates a self-contained fallback.)
3. Name, mood and message are encrypted in your browser (AES-256-GCM). In a link the sealed data sits after the `#`, which browsers never send to any server; nothing is uploaded or stored.
4. Your person finds the message by **hunting**: every word hides in a random flower. A 💡 bulb (top left) explains the game, gives a hint per word, makes the hiding flowers glow, and — after a couple of hints — can simply show the message. Flowers that hide a word pulse gently every few seconds. Finding every word reveals the full message with a shower of petals.

*Honest limits:* anyone who holds the complete link can open it, so send it only to the person it is for. The encryption keeps the content from servers, link previews and anyone who sees only part of the message.

**Files**
- `index.html` — the bouquet (loads three.js r159 from a CDN, so it needs internet once)

**Run locally**

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>. No build step.

**Deploy on GitHub Pages**
Upload the files to a repository root → Settings → Pages → Deploy from branch `main` / root → open `https://<user>.github.io/<repo>/`.

**Credits** — 3D engine: [three.js](https://threejs.org) r159 (MIT). All other code is original.

Licensed under the [MIT License](LICENSE).
