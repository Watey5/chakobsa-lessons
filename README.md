# Chakobsa Lessons

Learn Chakobsa, the Fremen language from *Dune* — from beginner to advanced.

**Play:** https://watey5.github.io/chakobsa-lessons/

91 lessons in 8 units, a dictionary with 437 entries, 153 phrases from the
films, and pregenerated audio. You start with word meanings; every
complicated form family (noun cases, aspect, causative, passive, adjective
degrees) has its own dedicated module — recognize it, choose it, write it,
then mix it with what you already know. No form is asked before it is
taught. English by default, with Romanian available through the EN/RO toggle on every screen; dark and light themes. Progress is
saved locally, on your device. The site is installable as an app (PWA) from
the browser menu or the install card in Profile.

Technical notes: `index.html` is the app; the files in `data/` hold the audio
sprites and the story-road illustration, base64-encoded as text, loaded on
demand and played back as Blob URLs. `sw.js` is the service worker that keeps
the installed app working offline.
