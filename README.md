# Chakobsa Lessons

Learn Chakobsa, the Fremen language from *Dune* — from beginner to advanced.

**Play:** https://watey5.github.io/chakobsa-lessons/

91 lessons in 8 units, a dictionary with 493 entries, 153 phrases from the
films, and pregenerated audio for every word and phrase in one deep,
resonant female voice (calm, almost whispered, clear and fluid), generated
from an Arabic-script respelling with diacritics derived from the IPA;
short e/o are approximated, as Arabic has only a/i/u (UNVERIFIED). You start with word meanings; every
complicated form family (noun cases, aspect, causative, passive, adjective
degrees) has its own dedicated module — first only the ending decides the
meaning (structured input), then you write the form from memory (typed
recall dominates over multiple choice), then it mixes in interleaved
contrast with what you already know. No form is asked before it is taught.
Review is spaced per skill (FSRS-like scheduling, ~88% target recall);
mistakes get a clue and a second try before the correction, its contrast
and a retype; a family counts as mastered only at ≥85% on a delayed check
at least 7 days after introduction. Real film phrases are also offered as
graded input at 95–98% known words, and new material pauses when the
review backlog grows too large. English by default, with Romanian available through the EN/RO toggle on every screen; dark and light themes. Progress is
saved locally, on your device, and can be copied to another device with
the Copy progress / Import progress code in Profile → Settings. The site is installable as an app (PWA) from
the browser menu or the install card in Profile.

Technical notes: `index.html` is the app; the files in `data/` hold the audio
sprites and the story-road illustration, base64-encoded as text, loaded on
demand and played back as Blob URLs. `sw.js` is the service worker that keeps
the installed app working offline.
