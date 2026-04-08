On this page I want to summarize some of the discoveries I found during reverse-engineering the ETA firmware.

First a warning:
**DO NOT EXPOSE YOUR ETA TERMINAL VIA PORT-FORWARDING TO THE INTERNET!** Always use a VPN tunnel to access its endpoints if you can't do it from the local network.

# Firmware File

You can download the ETA update file (*.eta or *.etax) on the meinEta page.

This file is an unencrypted squashfs filesystem which can be extracted using `binwalk`.
The extracted folder contains the in-RAM partition, which gets loaded and executed by uboot when a firmware update is performed.

The `/sbin/init` is the initial entry point which gets loaded by uboot and performs the actual update.

The update process will then copy and extract the update files to the local mtd partitions (`datafs`, `kernel`, `rootfs`).

**Note:** The `/update/rootfs.img/` folder contains the actual rootfs partition. It is usually split into 10MB chunks, and to extract it further it has to be merged into a single file before it can be extracted using `binwalk` again.

# ETA REST Interface

The firmware provides more than just the `/user/...` interface, but they are protected via a hardcoded password. I will not post the password here because it allows local code execution (user root) via a specific endpoint on newer firmware versions.

## /user/

These are the user-accessible endpoints, as defined in the ETA interface description.

## Others

The following domains are also available. These are all protected via the same username + password.

- `/datalog`
- `/etamon`
- `/ibn`
- `/pcpanel`
- `/pwa`
- `/system`
- `/techdoc`

The `/system` domain is especially dangerous because it allows someone to upload configuration files, shutdown the system, and even execute any command with the root user, thereby bypassing the local ssh server.

I have reverse engineered most of them but I won't post any more details here to avoid users bricking their system.

# Special cases for the `varinfo` and `var` endpoints

In this section I will summarize some of the finer details of the various user endpoints, which should help to understand some of the various edge cases when accessing the `/user/varinfo` and `/user/var` endpoints.

## Varinfo

### Possible types

The following sensor types can be reported by the firmware:

| Type        | Info                                        |
|-------------|---------------------------------------------|
| `IEEE-954`  | Floating point data                         |
| `TIMESLOT`  | `00:00 - 23:59`<br>or<br>`00:00 - 23:59 50` |
| `TIMEPOINT` | seems to be unused                          |
| `TEXT`      | Text or enum                                |
| `DEFAULT`   | Fallback and/or numeric data                |


### isWritable

The `varinfo` and `var` endpoints return a `isWritable` field. This can be used to determine writable endpoints.
The data actually comes from the internal ETA CAN metadata of the node, so it should be correct. If this field is set to 0, the node should definitely be read-only.

This can be used in the integration to correctly detect switches and other writable sensors.

### unit

The `unit` field which gets returned by `varinfo` and `var` can have different values. The reason is that the `unit` returned by `var` contains the actual raw value from the CAN node.

The `unit` which is returned by the `varinfo` endpoint on the other hand gets processed by the REST handler:
- First it gets compared to to some sort of internal `invisible` array, and gets cleared in case the node should be unitless (counters, raw values, etc.)
- Then a special flag (sent from the CAN node) gets checked. If it is true, the unit is also cleared.

Sometimes the unit is empty in `varinfo`, but a valid string in `var` (in all testcases the valid unit was actually always `s`). The most likely culprit is the second case because the affected nodes should definitely not be unitless. This seems to be a bug in the firmware, and we have to rely on the `var` endpoint instead.

In the integration we can use the unit from the `var` endpoint as a single source of truth, because it has always shown the correct unit, and there has never been a case where it was set to some value even if the node should be unitless.

### validValues

The `validValues` as reported by the `varinfo` endpoint are not only set for writable endpoints! They can also be set for enum nodes, which have the type `TEXT`. In these cases the `validValues` report all possible enum values and their translated string representation.

We should only rely on these for writable nodes, because the enum representation seems to not be implemented for all firmware and/or hardware versions.
My ETA unit for example only reports `validValues` for writable nodes, but never for enum types.

## Var

### strValue

The `strValue` as reported by the `var` endpoint can represent different meanings:

| strValue                                           | Info                            |
|----------------------------------------------------|---------------------------------|
| `xxx`                                              | ETA node offline, no valid data |
| `---`                                              | Node is in a fault state        |
| string representation of numeric value             | For all non-`TEXT` nodes        |
| translated string representation of the enum value | For all `TEXT` nodes            |

The special strings `xxx` and `---` are hardcoded in firmware and we should be able to use them to detect invalid and/or temporary unavailable nodes.