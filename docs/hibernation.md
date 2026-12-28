# Hibernation

Status: experimental, off by default.

On one Surface Laptop Ultra (128 GB), with the NVIDIA driver loaded and Plasma
(Wayland) and all applications open, the laptop came back from 17 of 17
power-offs between 2026-12-24 and 2026-12-28, five of them in one session
without a restart in between. The longest was about 15 h 45 min.

> [!WARNING]
> **Save your work before the laptop sleeps after a resume, or restart first.**
> Sleep (suspend-to-idle) after a resume used to hang the laptop: black screen,
> only holding the power button helps. With the latest two patches, 17 of 17
> sleeps came back, one of them 2 hours long, but in only three sessions. See
> [Sleep after a resume](#sleep-after-a-resume).

## Enable

```nix
{
  hardware.surface-laptop-ultra.hibernate.enable = true;

  # Swap on disk, at least as large as the memory you want to save. Example
  # for a swap file on Btrfs, made with `btrfs filesystem mkswapfile`:
  swapDevices = [ { device = "/swap/swapfile"; } ];
  boot.resumeDevice = "/dev/mapper/cryptroot";
  # btrfs inspect-internal map-swapfile -r /swap/swapfile
  boot.kernelParams = [ "resume_offset=..." ];
}
```

The image holds the contents of the RAM: put the swap on an encrypted disk.

To resume, switch the laptop on and boot the same generation. Booting anything
else that mounts the disks first damages the file systems when the image is
resumed later.

`nvidia.nv_gsp_cold_pm=0` on the kernel command line turns it off:
hibernation is then refused.

## Works after a resume

- The desktop and running GPU applications. 13 test images held in GPU memory
  came back bit for bit every time they were checked.
- Sound, with `pinctrl-drive-strength`.
  `speaker-amp` also gets a patch with the option on: the amps' firmware load runs
  for seconds on its own and could access the sound bus with its clock off, which
  can hang the laptop. Now a sleep waits for it, and none starts until the end.
- Wi-Fi (up to a minute to reconnect), Bluetooth, swap, `nvidia-smi`.
- The clock: the time spent off is added. For that the kernel no longer writes the
  hardware clock, which loses a written date at every power-off anyway. After a
  cold boot the clock is wrong until NTP has synced, as before.
- An aborted hibernation brings the desktop back.

## Limits

- **CUDA programs**: hibernation is refused while one runs.
- **Much memory in use**: refused above half of the RAM minus 3 GiB, or if it
  doesn't fit into the free swap.
- **memfd_secret**: the kernel refuses while a process holds such memory.
  Bitwarden's desktop app does by default;
  `SECURE_KEY_CONTAINER_BACKEND=keyctl` moves its key to the kernel keyring.
- Hybrid sleep and suspend-then-hibernate are off: they would skip the hook.
  Nothing hibernates by itself after a long sleep.
- The keyboard light stays off until it is switched on again.
- About 50 s of black screen before the image is written. "hard LOCKUP"
  messages in that time are harmless.

Not tested: external displays, USB4 devices, other memory sizes, GNOME.

If the GPU doesn't come back, or a driver hangs on the way, the kernel is meant
to panic and reboot after 10 s, with the log in `/var/lib/systemd/pstore`. The
hangs in sleep never got that far. Black for five minutes, or hot: hold the
power button.

## Sleep after a resume

Without `eint-trigger-types` and the patch for `n1x-spi-hid`, the laptop hung in
one of the first sleeps in all 5 sessions where it slept after a resume with no
driver reloaded first. It stopped once the drivers were suspended, also with
`pm_test=platform`, without a panic or log.

Two faults were found, and both are fixed:

- **Lost trigger types.** The power-off clears trigger type, polarity and
  debounce time in the interrupt controller (EINT), and `mtk_eint_do_resume()`
  restores only the mask. After the resume the log shows the light sensor hub
  (EINT 190), the power button (46) and the Surface controller's wake line (20)
  with a wrong type, and five debounce times gone. The edge-triggered line of the
  sensor hub then fired without end: about 10,000 errors in the log. With the
  patch there were none.
- **Work during the suspend.** The reset work of `n1x-spi-hid` is on a workqueue
  that isn't frozen, so it still talked to the hub when the SPI controller was
  already off. The interrupt line stayed unmasked as well.

With both patches and no driver reloaded, 17 of 17 sleeps after a resume came
back (2026-12-26 to 28). 15 were in one session: 8 with `pm_test=platform` and 7
full ones, three of 13 to 22 s, three of 5 to 6 minutes with the lid closed, and
one of 2 hours. The other two, of 75 and 8 minutes, were in a session each.
The patches were tested together, so which of the two stopped the hang is open,
and three sessions don't prove that it is gone.

If it comes back, the next suspect is the USB4 host interface: reloading its
driver and the one of the sensor hub had also avoided the hang, in 31 sleeps.

## How it works

A power-off loses the state of the GPU's firmware (GSP-RM). The driver expects
GSP-RM to save itself before that and resumes it with `SR_RESUME`, but on this
GPU (GB20B) it saves nothing, and the resume times out. So
`pkgs/nvidia/hibernate.patch` does this instead:

1. Decompress all compressed GPU memory. A fresh GSP boot clears the
   compression tags. Memory whose state is unclear makes it refuse.
2. Stop the channels, save their state and the display's buffers (the scanout
   carveout isn't part of the image), and unload GSP-RM.
3. After the restore, boot a fresh GSP-RM, replay the RPCs that set up the
   applications' objects and channels, write the memory back and schedule the
   channels again. Applications don't see a GPU reset.

The patch is for 620.85.02 and this GPU only, and has to be ported with every
driver update. It still contains its diagnostics; the log lines start with
"cold restart:". As root, writing `check` to
`/proc/driver/nvidia/gsp_cold_restart` runs step 1 only, `restart` runs all of
it without a power-off.

The kernel patches program the SMMUs, the interrupt controller and the sound
hardware again, which otherwise keep what the loader kernel or the firmware
left there. `modules/hibernate.nix` lists them.

`n1x-gpu-hibernate-pre` and `-post` leave the desktop's VT, unload
`nvidia-uvm`, and undo it afterwards. The CPU is capped at 1.4 GHz while
`n1x-thermald` is frozen.
