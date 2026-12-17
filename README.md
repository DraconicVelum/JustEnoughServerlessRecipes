<h1 align="center"><span style="color:#8000ff;">$\LARGE\color{green}{\textsf{Just Enough Serverless Recipes}}$</span></h1>

<p align="center"><a href="https://ko-fi.com/draconicvelum"> <img src="https://shields.io/badge/kofi-Buy_a_coffee-ff5f5f?logo=ko-fi&amp;type=patrons&amp;style=for-the-badge&amp;color=green&amp;logoColor=green" width="189" height="28"></a></p>

<p align="center">
<a href="https://github.com/DraconicVelum/JustEnoughServerlessRecipes/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/release/DraconicVelum/JustEnoughServerlessRecipes.svg?style=popout"></a>
<a href="https://github.com/DraconicVelum/JustEnoughServerlessRecipes/releases"><img alt="Total downloads" src="https://img.shields.io/github/downloads/DraconicVelum/JustEnoughServerlessRecipes/total.svg?style=popout"></a>
<a href="https://github.com/DraconicVelum/JustEnoughServerlessRecipes/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/DraconicVelum/JustEnoughServerlessRecipes.svg?style=popout"></a>
</p>

<p align="center">
<b><span style="color:#8000ff;">Just Enough Serverless Recipes</span></b> - 26.3 and 26.4 - restores JEI recipe transfer button on vanilla or lightly modded servers
that do <b>not</b> have JEI installed server-side.
<br>
<b><span style="color:#8000ff;">Just Enough Serverless Recipes</span></b> - from 1.21 to 26.2 - restores JEI recipes and recipe transfer on vanilla or lightly modded servers
that do <b>not</b> have JEI installed server-side.
</p>

---

## <span style="color:#8000ff;">$\large\color{green}{\textsf{How It Works}}$</span>
**Before 26.3:**

- In singleplayer, the mod reads recipes from the integrated server directly.
- In multiplayer, it uses a bundled vanilla fallback recipe dataset.
- For recipe transfer, it keeps JEI's button and uses vanilla container clicks.
- If a server already provides a recipe map, the mod stays out of the way.

**After 26.3:**

- Recipe transfer keeps the JEI button and uses vanilla container clicks.
- From v0.1.1.0, compatible trade recipes can fill the payments of an offer available in the open merchant menu. Click for one trade or Shift-click for the maximum complete trades.
- Optional fallbacks for JEI Trades, Just Enough Breeding and Just Enough Resources read locally installed data, without requiring a singleplayer cache.
- On 26.4, the Just Enough Breeding and Just Enough Resources fallbacks are disabled by default and not yet verified, because neither addon has a 26.4 version. They can be enabled in the config.

This keeps JEI usable without it being required on the server.

---

## <span style="color:#8000ff;">$\large\color{green}{\textsf{Requirements}}$</span>
- JEI is required on the client.

---

## <span style="color:#8000ff;">$\large\color{green}{\textsf{Installation}}$</span>
1. Choose the matching `Fabric` or `NeoForge` build.
2. Install the required loader for that build.
3. For Fabric, also install Fabric API.
4. Install the matching JEI build on the client.
5. Install `Just Enough Serverless Recipes` on the client.
6. Launch the game and enjoy.

---

## <span style="color:#8000ff;">$\large\color{green}{\textsf{Notes}}$</span>
- This is a client-side mod, the server does not need to install this mod, the server does not need to install JEI.
- The player needs JEI installed locally, because this is a JEI addon.
- Fallback data reflects locally installed resources. Server-only datapacks and changes are unavailable.

---

## <span style="color:#8000ff;">$\large\color{green}{\textsf{License}}$</span>
Licensed under [GPLv3.0](https://github.com/DraconicVelum/JustEnoughServerlessRecipes/blob/main/LICENSE).
