# Files and Versions

The **Files** tab holds the instance's content; the **Versions** tab publishes it. Players never see a draft: they sync to the active version.

---

## The file manager

Browse the instance folder as players will receive it. You can:

- **Upload** files or whole folders by drag-and-drop, with progress per file.
- **Create folders**, **rename**, **move** (single files or a selection), **delete** files and folders.
- **Edit** text files (configs, properties, TOML, JSON) in place.
- **Import a `.mrpack`**: mods listed in the pack are linked to Modrinth; overrides are uploaded.
- **Modrinth**: search and install a mod for the instance's Minecraft version and loader, or update one.
- **Archive**: download the whole instance as a zip, or restore from one.

### Where files are stored

| Source | Stored | Players download from |
|---|---|---|
| Uploaded | Private storage in the Neko cloud | A short-lived signed link issued per launch |
| Modrinth mod | Not stored; the Modrinth file is linked | Modrinth's CDN |

Only uploaded files count toward the workspace's storage limit. Workspaces on higher plans can connect their own Cloudflare R2 bucket in workspace settings.

### Managed and ignored paths

Everything in the file manager is **managed**: with *read-only* on, players receive it exactly and cannot keep changes. Paths on the instance's **ignored** list are written once and then left alone, so put player-facing defaults there (an `options.txt` with sensible key binds, a starter resource pack) and players keep their edits. See [Instances](instances.md).

## Versions

A version freezes the current file list, with a version string (`1.2.0`) and a changelog. Players sync to the **active** version.

- **Publish** a new version after changing files.
- **Activate** an older version to roll back instantly; files are not re-uploaded.
- **Restore files** from a version into the draft to edit from there.
- **Delete** a version you no longer need (the active one cannot be deleted).

The launcher shows the active version and the changelog on the instance page, with a version history.

## Mod delivery

The **Versions** tab has a **Mod delivery** list where you pick a mode for each mod JAR under `mods/`:

| Mode | What players get | Slot |
|---|---|---|
| Normal | The mod is downloaded into the instance's `mods` folder as usual | No |
| Managed | The launcher stores and loads the mod outside the instance's `mods` folder | 1 |
| Protected | Managed, plus a split download that is checked and reassembled before launch | 1 |

Managed and Protected share a limit of **10 mods** per instance; Normal has no limit.

- **Protected** works only for JARs uploaded to the instance's own storage. Mods linked from Modrinth or another external download can be Normal or Managed.
- **Protected** needs one of these loaders (set under **Runtime**): Forge for Minecraft 1.20.1-1.20.2 (build 47 or later), NeoForge 20.2+, 21.x or 26.x, or Fabric Loader 0.16 or later. On another loader, save or publish is refused with a message; choose Managed instead.
- **Protected on Fabric** needs the latest Neko Launcher. Players on an older launcher are asked to update before they can play.
- **Check pack access before launch** makes the launcher confirm the player may use this instance before it starts the game.
- Choices are frozen into each published version. **Save as instance defaults** reuses them when you prepare the next version.

Protected makes a pack harder to copy; it cannot stop a player from extracting files on their own machine.

## Compatibility check

The top of the **Versions** tab checks the draft before you publish:

- **Java and loader**: a Java version too old for the Minecraft version, Java newer than 8 for old Forge, or a NeoForge build that does not match the Minecraft version.
- **Mods**: each JAR under `mods/` is looked up on [Modrinth](https://modrinth.com) by its hash. The check reports a required dependency that is missing, a mod made for another loader, two mods marked incompatible, a dependency pinned to a different version, and mods that do not list your Minecraft version.

Problems are grouped by cause, most serious first, with the affected mods listed under each. A file Modrinth does not know (a CurseForge download or a custom build) is not checked itself, but its file name still counts when another mod needs it, so `fabric-api-….jar` satisfies a Fabric API dependency.

The check only warns. Publishing stays available, so test in game when a warning looks wrong.

## How syncing works on the player's machine

```mermaid
sequenceDiagram
    participant L as Launcher
    participant API as Neko API
    participant S as Storage
    L->>API: GET instance, GET install manifest
    API-->>L: file list with SHA-1 and signed URLs
    L->>L: compare hashes with local files
    L->>S: download changed files only
    L->>L: remove extra managed files when read-only
    L->>L: install loader and Java, start the game
```

Each file has a download deadline proportional to its size; a stalled download fails the launch with a message instead of hanging, and the next Play resumes from what was already fetched.

## See also

- [Instances](instances.md)
- [Instance manifest](../neko-launcher/instance-manifest.md)
