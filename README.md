<div align="center">
  <img width="256" height="256" alt="Every asset of the game culminated in a single screenshot." src="https://github.com/user-attachments/assets/031ae0c3-737c-42b1-8b68-a1b68f9826c5"/>
  
  <sub><em>Every contribution made by the community culminated in a single screenshot. Made by Mimicry (check contributors list).</em></sub>
  <h1>
    Baldi's Basics Times (Remastered)
  </h1>
</div>

Welcome to the repository of **Baldi's Basics Times** — a BepInEx mod for *Baldi's Basics Plus* that transforms the Super Schoolhouse into a **Mega Schoolhouse**, packed with new characters, items, events, structures, and more.

This project was built with the intention of not only showcasing the power of BepInEx for BB+ modding but proving that you can bring your dream project to life with programming skills alone. More importantly, *Times* was always meant to be a **community mod**, a place where everyone could contribute their ideas and shape something together.

You can find the original Gamebanana page [here](https://gamebanana.com/mods/541227).


## Discontinuation Notice

**Baldi's Basics Times has officially reached its lifetime.** After years of development, the project has been discontinued, and active updates will no longer be produced.

The short version: the mod grew to interact with nearly every system in *Baldi's Basics Plus*, creating an architectural complexity that became unsustainable for a single developer to maintain. More importantly, the passion that fueled the project's early days has faded, and I believe it's better to be honest about that than to force something that's no longer there.

For the full announcement and reasoning, please read the [markdown text online](https://mdbin.sivaramp.com/p/gnbebd2p).

## Project Structure

This repository contains approximately **273 C# source files** organized around:

- **Plugin entry point:** Initializes configuration, Harmony patches, save handling, localization, assets, and compatibility modules.
- **Custom content:** NPCs, items, random events, room functions, objects, map icons, builders, and music.
- **BBTimesManager:** Central creation pipeline that registers content and integrates it into floors and level generation.
- **Mod patches:** Adjustments to NPC behavior, items, environments, generators, and base-game systems.
- **Compatibility modules:** Optional integration with other BB+ mods and level editors.
- **Custom components:** Runtime helpers and components for gameplay, NPCs, events, and the secret ending.

The project targets **.NET Framework 4.6** and **Unity 2020.3.38**, relying heavily on [MTM101BaldAPI](https://github.com/MTM101BaldAPI) and several other modding libraries. It builds as `BBTimes.dll`.

## How to Build

To build the project from source:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PixelGuy123/New-Baldis-Basics-Times.git
   ```

2. **Ensure you have the required dependencies:**
   - .NET Framework 4.6
   - Unity 2020.3.38 (for reference assemblies)
   - BepInEx and the modding libraries referenced in the project

3. **Open the solution:**
   Open `BBTimes.csproj` in your preferred IDE (Visual Studio recommended).

4. **Configure your local paths:**
   The `.csproj` file expects certain references to be present on your system. You may need to adjust the paths to match your local installation of *Baldi's Basics Plus* and your modding library setup.

5. **Build:**
   Compile the project. The output will be `BBTimes.dll`, which can be placed in your `BepInEx/plugins` folder.

For detailed reference, check the [BBTimes.csproj](https://github.com/PixelGuy123/New-Baldis-Basics-Times/blob/master/BBTimes.csproj) file.

## Forking & Community Continuation

The project is licensed under the **MIT License**, which means you are free to fork it, modify it, and shape it into *your* Baldi's Basics Times.

**If you wish to fork or continue the project:**
- Be respectful to everyone who contributed assets and code to this project; a lot of love went into it.
- The GitHub repository will be maintained idle and eventually archived, but the code and assets remain public.

If a group wishes to form a team to continue *Times*, the door is open. If you want to take assets and build something new, the license allows it. Just be kind and give credit where it's due.

**What about the 0.14.X port?**
I will not be producing this port myself. However, because *Times* is MIT-licensed, the community is free to fork the project and organize a port using the existing foundation. You have my blessing.

### Contributors

As mentioned multiple times, this project wouldn't reach its peak without the contribution of many developers and artists. **If you're willing to fork this project, ensure to include this list!**

Below is a list of every contributor:
                                                    
- [32smackaroons](https://gamebanana.com/members/4044331) — contributed new posters for the mod.
- [AdvancedDasher](https://gamebanana.com/members/2391343) — created the ceiling texture and the Speed Potion item.
- [AlexBW145](https://gamebanana.com/members/1789398) — designed the Happy Holiday coal mechanic and also served as a beta tester.
- [Alex Director (RECENT)](https://gamebanana.com/members/3586700) — made stall-door sounds, new posters, and additional audio/texture work.
<details>
<summary>Click to expand the full contributor list...</summary>

- [Andrey2345](https://gamebanana.com/members/2016903) — contributed Hot Chocolate, the Invisibility Controller, and the Freezing event.
- [BaldiBall](https://gamebanana.com/members/2128762) — credited for “llaB idlaB.”
- [B-Side Skid](https://gamebanana.com/members/1879552) — developed school themes, The Watcher, elevator-music themes, new room variants/items, and beta testing.
- [Bladifaan](https://gamebanana.com/members/3082331) — made posters, new school music, and new room layouts.
- [BL6000](https://gamebanana.com/members/2083941) — suggested the Exit Sign idea.
- [Blin222](https://gamebanana.com/members/3615476) — created Ser Oran, improved the cold event, and improved/added many posters.
- [Busybody64](https://gamebanana.com/members/2661873) — contributed new room variants.
- [Chikipi](https://gamebanana.com/members/3347390) — added new items and the Earthquake event.
- [Cottykot](https://gamebanana.com/members/3239686) — made new posters.
- [CrystaltheProtogen](https://gamebanana.com/members/3447015) — contributed new posters.
- [Darksky_27](https://gamebanana.com/members/2656377) — designed Coach Dribble, made new posters, and beta tested the mod.
- [eeveelover42069](https://gamebanana.com/members/1764838) — added the Wedge item and new chocolate/water YTPs.
- [Eggdipie](https://gamebanana.com/members/1752530) — beta tester.
- [ElderberryStarz](https://gamebanana.com/members/3525333) — contributed new posters.
- [Excavator Man](https://gamebanana.com/members/3233615) — created large new room variants, decorations, and Mr. Kreye.
- [Filename3](https://gamebanana.com/members/1703348) — suggested Pencil Boy, the Pencil item, and Chef Joe from BBIALBOE.
- [Ghost2910776](https://gamebanana.com/members/2910776) — suggested Quiker sprites and the Crazy Clock idea.
- [GrandGames](https://gamebanana.com/members/2094582) — contributed Stunly, Computer Room assets, the Soap item idea, light switches, and beta testing.
- [I.AM STEEVE](https://gamebanana.com/members/2894249) — suggested Baldi’s Super Energy Drink and the Golden Quarter.
- [ilikeoranges445](https://gamebanana.com/members/3630224) — made a new wall texture for the Abandoned Room.
- [IrenDoesAnimations](https://gamebanana.com/members/3507219) — female voice actor.
- [ItzChalkles](https://gamebanana.com/members/3667012) — contributed new posters.
- [Jofitzy](https://gamebanana.com/members/2761045) — added windows in Special Rooms, the Numball popping animation, and more.
- Junk (discord) — originated the Focus Room idea and served as ink artist.
- [KasperMakesMods](https://gamebanana.com/members/3345942) — beta tester.
- [L1MBO](https://gamebanana.com/members/3420539) — contributed Rotten cheese.
- [Letspartythefunishere](https://gamebanana.com/members/3338763) — added new room variants and a large batch of items.
- [Matiaszxxz](https://gamebanana.com/members/3991490) — created Mr. Molar and posters.
- [Mimicry like from Times](https://gamebanana.com/members/3165945) — made new room layouts, the Past Hologram event, and Penny the Spelling Teacher.
- [MissingTextureMeow101](https://gamebanana.com/members/1665049) — beta tester and creator of the Baldi Dev API & Level Editor.
- [M.S.F](https://gamebanana.com/members/3356904) — created Pix Character, Glue Boy’s redesign, Bubbly, Focus Room’s side character, Quiker, Mugh, and beta tested.
- [mystman12](https://gamebanana.com/members/1656615) — creator of the game and voice actor for Baldi and Principal of the Thing.
- [originalyeah](https://gamebanana.com/members/3329780) — contributed new posters and room layouts.
- [Pannichamakes](https://gamebanana.com/members/2770527) — suggested the Camera Stand character idea.
- [PixelGuy](https://gamebanana.com/members/1713226) — programmer/developer for the mod.
- [Playg4meyt](https://gamebanana.com/members/3372913) — added new room variants, posters, and wall texture.
- [PurpleTheGhostEnjoyer2023](https://gamebanana.com/members/2871891) — contributed Glue Boy and new room layouts.
- [RexHax](https://gamebanana.com/members/1720065) — provided Office Chair inspiration.
- [Sabeh](https://gamebanana.com/members/3984910) — redesigned many items and room textures, and voiced Baldi.
- [saintza4](https://gamebanana.com/members/1657511) — created the Baldi model in Anim8or.
- Samimod (discord) — contributed Faker, Cherry Bsoda, Super Mystery Rooms, and more.
- [Stepan Sychev](https://gamebanana.com/members/1709519) — created the new Pencil Boy visual.
- SunriseMan (discord) — voice actor for the female Focused Student.
- [TABS_Dash](https://gamebanana.com/members/3259767) — improved the chocolate texture and made posters.
- [ThadGuy9](https://gamebanana.com/members/3813004) — created the Baldi model for Blender used by Sabeh.
- [TheCheesyGod](https://gamebanana.com/members/3574343) — added Cheese-tle Man, helped make Mopliss, and created new Dr. Reflex room variants.
- [TheEmeraldLegendURL](https://gamebanana.com/members/1683199) — created the Leapy character.
- [The Enkoded](https://gamebanana.com/members/2326750) — contributed the Magical Student.
- [TXV123Ham](https://gamebanana.com/members/2446584) — created Pran The Dancer and room layouts.
- [uncertain_luei](https://gamebanana.com/members/1670046) — beta tester.
- [ushla](https://gamebanana.com/members/2008801) — originated the Mopliss idea.
- [Valentinexus](https://gamebanana.com/members/2239600) — created the new main menu.
- [Wazkitta Naski](https://gamebanana.com/members/2180503) — created the Phawillow character and Focus Room layout.
</details>

*Side Note: The Discord usernames may be outdated.*

## A Final Thank You

To everyone who played, suggested, contributed, and supported *Times* over the years: **thank you**. This mod started as a solo experiment and grew into something far beyond what I imagined, all because of you.

You were pioneers with unique ideas. You helped shape an identity for this project. And while I'm stepping away from *Times*, I'm not leaving the modding scene, there are a few projects on which I'll put my passion on (once there's time for it, that is :P); it could take months or even years, but I won't forget what I planned to contribute to this community.

Thank you for being part of *Times'* lifetime. I really hope it inspires new _non-AI generated_ mods to fill up the game with content *Times* didn't had time to.

See you around.

— **PixelGuy123**

---

## Links

- [Gamebanana Page](https://gamebanana.com/mods/541227)
- [Full Discontinuation Announcement](https://mdbin.sivaramp.com/p/gnbebd2p)
- [Discord Server](https://discord.gg/ZfnVttHaRr)
