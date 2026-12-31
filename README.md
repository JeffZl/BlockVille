# Blockville

A small open-world crime sandbox that runs in your browser. Steal cars, drive taxis, pull off heists, race, fly, dive and build a business empire in a low-poly city at sunset.

The whole game is one HTML file. There's no install and no build step.

## Play

1. Download or clone this repository.
2. Open `Blockville.html` in a desktop browser. Chrome, Edge or Firefox work best.

```powershell
git clone https://github.com/JeffZl/BlockVille.git
```

The game loads three.js and fonts from a CDN, so the first start needs an internet connection. Online play also uses the public PeerJS server.

Progress saves automatically in your browser (localStorage). The start screen offers **Continue** or **New game**. A new game picks a new random city.

## Controls

### On foot

| Key | Action |
| --- | --- |
| W / S | Walk forward / back |
| A / D | Turn (strafe while aiming) |
| Shift | Sprint |
| Space | Jump, climb ledges, wall-run, open the parachute |
| E | Get in or out of a vehicle, use things |
| F or left click | Punch / shoot (hold for automatic weapons) |
| Right mouse button | Aim over the shoulder (sniper: scope) |
| Q (tap / hold) | Next weapon / weapon wheel |
| R | Turn toward the target |
| X (hold) | Spray graffiti |
| B | Take out your skateboard or BMX, or pitch your tent in the countryside |

### Driving

| Key | Action |
| --- | --- |
| W / S | Throttle / brake and reverse |
| A / D | Steer |
| Space | Handbrake (drift) |
| Shift | Nitro, if fitted |
| R | Change radio station |
| F | Drive-by shooting |

Planes, helicopters, boats, bikes, horses and the rest show their own controls on screen when you get in.

### Everywhere

| Key | Action |
| --- | --- |
| T | Phone (apps for jobs, story, races, GPS, stats, settings and more) |
| G or Tab | City map: search, filters, zoom, click to set a waypoint |
| J | Taxi fares on or off |
| N | Minimap: heading-up or north-up |
| C | Camera zoom |
| V | First person on or off (a cockpit in cars, buses and trucks; rider views on bikes, boats, horses and aircraft) |
| Z | Emotes: wave, dance, point, cheer, clap, sit |
| M | Mute |
| P | Pause |

Click the game to lock the mouse for aiming. Esc frees it.

A gamepad works too. On phones and tablets a touch joystick and buttons appear.

## What's in it

- **A seeded city:** a 12×12 grid of blocks in 13 districts, from Downtown, The Docks and Old Town to Chinatown, the Financial District, South Beach, the University, Westwood and The Ironworks. Around it are a ring highway, a beach, the bay, Palm Island and Rock Island prison. Traffic that stops at red lights, speed cameras, busy sidewalks (people on phones, walking dogs, sitting on benches, holding umbrellas in the rain), day and night, and weather. You can walk into the gun store, the 24/7s and the bank. Ambulances, fire trucks and tow trucks turn up after accidents. North of the city is the countryside: the town of Pine Hollow, farms, a lake with a dam and a ridge road through the pines. A subway links the city with Pine Hollow. A freight train runs from a yard by the ring highway past the farms to Pine Hollow, with level crossings where the barriers come down; you can ride it, rob its payroll car or beat it over a crossing. Three off-road rally stages start from Rally HQ, with a co-driver calling the bends, and you can drive them in a rally car or on a dirt bike. Off the road, the ground is loose and crests throw you into the air. Blockville Haulage by the freight yard hands out trucking jobs: back a semi onto a trailer, haul grain, lumber or fuel across the county and keep the load in one piece. The Block Bites food truck on the beach sells to the crowds downtown at lunch, at the beach, outside the club at night and at the car meet; you take orders at the hatch. Blockville International sits on the coast up there, and Redbarn Farms has a field you can buy.
- **Work and play out of town:** drive the freight train and couple the wagons yourself, fly passengers to Palm Island in a small jet, plow, sow and harvest your own field, hunt deer in the pine forest and camp in a tent.
- **Skate park, paintball and friends:** a skateboard and a BMX with flips, grabs, grinds and combos, 4-against-4 paintball (also online), and four friends you can call for bowling, golf, tacos or a race who do you favours once you know each other.
- **A living city:** shops open and close, people dress for their district and the time of day, walk in and out of shops, and remember what you did. Scare a district and prices go up; help it and you get a discount.
- **Real doors:** walk through the door of any shop, hospital, police station, casino or club and talk to the person at the counter.
- **Wanted level:** up to 5 stars. The police search where they last saw you, get out and run after you, follow you indoors and chase you on country roads. Change your clothes or car out of sight to throw them off. Patrol cars, roadblocks, a helicopter, SWAT vans, spike strips, police boats and bounty hunters come after you.
- **Story:** missions for Rosa at the docks, Marco at the airstrip and Mabel in Pine Hollow, four bank-style heists with prep work, stealth contracts and detective cases.
- **Jobs:** taxi and sky taxi, ambulance, vigilante, firefighter, bus, tow truck, deliveries, car export and a police career.
- **Vehicles:** cars from a dealer, bikes, boats, jet skis, a plane, helicopters, a monster truck, a tank, a hot-air balloon, horses, go-karts and an elevated train you can drive.
- **Racing and stunts:** the six-race Blockville Cup with sponsors, street races, a race creator, air races, drift trials, a drag strip, demolition derby, car soccer, car meets with pink slips stunt ramps and a drawbridge you can jump.
- **On foot:** parkour, a wingsuit and parachute, a jetpack, scuba diving, swimming, a fight club and a gym.
- **Money:** businesses with supply runs and raids, gang turf, rival fronts, house flipping, a stock market, a mayor election, robberies and casino games.
- **Fun stuff:** Funland with a roller coaster, big wheel, log flume and bumper cars. Also bowling, mini golf, fishing, surfing, darts, arcade machines, hidden packages, a photo hunt, Palm Island wildlife to photograph (and a white stag at dawn), smuggling from a cargo ship and plenty of secrets.
- **Customization:** a character creator, clothes shop, barber, car paint, tuning and body kits, an apartment, a crew to hire and a dog.
- **Finding things:** the phone's Activities app lists everything to do, what is new and what pays best.
- **Look and sound:** puddles that reflect the street, moving water, grass, seven radio stations, footsteps, birds, wind and voices. Graphics have Low, Medium and High settings.
- **Online:** play with friends peer-to-peer. Open the phone's Online app, host a game and share the code. There are free roam, races, cops and robbers, deathmatch and party modes (king of the hill, hide and seek, capture the flag, car soccer).

## Built with

- [three.js](https://threejs.org/) r128 for 3D graphics
- [PeerJS](https://peerjs.com/) 1.5.4 for online play
- Web Audio for all sound and radio music, generated in code
- Canvas for textures, generated in code, so there are no image or sound files

All the code is plain JavaScript inside `Blockville.html`.
