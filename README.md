# GOROS 2.4 - 64-bit VGA Desktop

<img width="1026" height="800" alt="Ekran görüntüsü 2026-12-28 230753" src="https://github.com/user-attachments/assets/9b11b468-bdf5-4cbb-bffb-f2a33f94b04c" />

GOROS 2.4 is a freestanding kernel for x86_64 and a QEMU RAMFB-based graphical desktop environment. This release adds desktop selection/dragging, a File Explorer context menu, runtime resolution and DPI scaling, desktop wallpaper caching, and a boot sound embedded inside the ELF binary.

## Starting with Windows + QEMU

1. Have QEMU System x86_64 installed and `qemu-system-x86_64.exe` in your `PATH`.
2. Double-click `başlat.bat`.
3. QEMU starts with 512 MiB RAM, RAMFB, an IDE FAT share, Sound Blaster 16, and PS/2 mouse/keyboard.
4. The serial kernel log is written to `build/qemu_serial.log`.

The QEMU window starts at 1024x768 with `ramfb`. You can select 800x600, 1024x768, 1280x720, 1600x900, or 1920x1080 under Settings > Display.

## Filesystem and Windows-style paths

Inside GOROS, the `C:` drive is mounted on the `/C` VFS mount point:

- `C:\\` - `C:` root directory
- `C:\\Users\\GOROS\\Desktop` - desktop files
- `C:\\Users\\GOROS\\Documents` - documents
- `C:\\Users\\GOROS\\Downloads` - downloads
- `C:\\Users\\GOROS\\Pictures` - pictures
- `C:\\Users\\GOROS\\Music` - music

The `goros_data` folder on the host machine is the persistent content of the virtual `C:` disk. In File Explorer, single-clicking a folder selects it and double-clicking enters it; double-clicking a file opens the text viewer. You can navigate directly by typing a path such as `C:\\Users\\GOROS\\Documents` into the address bar and pressing Enter. Path names are case-insensitive.

Right-click an empty area inside File Explorer: **New folder**, **New text document**, or **Refresh** operate on the currently open folder. Created text files are written to the real FAT filesystem along with their initial content.

The QEMU `fat:rw:` share is intended for development and testing. Do not modify the same `goros_data` folder using Windows File Explorer or other programs while the VM is running. Shut down GOROS first, then edit the host folder. Using ASCII characters in filenames is the most reliable approach.

## Desktop selection and icon positions

- Press and drag the left mouse button on an empty area: a Windows-like blue selection rectangle appears.
- The rectangle is a semi-transparent blue Windows selection marquee; multiple desktop icons can be selected.
- Dragging one of the selected icons moves all selected icons together as a group.
- Single-clicking an icon selects it; double-clicking opens it.
- Icon positions are saved to `C:\\Users\\GOROS\\.goros_desktop.layout` and restored on restart.
- Right-click on the desktop: New folder, New text document, and Refresh.

## Display settings

Under Settings > Display and desktop, you can choose from these RAMFB resolutions: 800x600, 1024x768, 1280x720, 1600x900, and 1920x1080. UI scaling can be changed to 100%, 125%, or 150%. Changes apply without requiring a restart; logical desktop size and mouse coordinates are converted together. The selected resolution and scale are written to the hidden `.goros_display` record on the `C:` drive and applied automatically on the next boot.

The wallpaper is cached/back-buffered on the first draw. The gradient and large G logo are not recomputed on window, desktop, or taskbar changes. The compositor does not render frames while the screen is static; on mouse movement alone, instead of rebuilding window/taskbar layers, it only updates the cursor over the saved composited frame.

## Boot sound (WAV -> ELF)

During compilation, `assets/gorosboot.wav` is converted with `objcopy` into a read-only ELF object and linked directly into `build/goros.elf`. On kernel boot, the WAV is played automatically through QEMU Sound Blaster 16 PCM output; no separate WAV drive is attached to QEMU.

`assets/gorosboot.wav` in this package is RIFF/WAVE PCM, 16-bit stereo, 48 kHz, 1.65 seconds. The kernel converts this to 11025 Hz mono 8-bit PCM; the SB16 ISA DMA buffer is kept below 16 MiB in a section reserved by the linker script.

## Building

Windows PowerShell (Clang + Zig + objcopy/llvm-objcopy):

```powershell
powershell -ExecutionPolicy Bypass -File scripts\\build.ps1
```

Linux/MSYS2:

```sh
make CC=x86_64-linux-gnu-gcc LD=x86_64-linux-gnu-ld
```

Output: `build/goros.elf`.

## Known limitations

GOROS is still under development. Applications run inside the kernel; full Unicode filenames, NTFS/exFAT, USB HID, GPU acceleration, a full network stack, true multi-process GUI isolation, and an advanced permission/ACL system are not yet supported. Display modes are for QEMU RAMFB; mode switching is not supported for other framebuffer devices. The file previewer currently shows the first 4 KiB of text files.

## GOROS 2.4 desktop / window / QEMU input

- Left or right Windows key (PS/2 E0 5B / E0 5C) opens/closes the G Start menu.
- When windows are created, an open spot is searched for; visible windows are not overlapped. If no space remains, the oldest window is minimized to the taskbar.
- Window dragging moves in steps of the window's own width/height + 16 px. Occupied target positions are rejected.
- A fullscreen window is displayed on its own; other windows are temporarily hidden and return when exited.
- 1920x1080 RAMFB and back-buffer support were added.
- QEMU SDL mouse capture is enabled: click inside the virtual machine window. Use Ctrl+Alt+G to release the mouse back to the host.

## PE64 / MinGW runtime synchronization fix

- The `kernel32` Critical Section API now uses the Windows x64 `RTL_CRITICAL_SECTION` memory layout.
- Owning thread ID and recursion count are tracked; re-entry from the same thread does not cause a deadlock.
- `InitializeCriticalSection`, `InitializeCriticalSectionEx`, `TryEnterCriticalSection`, `EnterCriticalSection`, `LeaveCriticalSection`, and `DeleteCriticalSection` work with the same ABI.
- This fix specifically targets the class of deadlocks seen during `DllMain` initialization of MinGW runtime DLLs such as `libstdc++-6.dll`.
- Confirmation that the hang is definitively resolved must be verified on the target machine with a GOROS build and `GorkemNET.exe` testing; QEMU/GOROS execution could not be performed in this environment.
