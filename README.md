# Brisbane Lens

A small location-based AR explorer for free and cheap things around Brisbane, built for the ASCILITE 2026 trip.
Live at **https://wcdmanz-netizen.github.io/brisbane-lens/**

- **Lens**: camera + GPS + compass; places float where they really are. Tap for the story, a "look for" challenge, a quiz and a stamp (within 150 m).
- **AR walking guide**: "Guide me" follows the OpenStreetMap walking route with a floating arrow; camera optional.
- **Missions**: step-by-step quests (Breakfast Quest first) with challenges and a crew badge.
- **Crew**: live leaderboard, feed pop-ups, daily kuril hunt, opt-in crew map, photo wall — via Firebase Realtime Database (see `DATABASE.md`, rules in `database.rules.json`).
- Installable to the home screen (Android one-tap, iPhone Share → Add to Home Screen).

Edit places, routes and missions in `places.js`. The database URL lives in `config.js`.
