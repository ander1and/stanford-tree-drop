# Stanford Arcade

Four small browser games with a Stanford twist. Everything is plain HTML, CSS and JavaScript, with no build step.

| Game | Folder | What it is |
|------|--------|------------|
| Stanford Tree Drop | [`tree-drop/`](tree-drop/) | Suika-style merging game: drop alums and combine matches up to Larry Page |
| Stanford Connections | [`connections/`](connections/) | Group 16 campus words into four hidden categories; three puzzles |
| Hoover Tower Climb | [`hoover-climb/`](hoover-climb/) | Doodle Jump-style climb up Hoover Tower to the observation deck |
| Stanford Bike Surfer | [`bike-surfer/`](bike-surfer/) | Subway Surfers-style lane runner: late for class in the campus bike lanes |

The root `index.html` is a hub page linking to all four.

## Play

Open `index.html` in a browser, or turn on GitHub Pages (Settings → Pages → deploy from the `main` branch). The arcade is then at `https://<user>.github.io/stanford-tree-drop/`.

### Hoover Tower Climb and Bike Surfer on phones

On a phone both games fill the whole screen like an app:

- Climb: hold the left or right half of the screen to steer, or choose **Steer by tilting** on the start screen.
- Bike Surfer: swipe left or right to switch lanes, up to hop, down to duck.
- It pauses itself when you switch apps, keeps the screen awake while you play, and buzzes on hits (Android).
- From GitHub Pages you can add it to your home screen (Share → Add to Home Screen on iPhone, or Install app on Android). It then opens full screen and works offline.

## Stanford Tree Drop

Drop alums onto the Farm; two matching alums merge into the next one up. Keep the pile below the dashed line. Physics comes from [Matter.js](https://brm.io/matter-js/) 0.19.0, loaded from cdnjs.

Controls: move the mouse or drag to aim, click or lift to drop. On a keyboard, ← → aim and Space drops.

| # | Alum | Icon | Net worth (est.) |
|---|------|------|------------------|
| 1 | Sigourney Weaver | Film reel | ~$60M |
| 2 | John Elway | Football | ~$145M |
| 3 | Tiger Woods | Golf ball | $1.5B |
| 4 | Evan Spiegel | Camera lens | $2.4B |
| 5 | Reed Hastings | Popcorn tub | $4.4B |
| 6 | Charles Schwab | Gold coin | $14.7B |
| 7 | Phil Knight | Running track | $28.6B |
| 8 | Steve Ballmer | Basketball | $165B |
| 9 | Jensen Huang | Computer chip | $192B |
| 10 | Sergey Brin | Airship | $256B |
| 11 | Larry Page | Web globe | $277B |

Net worths are rough late-2026 estimates (Forbes for most; Celebrity Net Worth for Weaver and Elway) and change daily. Tiger Woods and Steve Ballmer attended Stanford but didn't graduate. Only the first five can be dropped; the rest appear through merges.

## Stanford Connections

Pick four tiles and submit. Four mistakes ends the round. Progress and results are saved in the browser, and "Copy results" gives an emoji grid to share. Puzzles live in the `PUZZLES` array near the top of the script in `connections/index.html`; each puzzle must have exactly one valid grouping.

## Hoover Tower Climb

You bounce on your own; steer onto ledges. Cracked ledges crumble after one bounce, window-washer planks slide, and carillon springs launch you high. Pigeons appear from about 35 ft, and lightning strikes near the top. Reach the observation deck at 250 ft to ring the carillon.

## Stanford Bike Surfer

It's 9:58 and lecture starts at 10. Switch between three bike lanes to pass slower cyclists and campus tours (the guide walks backwards), hop dropped rental scooters, duck low oak branches, and take the yellow ramps onto Marguerite shuttle roofs. Units are the score: 180 and you graduate. The header shows your unit count against 180, and the game-over card recaps units (with progress to graduation), distance, best ride and most units. Crashing into a cyclist or tour plays a slow-motion pile-up: you vault the handlebars, they topple with dizzy stars, and your notes and units scatter. A well-timed hop can clear a cyclist; the rider turns see-through when something is right ahead. Coffee pulls in nearby units for 8 seconds; a helmet absorbs one crash. Every row of obstacles leaves at least one open lane. Keyboard: arrows or WASD, P to pause.

---

These are fan-made parodies and aren't affiliated with Stanford University, the Hoover Institution, or anyone named here.
