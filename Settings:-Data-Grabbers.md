Data Grabbers automatically fill out some of the information in the app in order to make setup time faster.
Right now, Heroes Lounge is the only supported data grabber. When more are added, they will be documented here.

## Heroes Lounge
![Heroes Lounge Data Grabber](https://i.imgur.com/CCGZXqp.png)

### One-Click Setup
The easiest way to use the HL data grabber is to use the One-Click Setup buttons.

1. Find the match ID from the Heroes Lounge website (`https://heroeslounge.gg/match/view/[the number is the ID]`)
2. Type that in to Match ID
3. Click either "Full Names" or "Short Names" (slugs) under One-Click Setup.
4. The data grabber will attempt to populate Team info (logos, team names, players), Tournament Standings, and the Ticker elements to the best of its ability. You should check out these tabs after the grabber runs to verify that the right data was loaded.

### Other Controls
** Load Match Data Only **

Also uses the Match ID field. Only loads Team info (logo, team name, players).

** Load Standings/Load Ticker **

Only works for Regular Season play (doesn't access playoffs). Use the League and Division dropdowns to find the desired division, then click either button to load the standings or ticker. Note that "Load Ticker" will also load the standings (side effect of grabbing the division page, which lists recent results and the standings)