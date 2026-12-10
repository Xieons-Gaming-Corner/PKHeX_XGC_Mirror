# PKHeX — XGC Mirror

A community-maintained mirror of [PKHeX](https://github.com/kwsch/PKHeX), hosted by [Xieon’s Gaming Corner](https://github.com/Xieons-Gaming-Corner), with a quality-of-life addition: downloadable Windows builds produced through GitHub Actions.

All credit for PKHeX and its development belongs to the upstream developers and contributors. This mirror is independently maintained and is not an official PKHeX distribution.

## Download XGC Builds

You don’t need to compile PKHeX yourself to use an available XGC build.

### Download a saved build ZIP

Visit the [saved builds folder](https://github.com/Xieons-Gaming-Corner/PKHeX_XGC_Mirror/tree/master/github_actions_builds) and download an available ZIP.

1. Open the ZIP file’s page.
2. Select **Download raw** to download it.
3. Extract the archive into its own folder.
4. Launch `PKHeX.exe`.

The workflow keeps the newest two build ZIPs in `github_actions_builds/` on the branch used for the build. Older ZIPs are removed from that branch’s current file listing when a new build is saved.

Build filenames include the UTC build timestamp, workflow run number, attempt number, and source commit identifier.

> If the folder is not available yet, a build must finish successfully and save its ZIP before a repository download appears.

### Download from GitHub Actions

Builds are also uploaded as workflow artifacts:

1. Open [Build PKHeX (Manual)](https://github.com/Xieons-Gaming-Corner/PKHeX_XGC_Mirror/actions/workflows/build-exe.yml).
2. Select a successful workflow run.
3. Under **Artifacts**, download `PKHeX-win-x64-run<run number>`.
4. Extract the archive and launch `PKHeX.exe`.

Actions artifacts are retained for 14 days. The saved repository ZIPs follow the separate newest-two-builds policy described above.

## Requirements

- Windows x64.
- [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) for Windows x64.
- A decrypted Pokémon save file supported by PKHeX.

These builds are framework-dependent: the .NET runtime is not bundled. Install the Windows Desktop Runtime, not only the base .NET Runtime.

The downloadable package contains:

- `PKHeX.exe`
- `PKHeX.Core.dll`

Extract the entire archive before running the application.

## How XGC Builds Work

The included GitHub Actions workflow:

- Runs manually through **Run workflow**.
- Builds the selected branch using the .NET 10 SDK.
- Publishes a Windows x64 Release build.
- Uploads the packaged files as an Actions artifact.
- Saves a dated ZIP back to the selected branch.
- Keeps the new ZIP and the newest previous ZIP in the build folder.

A new upstream commit does not automatically produce an XGC build. Build availability depends on the mirror’s source state and when the workflow is run.

Repository maintainers with the necessary permissions can start a build from the [workflow page](https://github.com/Xieons-Gaming-Corner/PKHeX_XGC_Mirror/actions/workflows/build-exe.yml).

## XGC Builds vs. Official Releases

XGC builds are convenience builds from this mirror’s selected source revision. They are not official upstream releases and may contain changes that have not appeared in an official release.

A successful workflow means the build and packaging steps completed; it does not guarantee that every application feature has been tested.

For the upstream project, official release information, and documentation, visit:

- [PKHeX upstream repository](https://github.com/kwsch/PKHeX)
- [PKHeX on Project Pokémon](https://projectpokemon.org/pkhex/)

## Back Up Your Saves

Always keep an untouched backup before editing a save.

Do not use edited Pokémon to deceive other players or gain an unfair advantage in battles or trades. Follow the upstream project’s responsible-use guidance.

## Credits and License

PKHeX is developed by its upstream authors and contributors. XGC maintains this mirror and its convenience build workflow.

The upstream [license](LICENSE), attribution, and third-party notices continue to apply.

---

## Upstream Documentation

The original PKHeX README continues below.


PKHeX
=====
<div>
  <span>English</span> / <a href=".github/README-es.md">Español</a> / <a href=".github/README-fr.md">Français</a> / <a href=".github/README-de.md">Deutsch</a> / <a href=".github/README-it.md">Italiano</a> / <a href=".github/README-ja.md">日本語</a> / <a href=".github/README-ko.md">한국어</a> / <a href=".github/README-zh-Hans.md">简体中文</a> / <a href=".github/README-zh-Hant.md">繁體中文</a>
</div>

![License](https://img.shields.io/badge/License-GPLv3-blue.svg)

Pokémon core series save editor, programmed in [C#](https://en.wikipedia.org/wiki/C_Sharp_%28programming_language%29).

Supports the following files:
* Save files ("main", \*.sav, \*.dsv, \*.dat, \*.gci, \*.bin)
* GameCube Memory Card files (\*.raw, \*.bin) containing GC Pokémon savegames.
* Individual Pokémon entity files (.pk\*, \*.ck3, \*.xk3, \*.pb7, \*.sk2, \*.bk4, \*.rk4)
* Mystery Gift files (\*.pgt, \*.pcd, \*.pgf, .wc\*) including conversion to .pk\*
* Importing GO Park entities (\*.gp1) including conversion to .pb7
* Importing teams from Decrypted 3DS Battle Videos
* Transferring from one generation to another, converting formats along the way.

Data is displayed in a view which can be edited and saved.
The interface can be translated with resource/external text files so that different languages can be supported.

Pokémon Showdown sets and QR codes can be imported/exported to assist in sharing.

PKHeX expects save files that are not encrypted with console-specific keys. Use a savedata manager to import and export savedata from the console ([Checkpoint](https://github.com/FlagBrew/Checkpoint), save_manager, [JKSM](https://github.com/J-D-K/JKSM), or SaveDataFiler).

**We do not support or condone cheating at the expense of others. Do not use significantly hacked Pokémon in battle or in trades with those who are unaware hacked Pokémon are in use.**

## Screenshots

![Main Window](https://i.imgur.com/KA6UBqt.png)

## Building

PKHeX is a Windows Forms application which requires [.NET 10](https://dotnet.microsoft.com/download/dotnet/10.0).

The executable can be built with any compiler that supports C# 14.

### Build Configurations

Use the Debug or Release build configurations when building. There isn't any platform specific code to worry about!

## Dependencies

PKHeX's QR code generation code is taken from [QRCoder](https://github.com/codebude/QRCoder), which is licensed under [the MIT license](https://github.com/codebude/QRCoder/blob/master/LICENSE.txt).

PKHeX's shiny sprite collection is taken from [pokesprite](https://github.com/msikma/pokesprite), which is licensed under [the MIT license](https://github.com/msikma/pokesprite/blob/master/license.md).

PKHeX's Pokémon Legends: Arceus sprite collection is taken from the [National Pokédex - Icon Dex](https://www.deviantart.com/pikafan2000/art/National-Pokedex-Version-Delta-Icon-Dex-824897934) project and its abundance of collaborators and contributors.

### IDE

PKHeX can be opened with IDEs such as [Visual Studio](https://visualstudio.microsoft.com/downloads/) by opening the .sln or .csproj file.
