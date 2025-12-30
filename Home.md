# Scrobble Analyzer - Project Knowledge Base

*Last updated: December 5, 2025 (v0.4.2)*

---

## Project Overview

**Goal:** Help Last.fm users surface and fix data quality issues in their scrobble history.

**Approach:** Post-scrobble cleanup tool. We identify problems and make it easy to navigate to Last.fm to fix them. We don't intercept scrobbles or auto-fix anything - user control over their data is paramount.

**Current Status:** v0.5.1 - Public release, actively gathering community feedback.

**Repository:** https://github.com/scoblitz/scrobble-analyzer  
**Live Tool:** https://scoblitz.github.io/scrobble-analyzer

---

## Data Sources & APIs

### Last.fm API

**Documentation:** https://www.last.fm/api

**Key Endpoint: `user.getRecentTracks`**
```
https://ws.audioscrobbler.com/2.0/?method=user.getrecenttracks&user=USERNAME&api_key=YOUR_API_KEY&format=json&limit=200
```

**What it returns per scrobble:**
```json
{
  "artist": {
    "mbid": "63aa26c3-d59b-4da4-84ac-716b54f1ef4d",
    "#text": "Tame Impala"
  },
  "album": {
    "mbid": "0d2cb66c-3a32-4f81-b977-9231c461c34a",
    "#text": "Lonerism"
  },
  "name": "Elephant",
  "mbid": "08b8e930-fa2d-454d-a659-069df6111a02",
  "date": {
    "uts": "1603188238",
    "#text": "20 Oct 2020, 10:03"
  }
}
```

**Key findings:**
- The `album.mbid` is a **MusicBrainz Release ID** (specific pressing/version), NOT a Release Group ID
- Not all scrobbles have MBIDs - depends on how the track was matched when scrobbled
- In Scott's data: 80% of scrobbles have an AlbumId (MBID)
- Rate limits: TBD (needs research)

**Other potentially useful endpoints:**
- `user.getTopArtists` - might help identify primary artist names
- `artist.getInfo` - get canonical artist info from Last.fm
- `album.getInfo` - get album details

### MusicBrainz API

**Documentation:** https://musicbrainz.org/doc/MusicBrainz_API

**Key Concepts:**

| Entity | Description | Example |
|--------|-------------|---------|
| **Release** | A specific version of an album (pressing, remaster, etc.) | "Close to the Edge (2003 Remaster)" |
| **Release Group** | The canonical album that groups all releases | "Close to the Edge" |
| **Artist** | A performer or group | "Yes" |
| **Recording** | A specific recorded performance of a track | "Close to the Edge" (the song) |

**The key relationship:**  
`AlbumId in CSV` → `Release MBID` → lookup → `Release Group MBID` (canonical album)

**Artist Aliases:**  
MusicBrainz stores common variations/misspellings as aliases. Example:
- Primary: "Tom Petty and the Heartbreakers"
- Alias: "Tom Petty & the Heartbreakers"

This could help us detect variations with more confidence than fuzzy matching.

**Rate limits:** 1 request per second for unauthenticated requests.

### lastfmstats.com Export Format

**Source:** https://lastfmstats.com (export feature)

**Format:** Semicolon-delimited CSV with header row
```
Artist;Album;AlbumId;Track;Date#username
```

**Key notes:**
- `AlbumId` is the MusicBrainz Release MBID (when available)
- Comes directly from Last.fm API - lastfmstats doesn't do additional lookups
- ~80% of scrobbles with albums have an AlbumId
- Date is in Unix timestamp format

**Other export tools tested:**
- lastfmtocsv: Different format (no header row, comma-separated, human-readable dates) - NOT currently supported

---

## Current Detection Methods

### What We Detect (v0.4.2)

| Issue Type | How We Detect | Threshold |
|------------|---------------|-----------|
| Artist Variations | Normalize (lowercase, remove "The", & → and) and group | 10+ scrobbles |
| Album Variations | Normalize (remove remaster/deluxe/edition suffixes) and group by artist | 5+ scrobbles |
| Track Variations | Normalize (remove live/remix/remaster suffixes) and group by artist | 3+ scrobbles |
| Missing Albums | Scrobbles where Album field is empty | 3+ scrobbles per artist |
| Compilations | Pattern match (greatest hits, best of, essential, etc.) | 3+ scrobbles |
| Invisible Characters | Compare "visible" string (after removing unicode) to original | 5+ scrobbles |

### Known Limitations

- Fuzzy matching can have false positives (legitimate variations flagged as issues)
- No way to know user's intent (maybe they WANT separate entries for live versions)
- Compilation detection has false positives (e.g., albums with "Gold" in title)

---

## Roadmap

### Completed
- ✅ v0.4.0 - Initial public release
- ✅ v0.4.1 - UI cleanup (underscore links, footer, README updates)
- ✅ v0.4.2 - Bug fix (reserved property name collision in analysis)
- ✅ v0.5.0 - File Persistence & Issue Dismissal
- ✅ v0.5.1 - Track based issue counting, better dismissal rendering, various UI tweaks



### Phase 2: MusicBrainz Integration
*Pending API research*
- [ ] For scrobbles with AlbumId: lookup Release → get Release Group
- [ ] Group issues by Release Group instead of fuzzy matching
- [ ] Show "MusicBrainz suggests..." with verification links
- [ ] Artist alias lookups for better variation detection
- [ ] **User control:** Always present as suggestions, never auto-apply

### Phase 3: Direct Last.fm API Access
*Pending API research*
- [ ] Pull scrobble data directly (no export step)
- [ ] Configurable date ranges
- [ ] Near-real-time monitoring of new scrobbles

### Future Ideas (Not Yet Planned)
- Personal discography (user-defined canonical versions)
- Export corrections for bulk edit tools
- Statistics/visualization of cleanup progress

---

## Technical Decisions

### Why Single HTML File?
- No build process or dependencies
- Works offline after download
- Easy to version and distribute
- Simple for non-technical users

### Why Client-Side Only?
- User data never leaves their machine (privacy)
- No server costs or hosting complexity
- Can iterate on data over time without re-uploading

### Why Maps Instead of Objects?
As of v0.4.2, we use JavaScript `Map()` for grouping operations. This prevents collisions with built-in Object properties (e.g., if an artist name normalizes to "constructor").

---

## Community & Feedback

### Where Feedback Lives
- **GitHub Issues:** Bug reports, specific problems
- **GitHub Discussions:** Feature ideas, general questions, show and tell
- **Reddit:** r/lastfm (initial launch post, ongoing community)
- **Discord:** Last.fm server

### Common Feedback Themes (as of v0.4.2)
- Interest in MusicBrainz integration
- Questions about link structure (+noredirect was key discovery)
- Request for more export formats (currently only lastfmstats.com supported)

---

## Open Questions

1. **What are the rate limits on Last.fm API?** Need to test before building direct access.
2. **Can we batch MusicBrainz lookups?** 1 req/sec limit could be slow for large libraries.
3. **How do we handle Release Groups with multiple valid albums?** (e.g., deluxe edition has extra tracks that don't exist on standard release)
4. **Should we cache API responses?** Would speed up repeated analysis but adds complexity.

---

## Resources

- [Last.fm API Documentation](https://www.last.fm/api)
- [Unofficial Last.fm API Docs](https://lastfm-docs.github.io/api-docs/) - More detailed, community maintained
- [MusicBrainz API Documentation](https://musicbrainz.org/doc/MusicBrainz_API)
- [lastfmstats.com Source Code](https://github.com/felhag/lastfm-stats-web) - Reference for how they use the API

---

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| v0.4.2 | Nov 30, 2025 | Bug fix: Map() instead of {} for grouping (reserved property collision) |
| v0.4.1 | Nov 30, 2025 | Underscore in Last.fm links, footer with repo link, README updates |
| v0.4.0 | Nov 28, 2025 | Initial public release with 6 detection types |
| v0.5.0 | Dec 10, 2025 | File Persistence |
| v0.5.1 | Dec 30, 2025 | Track based issue counting. Added lookup buttons for variations research |
