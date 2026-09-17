# Using data packs

If you are making a pack for your own mod, continue with [Creating Data Packs](Creating-Data-Packs).

Data packs are imported and saved in your browser. They are also activated separately for each save.
This is handy when you have different saves that use different mods or no mods at all.
**Each save can have more than one data pack active at a time.**

## Import a pack

1. Open **Settings**.
2. Find **Data packs**.
3. Choose **Import data pack**.
4. Select the pack's JSON file.

![Data packs section in Settings showing the import button and an installed pack](images/data-packs-settings.png)

Importing another pack with the same pack ID updates (or replaces) it.

## Activate a pack

1. Open the save's **Overview** page.
2. Open **Data packs**.
3. Select the packs that should be active for that save.

![Data packs dialog showing available and selected packs for a save](images/data-packs-activation.png)

Only active packs contribute entries and metadata to the editor. Deactivating a pack does not change the values in the save. They remain as is. They can be displayed as `Unknown` since a disabled data pack no longer provides the metadata.

## Pack status

There are a few possible statuses that can display on the Overview page:

- **Missing**: the save references a pack that is not present in this browser. Import the expected pack in Settings.
- **Version differs**: the installed pack's `modVersion` differs from the version referenced by the save. You can confirm that the installed version matches the mod.
- **Conflict**: two selected packs define the same numeric ID in the same data group. Deactivate one of the conflicting packs to resolve it.

![Missing data pack message on a save's Overview page](images/data-packs-missing.png)

## Updating and removing packs

To update a pack, simply import a newer data pack JSON and it will update the pack automatically if the root `id` is the same.

Removing a pack does not change the values in the save. A save that used this data pack will still reference it, so it will be displayed as missing on the Overview page.

## Shared saves

Share links include the IDs and referenced versions of active packs. They do not include the pack files themselves.

On import, Tenna Editor will show which packs are required, missing, or need a different version.
