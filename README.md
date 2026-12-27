# mod-skip-dk-starting-area

Fork of [mod-skip-dk-starting-area](https://github.com/azerothcore/mod-skip-dk-starting-area) by the AzerothCore team, which lets a new Death Knight skip its long scripted starting zone. This fork makes the skip complete and lets the player choose the rewards.

<!-- screenshot: The Lich King's cloak menu with the item links in chat (docs/mod-skip-dk-starting-area.png) -->

- Talk to the Lich King to skip; every quest of the zone is turned in, so quest history and achievements count.
- Pick the reward cloak and weapon from menus; the items are also linked in chat for their tooltips.
- Nothing is given until the weapon pick is confirmed.
- The character's hearthstone is set to Stormwind or Orgrimmar, and the character is sent there.

## Install

Clone into your AzerothCore source: `git clone https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-skip-dk-starting-area modules/mod-skip-dk-starting-area`, re-run CMake, and rebuild. Copy `conf/skip_dk_module.conf.dist` to `skip_dk_module.conf`.

License: MIT. Maintained for [Tofu Worldview](https://github.com/Tofu-Worldview-AzerothCore).
