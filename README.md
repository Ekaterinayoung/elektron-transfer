<h1 align="center">Elektron Transfer - Sample and Project Manager for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2b8a3e?style=flat" alt="Release 2026"></p>

<p align="center"><i>Elektron Transfer - sample transfer tool, project backup, hardware library sync, Windows app</i></p>

<p align="center"><img src="./assets/cover.png" alt="Elektron Transfer on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Click to Install</h2>

<p align="center">
  <a href="https://ekaterinayoung.github.io/elektron-transfer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Elektron Transfer

Elektron Transfer is the official Windows utility from Elektron that moves samples, projects, and sound content between Elektron hardware and a computer. It handles file transfer over USB and manages the content already stored on connected devices.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.6 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| Connection | USB 2.0 port | USB 2.0 port with direct connection |
| Storage | 250 MB free | 1 GB free for sample staging |
| Hardware | One supported Elektron device via USB | Device on latest firmware and Elektron USB driver |

## Recipes

### Recipe 1: Transfer a sample folder to a connected device

Copy a batch of WAV samples from your computer into a device's sample pool.

1. Connect the device by USB and power it on.
2. Open Elektron Transfer and select the device from the connection list.
3. Click the Computer side, navigate to the sample folder, and select the files.
4. Drag the selection onto the device side, or click Transfer, then confirm.

**Gotcha:** Files convert on the fly, so keep source samples at 48 kHz or the transfer will resample and lengthen the copy time.

### Recipe 2: Back up a project before overwriting it

Save a full project snapshot to your PC before you record over it.

1. Select the device in Elektron Transfer.
2. Open the Project folder on the device side.
3. Highlight the project and click Download to choose a destination on your PC.
4. Wait for the progress bar to finish before unplugging USB.

**Gotcha:** A project transfer does not bundle samples it references, so back up the sample pool separately.

### Recipe 3: Restore a saved project to the device

Push a previously downloaded project file back onto the hardware.

1. Connect and select the device.
2. On the computer side, browse to the saved project file.
3. Click Upload and pick the target project slot on the device.
4. Confirm the overwrite prompt if the slot is occupied.

**Gotcha:** Restoring into a slot with the same name replaces it without a second prompt, so check the slot number first.

### Recipe 4: Rename and clean up device samples

Tidy the sample list on the device without a computer-side copy.

1. Select the device and open the device sample list.
2. Highlight a sample and use the rename action.
3. Select unused samples and click Delete.
4. Confirm the deletion and let the device rescan finish.

**Gotcha:** Deleting a sample still referenced by a project leaves a missing-file placeholder in that project.

### Recipe 5: Move a sound pack from one device to another

Shift a folder of samples between two connected Elektron units.
​
1. Connect the first device, select it, and download the target folder to a staging folder on your PC.
2. Disconnect the first device and connect the second.
3. Select the second device and browse to the staging folder on the computer side.
4. Transfer the folder onto the second device.

**Gotcha:** Transfer supports one device connection at a time, so stage through the PC rather than copying device to device.

### Recipe 6: Verify a transfer completed cleanly

Check that file counts and sizes match after a large copy.

1. Note the number of files in the source folder on your PC.
2. After transfer, open the matching folder on the device side.
3. Compare the file count and total size shown in the list header.
4. Re-run the transfer for any files flagged as failed.

**Gotcha:** Interrupting a transfer mid-file can leave a partial sample, so always let the queue drain before disconnecting.

## FAQ

### Can I transfer while the device is in a different mode?

Elektron Transfer needs the device in its normal USB mode. Switch out of any alternate mode and reconnect before starting a transfer.

### Why does my device not appear in the connection list?

Usually a driver or cable issue. Install the Elektron USB driver, try a different cable, and connect straight to the PC instead of through a hub.

### Does transferring samples change their format?

The app converts samples to the format the device requires during transfer. Source files on your computer stay untouched.

### Can I queue multiple folders at once?

Yes. You can select several folders on the computer side and drop them into the transfer queue, and they process in order.

## Notes
​
Elektron Transfer is a product of Elektron Music Machines. Elektron, Digitakt, Digitone, Analog Rytm, and related names are trademarks of their respective owner. This page describes the Windows application and its file transfer behavior.

<!-- m:174addec62 -->

