# Surf Patrol — surfpatrol.club

The official site of the Surf Patrol, Lake Catherine. Hosted free on GitHub Pages.
Only people with write access to this repo (Cary and Tyler) can change it.

## Post a patrol (Events page)
Edit `data/events.json` on GitHub (pencil icon), add an entry, and commit:

```json
{"date": "2027-05-13", "time": "10:00 AM", "title": "Morning patrol, Lake Catherine", "details": "Two boats. Loud.", "status": "Confirmed", "hot": true}
```

Dates are `YYYY-MM-DD`. Past dates hide themselves. The home page "Next patrol" badge uses the earliest upcoming one.

## Update the playlist
Edit `data/playlist.json`:
- `spotify_url`: paste the Spotify playlist share link and the player appears on the Playlist page.
- `tracks`: the list shown on the page. `tag` is optional.
- `now_playing`: the song shown in the "Now cranking" box.

## Add photos (Gallery page)
1. Open the `photos` folder on GitHub, then **Add file > Upload files**, and drop in JPGs or PNGs (resize big phone photos to about 1600px wide first).
2. Edit `data/gallery.json` and add one line per photo:

```json
[
  {"file": "photos/thursday-glass.jpg", "caption": "Thursday 10:04 AM, glass"}
]
```

Changes go live about a minute after you commit.

## Apply page
There is no real application inbox. The quiz on the Apply page grades you and tells you to surf your application over to the boat. If you can catch it.

## Domain
`CNAME` holds `surfpatrol.club`. GoDaddy DNS points at GitHub Pages.
