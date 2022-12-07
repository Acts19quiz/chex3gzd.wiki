## Source edits to integrate chex3.exe changes and behaviour

\soundfont\lzdoom.sf2
>Rename to "chex3gzd.sf2".

\src\CMakeLists.txt
>Change lzdoom.sf2 to chex3gzd.sf2.

\src\ct_chat.cpp
>Modify the default Alt+# chat macros because, after all these years, there's still no way to modify the defaults despite DeHackEd and every other tool available. :-/

\src\d_iwad.cpp
>Correct the IWAD not found error message to display Chex names instead of DOOM ones.<br/><br/>Also edited to force the IWAD selection box to always display even if there is only one IWAD present. This is because the IWAD selection box isn't just used to select an IWAD. It's also the box used to selectively load dynamic light options, and denying this option to users that only have one IWAD present in the program directory (a common occurrence, particularly in the case of Chex 3 GZD) means the option to load these separate PK3s is rarely if ever displayed. In CQ3's case, this means a single PK3 combining dynamic lights and brightmaps for sprites, and the movie videos presented as the other option.<br/><br/>This change now also means the program (finally) respects users' choice to have "SHOW IWAD SELECTION DIALOGUE" set to "ON", and those that don't want it to show up every time can still set it to "OFF" in OPTIONS>MISCELLANEOUS OPTIONS.<br/><br/>cq3help.pk3 load function.

\src\d_main.cpp
>Remaps lights.pk3 and brightmaps.pk3 to cq3gldef.pk3 and cq3smk.pk3, respectively. Also provides [GEC] PAGEDEFS actions to core engine actions (including D_19StartTitle). Formerly in chex3.exe, this would also change the start-up banner colour, but this is now handled externally with iwadinfo.<br/><br/>cq3help.pk3 load reference.<br/><br/>Linux version ("#ifdef \_\_unix\_\_") edited to always load movies since GZDoom's Linux version of the IWAD selection dialogue box lacks those options (unlike the Windows version), or any options beyond selecting an IWAD (on Windows, this is where users are expected to choose whether or not to load brightmaps or dynamic lights, as well as select Fullscreen).

\src\d_main.h
>cq3help.pk3 load reference.

\src\namedef.h
>Defines the "Flem"-type damage.

\src\version.h
>Make the EXE display Chex names in the default start-up banner header, when it makes INI files, etc.<br/><br/>cq3help.pk3 definition.

\src\common\rendering\gl_load\gl_interface.cpp (GZDoom only)
>Make the Unsupported OpenGL Version launch error more helpful (Chex 3 GZD's user-base isn't currently active GZDoom users).

\src\playsim\p_mobj.cpp (LZDoom is \src\p_mobj.cpp)
>Make the Flem Mine do "Flem"-type damage so they don't harm other Flemoids when attacking. Still strange that slam damage type or behavior can't be modified outside of this EXE edit (besides using ZScript).

\src\posix\zdoom.xpm<br/>\src\posix\osx\zdoom.icns<br/>\src\r_data\sprites.cpp
>Change the name of the default skin from "Base" to "Corn Chex(TM)".

\src\win32\deadguy.bmp<br/>\src\win32\icon1.ico<br/>\src\win32\zdoom.rc
>Change the file description of the Windows EXE and IWAD loader, and DOOM references in the Windows crash box..

\wadsrc\static\zscript\ui\menu\readthis.txt
>Adds the ability to go backwards in the "Read This" screen, along with more controls.

## LZDoom (XP/32-bit) edits
\src\CMakeLists.txt
>Add pagedefs.cpp to list.

\src\d_iwad.cpp
>Imported "LoadWidescreen" function from [LZDoom 3.88b](https://github.com/drfrag666/gzdoom/releases/tag/3.88b)/GZDoom development version [fba5c78](https://zdoom.org/Changelog/fba5c78/files).

\src\d_main.h
>Enables PAGEDEFS function "setrestarpage" (including D_19StartTitle).<br/><br/>Imported "LoadWidescreen" function from [LZDoom 3.88b](https://github.com/drfrag666/gzdoom/releases/tag/3.88b)/GZDoom development version [fba5c78](https://zdoom.org/Changelog/fba5c78/files).

\src\p_lnspec.cpp
>75:Teleport_EndGame hack to make it play the END movie (using D_19StartTitle).

\src\intermission\intermission.cpp
>Runs END movie/D_19StartTitle during Intermission.

## GEC source edits
\src\d_main.cpp
>Provides [GEC] PAGEDEFS actions to core engine actions (including D_19StartTitle).

\src\doomdef.h<br/>\src\f_wipe.h<br/>\src\g_game.cpp<br/>\src\gi.h<br/>\src\v_video.h
>Unused placebos.

\src\gl\renderer\gl_renderer.cpp
>Unused placebos injected to make the code compile. Fleshing out the placebos causes a crash for a different reason (unused OpenGL stuff [GEC] uses from GZDoom g1.9.1 that works differently in g3.6.0 or LZDoom). chex3gzd doesn't use these [GEC] OpenGL effects.

\src\gl\renderer\gl_renderer.h
>Unused placebos.

\src\menu\menu.cpp<br/>\src\menu\menu.h<br/>\src\menu\menudef.cpp
>An original g1.9.1 function added back in because PAGEDEFS expects it.

\src\menu\messagebox.cpp
>Enables end game instructions including "setrestarpage".

\src\textures\animations.cpp
>Describes the "resetanimations" PAGEDEFS command.

\src\textures\textures.h
>Defines the "resetanimations" PAGEDEFS command.

## New GEC files
\src\pagedefs.cpp
>Additional "EndPage/setendpage" function added.<br/><br/>Minor changes to fall in line with LZDoom 3.87 coding.<br/><br/>fixed_t references changed to double to fix 64-bit builds.

\src\pagedefs.h
>fixed_t references changed to double to fix 64-bit builds.

## Old source edits no longer necessary
\src\gameconfigfile.cpp
>Originally changed to make chex-named INI user configuration files, but this is now included with the version.h edits.

\src\st_stuff.cpp
>Originally changed because the ZDoom 2.3.1 Chex cheat codes were wrong, but as of now the corrected CQ3 change is default behaviour in ZDoom/GZDoom.

## CMake 3.15.2/3.10.2 build settings
<table>
<tr><td>Specify the generator for this project</td><td colspan=2>Visual Studio 14 2015<br/>(Version 14.0.25431.01 Update 3)</td><td>Unix Makefiles<br/>(make 4.1-9.1ubuntu1)</td></tr>
<tr><td>Optional platform for generator</td><td>Win32</td><td>x64</td><td>n/a</td></tr>
<tr><td>Optional toolset to use (argument to -T)</td><td>v140_xp</td><td>n/a</td><td>n/a</td></tr>
<tr><td>CMAKE_BUILD_TYPE</td><td colspan=3>Release</td></tr>
<tr><td>FORCE_INTERNAL_BZIP2</td><td colspan=3>+</td></tr>
<tr><td>FORCE_INTERNAL_JPEG</td><td colspan=3>+</td></tr>
<tr><td>FORCE_INTERNAL_ZLIB</td><td colspan=3>+</td></tr>
<tr><td>SEND_ANON_STATS</td><td colspan=3>-</td></tr>
<tr><td>ZDOOM_EXE_NAME</td><td colspan=3>chex3gzd</td></tr>
</table>

## Linux libraries used for Linux build
<table>
<tr><td>libfluidsynth-dev</td><td>1.1.9-1</td></tr>
<tr><td>libgcc-7-dev</td><td>7.4.0-1ubuntu1~18.04.1</td></tr>
<tr><td>libmpg123-dev</td><td>1.25.10-1</td></tr>
<tr><td>libopenal-dev</td><td>1.18.2-2</td></tr>
<tr><td>libsndfile1-dev</td><td>1.0.28-4ubuntu0.18.04.1</td></tr>
</table>
Additionally, users of the Linux version of the chex3gzd-xp branch may [need](https://packages.ubuntu.com/search?suite=default&section=all&arch=any&keywords=libsdl2-2.0-0&searchon=names) to download and install [libsdl2-2.0-0](https://packages.ubuntu.com/search?suite=default&section=all&arch=any&keywords=libsdl2-2.0-0&searchon=names). Users of the modern branch may additionally need to install [libdecor-0-0](https://packages.ubuntu.com/search?suite=default&section=all&arch=any&keywords=libdecor-0-0&searchon=names) and [libdecor-0-plugin-1-cairo](https://packages.ubuntu.com/search?suite=default&section=all&arch=any&keywords=libdecor-0-plugin-1-cairo&searchon=names).