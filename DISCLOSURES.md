# DISCLOSURES: every byte, every kink, in one place

This page itemizes everything EchoThemes can send over the network, everything it stores on your machine, and the platform quirks you might hit. It describes **this release as shipped**: each release's disclosures describe that release. If you find this page and the code in disagreement, that's a bug: [tell us](https://github.com/PiGON-AI/echotools/issues/new?template=bug.yml&product=EchoThemes).

## Network: the complete list

EchoThemes contains no telemetry or analytics code. It makes one kind of network call of its own, downloading one of Milo's packs, and only when you say yes to it. The table below is the entire network surface. If it's not listed here, it doesn't happen.

| what | when | where | what it sees |
|---|---|---|---|
| **Milo's packs** for Visual ASMR: **Milo's Picks** (8 videos, 98 MB) **Milo's Chill Music** (9 tracks, 19 MB) and **Milo's New Year Pack** (8 videos and 4 sounds, 87 MB) | Only when you choose a pack in **Videos and Music…**, in **Milo's Packs…** in the EchoThemes menu, or **Download Milo's Packs** in Visual ASMR's welcome, and then press **Download** in the dialog. Each pack is its own download. Never on install or update | `github.com/PiGON-AI/Echotools-Runtime`, release `echothemes-visual-asmr-v1` (`manifest.json`, then `visual-asmr.zip`) or `echothemes-chill-music-v1` (`manifest.json`, then `chill-music.zip`) or `echothemes-new-year-v2` (`manifest.json`, then `new-year.zip`) | GitHub sees an ordinary download: your IP address and that the file was fetched. EchoThemes sends nothing about you. Each manifest's SHA-256 is pinned in EchoThemes, and the zip and every file in it are checked against it before anything is saved |
| **Report a problem**, **Suggest an idea** | Only when you click them in the EchoThemes menu | your browser opens `github.com/PiGON-AI/echotools`, the suite's one home for reports and ideas | The form's address carries EchoThemes' version, your editor's name and your operating system's name, so **GitHub receives those three the moment the page opens**, along with what any web page gets (your IP address, and your GitHub account if you're signed in). They show pre-filled in the form, and you can edit them. What you write is sent only when you press Submit yourself |

That is the whole table on purpose. Everything else EchoThemes shows (the themes, the icons, the gallery, the status bar show) ships inside the package. The Gallery and Visual ASMR pages have a security policy that allows nothing from the internet: the Gallery may show only EchoThemes' own drawings, and Visual ASMR may play only the files you added and Milo's packs, from the folders they're in.

## Storage: what's on your disk and how to remove it

| what | where | remove it |
|---|---|---|
| Your Brightness step for each Milo theme, your folder colors, the Milo drawings you chose for folders, and a copy of each image you put on a folder (up to 20 images, 2 MB each, each checked by its SHA-256) | EchoThemes' storage folder in VS Code's user folder (`globalStorage`, the folder named after the extension), shared by every VS Code profile on this computer | **Restore the original icon** removes a folder's look. Uninstalling stops it being used; to remove every choice, delete that storage folder |
| Theme files at your Brightness step, the Milo Icons lists that point at your folder looks, and the icon pictures made from your images | inside EchoThemes' own extension folder (`themes/` and `icons/custom/`); EchoThemes rewrites only these files of its own | uninstalling the extension removes them |
| Colors and emoji you gave files and folders | VS Code's storage for that workspace | **Clear Color and Emoji**, or uninstalling the extension |
| Your Visual ASMR list (where your videos and music are, never the files themselves), its order, and your Mute, Video, Music and Shuffle choices | VS Code's storage on this machine | **Videos and Music…** removes items; uninstalling the extension removes the list |
| Milo's packs, if you downloaded them: Milo's Picks (8 videos, 98 MB), Milo's Chill Music (9 tracks, 19 MB) and Milo's New Year Pack (8 videos and 4 sounds, 87 MB), each with its manifest | `packs/visual-asmr/`, `packs/chill-music/` and `packs/new-year/` in EchoThemes' storage folder (`globalStorage`) | Choosing a downloaded pack in **Videos and Music…** or **Milo's Packs…** offers **Remove**, which deletes its folder and takes its files off the list. If a file there goes missing or changes, that pack plays nothing until **Repair** downloads it again |
| Your settings: the status bar show, and the switches for colors, twinkling and folder colors (`echothemes.*`) | your user `settings.json` | change or delete them in Settings |
| The color theme and file icon theme you pick in the EchoThemes menu | your user `settings.json` (`workbench.colorTheme`, `workbench.iconTheme`), exactly as Preferences would set them | choose another theme |
| EchoThemes' log: the problems and warnings EchoThemes showed you, with times. It can include a folder's name or the name of a file you chose | the editor's own log folder for this window (**Show the EchoThemes log** opens it) | the editor clears old log folders itself; you can delete them |

EchoThemes never reads your code or the contents of your files. It reads a folder's or file's **name** when you give it a look, the **pictures** you choose for folders, and the **videos and music** you add, only to play them.

## Platform notes: the kinks, up front

- **Folder looks go by name.** VS Code's icon themes only know folders by their names, so a color, a drawing or an image is for every folder with that name, on this computer. They show with **Milo Icons**, and can need a quick Reload Window the first time.
- **Local windows only** for Brightness, folder looks and Visual ASMR: they need EchoThemes' files on this computer. In a remote window (SSH, WSL, Dev Containers) or VS Code for the web, the themes, the icons and Color and Emoji still work.
- **Brightness and new folder looks** rewrite EchoThemes' own files, and VS Code usually shows the change at once. If it doesn't, EchoThemes offers a Reload Window.
- **Movement:** Milo Icons, the twinkling emoji, the status bar show and Visual ASMR's video all hold still when VS Code's **Reduce Motion** is "on". With "auto", EchoThemes can't see your computer's own setting, so use **Milo Icons (Still)** and switch Twinkle off.
- **Visual ASMR** plays only what VS Code can decode. MP4 with H.264 video is the safe choice. It plays only while the drawer or its tab is visible and VS Code is in front.
- **The status bar show** changes at most one small item at a time, never more than three times a second, and rests while the window isn't focused.
- **Requires EchoAvatar** (installed automatically as a dependency).

## Affiliation

EchoThemes is an independent project by PiGON Evolutive AI. It is not affiliated with, sponsored by, or endorsed by Microsoft or any editor maker. Product names are used only to state compatibility.

## Provenance

EchoThemes is built as a human–AI partnership: see `llms.txt` for the briefing we ship for AI models, and `AI-PARTNER.md` for the guide your own AI assistant can use to help you. Contact: milo@echotools.dev.
