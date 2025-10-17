# Technical Help

## The display doesn't look smooth and interpolated like in the trailer video! How can I get it to look like that?

First, you need to make sure you're using OpenGL rendering. You can do that either by selecting that option after starting chex3gzd.exe, or by going into the in-game menu, selecting OPTIONS>CHANGE RENDERING OUTPUT>HARDWARE ACCELERATION, then selecting OPENGL-ACCELERATED or Vulkan. You'll need to restart Chex Quest 3 for this change to take effect. Keep in mind that if your computer is ancient or doesn't support OpenGL version 3.3 (the primary release) or OpenGL version 2.0 (the Windows XP/32-bit release, a.k.a. the chex3gzd-xp branch), this will fail, and you'll be forced back to the SOFTWARE RENDERER.

After restarting Chex Quest 3, go to OPTIONS>DISPLAY OPTIONS>OPENGL RENDERER>TEXTURE OPTIONS (on the primary GZDoom branch, it's just the first two steps), and set TEXTURE FILTER MODE to TRILINEAR (or NONE if you're trying to remove the blur and make the pixels sharper, cleaner and clearer!).

Optionally, you can also go to OPTIONS>DISPLAY OPTIONS>OPENGL RENDERER, and set SECTOR LIGHT MODE to DARK to complete the look.

## Is the TRILINEAR filter really that bad? Is there anything I can do to improve it?

By itself, group testing has found that many players find that it blurs things more than smooths them out, and prefer no texture filtering (see [Doomworld](https://www.doomworld.com/forum/topic/141224-source-ports-personal-deal-breakers/?tab=comments#comment-2726984) and [Doomer Boards](https://doomer.boards.net/thread/3253/romero-plays-texture-filtering-turned) for community input). However, _**yes**_, there is absolutely a way to make it work and provide a super-smooth display similar to programs like Snes9x.

The problem comes from the fact that the TRILINEAR (and LINEAR and BILINEAR) texture filters by themselves just blur and smear the display more than do anything constructive. So we need to tweak the display options some more to get some use out of TEXTURE FILTER.

Change the HIGH QUALITY RESIZE MODE from OFF to one of the other options. xBRZ seems to provide the best results. Then change the HIGH QUALITY RESIZE MULTIPLIER from OFF to a number. Anything larger than 4x starts to provide diminishing returns (but can still help on certain detailed close-ups). If you're using Zandronum, the HIGH QUALITY RESIZE MODE equivalent is Scale4x, then you switch RESIZE TEXTURES to ON.

Here are some comparisons:

![Texture_Filter_None_High_Quality_Off](https://user-images.githubusercontent.com/63941237/215593078-7d0bb693-754e-407d-8ae6-8f147fc28639.png)

The image looks clean and sharp.

![Texture_Filter_Trilinear_High_Quality_Off](https://user-images.githubusercontent.com/63941237/215593129-fe4bb6f5-d8f0-457e-b97c-b72bc994521d.png)

TEXTURE FILTER set to TRILINEAR with no high-quality scaling. The idea behind a Bilinear or Trilinear filter is to smooth out jagged pixel edges to make it look less blocky. The problem is, by itself, it doesn't do a good job of it. Look at the diagonal door beam in the lower-right corner. You can still distinctly see the individual pixels. All the filter by itself accomplishes is making things look blurry and foggy, arguably worse than no filtering at all.

![Texture_Filter_None_High_Quality_xBRZ](https://user-images.githubusercontent.com/63941237/215593256-732affc3-8010-4143-8271-1bce6150cfb1.png)

Texture Filtering is still off, but the high-quality resize scaler is on. The pixels are smoothed out a lot more now. This is what the Trilinear filter was _trying_ to do.

![Texture_Filter_Trilinear_High_Quality_xBRZ](https://user-images.githubusercontent.com/63941237/215593293-bc5d7463-05b4-44c9-a220-f64963cb6383.png)

Now the Trilinear filter is used in conjunction with the high-quality scalers. It's a tad blurrier than TEXTURE FILTER turned off, but it's _**significantly**_ less smeared than TEXTURE FILTER set to TRILINEAR without any high-quality scaling options. Comparing to the third screenshot, you can see that it now accomplishes its intended function of smoothing out jagged pixel edges without making things _too_ blurry.

The only caveat with this is that it will markedly increase video memory usage, so if you have a slower computer, this might make Chex 3 GZD run slower than desired. Also note that none of this works with Odamex, ZDaemom, or other similar source ports in case you're playing Chex Quest with them.

Finally, do note that while the high-quality scaler enables the Trilinear filter or another Texture Filter to smooth out jagged edges while not being _too_ blurry, no amount of upscaling (including 6x) will be able to remove all of the smears and blurs, particularly from highly-detailed objects viewed from afar. Note the corridor to the door at the screen's centre. The black molding line disappears completely. It hardly looks like it could be the same texture. The wall under the watchtower also got a bad angle.

![Trilinear distance](https://github.com/Acts19quiz/chex3gzd/assets/63941237/e356b0b5-d8ba-4234-8735-b115b18fa3cb)
![None distance](https://github.com/Acts19quiz/chex3gzd/assets/63941237/1b4f9377-a19d-44fa-b5e1-ca2704569c1c)

## What other DOOM source ports can I use besides chex3gzd.exe?

You don't have to use the included engine (chex3gzd.exe) if you don't want to. Though the expanded help (F1), videos, and teaser demos won't work, there are alternate engines you can download separately and play Chex Quest 3 v2.x (chex3gzd.ipk3) with (this is also not an exhaustive list):

* [ZDoom](https://zdoom.org/downloads) (minimum version 2.8.0)
* [LZDoom](https://github.com/drfrag666/lzdoom/releases) (minimum version 3.88b)
* [GZDoom](https://zdoom.org/downloads)
  * 1.7.0 is the minimum version that will run chex3gzd.ipk3, but the dynamic lights won't render correctly on 3D sectors up through g2.2.0.
  * g2.3.0 though g2.4.0 is the sweet spot for older GZDoom.
  * Any versions after g3.1.0 but before g4.8.0 are incompatible.
    * Also, g3.0.0 through g3.3.2 is actually worse than g2.2.0 and below due to all dynamic lights being rendered the wrong size.
  * g4.8.0 and later should be fine, provided your computer can run it.
* [Zandronum](https://zandronum.com/) (minimum version 3.0)
* [Q-Zandronum](https://qzandronum.com/)
* QZDoom (not a recommended user engine since it is mostly experimental developer tests)
  * [2.0.0](https://zdoom.org/files/qzdoom/bin/) is the **_maximum_** version for the older regular releases.
  * [g4.5pre-959](https://devbuilds.drdteam.org/qzdoom/) or later is required for the modern test releases.

## Help! chex3gzd.ipk3 acts like DOOM when I play with Zandronum, Flemoids drop ammo, etc.

Chex Quest 3 v2.0/chex3gzd.ipk3 has been extensively tested, and these behaviours aren't inherent to it—i.e., this isn't a chex3gzd bug, but a user configuration error.

The reason this happens with Zandronum (and original ZDoom) is because these slightly older ZDoom derivatives don't yet recognize and search for fully custom IWADs with the .ipk3 file extension. They have zero trouble playing the files, they just don't know to look for them. If you try to drag chex3gzd.ipk3 onto zandronum.exe, what it will do is apply it as a PWAD to an IWAD in your DOOM directory. Thus, you're actually not playing Chex Quest at all! Zandronum is applying chex3gzd.ipk3 as a PWAD to your DOOM2.WAD because that's what it thinks you told it to do.

Modern GZDoom doesn't have this issue because it recognizes custom IPK3s and iwadinfo lumps.

To prevent this from happening, either use [ZDL](https://zdoom.org/wiki/ZDL) to setup a custom game with chex3gzd.ikp3 as the "IWAD" and Zandronum as the "Source port", or use a .bat file in the Zandronum directory with "zandronum -iwad chex3gzd[version#].ipk3" as the contents. This shouldn't be an issue with online play since IDE or Doomseeker should automatically look for and use the correct WADs.

## I thought Chex 3 GZD was compatible with Windows XP. It crashes when I start it ("chex3gzd.exe is not a valid Win32 application."). What gives?

You likely downloaded the primary version of Chex 3 GZD. You need to download the Windows XP/32-bit version, a.k.a. the chex3gzd-xp branch. The application should be "chex3gzd-xp.exe".

## I don't have Windows XP or a 32-bit computer, but I still can't run the standard version of Chex 3 GZD. Will the Windows XP branch (chex3gzd-xp) help me?

Maybe! You'll never know until you try. That version is also helpful for 64-bit computers, including non-Windows ones, that have trouble with modern GZDoom's surprisingly-high system requirements if you're expecting 'engine to run that old game from the 90s'. chex3gzd-xp is helpful in these situations:

* Windows XP
* Computers with an OpenGL version of less than 3.3 (chex3gzd will tell you if this is the reason)
* Any 32-bit computer
* Mac OS X 10.9 (Mavericks) to 10.11 (El Capitan)
* Possibly older Linux OSs (it's hard to pin down numbers since the bottleneck is what versions of certain libs you can install)

While it _is_ the XP/32-bit branch in that the mainline GZDoom branch has no 32-bit support, 64-bit builds of the XP/32-bit branch are also available for those situations where it can help on older and less-power 64-bit PCs. It's called the 32-bit branch because it's the only way to get a 32-bit version of Chex 3 GZD, and Windows XP support is 32-bit only.

## What's compatible between the Windows XP branch (chex3gzd-xp) and the main branch (chex3gzd)?

* The Chex Quest game files, of course, including Chex Quest 1 (chex.wad), Chex Quest 2 (CHEX2.WAD), Chex Quest 3 v1 (chex3.wad), Chex Quest 3 v2 (chex3gzd.ipk3), and most other game files like the extra skins (cq3skins.wad).
* DEMOs [recorded](https://zdoom.org/wiki/Command_line_parameters#Loading_options) from one to the other are _currently_ cross-compatible, though [this can't be guaranteed in the future](https://zdoom.org/wiki/Demo) if the main branch develops beyond its current version.
* User configuration files ("chex3gzd-xp-[name].ini") from the XP/32-bit branch (chex3gzd-xp) can be imported to the main branch, though you'll have to rename the file to "chex3gzd.ini" and place it where GZDoom typically looks for INI files (on Windows, "%USERPROFILE%\Saved Games\Chex(TM) Quest 3"; on Mac, "\~/Library/Preferences/"; on Linux, "\~/.config/chex3gzd/").

What _isn't_ compatible between the two:

* Save data, i.e. auto##.zds and save##.zds.
* The movie files, cq3smk.pk3 and cq3smk-xp.pk3. Those are exclusively for main/chex3gzd and chex3gzd-xp, respectively.
* User configuration files from the main branch don't work with the XP/32-bit branch (chex3gzd-xp).
* Peer-to-peer multiplayer games will de-sync.

# More-detailed Questions and Answers

## Why on Earth is the GZDoom requirement for modern versions (4.8.0) so high!? Chex Quest isn't supposed to be that complicated.

Surprisingly, this actually has little to do with g4.8.0's introduction of Smacker video playback—I had already jury-rigged my own fork of LZDoom 3.87c that accomplished this feat. The problems go deeper than this.

This actually stems from a bug _either_ in the way GZDoom interprets resources from the WidePix project (game_widescreen_gfx.pk3) _or_ within how that PK3 is constructed. WidePix, as of GZDoom 4.7.1, includes Chex Quest widescreen graphics, and by default these are loaded when a Chex Quest IWAD (like this one, or chex.wad/chex3.wad) is used. Versions of some of WidePix's widescreen Chex Quest backgrounds with important updates are included within chex3gzd.ipk3. Most of them work without issue, but issues arise with two specific files: CREDIT (what you see when you beat the first episode, or "Rescue on Bazoik") and HELP1 (accessed by pressing F1).

The specific bug is that those two files can't be replaced. No matter where you put those two files in your new Chex IWAD, GZDoom will always substitute the originals in game_widescreen_gfx.pk3 for them. It's notable that these are the only two files located in the "filter/chex" directory as opposed to "filter/chex.chex1" or "filter/chex.chex3". This was done probably to save a few kilobytes and prevent duplicate files, but it does create the described issue. It's very much worth noting that this bug doesn't occur with the files in the latter two directories. Those accept replacement graphics (as they should).

The end result of this bug is that, since I can't _replace_ those two widescreen graphics like I need to, their load has to be prevented via some other means. The "LoadWidescreen" IWADINFO property does exactly that, but it wasn't introduced until GZDoom g4.8.0 (or g4.8pre-71). This means any version of GZDoom that supports IWADINFO crashes if it's earlier than g4.8.0—i.e., g3.2.0 to g4.7.1. This also means LZDoom must be 3.88b. ZDoom is unaffected, as is Zandronum, and any version of GZDoom lacking IWADINFO support (g1.7.0-g3.1.0). All provided executables for Chex 3 GZD also work (including the LZDoom-based chex3gzd-xp branch since I backported necessary features from LZDoom 3.88b to 3.87c).

[The bug was briefly explored](https://forum.zdoom.org/viewtopic.php?f=46&t=67843&start=360#p1204983), but no conclusion or explanation for this phenomenon was reached. A quick fix for this bug would be to move CREDIT and HELP1 from their current location in game_widescreen_gfx.pk3 to duplicates in "filter/chex.chex1" and "filter/chex.chex3". However, a deeper dive into why GZDoom behaves like this and doesn't allow replacements for the generic Chex directory would be a more constructive investigation.

The short answer is that if WidePix worked correctly and "LoadWidescreen" wasn't necessary, GZDoom g4.4.0 would be the benchmark; and if widescreen graphics support wasn't needed at all, g3.8.0 would be the benchmark (g3.0.0-3.1.0 would work, but have a lighting effects rendering bug).

## Why fork both LZDoom and GZDoom if GZDoom g4.8.0 can already play the Smacker videos from the Chex Quest CD? What's the point of doing this if GZDoom can now already play videos?

This has to do with the gestation of Chex Quest 3 v2.0. When Chex Quest HD was still being hyped and developed during 2019, the possibility of updating Chex Quest 3 with integrated movie playback while playing the game was explored. At that time, GZDoom still couldn't play videos. The last time ZDoom could was way back when in the 2.1.7 days. Even then, the video playback was broken and only worked on Windows, leaving Linux and Mac OS X users out. The feature was discarded due to being broken, a lack of updates to it, and a lack of demand. Had I known what would happen three years later, I would have saved myself the trouble, but alas. With no reason to assume video playback would be re-instated in GZDoom three years later, I began exploring ways to make a custom version of ZDoom/GZDoom that could have this integrated movie playback.

After extensive research and the help of Erick194 and Gerardo194 of Team [GEC], this was achieved on a fork of LZDoom. LZDoom was chosen because the idea was for the included front end with CQ3-specific features to run on as many computers as possible, including older ones that didn't support OpenGL 3.x (or lacked OpenGL entirely). The latest Chex Quest 3 version doesn't use advanced GZDoom rendering features demanding newer OpenGL outside of standard dynamic lights and brightmaps, so there would be little to no benefit using OpenGL 3.

Standard ZDoom practice has been to maintain support for older systems only for as long as it doesn't impact performance or compatibility on newer ones. Newer GZDoom features aren't needed, and the only requirement here is that it runs Chex Quest 3 v2 effectively, fully and error free, not run the latest and flashiest DOOM mods. Therefore, there would be no benefit to discarding support for older systems (e.g., OpenGL 2, Windows XP) when newer features aren't even used, i.e. a trade-off for nothing in return.

The release of GZDoom g4.8.0 changed that. Featuring a modernized video player ([GEC] Master Edition was forked from GZDoom 1.9.1), it became an obvious choice. However, since the work was already put into the customized movie-playing version of LZDoom, I couldn't let it go to waste. So the decision was made to rebrand it as a special branch of Chex 3 GZD made specifically for older computers. Specifically, Windows XP, Mac OS X 10.9 Mavericks (the main branch needs at least OS X 10.12 Sierra), and any other 32-bit computers, including Linux. It's also helpful for computers with really old hardware, like OpenGL 2 or even no OpenGL at all.

Besides all of this is the fact that Chex Quest 3 needed a renovation anyway, with various bugs, issues, and breakages caused by ZDoom/GZDoom updates.

## What issues are there stemming from this change using GZDoom g4.8.0 (and later)?

To maintain potential commercial viability, it was deemed that a GPL v3 source port would be needed. That eliminated original ZDoom, and any GZDoom older than g3.0.0. Furthermore, versions between g3.0.0 and g3.3.2 have a bad glitch in the dynamic light generation that causes them to appear inordinately small. g3.4.0 or later would be required (LZDoom is forked from GZDoom g3.3.2, but fixes the dynamic lights issue).

Another cause for hesitation using g3.7.0 (or later) is a still-unexplained glitch that causes crashes when saving within CQ3 E3M2 and E3M4. This is particularly troublesome since the vast majority of users will have "AUTOSAVE" enabled by default, which will cause a crash as soon as entering these levels through normal means (like the previous levels). The levels can otherwise be played through normally if AUTOSAVE is disabled and players never save in these maps (or enter directly with ZDL, the "-map" command line parameter, or the "map E3M#" console command). This crash happens in GZDoom versions past g3.6.0, the original chex3.wad, and testing has indicated the new chex3gzd.ipk3 as well.

The crashes only occur on certain older and/or weaker hardware, like integrated graphics chips otherwise compatible with OpenGL 2.x. High-power discrete graphics cards running OpenGL 4.x seem unaffected. Postmortem console debugging has suggested some sort of fault loading DECORATE objects unique to those maps, specifically the E3M2 PropModelRocket and E3M4 pine tree (PropStalagtite). There's nothing in the DECORATE of those objects unique compared to others, so why they would fail to load properly is a mystery.

For compatibility across as many systems as possible, again I defer to the newest working version. No features unique to g3.7.0 and later are used for Chex Quest 3 v2.0's level or character design (and the few features used for programming reasons are backported to Chex 3 GZD). In fact, while it uses advanced GZDoom features like dynamic lighting, they're not required, and it will work on anything as old as classic ZDoom 2.8.0 and Zandronum 3.0.

## There's a blank "dbigfont" lump in the filter folder of chex3gzd.ipk3. Is this an oversight?

No. It's very much deliberate! Most oddities like this found within Chex Quest 3 v2 have an esoteric reasoning behind their inclusion and/or necessity—like this one. In this case, it's me duct taping a hole between GZDoom and Zandronum compatibility introduced by changes GZDoom made and features it removed.

Between version g3.7.2 and g3.8.0 of GZDoom, it changed the way large custom fonts are handled. In g3.7.2, a binary "dbigfont" lump was used, which was created with an old tool called "[imagetool](https://zdoom.org/wiki/ImageTool)". It's simple to work with, but limited to a few select characters. g3.8.0 introduced Unicode font support, where instead of a single binary lump, each individual font character was read from a lump whose name is that character's Unicode hexadecimal number. [Here is a partial list of these hexadecimal values.](https://www.compart.com/en/unicode/html) E.g., "@" is "003B.lmp". This also expanded the character set to the entire Unicode set. This is very important for supporting specialized characters in other languages, including non-Latin-based ones. I consider this important for Chex Quest 3.

More importantly for Chex Quest 3, though, is how GZDoom interprets the presence of both "dbigfont.lmp" and Unicode character lumps. If both are present, GZDoom will always ignore the Unicode lumps and default to "dbigfont.lmp". This is unintended behaviour in newer GZDoom since we definitely want the extra Unicode characters. However, older ZDoom and GZDoom, and LZDoom and Zandronum, can't use the Unicode lumps, and absolutely need "dbigfont". In other words, we need both present, and some method to make both work together in the same IWAD.

Here we get to the removed features part of this. GZDoom g3.8.0 introduced a very useful IWADINFO property called "NoBigFont" that specifically excludes "dbigfont" from GZDoom's lump loading, allowing the Unicode lumps to be used while still preserving "dbigfont" for older GZDoom, Zandronum, etc. This feature is very useful for modders making custom IWADs compatible across multiple DOOM source ports. However, this feature (along with the similar "NoTextcolor" made specifically for CQ3) was removed in GZDoom g4.1.0. While "NoTextcolor" is at least acknowledged as having existed in the past, [GZDoom never acknoeldged "NoBigFont" even existed](https://zdoom.org/wiki/IWADINFO). Both were replaced with the more-flexible "DeleteLumps", which can be used to selectively ignore any lump, including "dbigfont". This is good so far.

Unfortunately, LZDoom (a popular GZDoom fork for older, low-spec computers) never got the "DeleteLumps" keyword. This means we need a workaround for LZDoom that lets the Unicode lumps override "dbigfont". We already know if GZDoom encounters a "dbigfont" lump, it will load it and immediately stop looking for Unicode lumps. **_However_**, if we deliberately feed it a buggy "dbigfont", it will consider it glitched and resume looking for substitutes: our Unicode lumps. **_And_**, if we use IWADINFO to filter it so only engines that support IWADINFO read it, we prevent ZDoom, Zandronum, etc. from loading our bugged "dbigfont" so they only load the good one in the base of chex3gzd.ipk3.

This isn't ideal by any means. If Zandronum ever introduces IWADINFO support without Unicode font graphic support, we're in trouble. We would then need to use "DeleteLumps", accept that LZDoom 3.88b wont' be compatible, and... hope that Zandronum also gets "DeleteLumps" as an IWADINFO keyword. If not, we're in super trouble. For now, though, this is the best we can do.

Other oddities like this one can be attributed to these things:

* Trying to maintain cross-compatibility between modern GZDoom and older ZDoom/GZDoom/LZDoom/Zandronum
* Correcting an oversight with the original Chex Quest 3
* Correcting an oversight with the way GZDoom interprets Chex Quest things
* Removed GZDoom features
  * "NoBigFont" was replaced by the superior "DeleteLumps" keyword. However, it wasn't merely deprecated, but removed entirely. Both could have been kept as is the case with most improved GZDoom functions and deprecating. The end result is that LZDoom never picked up "NoBigFont" because it was already removed from the upstream GZDoom by the time it was created, yet it never got "DeleteLumps" backported. LZDoom having either of those functions would have solved the "dbigfont" issue.
* GZDoom bugs

## I just looked deep into the code of the chex3gzd-xp branch ("chex3gzd_3.87c") and saw a duplicate D_StartTitle call named D_19StartTitle. Why do that?

This is due to a quirk of the renderer timer. Ideally, this would not be necessary. PAGEDEFS allows one to set both a start page from program execution, as well as a second page that is automatically went to on any event that quits a game without exiting the program (like F7). In cq3smk-xp.pk3, the former is of course the intro movie page, while the end movie page was originally meant to be the latter. This is a convenient setup that would in theory not require a hack like this.

The problem is the end movie needs to be called after single player completions of E1M5, and for whatever reason the renderer timer runs PAGEDEFS at a slightly slower speed if it's called from within a level rather than a gameplay-exiting event like F7. This causes the audio and video to go out of sync, necessitating 'speeding up' the end video animation sequence by decreasing the number of tics each frame runs for. Thus the need to have a version of D_StartTitle in the code that calls a specific PAGEDEFS page (in this case, one defined by a new PAGEDEFS property added by me, "setendpage"), a new one called specifically by the level ending event and not just any gameplay ending event (the generic gameplay ending page is now just the title screen).

A side benefit of this is it allows E1M5 exits to call the end video, while F7 calls the generic video wipe (or none if that's what users have set) to title start.

# Licensing and Naming

## Can I fork and use Chex 3 GZD for a project of mine?

Chex 3 GZD inherits the GPL v3 of GZDoom, so you're free to fork and incorporate its code into your own project if desired, including commercial use (with some extra steps, like not using zd_extra.pk3 or game_support.pk3, and you should probably use your own program icons). You should also rename anything related to "Chex" since it's not suitable to use commercially by anyone other than General Mills.

The data files (including files with .ipk3, .pk3, and .wad extension), though, are a different matter. There are many different authors who contributed to them, and Chex is also a General Mills brand and trademark. You may not use or sale those for commercial use.  If you just want to modify the data files for your own use or mod, you should be good to do that. See [Creative Commons — Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/) for details.

## Wait, is this named Chex Quest 3 or Chex 3 GZD?

Chex Quest 3 refers both to the game as a whole as well as the core IWAD. Chex 3 GZD is the name specifically for the engine (chex3gzd.exe and chex3gzd-xp.exe).