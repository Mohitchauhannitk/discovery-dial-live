# Discovery Dial — live prototype (Spotify API + Claude)

## Deploy (10 min)
1. Install Vercel CLI:  npm i -g vercel
2. In this folder run:  vercel   (accept defaults; say NO to linking existing project)
3. Add environment variables (Vercel dashboard -> your project -> Settings -> Environment Variables):
   - SPOTIFY_CLIENT_ID
   - SPOTIFY_CLIENT_SECRET
   - ANTHROPIC_API_KEY   (optional — without it, reasons use templates)
4. Redeploy to pick up the vars:  vercel --prod
5. Open the printed URL. Done.

## What is real
- Tracks, artists, artwork, popularity: live from Spotify's Search API (client credentials).
- The dial maps to Spotify's popularity signal: high dial pulls low-popularity (underground) tracks.
- "More discovery" and "Give me a different 10" exclude every track already shown this session (never-repeat memory).
- "Why this" lines are written live by Claude Haiku when ANTHROPIC_API_KEY is set.

## Honest limits (say these in the deck)
- Client-credentials auth cannot read a user's real library, so the "rediscover" tier is approximated by mid-popularity tracks.
- Spotify restricted 30-second preview URLs (Nov 2024), so tapping a track sets Now Playing state rather than streaming audio.
