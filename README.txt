NOCTURNE — a descent for two

PLAY IN A BROWSER
  https://starwarsbobafett92-afk.github.io/nocturne/
  Both players open that link (companion: add ?npc, debug: add ?solo).

VERSIONS
  The version is shown at the bottom right of the title screen. When two players
  connect, each checks the other's version and warns both if they differ. On the
  website the game also checks every few minutes for a newer copy and says so.
  When you change the game, bump  const VERSION='...'  near the top of index.html.

PLAYING ONLINE (two computers, any networks)
  1. Both players open index.html in Chrome, Edge or Firefox (needs internet).
     Easiest: send your friend this file, or host the folder anywhere
     (itch.io as an HTML game, GitHub Pages, Netlify Drop) and share the link.
  2. One player clicks "host" and reads out the 5-letter code.
  3. The other clicks "join", types the code, and presses "descend".
  Connection is peer-to-peer (WebRTC via the free PeerJS service).
  On very strict networks (some offices/schools) it may fail to connect.

CONTROLS
  WASD / arrows   move
  hold E / Space  reach out (take your friend's hand, interact)
  Q               call out (your friend hears it and sees where you are)
  click           leave a light mark on the ground (both of you see it)

TESTING ON ONE MACHINE
  Open index.html?local in two tabs of the same browser: host in one, join in
  the other. Add &lvl=3 to start at a given circle (0-9).

ALONE (debug)
  index.html?npc     you play one friend; the other is a companion who knows
                     each circle (what it is doing is written under the controls).
                     Tab swaps which friend you are. N turns the companion off.
  index.html?solo    you drive both: p1 WASD + E (Q call), p2 arrows + right
                     Shift / Enter (/ call). Tab swaps whose view you see.
  In both: [ and ] change circle, &lvl=N starts at circle N.
