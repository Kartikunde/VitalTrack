# VitalTrack

Real-time sleep, activity and diet tracker with weekly insights.
Works in any phone or desktop browser and can be added to the home screen.

## Features

- Accounts with salted scrypt password hashing
- Log sleep, activity and meals (Indian food quick-add)
- Live sync over WebSocket: log on one device and every other device updates instantly
- Live workout timer shared across devices, saved as an activity on finish
- Insights engine: sleep vs goal, week-over-week change, activity vs next-night sleep,
  late dinner vs sleep, calorie balance, and a single "one thing to improve"
- Editable goals, delete entries, delete account and all data

## Files

- `server.js` Express API, WebSocket server, insights engine, JSON storage (`data.json`)
- `public/` the app (HTML, CSS, vanilla JS, no build step)
- `test.js` end-to-end test: `npm test`

## Notes

- Set `PORT` or `DATA_FILE` environment variables to change the port or storage file.
- For public hosting, put it behind HTTPS (the app switches to wss automatically).
- Insights are wellness suggestions, not medical advice.
