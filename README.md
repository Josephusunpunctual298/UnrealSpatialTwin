# 🌍 UnrealSpatialTwin - Build Persistent 3D Worlds Easily

[![Download UnrealSpatialTwin](https://img.shields.io/badge/Download-UnrealSpatialTwin-8A2BE2?style=for-the-badge&logo=github&labelColor=2E8B57)](https://github.com/Josephusunpunctual298/UnrealSpatialTwin)

**Visit this link to download the application:** https://github.com/Josephusunpunctual298/UnrealSpatialTwin

UnrealSpatialTwin is an open-source toolkit that helps you build, check, and keep 3D world data for Unreal Engine projects. It combines a Codex plugin with an MCP toolkit so that world information stays consistent between sessions, so you can author layouts offline, and so you can verify that your scene is walkable and collision-safe before you ever press Play. Everything on this page is written for a normal Windows user with no programming background. If you can download a file and double-click it, you can follow along.

## ✨ What Is UnrealSpatialTwin?

Think of a large 3D game level as a city. A city needs records: which building sits on which street, which doors open, which sidewalks connect. In most game projects, that knowledge lives partly in the editor, partly in someone's notes, and partly in their head. When the project grows, things drift apart — a wall moves but the walkable path does not, a doorway gets blocked but nobody notices until playtesting.

UnrealSpatialTwin is the filing cabinet for that city. It keeps a persistent record of your world data, lets you draft and edit spatial layouts while offline, and runs collision and navigation checks so you find problems early instead of after the level is built. It works alongside Unreal Engine 5 and communicates through MCP (Model Context Protocol), which is simply a shared language that lets different tools talk about the same world without one overwriting the other.

The project ships as a plugin plus a companion toolkit, written in C++, Python, and built around Recast for navigation mesh work. You do not need to understand any of those words to use it, but they explain why the tool is fast and why it fits neatly into existing Unreal Engine workflows.

## 🚀 Getting Started

The whole process is short. You will download the application, open it on your Windows machine, and point it at a project folder. There is no compiling, no command line, and no developer account required.

Before you begin, make sure you have:

- A Windows 10 or Windows 11 computer with at least 8 GB of memory (16 GB recommended for larger levels).
- Around 2 GB of free disk space for the application and its working files.
- An internet connection to download the application and, if you use it, to sync with your Unreal Engine project folder.
- A modern browser such as Edge, Chrome, or Firefox to reach the download page.

## 📥 Download and Setup

**Visit this link to download the application:** https://github.com/Josephusunpunctual298/UnrealSpatialTwin

Once the page loads, look for the download area and grab the latest available package for Windows. Save it somewhere easy to find, such as your Downloads folder or a dedicated folder like `C:\Tools\UnrealSpatialTwin`. Keeping it out of temporary folders means Windows is less likely to clean it up later.

If Windows shows a blue "Windows protected your PC" box when you first open the downloaded item, click **More info** and then **Run anyway**. This message appears for any newly published application and is not a sign that something is wrong.

After the application opens for the first time, it will offer to create a workspace. A workspace is just a folder where UnrealSpatialTwin keeps your world records, offline drafts, and check reports. Accept the default location or choose your own, then click **Create**. You are now ready to work.

## 🪜 Step-by-Step: Your First Run

1. **Download the application** using the link above and save it in a permanent folder.
2. **Open the application** by double-clicking the item you saved.
3. **Create a workspace** when prompted. Use the suggested folder unless you have a reason to change it.
4. **Connect a project.** Use the **Add Project** button and browse to the folder where your Unreal Engine project lives. The application remembers this path, so you only do this once per project.
5. **Run a first sync.** Click **Scan World**. This reads the current layout of your project and stores a snapshot in your workspace.
6. **Review the summary.** You will see a list of recorded objects, walkable areas, and any items that could not be read. Nothing is changed on your project during a scan.
7. **Try an offline draft.** Switch to the offline authoring view, move a few objects around, and save. Your draft stays separate from the live project until you choose to apply it.
8. **Run a check.** Click **Check Collision and Navigation** to test the draft. Results appear as a plain list: pass, warning, or needs attention, each with a short explanation.
9. **Close and reopen.** Confirm your world data is still there. Persistence is the core promise of this tool, and a quick reopen is the easiest way to see it working.

## 🧰 What You Can Do With It

**Keep world data persistent.** Every scan stores a durable record of your layout, so a change made on Monday is still known on Friday. Nothing depends on an editor session staying open.

**Author offline.** Draft changes without Unreal Engine running at all. This is useful on a laptop, on a long flight, or whenever you want to plan before touching a live project. Drafts are clearly marked so you never confuse them with the real thing.

**Check collision before it bites.** The toolkit flags overlapping geometry, missing collision volumes, and objects that will trap a player. You get a readable list rather than a mystery bug during playtesting.

**Validate navigation.** Recast-powered navigation checks tell you whether a character can actually reach the places you designed. Gaps, blocked corridors, and unreachable rooms are reported with their locations.

**Share one source of truth.** Because the toolkit speaks MCP, the Codex plugin and other connected tools read from the same world record. Two tools editing the same level will not silently disagree.

**Verify native builds.** A verified native application path means you can confirm the rest of the chain is intact before you package anything.

## 🖥️ System Requirements

| Item | Recommended |
| --- | --- |
| Operating system | Windows 10 (64-bit) or Windows 11 |
| Memory | 16 GB (8 GB minimum) |
| Storage | 2 GB free, plus space for your project |
| Display | 1366 × 768 or higher |
| Additional software | Unreal Engine 5 installed if you plan to connect a live project |
| Permissions | Standard user account; administrator rights only if you place the app in `C:\Program Files` |

Offline authoring and checking work without Unreal Engine installed. Connecting to a live project is the only part that needs it.

## 🧭 Tips for a Smooth Experience

Keep one workspace per project. Mixing two projects in one workspace is the most common source of confusing check results.

Save drafts with dated names, such as `Level01-Monday`. Drafts are cheap and you will be glad to have an older version to compare against.

Run a scan before and after any large structural change. Scans are fast, and comparing two snapshots is far easier than remembering what a corridor looked like last week.

Read warnings even when a check passes. A warning means something works now but may stop working once your level grows.

## 🔧 Troubleshooting

**The application does not open.** Confirm the file finished downloading and that you are opening the copy in your permanent folder, not a temporary browser cache.

**My project folder is not detected.** Use the **Browse** button and select the top-level project folder rather than a subfolder inside it.

**Scan finishes but shows zero objects.** The wrong folder is usually the cause. Remove the project from the list and add it again, this time choosing the folder that contains your project file.

**Checks report warnings on objects I know are fine.** Some objects are intentionally passable, such as decorative foliage. Mark them as ignored in the object list and they will stop appearing in reports.

**My draft disappeared.** Check that you saved the draft rather than applying it. Applied drafts are merged into the live record, not kept separately.

**Windows blocks the app every time.** Right-click the saved file, open **Properties**, and tick **Unblock** at the bottom of the General tab.

## ❓ Frequently Asked Questions

**Do I need to know how to code?** No. The application is point-and-click. Programming knowledge only helps if you want to extend the toolkit.

**Does it change my Unreal Engine project automatically?** Not without your action. Scans are read-only, drafts are separate, and applying a draft is an explicit step.

**Is my data sent anywhere?** Your workspace lives on your own computer. Sharing only happens if you choose to sync or publish something.

**Can I use it on more than one project?** Yes. Create a separate workspace for each project to keep records clean.

**What happens if I delete the workspace folder?** Your saved world records go with it. Back up the folder if the history matters to you.

**Is it free?** Yes. UnrealSpatialTwin is open source and published under an open license.

## 🤝 Community and Support

Questions, bug reports, and feature ideas are all welcome on the project page. When reporting a problem, include your Windows version, the steps you took, and the exact message you saw. Screenshots of a check report are especially helpful because they show which object triggered a warning. Contributions to documentation are just as valuable as code contributions, and first-time contributors are treated kindly.

## 📜 License

UnrealSpatialTwin is released as open-source software. See the repository for the full license text and for the terms that apply when you redistribute the toolkit or bundle it with your own work.

Keywords: blender, codex, codex-plugin, cpp, game-development, mcp, model-context-protocol, navigation-mesh, offline-authoring, openai, python, recast, spatial-data, unreal-engine, unreal-engine-5