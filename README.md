# DTNxFD

A lightweight **Minecraft 1.21.1 (NeoForge)** compatibility datapack bridging **Doggy Talents Next (DTN)** and **Farmer's Delight (FD)**, with optional support for several Farmer's Delight add-ons and fishing mods.

All optional mod entries use `"required": false`, so the datapack loads cleanly without errors even if you don't have every supported add-on installed.

---

## Features

### Dog Food & Safe Food Whitelist
* **Farmer's Delight Dog Food works on DTN dogs:** Adds `doggytalents:dog` to `farmersdelight:dog_food_users`.
* **Dog-safe food whitelist:** Adds plain meats, fish fillets, safe seafood cuts, and tofu to `doggytalents:whitelist_food` while intentionally excluding real-world dog toxins (onions, garlic, leeks, pufferfish/fugu, grapes, chocolate, spices) and complex human meals.

### Common Tag Unification (`c:`)
* Tags `doggytalents:uncooked_rice` as `c:crops/rice`.
* Tags `doggytalents:soy_milk` (and optionally `crabbersdelight:coconut_milk`) as `c:foods/milk`.
* Unifies optional seafood tags under `c:foods/raw_fish` and `c:foods/cooked_fish`.
* Adds `c:crops/*` and `c:foods/corn` unifications for supported crop add-ons (bell pepper, broccoli, cauliflower, corn, garlic, sweet potato, turnip, zucchini).

### Farmer's Delight Recipes
* **Cutting Board:** Cut `doggytalents:rice_wheat` with any knife (`c:tools/knife`) → `1× doggytalents:rice_grains` + `1× farmersdelight:straw`.
* **Cooking Pot:** Cook `5× c:crops/rice` with a bowl → `1× doggytalents:rice_bowl`.

---

## Compatibility & Tested Versions

**Minecraft:** 1.21 – 1.21.1 (`pack_format: 48`)  
**Loader:** NeoForge

### Required
* **Doggy Talents Next** — `DoggyTalentsNext-1.21.1-1.19.4.jar`
* **Farmer's Delight** — `FarmersDelight-1.21.1-1.3.4.jar`

### Optional (`"required": false`)
* **Aquaculture 2** — `Aquaculture-1.21.1-2.7.22.jar` (raw & cooked fish fillets)
* **Corn Delight** — `corn_delight-1.2.10-1.21.1.jar` (`c:crops/corn` & `c:foods/corn` tags)
* **Crabber's Delight** — `crabbersdelight-1.21.1-1.3.1.jar` (seafood & coconut milk)
* **Ocean's Delight** — `oceansdelight-neoforge-1.0.4-1.21.1.jar` (guardian tail & elder guardian slices)
* **Vegan Delight** — `vegandelight-neoforge-1.21.1-2.0.0-beta4.jar` (plain tofu)
* **Veggies Delight** — `VeggiesDelight-1.21.1-1.9.3.jar` (`c:crops/*` tags)

---

## Installation

1. Download the latest `DTNxFD-v*.zip` from the [Releases](../../releases) page.
2. Place the `.zip` into your world's `datapacks/` folder (or your global datapack folder if using OpenLoader / Paxi).
3. Launch the world or run `/reload`.
4. Confirm it is active with `/datapack list`.

---

## Credits & License
* Icon combines the **Doggy Talents Next** and **Farmer's Delight** icons.
* See the [`LICENSE`](LICENSE) file for license details.
```[cite: 3]
