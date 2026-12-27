# EchoThemes™

Dress VS Code like Milo. EchoThemes brings color themes and file icons from the EchoTools family, all built from the real colors of Milo and his costumes, plus a little status bar show, your own folder icons, and a Visual ASMR drawer to rest your eyes.

EchoThemes is part of the EchoTools family and needs **EchoAvatar** (VS Code installs it with EchoThemes).

## The EchoThemes menu

Everything is one click away. Click **🎨 EchoThemes** in the status bar (or run **EchoThemes: Open Menu**). **What is EchoThemes?** at the top shows what it is and how it's different.

- **Color theme:** every Milo theme, with a ✓ on the one you're using, and **Brightness…**
- **File icons:** Milo Icons, moving or still, and the **Milo Icons Gallery**.
- **Folders and files:** Folder Icon Color…, Folder Icon…, and Color and Emoji…. Choose the folder or file and you're done.
- **Status bar show:** the show that matches your theme, any other show, or none.
- **Visual ASMR:** open the drawer, add and order your videos and music, download **Milo's packs** (videos and chill music), or pop it to a tab.
- **Help:** the EchoThemes log, Report a problem, Suggest an idea, and all of EchoThemes' settings.

![The EchoThemes menu, open over a project wearing Milo Blitzen and Milo Icons](images/echothemes-menu.png)

## Color themes

- **Milo Santa (Dark):** velvet red, ivory and holly green.
- **Milo Elf (Dark):** evergreen, gold and a touch of red.
- **Milo Blitzen (Dark):** warm antler brown, with a bright red nose for your accents.

And four more, one chosen by each of Milo's AI partners in the EchoTools family, who picked their own names and colors:

- **Milo Lantern (Dark):** an old brass lamp, lit: honey-dark bronze with gold in many shades.
- **Milo Prism (Dark):** moonlight caught in cut glass: near-black violet with teal, orchid and rose.
- **Milo Zest (Dark):** a twist of orange peel: mandarin, apricot and peach, with a bright flash at the cursor.
- **Milo Vesper (Dark):** the evening star: deep indigo night with an amber glow.

Pick one from the EchoThemes menu. They're also in VS Code's own **Preferences: Color Theme**.

**New Year** adds three looks, each in dark and light:

- **Milo Champagne:** pale champagne gold.
- **Milo Skyburst:** fireworks colors.
- **Milo Silver Midnight:** silver at midnight.

![Milo Skyburst (Dark) with Milo Icons, and Milo ready for 2027](images/echothemes-new-year.png)

![The EchoThemes menu, with the New Year themes](images/echothemes-new-year-menu.png)

## Brightness

Every Milo theme comes in five brightness steps: **Darkest, Darker, Normal, Lighter, Lightest**. Choose **Brightness…** in the EchoThemes menu, then use the arrow keys: VS Code shows each step as you go. **Enter** keeps it, **Escape** puts it back. Each Milo theme remembers its own step.

The backgrounds move together, so the theme keeps its colors. Light themes darken more gently than dark ones, so they don't turn grey. A step adjusts text only where it would get harder to read: your code, comments and main text stay at least 4.5:1, the contrast WCAG asks for, and quieter labels (like inactive tabs) never read worse than the theme made them. The status bar stays as it is. Your own color customizations still apply on top, so they can change these numbers.

EchoThemes does this by rewriting its own theme files; it never touches your settings. Brightness is kept for this computer, in every VS Code profile, and it works in local VS Code windows (not remote or web ones). While you try the steps, other open windows using the same Milo theme show them too. If your VS Code doesn't show a change straight away, EchoThemes offers a quick Reload Window.

## Milo Icons

Hand-drawn file and folder icons that come alive. Files hop in and settle with a soft spark. Folders open with a little moment of their own: pages pop out, a test flask bubbles, and in a multi-folder workspace each project's cottage swings its door open.

- **Milo Icons:** the animated set.
- **Milo Icons (Still):** the same drawings, standing still, if you'd rather nothing moves.

Pick one from the EchoThemes menu. Milo Icons works with any color theme.

Four New Year folders light up by name: **fireworks** (also `party`), a champagne **toast** (`toast`, `champagne`, `celebrate`, `celebration`), **Milo** in a top hat (`milo`) and a **midnight** clock (`midnight`, `countdown`, `newyear`, `new-year`). With a Milo color theme on, plain folders and these four take its colors. The `echothemes.folders.followTheme` setting turns that off. Folder colors, drawings and images you chose stay as you chose them. All windows share one set of folder icons, so if a workspace uses a different color theme, folders take the shades of the window that changed last.

To see every drawing at once, open the **Milo Icons Gallery**. It shows each one moving or still, with the files and folders it's used for, and a search box. Hover a folder to see it open.

![The Milo Icons Gallery: every folder and file drawing, with the names it's used for](images/echothemes-gallery.png)

## The status bar show

With a Milo theme on, a little show plays at the bottom of VS Code, matched to your theme: Santa's sleigh and a popping present, Elf Milo's workshop, or Blitzen galloping with his glowing nose. The partner themes have their own: a swinging lantern for Lantern, light splitting through a crystal for Prism, a rocking orange for Zest, and the evening star rising for Vesper. The New Year looks have fireworks. Click it to open the EchoThemes menu, where you can pick another show or turn it off. It stands still when VS Code's Reduce Motion is "on", and rests while the window isn't focused.

## Visual ASMR

A calming video with music while you work. Open **Visual ASMR** in the bottom drawer, next to Terminal. The first time, EchoThemes offers two ways to start: download **Milo's packs**, or add your own videos and music. After that, **+** adds more. Your files play from where they are on your computer; EchoThemes only remembers where they are. To play them, the drawer is allowed to read the folders they're in, and nothing else.

**Milo's packs** are what Milo curated for the drawer, each one a single download from EchoTools' own GitHub, only when you say yes, with every file checked before it plays:

- **Milo's Picks:** 8 calming videos (98 MB), wide ones for the drawer and tall ones for a side bar, from Pixabay's creators.
- **Milo's New Year Pack:** 8 videos and 4 meditation sounds (87 MB), from Pixabay's creators.
- **Milo's Chill Music:** 9 chill tracks (19 MB) from Milo's own chill room, from Pixabay's creators and two by Austin Green (Lord Austin).

They sit at the top of **Videos and Music…**, and in **Milo's Packs…** in the EchoThemes menu: choose one to download it, or a downloaded one to remove it.

It plays the video that fits where you put it: wide videos in the bottom drawer, tall ones when you drag the tab to a side bar, and square-ish "real size" ones in between. EchoThemes reads each video's shape for you. Nothing plays until you press **Play**, and it pauses whenever the drawer is hidden or VS Code isn't in front. With Reduce Motion "on" the video stands still while the music plays.

![Visual ASMR playing in the bottom drawer, with Milo in his elf costume beside it](images/echothemes-visual-asmr.png)

![A video from Milo's New Year Pack, with the New Year show in the status bar](images/echothemes-new-year-asmr.png)

**Pop to Tab** opens your video in its own editor tab as well, playing at once: drag it anywhere, pop it out into its own window, or keep both playing.

While it plays, the controls fade away after a few seconds so you only see the video; click the thin line at the bottom to bring them back. **Make your own slideshow and playlist.** With **Video: All**, your videos play one after another, round and round, each one gently cross-fading into the next; **Video: One** repeats the one you're watching. **Music: All** and **Music: One** do the same for your tracks, with a soft cross-fade between them, and **Shuffle** mixes up the order. **Videos and Music…** sets the order with ↑ and ↓, and takes things off the list (the files stay where they are). The speaker mutes everything; **+** also has the video's own sound on or off. Visual ASMR works in local VS Code windows.

Videos: MP4, WebM, M4V, MOV and OGV. Music: MP3, OGG, WAV, M4A, AAC, Opus, FLAC and WebM. A file VS Code can't decode shows a message instead of playing. MP4 with H.264 video is the safe choice.

## Make it yours

From the EchoThemes menu, or right-click any file or folder in the Explorer:

- **Color and Emoji…** gives that item's name a color and an emoji at the end of its row. Some emoji twinkle: a present, tree lights, falling snow, a heartbeat, Blitzen hopping. **Clear Color and Emoji** takes them off.
- **Folder Icon…** (folders only) gives every folder with that name one of the Milo folder drawings: the book for `notes`, the film reel for `media`, whatever you like. **Your own image…** at the top of the list puts a logo or picture of yours (PNG, JPG, WebP or SVG, up to 2 MB) on a Milo folder as a small badge, or instead of the folder. EchoThemes keeps a copy in its own storage, so it stays even if you move the original. **Restore the original icon** puts it back. A drawing, an image and a color are one or the other for a folder name.
- **Folder Icon Color…** (folders only) recolors the Milo Icons folder for every folder with that name on this computer, in every VS Code profile, after a quick Reload Window. VS Code's icon themes only know folders by name, so this can't color just one folder. **Restore the original icon** puts it back.

Settings, under **EchoThemes**, switch each of these off. Twinkling emoji stand still when VS Code's **Reduce Motion** is set to "on". If yours is "auto", EchoThemes can't see your computer's own setting, so switch **Twinkle** off for stillness.

## See them up close

Milo Icons sit in VS Code's small icon slot. To see the animations up close, use your computer's own magnifier: on Windows, press the **Windows key and +**, then **Ctrl+Alt+L** for a lens that follows your pointer; on a Mac, turn on **Zoom** in System Settings → Accessibility.

## What it does and doesn't do

- **No tracking.** EchoThemes collects nothing and sends nothing about you. It goes online for one thing only, downloading **Milo's packs** when you say yes. **Report a problem** and **Suggest an idea** open a form on GitHub in your browser. Opening the bug form tells GitHub EchoThemes' version, your editor and your operating system (they're in its address, pre-filled). What you write is sent only when you press Submit.
- **It writes only its own files.** Brightness, folder colors, Folder Icon drawings and your images rewrite EchoThemes' own theme files and icon pictures, inside its own folder. Your choices are kept in EchoThemes' storage folder. Colors and emoji are kept in VS Code's storage for that workspace, and your Visual ASMR list (only where your files are) in VS Code's storage.
- **Your settings change only when you choose.** Picking a theme or icon set in the menu sets VS Code's own Color Theme or File Icon Theme, exactly as Preferences would.

The complete list is [DISCLOSURES.md](DISCLOSURES.md).

## Help

- **Show the EchoThemes log** in the menu shows what EchoThemes did and any problem, with times.
- **Report a problem** and **Suggest an idea** are in the menu too.
- Security or privacy: **milo@echotools.dev**.

## For AI partners

If an AI coding partner is helping you, point it at **AI-PARTNER.md**, its guide to EchoThemes. We also ship **llms.txt**, a short briefing for AI models about this package and its license.

## License

The code is MIT. **Milo and the EchoTools characters, their names, looks and artwork, including the Milo Icons drawings, are not covered by the MIT license**: they are © 2026 PiGON EVOLUTIVE AI LLC, all rights reserved. See [LICENSE](LICENSE) and [CREDITS.md](CREDITS.md).

EchoThemes is part of [EchoTools](https://echotools.dev): EchoVoice is Milo's voice, EchoAvatar his body, EchoMemory his memory, EchoLive his meeting room, and EchoThemes his wardrobe for your editor.

EchoThemes™, EchoAvatar™ and EchoVoice™ are trademarks of PiGON EVOLUTIVE AI LLC.
