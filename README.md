# blood-ui-windows

Native drawing and input in [Blood](https://github.com/anomalyco/blood). Use the portable packages without a UI toolkit, or use `host` with Blood’s `ui` on Windows.

`ui` draws windows, buttons and text. On Windows its bottom layer is C, using DirectX 12. This replaces that layer with Blood code that calls Windows directly and draws with Vulkan, or on the processor when there is no Vulkan. Programs don't change.

## Try it

You need Blood 0.0.23, and the Windows SDK.

```
blood pkg lock
blood build counter --target x86_64-pc-windows-msvc -o counter.exe
blood build gallery --target x86_64-pc-windows-msvc -o gallery.exe
```

`counter` is a window with one button. `gallery` is Blood's checklist example.

## Use it

Pin this repository as a submodule and list `host`, `paint`, `recovery` and `vulkan` as workspace members. The Windows calls require workspace access to `std.Unsafe`. Use one copy of the UI kit: either the example packages under `pkg` listed in `workspace.blood`, or a compatible kit such as `nako-blood-ui/kit` without a second Windows host. Depend on both `ui` and `host`:

```
Dep { name: "ui", allow_ffi: true }
Dep { name: "host", allow_ffi: true }
```

`pkg/ui` is Blood 0.0.22's own `ui` with two changes. Its Windows C files are gone, because two copies of the same functions can't be linked. Its limits on memory use (`@budget(max_heap_allocs: 0)`) are gone too, because they would count what this host uses. Its tests, examples and mobile parts are left out.

## Share a frame between Vulkan and the CPU

For a native window you already own, include `paint` and `vulkan`. The app needs `ffi: Ffi {}`, `Dep { name: "vulkan", allow_ffi: true }` and `Dep { name: "paint" }`. Provide `std.Unsafe` and `vulkan.Driver` at entry. No UI library or Vulkan SDK is required.

Open one `vulkan.Device` with `.Win32 { instance, window }`, `.Xlib { display, window }`, `.Android { window }` or `.Offscreen`. Keep the native handles alive until `vulkan.Device.close(move device)`. Use a 64-bit target. On X11 initialize Xlib threading before opening the display.

```blood
let frame = vulkan.Frame.new(128, 80, 2.0)
let ok = frame.quad(paint.Quad {
    rect: std.simd.f32x4.from_array([24.0, 20.0, 80.0, 40.0])
    fill: std.simd.f32x4.from_array([0.125, 0.25, 0.875, 1.0]).to_f16()
}, paint.Clip {})
```

Submit shapes in drawing order. An append returns false if the list is full. `device.present(frame, 256, 160)` returns false if the surface is temporarily unavailable. On a driver error, close it and use `frame.draw(mut surface, 256, 160)` with a `paint.Surface`. For textures and glyphs use `device.upload` and `device.render` with atlas updates, or `frame.draw_with` with the corresponding bitmaps and atlas. `device.pixels` reads offscreen pixels as BGRA bytes. The `recovery` package can schedule a retry using monotonic nanoseconds.

## Draw without a window

For the CPU renderer alone, list just `paint` in your workspace and add `Dep { name: "paint" }`. It needs no toolkit, FFI, display server or graphics driver. The Windows host uses the same renderer when Vulkan is unavailable.

```blood
let surface = paint.Surface.new()
if surface.begin(256, 160, (128, 80), 2.0, 0xff181828) {
    surface.quad(paint.Quad {
        rect: std.simd.f32x4.from_array([24.0, 20.0, 80.0, 40.0])
        fill: std.simd.f32x4.from_array([0.125, 0.25, 0.875, 1.0]).to_f16()
        radii: std.simd.f16x4.splat(12.0)
    }, paint.Clip {})
    let pixels = surface.pixels()
    assert pixels.len() == 256 * 160
}
```

Call `begin` for each frame with its pixel size, size in points, scale and background. It clears the drawing on success and leaves the last frame intact on invalid dimensions or scale. The background and output use `0xAARRGGBB`, top row first. Draw quads, triangles, strokes, images and glyph masks in the order you want them layered. The caller supplies shaped glyphs, handles input and presents the pixels.

## Open a Linux window

For a framework-independent window, list `x11` in the workspace and add `Dep { name: "x11", allow_ffi: true }`. This uses libX11 directly, not the example kit. Build on 64-bit Linux with the X11 development library. Use `provide { std.Unsafe } { provide { x11.Xlib } { run() } }` from a local FFI-enabled entry point.

```blood
fn run() needs { x11.Xlib, std.Unsafe } {
    let win = x11.Window.open(c"Example", 256, 160) ?? return
    defer x11.Window.close(move win)
    let surface = paint.Surface.new()
    let w = 256u32
    let h = 160u32
    loop {
        let .Some(event) = win.next(true) else { break }
        match event {
            .Close => break
            .Resize { width, height } => { w = width; h = height }
            .Redraw => ()
            _ => continue
        }
        if !surface.begin(w, h, (w, h), 1.0, 0xff181828) { break }
        // Draw the frame here.
        if !win.present(surface.pixels(), w, h) { break }
    }
}
```

`next(false)` polls instead of blocking. Events include focus, motion, raw button and key transitions. Pixels go to a 24-bit X11 display with 32-bit little-endian RGB storage. This is an opaque CPU path, not a full desktop shell: no text composition, clipboard, native Wayland or Linux GPU support yet.

## Draw on Android

`touch` is an arm64 `NativeActivity` example. Tap to move the square and change its colour, drag it, or press A to switch colours. The manifest uses the activity provided by Android. The app has no C, Java, Kotlin or widget toolkit code.

With Blood 0.0.23 and the Android NDK:

```
blood build touch --target android-arm64 --emit cdylib -o libtouch.so
```

Package the result at `lib/arm64-v8a/libtouch.so` in an APK with `touch/AndroidManifest.xml`, then align and sign it with Android build tools.

For your own app, include `android` and `paint` as workspace members. Allow FFI for `android` and link `android` in the app package, as in `touch/package.blood`. `android.start` installs the window and input callbacks and stores your context on the activity. Keep it until the activity is destroyed, not just until the window goes away. `android.present` draws a CPU frame on the current window. `android.drain` delivers raw pointer and key events on the main looper. Return false for keys the system should handle.

This is a basic synchronous drawing path, not a replacement for a full mobile shell. No Android Vulkan, text composition or accessibility integration yet.

## What works on Windows

Client-drawn frames support native move, resize, minimize, maximize and restore. `WM_DROPFILES` supplies escaped file URLs at drop time. Mouse input includes right and middle buttons, leave events and precise wheel deltas.

Windows, panels, full screen, mouse, keyboard, input methods, clipboard, hotkeys, screens with different scales, every shape `ui` draws, pictures, text, icons and screen readers.

`check` calls the host directly and prints the answers. Built once with this host and once with the C one, under Wine with software drawing:

- all 46 lines of answers are the same
- `counter` and `gallery` match pixel for pixel
- a frame with every kind of shape differs in 3 of 504,000 pixels, by one shade

Drawn on the processor, the answers are the same and no pixel is more than 2 shades out of 255 away. Set `BLOOD_UI_FORCE_WARP=1` to ask for it, as with the C host.

Panels, overlays, and windows that ignore the mouse let the desktop show through where nothing is drawn.

## What doesn't, yet

- It has had one quick try by hand on a real Windows PC, where it seemed to work. The comparisons above were all made under Wine.
- Windows' backdrop showing through an ordinary window is written but untested, because Wine has no backdrop.
- An ordinary window whose first frame is solid stays solid. The C host lets it change later.
- Starting over after losing the graphics card is written but untested.
- Pressing things from a screen reader is written but untested, because Wine can't do it.
- Only 64-bit Intel and AMD.

The C host doesn't do glass, full-colour icons or haptics on Windows, and neither does this.

## Licence

MIT. The code follows Blood's C host closely and includes parts of Blood, which is MIT too: see `LICENSE.blood` and `THIRD-PARTY-NOTICES.blood.md`.
