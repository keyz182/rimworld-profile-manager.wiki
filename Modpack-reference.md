# Modpack reference

Facts about `.rimpack` files and the **Share as modpack…** dialog. For the steps, see [[Modpacks]]. For the file format and the checks, see [[Modpack files]].

## What you can tick

| Box | What it adds |
|---|---|
| **Mod settings** | The settings files of your mods. This box starts ticked. See the warning in [[Modpacks]]. |
| Scenarios, ideoligions, xenotypes and exported pawns | The things you made in the game. This box starts ticked. |
| Game settings | Screen size and key bindings. This box starts unticked. |
| Saves | One tick for each save. They start unticked. If you tick a save, you can choose one of them as the save to start from. |

The mod list is always in. For each mod the app also records its Steam number, the time Steam last updated it, and its version when the mod says one.

### Choose single items

Under **Mod settings**, and under the box for the things you made, select **Choose which**. A list opens with one box for each item. All items start ticked. Untick the items that you do not want to share.

- Mod settings show one box for each settings file. If the file name has a Steam number that matches a mod in your list, the app shows the name of that mod first.
- The things you made show under the name of their folder: Scenarios, Ideoligions, Xenotypes and Exported pawns.
- The list shows only files that a modpack can hold.
- If you untick every item of a box, the app unticks the box. Tick the box again to tick all items.
- The size of the box changes to show what is ticked, for example "3 of 12".

## Description and cover

The description can use Markdown. Select **Preview** to see how it will look. Select it again to go back to editing. The description can hold up to 2000 characters.

| You type | What people see |
|---|---|
| `# Title` | A heading |
| `**bold**` and `*italic*` | Bold and italic text |
| `- item` or `1. item` | A list |
| `> text` | A quote |
| `` `code` `` | Code |
| `[words](https://…)` | A link |

Images and raw HTML are not drawn. An image shows as its alt text. The app never loads anything from the net for a description.

A link opens only if it goes to a Steam page. Any other link does nothing when you select it.

To add a cover, select **Choose picture…**. The picture must be a PNG or a JPEG. The app shrinks it to fit 1024 pixels and keeps it as a PNG. The result can be 2 MiB at most. If the app cannot use the picture, it says why and adds nothing.

## What the app leaves out

A file that is not plain data is not put in the modpack. A mod that the app cannot list safely is left out of the list. The app tells you how many.

## Limits

- The Workshop has no versions. A mod may have changed since the pack was made. A save may then not load.
- If you have no RimWorld from Steam (for example from GOG), the app cannot check what you have. It lists every mod as one to get.
- The app opens only Steam pages. The **Open Steam page** button builds its address from a Steam number. A link in a description opens only if it is a Steam page. Any other link in a pack is text or does nothing.
- A pack that is too big, or that holds anything it should not, is refused with a plain-words reason. Nothing is made.
- Older versions of the app cannot open a pack that has a cover. A pack without a cover opens in all versions.
- Older versions of the app cannot open a pack that shares only some of the mod settings or only some of the things you made. If you tick every item, the pack opens in all versions.
- Older versions of the app cannot read the profile of a pack that you opened with a newer version. Keep to one version, or make a copy of the profile first.
- macOS: the file does not open by double-click yet. Use **Open modpack…**.

