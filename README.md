# blood-ui-windows

The Windows half of [Blood](https://github.com/anomalyco/blood)'s `ui` library, written in Blood instead of C.

`ui` draws windows, buttons and text. On Windows its bottom layer is C, using DirectX 12. This replaces that layer with Blood code that calls Windows directly and draws with Vulkan. Programs don't change.

## Try it

You need Blood 0.0.22, the Windows SDK, and a graphics driver with Vulkan.

```
blood pkg lock
blood build counter --target x86_64-pc-windows-msvc -o counter.exe
blood build gallery --target x86_64-pc-windows-msvc -o gallery.exe
```

`counter` is a window with one button. `gallery` is Blood's checklist example.

## Use it

Copy `host`, `pkg/ui` and `pkg/abi` into your workspace, list them as members the way `workspace.blood` does, and depend on both `ui` and `host`:

```
Dep { name: "ui", allow_ffi: true }
Dep { name: "host", allow_ffi: true }
```

`pkg/ui` is Blood 0.0.22's own `ui` with two changes. Its Windows C files are gone, because two copies of the same functions can't be linked. Its limits on memory use (`@budget(max_heap_allocs: 0)`) are gone too, because they would count what this host uses. Its tests, examples and mobile parts are left out.

## What works

Windows, panels, full screen, mouse, keyboard, input methods, clipboard, hotkeys, screens with different scales, every shape `ui` draws, pictures, text, icons and screen readers.

`check` calls the host directly and prints the answers. Built once with this host and once with the C one, under Wine with software drawing:

- all 46 lines of answers are the same
- `counter` and `gallery` match pixel for pixel
- a frame with every kind of shape differs in 3 of 504,000 pixels, by one shade

## What doesn't, yet

- It has only run under Wine, not on a real Windows PC.
- Windows are always solid. The C host can let the desktop show through.
- Without Vulkan nothing is drawn. The C host falls back to drawing in software.
- Pressing things from a screen reader is written but untested, because Wine can't do it.
- Only 64-bit Intel and AMD.

The C host doesn't do glass, full-colour icons or haptics on Windows, and neither does this.

## Licence

MIT. The code follows Blood's C host closely and includes parts of Blood, which is MIT too: see `LICENSE.blood` and `THIRD-PARTY-NOTICES.blood.md`.
