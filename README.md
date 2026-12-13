# Start / Sit

A free, no-login web app for Sleeper fantasy football. Enter your Sleeper username, pick a league, choose the players you're deciding between, and get a start/sit card you can save, share as an image, or send as a live link.

**Open it:** https://ffpzac.github.io/Start-Sit/

## What's on the card

- **Projected points** for each player, scored with your league's own settings (PPR, half PPR or standard, TE premium and pass TD points included)
- **Matchup and kickoff** for each player, with the opposing defense color-coded by how many fantasy points it allows to that position
- **Kickoff weather** for outdoor games: temperature, wind and chance of rain or snow
- **Positions to fill**, filled in from your lineup and editable
- **Team projections** (optional): your projected total against your opponent's and the league median
- **Full team** (optional): your whole starting lineup and bench

## Season stats

Tap any QB, RB, WR or TE on the card to open a week-by-week table of their season so far. Each row shows the opponent (colored by how tough that defense is), the fantasy points they scored in your league's scoring, and their stats:

- **QB:** passing attempts, completions, yards, TDs and INTs, then rushing attempts, yards and TDs
- **RB:** rushing attempts, yards and TDs, then targets, catches, receiving yards and TDs
- **WR / TE:** targets, catches, receiving yards and TDs, then rushing attempts, yards and TDs

Bye weeks and games a player missed get their own rows. Tap the player again to close the table. Any tables you have open when you save or share the image are included in it.

## Sharing

- **Image:** the download and share buttons save the card as a picture, without the edit button or switches.
- **Live link:** the link button gives you a short link to your card. Whoever opens it sees the same players, positions and sections, but with up-to-date projections, weather and matchups, and they can tap players for season stats. They don't need a Sleeper account. Links expire once that week's games are over. Links made in the iPhone app open here too.

## How to use it

1. Open the link and enter your Sleeper username (no password needed).
2. Pick a league.
3. Tap the players you're choosing between, then tap **Compare**.
4. Save or share the image, or tap the link button to send a live link.

On iPhone, you can tap Share → **Add to Home Screen** to keep it like an app.

## Data sources

- [Sleeper API](https://docs.sleeper.com/) for leagues, rosters, projections and weekly stats
- ESPN's public scoreboard for kickoff times and venues
- [National Weather Service](https://www.weather.gov/documentation/services-web-api) and [Open-Meteo](https://open-meteo.com/) for weather

## Privacy

Everything runs in your browser. There's no account, no server and no tracking. Your username and display settings are remembered only in your own browser. A shared link contains just the league, team, week and players on the card.

## Caveats

This relies on some of Sleeper's unofficial public endpoints (projections, stats and schedule), which could change or stop working without notice. It isn't affiliated with Sleeper, ESPN or the NFL.
