# LUD-data

Player mappings and skins for the **LilyUnlisted Doggy** mod. The mod downloads this repo's
files, so changes here reach everyone without a new mod build.

```
player_animals.json   who becomes what
skins/                custom player skins (PNG)
```

## How changes reach players

- The mod downloads the data when the game starts, when someone presses **F3+T**, and with the
  **`/ludpull`** command, which also says in chat whether it worked.
- While the game is running, it checks for changes every **10 minutes** but doesn't apply them:
  players get a chat message with a sound, and the change shows up when they press **F3+T**.
- Downloads come from the repo's latest commit, so a push shows up straight away.
- If the JSON is broken, the mod ignores it and everyone keeps the last working version. Your
  mistake won't break anyone's game, but your change won't show up either.
  [Check your edit](#testing-a-change) after pushing.

---

## Adding a player

Every player is one entry in the `players` list in `player_animals.json`:

```json
{
	"players": [
		{
			"name": "LILYUNLISTED",
			"uuid": "a17cc6c1-5958-437f-acbc-298ea539757f",
			"entity": "minecraft:wolf",
			"variant": "minecraft:rusty"
		}
	]
}
```

Entries are separated by commas, and the last one has **no** comma after it.

### Step 1: Find the player's UUID

Look up their username on [mcuuid.net](https://mcuuid.net) or [namemc.com](https://namemc.com)
and copy the UUID **with dashes**, e.g. `a17cc6c1-5958-437f-acbc-298ea539757f`.

Players are matched by UUID, not by name. `name` is only a label for you and for the mod's log,
so it can be anything. It doesn't have to stay up to date if they change their username.

### Step 2: Choose a mob *or* a skin

Each entry has **at most one** of these:

| Field | Result |
|---|---|
| `"entity": "minecraft:fox"` | The player is drawn as that mob. |
| `"skin": "coolname"` | The player stays a player but with a different skin. See [Custom skins](#custom-skins). |
| neither | The player keeps their own look, for entries that only resize, turn, spin or freeze them. |

To find a mob's ID, look it up on the [Minecraft Wiki](https://minecraft.wiki): the
**Data values** section of each mob's page shows its ID. You can also type `/summon minecraft:`
in a singleplayer world and press **Tab** to list every ID.

### Step 3 (optional): Choose a variant

Some mobs come in several looks. Set the look with `variant`:

| Mob | `variant` values |
|---|---|
| `minecraft:wolf` | `minecraft:pale`, `minecraft:ashen`, `minecraft:black`, `minecraft:chestnut`, `minecraft:rusty`, `minecraft:snowy`, `minecraft:spotted`, `minecraft:striped`, `minecraft:woods` |
| `minecraft:cat` | `minecraft:tabby`, `minecraft:black`, `minecraft:red`, `minecraft:siamese`, `minecraft:british_shorthair`, `minecraft:calico`, `minecraft:persian`, `minecraft:ragdoll`, `minecraft:white`, `minecraft:jellie`, `minecraft:all_black` |
| `minecraft:pig` / `minecraft:cow` / `minecraft:chicken` / `minecraft:frog` | `minecraft:temperate`, `minecraft:warm`, `minecraft:cold` |
| `minecraft:zombie_nautilus` | `minecraft:temperate`, `minecraft:warm` |
| `minecraft:villager` | `minecraft:plains`, `minecraft:desert`, `minecraft:jungle`, `minecraft:savanna`, `minecraft:snow`, `minecraft:swamp`, `minecraft:taiga` |
| `minecraft:axolotl` | `lucy`, `wild`, `gold`, `cyan`, `blue` |
| `minecraft:fox` | `red`, `snow` |
| `minecraft:horse` | `white`, `creamy`, `chestnut`, `brown`, `black`, `gray`, `dark_brown` |
| `minecraft:llama` | `creamy`, `white`, `brown`, `gray` |
| `minecraft:mooshroom` | `red`, `brown` |
| `minecraft:parrot` | `red_blue`, `blue`, `green`, `yellow_blue`, `gray` |
| `minecraft:rabbit` | `brown`, `white`, `black`, `white_splotched`, `gold`, `salt`, `evil` |
| `minecraft:copper_golem` | `unaffected`, `exposed`, `weathered`, `oxidized` (needs a mod build with copper golem support; older builds show plain copper) |

A mob that isn't in the table has only one look, so leave `variant` out.

### Step 4 (optional): Other options

| Field | Example | What it does |
|---|---|---|
| `baby` | `true` | Uses the baby model. Only for mobs that have one. |
| `armor` | `true` | Wears the player's armour, on mobs that can show it (armour stands, zombies, skeletons, piglins and the like). Players with a `skin` keep their armour instead of having it hidden. Slots set in `equipment` win. Off by default. |
| `freeze` | `true` | Stops the model's animations: no walking, head turning, arm swings or idle movement (tail wags, breathing). It still turns with the player, and `rotation` and `spin` still work. Off by default. A number instead of `true` holds that animation frame, in ticks (20 a second), e.g. `"freeze": 40`; `true` holds whatever pose it was in. Floating held items keep moving. |
| `scale` | `1.5` | Resizes the whole model. |
| `x` / `y` / `z` | `"y": 0.5` | Stretches or squashes one axis: `x` is width, `y` is height, `z` is length. |
| `equipment` | see below | Items the mob holds or wears. |
| `components` | see below | Other mob options, like collars and colours. |
| `slim` | `true` | Skins only: uses the thin-armed (Alex) model. |
| `block` | `"minecraft:oak_stairs[facing=east]"` | Only for `minecraft:block_display`: the block to show, written as in commands. Grass block if left out. |
| `float` | `0.5` | Floats the model this many blocks above the ground (negative sinks it). Only the looks move: the shadow and hitbox stay where the player is. |
| `rotation` | `[0, 90, 0]` | Turns the model, in degrees: `[x, y, z]`. `x` tips it forward, `y` turns it, `z` rolls it sideways. Relative to the way the player faces, so it still turns with them. |
| `spin` | `[0, 90, 0]` | Keeps turning the model, in degrees per second about `[x, y, z]`, on top of `rotation`. It spins about the upright model's axes, not the rotated model's: a model tipped on its side with `rotation` still spins about the vertical with `y`. `[0, 90, 0]` spins it once every 4 seconds; negative spins the other way. Smooth even on laggy servers; other players may see it at a different angle. |

#### Scaling

`scale` multiplies all three axes, and `x`, `y` and `z` multiply on top of that. Leaving a value
out means `1`, and every value must be greater than `0`.

| You write | Width × height × length |
|---|---|
| `"scale": 2` | 2 × 2 × 2 |
| `"y": 0.5` | 1 × 0.5 × 1 (flat) |
| `"scale": 3, "x": 2` | 6 × 3 × 3 |

The model is scaled from its feet, so it stays on the ground. Only the looks change: the hitbox
stays the normal size.

#### Equipment

Slots are `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet` and `body` (`body` is for
armour on wolves, horses and similar mobs). Item IDs are on each item's wiki page.

Every mob shows whatever the player is holding. Mobs with arms hold it in their hand, wolves carry
the main-hand item in their mouth, and other mobs show it floating above their head (it stays
above the head's upright place, even when the model is turned with `rotation`). Item frames show it too. Setting `mainhand` or `offhand` here fixes that slot to the item you
choose instead. Other non-mob entities, like arrows and minecarts, can't hold items.

```json
"equipment": {
	"mainhand": "minecraft:cooked_chicken",
	"body": "minecraft:wolf_armor"
}
```

#### Components

These are extra options for some mobs. Use the full ID:

| Component | Values |
|---|---|
| `minecraft:wolf/collar`, `minecraft:cat/collar` | a dye colour (see below) |
| `minecraft:sheep/color`, `minecraft:shulker/color` | a dye colour |
| `minecraft:salmon/size` | `small`, `medium`, `large` |
| `minecraft:tropical_fish/pattern` | `kob`, `sunstreak`, `snooper`, `dasher`, `brinely`, `spotty`, `flopper`, `stripey`, `glitter`, `blockfish`, `betty`, `clayfish` |
| `minecraft:tropical_fish/base_color`, `minecraft:tropical_fish/pattern_color` | a dye colour |

Dye colours: `white`, `light_gray`, `gray`, `black`, `brown`, `red`, `orange`, `yellow`, `lime`,
`green`, `cyan`, `light_blue`, `blue`, `purple`, `magenta`, `pink`.

```json
"components": {
	"minecraft:cat/collar": "light_blue"
}
```

---

## Custom skins

1. Put the skin in `skins/`, e.g. `skins/coolname.png`. It must be a normal Minecraft skin file
   (64×64, or the old 64×32 size).
2. In the entry, set `"skin"` to the filename **without** `.png`.
3. Add `"slim": true` if the skin was made for the thin-armed (Alex) model.

```json
{
	"name": "SEFU__",
	"uuid": "7e9a4958-dd88-44d1-a606-9cdc4c7ab8ce",
	"skin": "coolname",
	"slim": true
}
```

To change a skin, replace the PNG and keep the same filename. Players keep their real cape.

---

## Full examples

A baby tabby cat:
```json
{
	"name": "BABYTABBY",
	"uuid": "00000000-0000-0000-0000-000000000000",
	"entity": "minecraft:cat",
	"variant": "minecraft:tabby",
	"baby": true
}
```

A big, slightly squashed wolf in armour with a pink collar:
```json
{
	"name": "LILYUNLISTED",
	"uuid": "a17cc6c1-5958-437f-acbc-298ea539757f",
	"entity": "minecraft:wolf",
	"variant": "minecraft:rusty",
	"scale": 1.5,
	"y": 0.8,
	"equipment": {
		"body": "minecraft:wolf_armor"
	},
	"components": {
		"minecraft:wolf/collar": "pink"
	}
}
```

A pink sheep:
```json
{
	"name": "SOMEONE",
	"uuid": "00000000-0000-0000-0000-000000000000",
	"entity": "minecraft:sheep",
	"components": {
		"minecraft:sheep/color": "pink"
	}
}
```

---

## Testing a change

1. **Check the JSON is valid** before pushing: paste it into [jsonlint.com](https://jsonlint.com).
   Missing or extra commas are the most common mistake.
2. Push, then type **`/ludpull`** (or press **F3+T**) in-game.
3. If it still doesn't look right, open `.minecraft/logs/latest.log` and search for
   `lilyunlisted-doggy`. The mod logs every problem it finds:

| Log message | Meaning |
|---|---|
| `Could not read player animal config` | The JSON is broken, or an entry is missing a field or has a bad value. Nothing in this version was applied. |
| `can't have both "entity" and "skin"` | The entry has both. Keep one. |
| `Unknown entity '…'` | The mob ID is wrong. |
| `Unknown component '…'` | The component ID is wrong. |
| `Invalid value … for component '…'` | The variant or component value is wrong. The message says why. |
| `Unknown item '…'` / `Unknown equipment slot '…'` | An equipment item ID or slot name is wrong. |
| `Could not load skin '…'` | The skin PNG is missing, misnamed, or not a valid skin size. |

---

## Commit messages

Keep them short and say what changed:

```
Add OWOLIAM as ashen wolf
Make LILYUNLISTED a black wolf
Scale SCQFFOLD up to 1.5x
Remove STATIC45_
Add skin coolname.png
```
