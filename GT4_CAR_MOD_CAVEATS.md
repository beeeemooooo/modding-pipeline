# Car mod caveats

What tends to go wrong when a mod car with a body of its own goes into Gran Turismo 4 Revisited, and what to do about it.
The formats themselves are in [PLAYING.md](PLAYING.md) ("Mod cars") and GT3 Revisited's
[MODDING.md](../engine/gt3r/docs/MODDING.md) ("Car models", "Lamps"); read those first.

Numbers marked *example* come from two converted cars: a 1,065 kg, 92 PS compact minivan made from `cube_ex_2wd_02`, and a
965 kg, 88 PS one made from `micra_12c_5d_03`, whose model was a body with no cabin.

## Find your problem

| What you see | Section |
|---|---|
| The car sits too low or too high, but only the one in the garage | [Ride height](#ride-height-is-saved-with-the-car) |
| A changed final drive or spring rate does nothing | [Saved settings](#a-car-in-the-garage-keeps-its-settings) |
| The paint looks flat, too shiny, or wrong in the shade beside the disc's cars | [Light and reflection](#light-and-reflection) |
| Dark glass or trim shows gray | [Colors](#colors-are-linear-except-with-a-gt3r-state) |
| The driver's head is through the headrest | [Driver](#the-driver-sits-where-the-body-car-has-him) |
| The wheels changed after setting `[car] model` | [Body car](#the-body-car-brings-more-than-a-body) |
| The shadow is too short, or stands off the car | [Body car](#choosing-the-body-car) |
| A wing from GT Auto is inside the car, or floats | [Wings](#a-fitted-wing-goes-where-the-body-car-has-it) |
| The wheels stick out too far | [Wheels](#wheels-and-track) |
| The cabin is gray, or shows strips of body color | [Cabin](#the-cabin-is-flat-black) |
| Daylight or the lamps' backs show from inside the cabin | [Holes](#holes-in-the-shell) |
| Black spikes, dots or outlines on the paint | [Holes](#black-parts-must-stay-inside-the-shell) |
| A door mirror is hollow, or its glass too small | [Holes](#holes-in-the-shell) |
| Clear windows do not reflect the sky | [Glass](#glass-reflects-as-much-as-it-is-opaque) |
| A part takes the car's color when it should not | [Material names](#material-names-choose-the-surface) |
| A surface is plain white | [Textures](#textures) |
| A trim part glows or shines for no reason | [Material names](#material-names-choose-the-surface) |
| Headlights look like flat stickers | [Lamps](#lamps) |
| The art on a lamp is jagged or folded | [Lamps](#lamps) |
| A `[raw.*]` value works as sold, but not with shop parts | [Raw values](#raw-values) |

## Choosing the donor

- **Pick the donor for its power, weight and layout**: everything the file leaves out stays the donor's, the engine
  sound included.
- **The steering and the differential cannot be changed**: `[raw.*]` has no STEER or LSD table. Choose a donor
  whose steering suits the car.
- **`[raw.*]` reaches** BRAKE, SUSPENSION, CHASSIS, RACINGMODIFY, DRIVETRAIN, GEAR, ENGINE, FRONTTIRE and REARTIRE only.
- **Keep `label` for good once the car is in a save**: the save's code for the car is made from it. `name` and
  `year` can change at any time.

### The body car brings more than a body

`[car] model =` names another disc car as the body car. With a GLB of your own in its place, these still come from the
body car (the donor when the line is left out):

- the wheels, unless `[model] wheel` names a rim
- the driver's seat and pose
- the shadow on the ground
- the place and width of a wing fitted at GT Auto
- the camera places
- the lamp glows, unless `[lamps]` places them

`fit_body` does not help: it stretches a borrowed body with its shadow and lamps, and does nothing to a car with a GLB.

So changing the body car to fix the driver also swaps the wheels. To keep the old wheels, name them in
`[model] wheel`, or leave the body car alone and move the seats in the GLB.

### Choosing the body car

The donor and the body car are two separate choices: the donor for how the car drives, the body car for its shadow, driver
and wing. Compare candidates in this order:

1. **The side the driver sits on.** Do not go by the maker's country: the Micra's and the American xB's (`xb_15z_x_2wd_03`)
   drivers sit on the left, the Cube's and the RunX's on the right. In the car's file it is the sign of the seat's x, the parts
   block's `+0x34`: positive is the right side.
2. **Overall length**, for the shadow. It keeps the body car's outline. *Example:* under a 4,110 mm car the Cube's shadow was
   38 cm too short; the 4,175 mm RunX's (`runx_z_aero_tourer_02`) reached both ends.
3. **The seat's height and place.** Seats can be moved in the GLB, the shadow cannot.
4. **The wing's place**, if the car should take one (below).

After changing it, look at all of them again: driver, seats, wheels, shadow from both ends, wing.

### A fitted wing goes where the body car has it

A wing from GT Auto is drawn at the body car's own place for it, at the body car's width. **No key in the car file moves it.**
On a body of another shape it ends up inside the cabin or in the air.

- The place is in the body's frame, so the wing stands at the body car's height **plus the mod car's ride height**, at the body
  car's distance behind the middle of the wheelbase.
- *Example:* the RunX's wing is at 1.243 m, 1.480 m back, 1.35 m wide. With a 180 mm ride height that is 1.42 m above
  the road: inside the rear side windows of a 1.6 m tall van.
- The stays that hold a wing are part of the body car's own body. A GLB has none, so a wing that is not close to the
  body's surface floats.
- A spoiler modeled into the GLB stays on when a wing is fitted. Only the disc's own bodies take theirs off.

| Body car | Wing height, m | Behind the middle, m | Width, m |
|---|---|---|---|
| `micra_12c_5d_03` | 1.310 | 1.220 | 1.30 |
| `cube_ex_2wd_02` | 1.200 | 1.600 | 1.60 |
| `runx_z_aero_tourer_02` | 1.243 | 1.480 | 1.35 |
| `xb_15z_x_2wd_03` | 1.510 | 1.730 | 1.60 |
| `element_03` | 1.650 | 1.940 | 1.38 |

(From the showroom models, heights without the ride height. For another car read its file: [formats/model.md](formats/model.md),
"Parts block", `+0xD0` and `+0xDC`.) Many cars hold what looks like a placeholder, 1.600 back and 1.60 wide, so judge the place
by eye in the wing shop. Until the car file can set it, the choices are a body car with a suitable place, which changes the
driver, shadow and wheels too, or telling players that wings do not fit the car.

## Making the body

### Place and size

- glTF axes: +Y up, the car faces +Z, so its left side is +X. Meters; the origin is on the ground at the middle of
  the wheelbase.
- Scale a converted model by its wheelbase, then check the overall length, width and height against the real car.
- Converted models are often lowered. Raise the body in the GLB, or with `lower_mm` (negative is up). **Do not use
  `ride_height_mm` for looks** ([why](#ride-height-is-saved-with-the-car)).
- Leave the source's wheels, tires, brake discs and calipers out: the game draws its own, sized by `[tires]`.

### Wheels and track

- `front_track_mm` and `rear_track_mm` are between the wheels' middles. A wheel offset is for one wheel, so moving each
  wheel in by 20 mm takes **40 mm** off the track.
- The real car's track can look too wide with the body car's rims. Judge it from straight ahead and behind.
- The track is part of the handling as well as the looks.

### Building a car from two models

A model without a cabin can take another's. What to expect:

- **One scale does not fit.** Match places along both cars (the window edges front to rear, the waistline, the window tops)
  and stretch between them. Then press in whatever still comes through the sides, and cut what stands in the wheel arches.
- Leave out the second car's roof and pillars, and line the new shell from inside instead ([Holes](#holes-in-the-shell)).
- **Small parts such as number plates** are laid on the new panel: turn them to the panel's own slope, and put them about 2 mm
  off it, or they flicker or sink in. Check them from the side.
- Two cars given the same plate show the same number.
- Both models' authors have a say in sharing the result.

### Holes in the shell

A model made to be seen from outside often has no inside. Seen through the windows and from the driver's place, that shows as:

- slits of daylight between the roof, pillars and doors
- light behind the grille
- the backs of the headlights beside the dashboard
- door mirrors with no glass, only an open housing

What works:

- **Line the shell:** a copy of the body's triangles turned to face inward, flat black. Make this material **single-sided**. It
  lies exactly on the paint, and a double-sided one flickers through it.
- **Back the slits** with narrow black strips behind the open edges, **round the windows only**.
- **Make a mirror's glass from the edge of its housing's opening**, not from a guessed rectangle, and give the other side the
  same.
- **Moving the seats can open a hole** they used to hide. Look at the door pillars again afterward.

#### Black parts must stay inside the shell

Anything black added behind the paint can come through it, as a spike, a dot or an outline. It happens easily:

- A wall across the car must follow the body's real cross-section at that place. Fenders fall away steeply, so the highest
  point near the edge is too high.
- Strips behind **every** panel edge draw black outlines round the wheel arches.
- Single-sided parts do not save you: they show from the side they face. A wall facing the cabin is seen from behind the car.

**Compare with a build without the black parts.** Take the same pictures of both, from both sides, front, rear, above and close to
each fender, and look at the pixels that differ. Differences belong in the windows and door seams, none on the paint. Looking
at a few pictures by eye missed two such faults in a row.

### Textures

- Only PNG pictures embedded in the GLB are read. JPEGs and separate files show white. DDS files must be converted.
- One UV set and one base color texture per material. Normal maps and custom shaders are not used, so anything the source's
  shader made (painted lamps, detail layers) has to be painted into the base color texture.

### Material names choose the surface

The loader looks for these words anywhere in the name, in this order:

| Word | Becomes |
|---|---|
| `paint`, `body` | car paint: takes the chosen color, reflective |
| `glass`, `window` | glass, reflective |
| `chrome`, `metal` | reflective metal |
| `brake`, `tail` | glows while braking |
| `head`, `lamp`, `light` | always lit by itself |

Names match by accident: `headliner` contains `head`, so it glows; `body_trim` turns into paint; `painted_insides`, on a
lamp's bowl, gave the lamps the car's color. Rename parts that should be plain, for example `roof_lining`, `black_trim`,
`rear_lens`, `reflector`. A fault of this kind is easy to miss on a white car: look at a strong color.

### Glass reflects as much as it is opaque

The reflection is weighed by the surface under it. A window with a low alpha hardly reflects the sky, whatever its
`reflection` is. *Example:* near-black glass with an alpha of 0.80 in front and 0.88 behind shows both the sky and the cabin. A
clear lamp lens can stay at 0.06.

### Light and reflection

Ambient light fills the shaded side; diffuse is the direct sun. A shaded side that is too dark has too little ambient for its
diffuse.

A material is lit as the disc's cars most often light that kind of surface (PLAYING.md, "Mod cars"): ambient 1, diffuse 1, and
for paint a highlight and a reflection. Metallic paints on the disc differ: the Prius `03's race model has diffuse 0.5,
specular 1.5 and shininess 16. Set such values in the car file, with no change to the GLB:

```ini
[material.paint]
diffuse = 0.5
specular = 1.5
shininess = 16
```

**A material with `extras.gt3r` takes nothing from its name's defaults**: the extras are its whole draw state. Only the
surfaces that need it should have one (the flat black cabin, the lamp glows below), and each must then say everything:

- paint: the flag `paint`
- a glowing material: its glow in `lighting.emission` (`emissiveFactor` is ignored)
- glass: the flags `glass` and `noDepthWrite`

### Colors are linear, except with a gt3r state

- Base color factors, vertex colors and emissive factors are linear, as glTF has them and as Blender writes them. A script
  that writes the color as it should look gets it too bright: 0.03 shows as 0.19, so black glass turns gray.
- In a material with `extras.gt3r` the same numbers are the colors shown, not linear.
- PNG textures and the `[paints]` colors show as they are in both.

### The cabin is flat black

The disc's race cars show the cabin as a black shape, with no light on it.

- Use a black base color, `KHR_materials_unlit`, `doubleSided`, and `"extras": {"gt3r": {"flags": ["unlit"]}}`.
- The cabin is double-sided, but a lining that lies on the paint must not be ([Holes](#holes-in-the-shell)): use two materials.
- Trim seen from inside (pillars, the roof's edge) belongs to the cabin material too, or it shows gray.
- Grooves pressed into the roof can reach below the headliner and show as strips of body color. Lower the headliner a
  little (*example:* 25 mm).

### The driver sits where the body car has him

No key moves the driver. There are two ways:

1. Set `[car] model` to a disc car whose seat is in the right place. This also changes the wheels, shadow and cameras.
2. Move the front seats in the GLB to the driver (*example:* 240 mm back and 35 mm inward). In a black cabin the moved
   seats are hard to notice. They may have been hiding a gap in the door pillar.

He is a black figure in a black cabin and easy to miss. To find him, build the car once without its cabin and windows.

The driver belongs to the body's frame, so changing `ride_height_mm` moves him against a GLB body by as much. Check
the seat again after changing it.

## Lamps

The disc's cars have a painted reflector inside and a clear lens over it. Build the same, not one opaque painted lens:

- **Reflector:** the bowl, bezel and bulbs as one mesh, UV-mapped straight from the front (or from behind for the tail), with
  one painted picture. Paint a little past the lens outline so no black shows at the edge.
- **Lens:** a material with `glass` in its name and a very low alpha (*example:* 0.06). The game adds the reflections, so
  leave glare out of the reflector's picture.
- **Remove the source's covers** that only haze the lamp behind them.
- **If the model has real bowls and bulbs, paint those**, not the lens: project the picture onto them from the front. The lamp
  then has depth from every angle.
- **Triangles folded over the lamp's inner lip** land on top of the art in a straight projection and cut jagged shards into it.
  Leave them out of the layout.
- **Drawn art rarely meets the lens outline exactly.** Warp it to the outline when building, and keep the drawing as it was.
- One drawing can serve both lamps, mirrored.

Glow that does not depend on the scene's light is a second copy of the mesh, a few millimeters in front, drawn additively:

```json
"alphaMode": "BLEND",
"extras": { "gt3r": {
  "flags": ["add", "noDepthWrite"], "fog": [0, 0, 0],
  "lighting": {
    "ambient": [0, 0, 0], "diffuse": [0, 0, 0], "specular": [0, 0, 0],
    "emission": [1, 0.96, 0.88], "lampEmission": [0, 0, 0], "shininess": 0, "scale": 1
  }
} }
```

- `emission` always shines; `lampEmission` only while braking. Use the second for the brake lamps.
- `fog` at zero keeps fog from adding its color to the glow.
- A good glow picture is the lit art minus the unlit art: the bulb and bowl shine, the chrome bezel does not. The two
  pictures must line up exactly.
- **The difference alone is a poor glow.** It keeps only the colors that changed, so it comes out orange and blotchy. Keep the lit
  picture's colors and multiply them by a separate gray mask: white glows fully, black not at all.
- Full white everywhere flattens the bowl. Leave some gray, and lower the whole glow (*example:* 0.75).
- From straight ahead the game's flare covers most of the lamp. Judge the art from a corner.
- **Lights on and off are two models**: `file =` unlit, `eve =` and `night =` lit. The menus show `file` (or `menu`), so they
  say nothing about the night model.
- **Reverse lights and turn signals never light.** A mod's body has no state for them, so one unlit picture is enough.
- `[lamps]` places the flares round the lamps. It is separate from the glow on the mesh, and a car needs both.

## Handling

### A car in the garage keeps its settings

Buying a car copies its adjustable settings into the save. A later change in the car file reaches only cars bought afterward:

| Saved with the car | Read from the car file every time |
|---|---|
| gear ratios, final drive | engine curve, limits |
| ride height, spring rates, camber, toe | weight, dimensions, center of gravity |
| damper, anti-roll bar and brake balance **steps** | what each damper and anti-roll bar step is worth |
| differential, downforce, front torque share | brake strength, tires, unsprung mass |

Test handling changes on a newly bought car or in a scripted race, which builds the car as sold. Testing only that way
hides problems of cars already owned: check one of those too.

### Ride height is saved with the car

The race takes the ride height from the save, while the GLB is moved down by the car file's. When the two differ, the
whole body is drawn too low or too high by the difference. *Example:* raising the file from 140 to 200 mm put a
car bought before the change 60 mm into its wheels, and a car bought at 200 mm sits 60 mm too high once the file is back at 140.

- **Settle `ride_height_mm` before anyone buys the car.** Afterward, leave it.
- On a car as sold it does not change how high a GLB body stands: the race lifts the body by it, the loader lowers it by it.
- It does raise the center of gravity, and against a GLB body it raises the driver and a fitted wing. To raise the center of
  gravity alone, write its own term:

```ini
[raw.CHASSIS]
0x1E = 160        ; the center of gravity above the ride height, mm (one byte)
```

The car's center of gravity is its ride height plus this term. The term is 60 to 100 on nearly all of the
disc's cars (90 is the most common), and `[body] height_mm` already scales it by the car's height against the donor's; a raw
value replaces the result.

### Raw values

- `[raw.*]` is written last, over everything the other sections worked out (`scale_suspension`, `scale_brakes`, ...).
- It changes the **stock** parts only. Suspension kits and brakes from the tune shop keep the values scaled from the donor.
- A plain number writes one byte, 0 to 255. Wider values need a type: `0x30:u16 = 1000`.
- An adjustable value is three numbers: least, greatest, default. Set all three, or the default is held inside the old range.

| SUSPENSION | What | Unit |
|---|---|---|
| 0x2D, 0x2E | bump travel, front and rear | mm |
| 0x2F, 0x30 | gap before the springs stiffen, front and rear | mm |
| 0x31, 0x32 | droop travel, front and rear | mm |
| 0x34, 0x35, 0x36 | front springs: least, greatest, default | 0.1 kgf/mm |
| 0x37, 0x38, 0x39 | rear springs: the same | 0.1 kgf/mm |
| 0x64, 0x65 | unsprung mass per wheel, front and rear | 0.25 kg |
| 0x67, 0x68 | front anti-roll bar: least, greatest | |
| 0x6B, 0x6C | rear anti-roll bar: least, greatest | |

The disc's ordinary road cars that were compared share one set of dampers and anti-roll bars (110 front, 85 rear). Change
springs, the center of gravity and grip first, and leave the dampers alone.

**Matching the weight and ride height does not make the suspension fit.** `scale_suspension` scales the donor's springs for the
new weight, but travel stays the donor's. A tall car from a low donor keeps short travel. Take the travel and springs of
a disc car of the same build instead. *Example*, stock suspension, front / rear:

| | Scaled from the Micra | After the xB, a tall car |
|---|---|---|
| Springs, kgf/mm | 2.5 / 2.3 | 2.2 / 1.9 |
| Bump travel, mm | 27 | 34 |
| Gap before the springs stiffen, mm | 40 | 50 |
| Droop travel, mm | 46 | 80 |

Anti-roll bar values are the game's own strength numbers, not a real unit. Six small cars (Micra, Cube, Fit, Demio, RunX, xB)
all have 110 / 85; a Fiat 500 F has 80 / 60 and a 300ZX 140 / 110.

### Finding real figures

- Check which trim a figure belongs to. Spec tables put several versions side by side, and the final drive and tire size
  often differ between them.
- A car sold under two badges has two sets of published figures. The twin often fills the gaps.
- Power, torque, dimensions and weight are easy to find, and gear ratios usually. Spring rates, anti-roll bars, axle loads
  and the center of gravity usually are not: mark them as estimates in the file.
- `grip_pct` is an estimate too. About 95 suits economy tires.

## Logo and icon

- `[dealer] logo =` is the car's name as artwork, a PNG with transparency. The disc's are light letters with a soft dark
  shadow; dark letters vanish on the menus' dark pages.
- One picture stands in for two of the disc's: 640 x 80 (maker and model) and 252 x 90 (model only). A picture in
  the second one's proportions, such as 504 x 180, with the lettering centered, is the safer choice.
- `[dealer] thumb =` is the small icon in the car lists. Redraw it when the body changes.
- When drawing the icon from the GLB with a script, leave the inner lining out: it lies on the paint and shows as black speckle.

## Checking a car

Errors, and the weight, power, gears and tires beside the donor's:

```
gt4tool modcar <disc> <mod folder>
```

A picture, without touching your settings or save (`GT4R_DATA_DIR` is a scratch folder with the mod in its `mods/`):

```
GT4R_DATA_DIR=<scratch> SDL_AUDIODRIVER=dummy \
GT4R_RACE="course=tsukuba,car=<label>,cars=1,drive=pad,hud=0,start=60,eye=<x>:<y>:<z>:<x>:<y>:<z>" \
    gt4r <disc> --screen race --shot-frame 60 --shot out.png
```

- `eye=` is the camera's place, then the point it looks at. The log gives the car's place ("Drive: the car at ...").
- `drive=auto,skip=1500` starts 1,500 steps into a lap with the computer driving.
- `paint=<n>` chooses the color, from 0.
- The log's place is written at frame 5. With a moving car, take the picture just after it (`--shot-frame 6`) from a place read in
  an earlier, identical run.

Before calling a car done, look at:

- [ ] a disc car of similar color from the same camera, on the sunny side **and** the shaded side
- [ ] day, evening and night; `route5` is a night course
- [ ] standing, at speed, in a corner and braking
- [ ] the driver and cabin through the side windows and from the roof view
- [ ] from the driver's place outward: the mirrors, the pillars, beside the dashboard
- [ ] close to each fender from behind, on **both** sides
- [ ] the shadow at the front and the rear
- [ ] a wing from GT Auto, in the shop and in a race
- [ ] every paint color
- [ ] the dealer and garage pages: icon, logo and body
- [ ] a car bought **before** the latest change, as well as a new one

## Installing and sharing

- The game reads installed mods from unpacked folders, `mods/<name>/` in its data folder. A `.zip` is for sharing: **Install a
  mod** on the Mods page unpacks it, or drop it on one of the app's own pages. Put the mod's folder at the top of the zip.
- A zip does not follow later changes. Pack it again after each one.
- After copying a mod over an installed one, compare the two folders: a half-copied model looks like a bug in the car.
- Restart the game after replacing the files of a mod that is already installed.
- Look at the car again after updating the game: the loader's defaults for light, color and reflection can change.
- **A build that fails leaves the old GLB in place**, and the next picture shows the old car. Check that the build finished
  before judging the picture.
- Keep the source pictures and the build script outside the mod folder, and rebuild both the day and night models together.
- Check the body's author allows a converted copy before sharing it, and credit them in `mod.ini`. Never include the disc's own
  models or pictures.
