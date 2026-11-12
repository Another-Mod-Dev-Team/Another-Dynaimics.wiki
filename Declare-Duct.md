# Declare Duct

**Type:** `another_dynamics:declare_duct`  
**Path:** `data/<namespace>/load/**/*.json`  
**Reload:** `/reload`

Defines a **logical duct id**: transport kinds, quantity/rate/speed, Sequential Stacks, filter bank sizes, module slots, rendering, and feature restrictions. Creative stacks use the shared duct item + logical-id component; you do not register a new block class from datapack alone (builtin items already cover shipped types).

## Minimal example

```json
{
  "type": "another_dynamics:declare_duct",
  "id": "mypack:fast_item_duct",
  "name": "duct.mypack.fast_item_duct",
  "put_in_creative_menu": true,
  "module_slots": 1,
  "can_transport": [
    {
      "dec": "item",
      "batch": { "default": 64, "max": -1 },
      "seq_stack": { "default": 1, "max": 16 },
      "rate": { "default": 5, "min": 1 },
      "speed": { "default": 5, "min": 2 },
      "filter": {
        "deny": 8,
        "allow": 8,
        "deny_hybrid": 4,
        "allow_hybrid": 4
      }
    }
  ],
  "connect_with_compatbile": true,
  "disabled_features": [],
  "rendering": {
    "always_opaque": false,
    "default_texture": "another_dynamics:block/duct/item/item_duct_0_light",
    "model_default": "another_dynamics:block/simple_duct_default",
    "model_line": "another_dynamics:block/simple_duct_line"
  }
}
```

## Top-level fields

| Field | Required | Description |
|-------|----------|-------------|
| `type` | yes | `another_dynamics:declare_duct` |
| `id` | yes | Logical duct id (`namespace:path`) |
| `name` | no | Lang key for display |
| `put_in_creative_menu` | no | Default false if omitted by loader rules; builtin files set `true` |
| `sound` | no | Place/break/step sound key (case-insensitive). Default / unknown → `copper`. See [Sound list](#sound-list) |
| `module_slots` | no | Face module capacity (integer ≥ 0) |
| `can_transport` | yes | Array of transport entries (see below) |
| `connect_with_compatbile` | no | Typo alias kept; whether to connect with compatible networks |
| `disabled_features` | no | Feature keys always off (alias `disabled_feathures`) |
| `forbidden_features` | no | Same vocabulary; locked until a module is present on the face/duct (aliases `module_features`, `upgrade_features`) |
| `restrictions` | no | Optional object wrapping the feature fields above instead of root |
| `rendering` | no | Textures / models / `always_opaque` |
| `neoforge:conditions` | no | Standard NeoForge load conditions (e.g. `mod_loaded`) |

## Sound list

Optional top-level `sound`. Matching is case-insensitive. Blank or unknown values fall back to **`copper`** (unknown values also log a warning).

**How keys are resolved (1.3.0.1.0+):** every public static `SoundType` field on vanilla Minecraft is accepted as its **lowercase** name (via reflection). Pack-friendly aliases: `metallic` → `metal`, `rock` → `stone`, and **`iron` → `metal`** (forced even on 26.x, where vanilla also has a separate `SoundType.IRON` that is nearly identical).

The table below lists accepted keys. Column **From** is the earliest Minecraft/NeoForge line where that vanilla `SoundType` exists (`1.21.1+` = also on 1.21.1; `26.1.2+` = 26.1.2 onward only — on 1.21.1 those fall back to `copper` with a warning).

| Sound key | From | Notes |
|-----------|------|--------|
| `copper` | 1.21.1+ | Default when omitted / unknown |
| `metal`, `metallic`, `iron` | 1.21.1+ | Same metal sound (`iron` / `metallic` are aliases) |
| `stone`, `rock` | 1.21.1+ | Same stone sound |
| `amethyst` | |
| `amethyst_cluster` | |
| `ancient_debris` | |
| `anvil` | |
| `azalea` | |
| `azalea_leaves` | |
| `bamboo` | |
| `bamboo_sapling` | |
| `bamboo_wood` | |
| `bamboo_wood_hanging_sign` | |
| `basalt` | |
| `big_dripleaf` | |
| `bone_block` | |
| `cactus_flower` | 26.1.2+ | |
| `calcite` | |
| `candle` | |
| `cave_vines` | |
| `chain` | |
| `cherry_leaves` | |
| `cherry_sapling` | |
| `cherry_wood` | |
| `cherry_wood_hanging_sign` | |
| `chiseled_bookshelf` | |
| `cobweb` | |
| `copper_bulb` | |
| `copper_golem_statue` | 26.1.2+ | |
| `copper_grate` | |
| `coral_block` | |
| `creaking_heart` | 26.1.2+ | |
| `crop` | |
| `decorated_pot` | |
| `decorated_pot_cracked` | |
| `deepslate` | |
| `deepslate_bricks` | |
| `deepslate_tiles` | |
| `dried_ghast` | 26.1.2+ | |
| `dripstone_block` | |
| `empty` | 1.21.1+ | Vanilla empty SoundType |
| `flowering_azalea` | |
| `froglight` | |
| `frogspawn` | |
| `fungus` | |
| `gilded_blackstone` | |
| `glass` | |
| `glow_lichen` | |
| `grass` | |
| `gravel` | |
| `hanging_roots` | |
| `hanging_sign` | |
| `hard_crop` | |
| `heavy_core` | |
| `honey_block` | |
| `ladder` | |
| `lantern` | |
| `large_amethyst_bud` | |
| `leaf_litter` | 26.1.2+ | |
| `lily_pad` | |
| `lodestone` | |
| `mangrove_roots` | |
| `medium_amethyst_bud` | |
| `moss` | |
| `moss_carpet` | |
| `mud` | |
| `mud_bricks` | |
| `muddy_mangrove_roots` | |
| `nether_bricks` | |
| `nether_gold_ore` | |
| `nether_ore` | |
| `nether_sprouts` | |
| `nether_wart` | |
| `nether_wood` | |
| `nether_wood_hanging_sign` | |
| `netherite_block` | |
| `netherrack` | |
| `nylium` | |
| `packed_mud` | |
| `pink_petals` | |
| `pointed_dripstone` | |
| `polished_deepslate` | |
| `polished_tuff` | |
| `powder_snow` | |
| `resin` | 26.1.2+ | |
| `resin_bricks` | 26.1.2+ | |
| `rooted_dirt` | |
| `roots` | |
| `sand` | |
| `scaffolding` | |
| `sculk` | |
| `sculk_catalyst` | |
| `sculk_sensor` | |
| `sculk_shrieker` | |
| `sculk_vein` | |
| `shelf` | 26.1.2+ | |
| `shroomlight` | |
| `slime_block` | |
| `small_amethyst_bud` | |
| `small_dripleaf` | |
| `snow` | |
| `soul_sand` | |
| `soul_soil` | |
| `spawner` | 26.1.2+ | |
| `sponge` | |
| `spore_blossom` | |
| `stem` | |
| `suspicious_gravel` | |
| `suspicious_sand` | |
| `sweet_berry_bush` | |
| `trial_spawner` | |
| `tuff` | |
| `tuff_bricks` | |
| `twisting_vines` | |
| `vault` | |
| `vine` | |
| `wart_block` | |
| `weeping_vines` | |
| `wet_grass` | |
| `wet_sponge` | |
| `wood` | |
| `wool` | |

Builtin packs typically use `metallic` or `copper`.

## `can_transport[]`

Each entry needs `dec` plus kind-specific stats.

### `item` / `fluid` / `mek_gas`

| Field | Description |
|-------|-------------|
| `batch.default` / `batch.max` | Transfer quantity per shipment; `max: -1` = uncapped |
| `seq_stack.default` / `seq_stack.max` | **Sequential Stacks** (from **1.3.0.0.0**): how many extract/retrieve shipments to schedule per rate tick (default 1, hard cap 16); modules can raise the setting cap |
| `rate.default` / `rate.min` | Action interval (ticks); lower = faster |
| `speed.default` / `speed.min` | Travel time along ducts; lower = faster |
| `filter.allow` / `deny` / `allow_hybrid` / `deny_hybrid` | Base filter line counts |
| `move_radioactive` | (`mek_gas` only) allow radioactive chemicals |

**`seq_stack` key aliases** (same object; first match wins): `seq_stack`, `seq_stacks`, `sequential_stack`, `sequential_stacks`, `seq`, `seqs`, `stack`, `stacks`.

### `forge_energy`

| Field | Description |
|-------|-------------|
| `extract` | Default extract amount |
| `transfer` | Max transfer |
| `ray_color` | Optional hex color for energy ray visuals |

### `unknown_flux` (experimental)

Requires optional **Iskandert's Library** (`iska_lib`). Same field shape as `forge_energy` (`extract`, `transfer`, `rate`, `ray_alpha`, etc.), but amounts are **Unknown Flux** (`long`), not FE — no FE conversion.

| Field | Description |
|-------|-------------|
| `extract` | Default extract per action |
| `transfer` | Legacy transfer field (compatibility) |
| `rate.default` / `rate.min` | Ticks between actions |
| `ray_color` | Optional; default `#2b576c` if omitted |
| `ray_alpha` | Path visibility (client uses `iska_lib:unknown_flux_hit`) |

If `iska_lib` is not loaded, the `unknown_flux` `can_transport` row is **skipped** (other lanes on the same duct still load). AD 1.3.0.1.0 does not ship a builtin duct with this `dec`.

### `mek_heat`

| Field | Description |
|-------|-------------|
| `insulation` | Heat moved per action |

If Mekanism is missing or chemical/heat APIs are unavailable (see [Tags and Compatibility](Tags-and-Compatibility)), `mek_gas` / `mek_heat` entries are **skipped** at load with a warning.

## Feature keys (`disabled_features` / `forbidden_features`)

Keys are lowercased by the loader. Unknown keys log a warning (any string starting with `mode:`, `routing:`, `list:`, `filter:`, or `special:` counts as “known” for that check).

### `disabled` vs `forbidden`

| Set | Behavior |
|-----|----------|
| `disabled_features` | Feature is **always unavailable** |
| `forbidden_features` | Feature is locked **until a module** is present (face/duct check depending on the feature); same key vocabulary |

Alias: `special:upgrades` → `special:modules`. Field aliases for the forbidden set: `module_features`, `upgrade_features`.

### Special

| Key | Effect |
|-----|--------|
| `special:channel` | Channel / multi-lane controls |
| `special:modules` | Module slots UI/behavior (`special:upgrades` alias) |

### Filter syntax families

| Key | What it gates |
|-----|----------------|
| `filter:item` | Exact item id lines (no special prefix) |
| `filter:tag` | Lines starting with `#` |
| `filter:modid` | Lines starting with `@` |
| `filter:nbt` | Lines starting with `?` |
| `filter:predefined` | Lines starting with `&` macros |
| `filter:remote_node` | Remote destination binding (tool / GUI), not a filter-line prefix |

### Modes

| Key |
|-----|
| `mode:none` |
| `mode:extraction` |
| `mode:filtering_insertion` |
| `mode:extraction_filtering` |
| `mode:retrieving` |
| `mode:retrieving_extraction` |

### Routing

| Key |
|-----|
| `routing:nearest` |
| `routing:farthest` |
| `routing:middlest` |
| `routing:round_robin` |
| `routing:random` |

### Lists (allow / deny / precedence)

Suffix is always one of: `allow`, `deny`, `precedence`.

**Simple modes** (no bank segment):

| Key pattern |
|-------------|
| `list:extraction:<suffix>` |
| `list:filtering_insertion:<suffix>` |
| `list:retrieving:<suffix>` |

**`mode:none`** (bank = `extractor` \| `retriever` \| `filter`):

| Key pattern |
|-------------|
| `list:none:<bank>:<suffix>` |

**Hybrid modes** (bank = `extractor` \| `filter` \| `retriever`):

| Key pattern |
|-------------|
| `list:extraction_filtering:<bank>:<suffix>` |
| `list:retrieving_extraction:<bank>:<suffix>` |

Examples: `list:extraction:allow`, `list:extraction_filtering:extractor:deny`, `list:retrieving_extraction:retriever:precedence`, `list:none:filter:allow`.

Use these to strip modes, routing options, filter syntax, or list editing from a duct type without changing Java.

## Builtin logical ids (shipped)

| Id | Notes |
|----|--------|
| `another_dynamics:item_duct` | Items |
| `another_dynamics:fluid_duct` | Fluids |
| `another_dynamics:flux_duct` | FE |
| `another_dynamics:gas_duct` | Mek gas + `neoforge:mod_loaded` mekanism |
| `another_dynamics:heat_duct` | Heat insulation 10; `module_slots: 1`; Mek condition |
| `another_dynamics:universal_duct` | All kinds in one definition |

Project ducts are a separate block (not a `declare_duct` logical type for conversion targets).

## Pack tips

- Override balance by shipping replacement JSON with the **same `id`** and higher datapack priority, or add new ids and wire recipes/items yourself.
- Extra module slots or alternate tiers need both datapack definitions and matching registered items/recipes.
- Prefer `disabled_features` over forking Java for simple pack constraints.
