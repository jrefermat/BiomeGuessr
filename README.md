# BiomeGuessr

A geography guessing game: study a photo, drop a pin, score points. A UI and product-craft project.

**[Play it](https://biomeguessr.bolt.host)** · GitHub Pages: _placeholder, not set up_

## Features
- Five rounds, up to 25,000 points
- Scoring combines a biome match with distance from the true location
- Optional hints, result map and shared leaderboard
- Biomes (tropical, arid, temperate, boreal, polar) are approximated from latitude alone

## Tech Stack
React, TypeScript, Vite, Tailwind CSS, Leaflet, Supabase, Lucide icons. Photos from Pexels.

## Run Locally
Create a `.env` file with `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, apply the SQL in `supabase/migrations/`, then:

```bash
npm install
npm run dev
```

## License
[MIT](LICENSE)
