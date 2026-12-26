# Hibernation

Status: experimental, off by default. Hibernation itself works, **sleeping
afterwards does not**.

On one Surface Laptop Ultra (128 GB), with the NVIDIA driver loaded and Plasma
(Wayland) and all applications open, the laptop came back from 10 of 10
power-offs between 2026-12-24 and 2026-12-26.

> [!WARNING]
> **After a resume, restart before the laptop sleeps again.** In all 5 sessions
> where it slept after a resume with no driver reloaded first, it hung in one of
> the first sleeps (suspend-to-idle): black screen, no reaction, only holding
> the power button helps. Unsaved work is lost, and on battery it runs until it
> is empty. In a fresh boot, sleep works. See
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
- Wi-Fi (up to a minute to reconnect), Bluetooth, swap, `nvidia-smi`.
- An aborted hibernation brings the desktop back.

## Doesn't work

- **Sleep after a resume**, see above. Closing the lid or an idle timeout is
  enough to trigger the hang.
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

Not tested: a second hibernation in the same session, external displays, USB4
devices, a night switched off, other memory sizes, GNOME.

If the GPU doesn't come back, or a driver hangs on the way, the kernel is meant
to panic and reboot after 10 s, with the log in `/var/lib/systemd/pstore`. The
hangs in sleep never got that far. Black for five minutes, or hot: hold the
power button.

## Sleep after a resume

Not solved yet. Known so far (2026-12-26):

- It hangs once the drivers are suspended, also with `pm_test=platform`, so
  before the SoC really sleeps. The whole machine stops, without a panic or log.
- Unbinding the USB4 host interfaces and the light sensor hub after a resume and
  binding them again later gave 31 sleeps without a hang. So something in these
  two is not set up again. Registering the USB4 routers with the power controller
  again (`power-wrap-reprobe`) was not enough.
- One gap is known: the power-off clears the trigger types in the interrupt
  controller, and `mtk_eint_do_resume()` restores only the mask. After a resume,
  the line of the light sensor hub fired about 100,000 times within seconds.
  Whether that causes the hang is open. A patch is being reviewed; it hasn't run
  yet and isn't included.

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
