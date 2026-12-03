# bs-battlelog-coaching

Match log for Brawl Stars Ranked and the source of truth for the draft coach of the trio Angel, Alejandro and Sergio.

## Structure

- `skill/SKILL.md` — official version of the `coach-brawl-stars` skill (coach instructions + roster).
- `matches/YYYY-MM.md` — one entry per match, grouped by month.
- `screenshots/` — end-of-match stats screenshots, named `YYYY-MM-DD_HHMM.png`.
- `data/brawlers.json`, `data/maps.json` — brawler and map IDs with image URLs (Brawlify CDN mirror on jsDelivr, used under the Supercell Fan Content Policy).
- `templates/draft-board.html` — visual draft board shown in chat while screen sharing.
- `lessons.md` — lessons summarized from the matches; copied into the skill on "actualiza la skill".

## Flow

1. After any match (coached or not), the end-of-match stats screenshot is sent → the match is logged in Claude's memory (works in any chat, including voice).
2. Right after each match (and also on "respalda las partidas") pending entries are pushed to `matches/` (and screenshots to `screenshots/` when available as files).
3. On "actualiza la skill" lessons are summarized into `lessons.md` and `skill/SKILL.md`, and the roster is refreshed from Brawlify.

## Entry format

```markdown
### 2026-12-02 23:50 — Win — Gem Grab / Hard Rock Mine
- Bans: Kenji, Gray, Lou, Melodie, Mandy, Byron
- Us: Angel (Gene), Alejandro (Griff), Sergio (Tara)
- Opponents: Piper, Emz, Gale
- Coach: yes
- Star Player: Angel (Gene)
- Stats: Angel 8 kills / 2 deaths; Sergio 31k damage
- Lesson: opening with Tara worked against a control comp.
- Screenshot: screenshots/2026-12-02_2350.png
```
