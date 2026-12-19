# QA plan — Cyberpirates!

## 0. Offline
- [ ] `npm run validate` passes (field names AND scalar types against the live-schema snapshot); `npm run lint` is clean.
- [ ] In Foundry, `tools/foundry-check.js` reports every document valid.

## 1. In Foundry
- [ ] The "Cyberpirates!" folder shows every pack; each opens.
- [ ] An Edge and a Flaw drop onto a character and count build points like the Companion's.
- [ ] Diving and Ship skills drop and roll.
- [ ] Quench batches `sr2e-cyberpirates.totems` and `sr2e-cyberpirates.ancestor` pass (keep the Quench window open while they run).
- [ ] Startup: save a Force-4 ancestor spirit, reload, read it before any update → B6 Q4 S5 R4, ×3, (Strength)M Stun — not the fire profile (2026-10-29: passed).
- [ ] Conjure an ancestor spirit as a Cat shaman: +2 on Conjuring and Drain; its portrait shows.
- [ ] A shaman can pick each African totem on the Magic tab; a Nau shaman's combat spell shows +2 totem dice.
- [ ] The Reference journal opens: Ancestor Spirits (3 pages), African Totems (13 pages).
- [ ] The Ships journal opens: Ships and Submarines (9 pages), Ship Weapons and Accessories (12 pages); stat tables render.
- [ ] Speargun, harpoon gun, gyrojet pistol attack; gyrojet ammo loads.
- [ ] Harpoon gun and speargun damage cards resist with Impact armor (also after reloading a harpoon item).
- [ ] Explosive gyrojets add +2 Power; APDS gyrojets halve Ballistic armor.
- [ ] Ink grenade drops a smoke-style cloud; Rattan Sticks swing as (Str+1)M Stun, Spear as (Str+2)M Physical.
- [ ] Diving armor equips (4/2); cybergill, cyberfins, peg leg and hook hand install with their Essence.
- [ ] A critter drags onto a scene and rolls an attack; Reaction, Initiative dice, Essence, armor and dual nature match the printed line in its biography (Gomatia: Tongue 6L Stun and Bite 6M).
- [ ] (0.5.0) Warek: shift to Leopard form → B7 Q6 S7, 3D6; only Natural Attack (Leopard) 10S rolls; the Unarmed Strike reads "(other form)". Damage resistance offers the bane box ("gold"). Malakat Dog form → B6 Q6 S5, 2D6, 7M. (0.5.1) Pugot Hog form → B6 Q5 S6, 3D6, 7M.
- [ ] A banca, the Anago, the Sea Stallion and a Delphin drag onto a scene and open their sheets (notes list Sonar/Depth/fuel); the ship reference pages open.
- [ ] Every compendium entry shows its art; vehicle tokens are transparent, sized to the art, and turn to face movement (nose leading).

## Foundry v14
- [x] On 14.369 every pack opens with no invalid entry (2026-12-19). Repeat on each new v14 build the table moves to.
