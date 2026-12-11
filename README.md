<div align="center">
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

As mentioned multiple times, this project wouldn't reach its peak without the contribution of many developers and artists. Here's a list with their names and what they've contributed to:
                                                    
- [32smackaroons](https://gamebanana.com/members/4044331) — Contributed a batch of new posters.
- [AdvancedDasher](https://gamebanana.com/members/2391343) — Added the ceiling texture and the Speed Potion item.
- [Alex Director (RECENT)](https://gamebanana.com/members/3586700) — Provided stall door sounds, new posters, and served as an audio/texture maker.
- [AlexBW145](https://gamebanana.com/members/1789398) — Implemented the Happy Holiday coal mechanic and beta tested.
<details>
<summary>Click to expand the full contributor list...</summary>
  
- [Andrey2345](https://gamebanana.com/members/2016903) — Added Hot Chocolate, the Invisibility Controller, and the Freezing Event.
- [B-Side Skid](https://gamebanana.com/members/1879552) — Contributed School Themes, The Watcher, elevator music themes, new room variants, and new items; also beta tested.
- [BaldiBall](https://gamebanana.com/members/2128762) — Created "llaB idlaB."
- [bigthinker373](https://gamebanana.com/members/2910776) — Suggested Quiker sprites and the Crazy Clock idea.
- [bladiFaan](https://gamebanana.com/members/3082331) — Added posters, new school musics, and new room layouts.
- [Blin222](https://gamebanana.com/members/3615476) — Added Ser Oran, improved the cold event, and improved/added many posters.
- [Busybody64](https://gamebanana.com/members/2661873) — Added new room variants.
- [Chikipi](https://gamebanana.com/members/3347390) — Added new items and the Earthquake event.
- [Cottykot](https://gamebanana.com/members/3239686) — Contributed new posters.
- [CrystaltheProtogen](https://gamebanana.com/members/3447015) — Contributed new posters.
- [Darksky_27](https://gamebanana.com/members/2656377) — Created the Coach Dribble character and new posters; also beta tested.
- [eeveelover42069](https://gamebanana.com/members/1764838) — Added the Wedge item and new chocolate and water YTPs.
- [Eggdipie](https://gamebanana.com/members/1752530) — Served as a beta tester.
- [ElderberryStarz](https://gamebanana.com/members/3525333) — Contributed new posters.
- [Excavator Man](https://gamebanana.com/members/3233615) — Added new big and cool room variants, new decorations, and made Mr. Kreye.
- [Filename3](https://gamebanana.com/members/1703348) — Contributed Pencil Boy, the Pencil Item, and Chef Joe from BBIALBOE.
- [GrandGames](https://gamebanana.com/members/2094582) — Added Stunly, Computer Room assets, the Soap item idea, and Light Switches; also beta tested.
- [haha funny](https://gamebanana.com/members/2894249) — Added Baldi's Super Energy Drink and the Golden Quarter.
- [humanpersonfromearth](https://gamebanana.com/members/3329780) — Added new posters and new room layouts.
- [ilikeoranges445](https://gamebanana.com/members/3630224) — Added a new wall texture for the Abandoned Room.
- [Iren-](https://gamebanana.com/members/3507219) — Provided female voice acting.
- [ItzChalkleslol](https://gamebanana.com/members/3667012) — Contributed new posters.
- [Jofitzy](https://gamebanana.com/members/2761045) — Added windows in Special Rooms, the Numball popping animation, and more.
- Junk (Discord) — Suggested the Focus Room idea and created the Ink Artist.
- [L1MBO](https://gamebanana.com/members/3420539) — Added Rotten Cheese.
- [Letspartythefunishere](https://gamebanana.com/members/3338763) — Added new room variants and a bunch of items (see update log).
- [Lither](https://gamebanana.com/members/3165945) — Added new room layouts, the Past Hologram event, and Penny the Spelling Teacher.
- [M.S.F](https://gamebanana.com/members/3356904) — Contributed the Pix character, Glue Boy's redesign, Bubbly, the Focus Room's side character, Quiker, and Mugh; also beta tested.
- [Master_64](https://gamebanana.com/members/2083941) — Suggested the Exit Sign idea.
- [Matiaszxxz](https://gamebanana.com/members/3991490) — Created Mr. Molar and posters.
- [MissingTextureMan101](https://gamebanana.com/members/1665049) — Provided the Baldi Dev API and Level Editor; also beta tested.
- [mystman12](https://gamebanana.com/members/1656615) — Voice actor of Baldi and Principal of the Thing.
- [OLI le Oil](https://gamebanana.com/members/2770527) — Suggested the Camera Stand character idea.
- [PixelGuy](https://gamebanana.com/members/1713226) — Key author and programmer/developer of the mod.
- [Playg4meyt](https://gamebanana.com/members/3372913) — Added new room variants, new posters, and a new wall texture.
- [PurpleTheGhostEnjoyer2023](https://gamebanana.com/members/2871891) — Contributed Glue Boy and new room layouts.
- [RandomMakesMods](https://gamebanana.com/members/3345942) — Served as a beta tester.
- [RexHax](https://gamebanana.com/members/1720065) — Provided Office Chair inspiration.
- [Sabeh](https://gamebanana.com/members/3984910) — Made many redesigns for items, room textures, etc.; provided Baldi voice acting.
- [saintza4](https://gamebanana.com/members/1657511) — Created the Baldi model in Anim8or.
- Samimod (Discord) — Contributed Faker, Cherry BSoda, Super Mystery Rooms, and more.
- [Stepan Sychev (Baldi)](https://gamebanana.com/members/1709519) — Created the new Pencil Boy visual.
- SunriseMan (Discord) — Provided voice acting for the female Focused Student.
- [TABS_Dash](https://gamebanana.com/members/3259767) — Improved the chocolate texture and contributed some posters.
- [ThadGuy9](https://gamebanana.com/members/3813004) — Created the incredible Baldi model for Blender (used by Sabeh).
- [The Enkoded](https://gamebanana.com/members/2326750) — Contributed the Magical Student.
- [TheCheeseGod](https://gamebanana.com/members/3574343) — Added Cheese-tle Man, helped make Mopliss, and added new Dr. Reflex room variants.
- [TheEmeraldLegendURL](https://gamebanana.com/members/1683199) — Created the Leapy character.
- [TXV123Ham](https://gamebanana.com/members/2446584) — Created Pran The Dancer and room layouts.
- [uncertain_luei](https://gamebanana.com/members/1670046) — Served as a beta tester.
- [ushla](https://gamebanana.com/members/2008801) — Made the Mopliss idea.
- [Valentinexus](https://gamebanana.com/members/2239600) — Created the new main menu.
- [Whiytelly Developer](https://gamebanana.com/members/2180503) — Contributed the Phawillow character and the Focus Room layout.
</details>

*Side Note: The Discord usernames may be outdated.*

**If you're willing to fork this project, ensure to include this list!**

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
