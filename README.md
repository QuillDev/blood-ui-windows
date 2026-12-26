# nako-renderer

Native drawing and input in [Blood](https://github.com/anomalyco/blood). Use the portable packages without a UI toolkit, or use `host` with Blood’s `ui` on Windows.

## One desktop app on Windows, Linux and macOS

Use Blood 0.0.23 on a 64-bit target. Build with the Windows SDK, the Linux X11 and xkbcommon development libraries or the macOS SDK. On Windows and Linux the Vulkan loader is optional. The CPU draws the same commands if the driver is missing or lost. A later frame retries Vulkan. On macOS, Metal draws the frame on the GPU. If the shaders fail, the CPU draws it instead. If Metal cannot open, Core Graphics presents the CPU pixels. No UI kit or Vulkan SDK is needed.

For a separate workspace, include `desktop`, `paint`, `input`, `recovery`, `presenter`, `vulkan`, `win32`, `win32_vulkan`, `x11`, `x11_input`, `x11_text`, `x11_vulkan`, `appkit` and `metal`. Only the target's libraries are linked. Give the app `ffi: Ffi {}` and these dependencies:

```
deps: [
    Dep { name: "desktop", allow_ffi: true }
    Dep { name: "paint" }
    Dep { name: "input" }
]
```

Set the entry to `example.main`. Resize the window or press Escape to close it.

```blood
namespace example

pub fn main() -> u8 {
    provide { std.Unsafe } { provide { desktop.Host } {
        let win = desktop.Window.open("Example", 640, 400) ?? return 1
        defer desktop.Window.close(move win)
        let redraw = true
        loop {
            if redraw {
                redraw = false
                if win.frame() is .Some(frame) {
                    frame.clear(0x181828)
                    if !frame.quad(paint.Quad {
                        rect: std.simd.f32x4.from_array([24.0, 20.0, 160.0, 80.0])
                        fill: std.simd.f32x4.from_array([0.125, 0.25, 0.875, 1.0]).to_f16()
                    }, paint.Clip {}) { return 2 }
                    redraw = win.present(frame).is_none()
                }
            }
            let .Some(e) = win.next(!redraw) else { continue }
            match e {
                .Close => break
                .Key { phase: .Down, .. } => { if win.key(e) == .Some(.Escape) { break } }
                .Redraw | .Resize { .. } => redraw = true
                _ => ()
            }
        }
        0
    } }
}
```

Open, use and close the window on the main thread. On macOS open one window before starting any other AppKit event loop. `frame()` uses client pixels, as do pointer events. For a logical viewport use `vulkan.Frame.new(width_in_points, height_in_points, win.scale())` instead. The scale comes from the window DPI on Windows, the Xft.dpi desktop hint on X11 or the backing scale on macOS. `present` returns the rasterizer used, or `None` if nothing was shown. Process pending events before retrying.

`next(true)` waits, `next(false)` polls. Use `Text` for Unicode scalars. `next_with_modifiers` reads the same queue as `(event, modifiers)` pairs. On key down use `win.key(e)` for named keys and `win.shortcut(e)` for lowercase ASCII letters and digits. On macOS Command is `meta`, Option is `alt`, and shortcuts use physical ANSI positions. X11 uses XKB with UTF-8 Compose data and requests key repeat without synthetic releases. The desktop wrappers do not implement a full input method editor. `upload` and `forget` manage zero-based image slots with tightly packed RGBA bytes. `atlas` replaces a 2048×2048 grayscale glyph mask. The caller shapes the text. The renderer keeps the images and mask across driver changes.

## Use Blood's ui on Windows

`host` replaces the kit's C and DirectX 12 backend with Blood calling Windows directly. To build the two examples:

```
blood pkg lock
blood build counter --target x86_64-pc-windows-msvc -o counter.exe
blood build gallery --target x86_64-pc-windows-msvc -o gallery.exe
```

`counter` is a window with one button. `gallery` is Blood's checklist example.

Pin this repository as a submodule and list `host`, `paint`, `recovery` and `vulkan` as workspace members. The Windows calls require workspace access to `std.Unsafe`. Use one copy of the UI kit: either the example packages under `pkg` listed in `workspace.blood`, or a compatible kit such as `nako-ui/kit` without a second Windows host. Depend on both `ui` and `host`:

```
Dep { name: "ui", allow_ffi: true }
Dep { name: "host", allow_ffi: true }
```

`pkg/ui` is Blood 0.0.22's own `ui` with two changes. Its Windows C files are gone, because two copies of the same functions can't be linked. Its limits on memory use (`@budget(max_heap_allocs: 0)`) are gone too, because they would count what this host uses. Its tests, examples and mobile parts are left out.

## Share a frame between Vulkan and the CPU

For a native window you already own, include `paint` and `vulkan`. The app needs `ffi: Ffi {}`, `Dep { name: "vulkan", allow_ffi: true }` and `Dep { name: "paint" }`. Provide `std.Unsafe` and `vulkan.Driver` at entry. No UI library or Vulkan SDK is required.

Open one `vulkan.Device` with `.Win32 { instance, window }`, `.Xlib { display, window }`, `.Xcb { connection, window }`, `.Wayland { display, surface }`, `.Android { window }` or `.Offscreen`. Keep the native handles alive until `vulkan.Device.close(move device)`. Use a 64-bit target. For `.Xlib`, initialize Xlib threading before opening the display. For `.Xcb`, pass an `xcb_connection_t*` and a 32-bit window ID. For `.Wayland`, pass a `wl_display*` and its configured `wl_surface*`. The XCB and Wayland targets also work with `presenter.Presenter.present`.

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

## Use native windows directly

On Windows, `win32.Window` accepts CPU pixels and returns `input.Event` directly. `win32_vulkan.Window` adds automatic fallback. On Linux, `x11_vulkan.Window` adds the same fallback to the raw X11 API below. Both wrappers use `presenter.Presenter`, which can also draw to a window you own.

For an X11 window without a renderer, list `x11` in the workspace and add `Dep { name: "x11", allow_ffi: true }`. This uses libX11 directly, not the example kit. Build on 64-bit Linux with the X11 development library. Use `provide { std.Unsafe } { provide { x11.Xlib } { run() } }` from a local FFI-enabled entry point.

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

`next(false)` polls instead of blocking. Events include focus, motion, raw button and key transitions. Pixels go to a 24-bit X11 display with 32-bit little-endian RGB storage. For hover transitions too, use `next_input` with `x11_input.translate` or `x11_text.Keyboard.feed_input`. This is X11, not native Wayland.

## Draw on Android

`touch` is an arm64 `NativeActivity` example. Tap to move the square and change its colour, drag it, or press A to switch colours. The manifest uses the activity provided by Android. The app has no C, Java, Kotlin or widget toolkit code.

With Blood 0.0.23 and the Android NDK:

```
blood build touch --target android-arm64 --emit cdylib -o libtouch.so
```

Package the result at `lib/arm64-v8a/libtouch.so` in an APK with `touch/AndroidManifest.xml`, then align and sign it with Android build tools.

Use `touch/package.blood` as the app dependency and link example. Include `android`, `android_vulkan`, `paint`, `presenter`, `recovery` and `vulkan`. `android.start` installs the callbacks. Keep one `android_vulkan.Renderer` per activity, call `present` on the current window (or `present_frame` for an already recorded frame), `detach` before the window goes away and `close` when the activity is destroyed. `android.scale(activity)` gives pixels per dp. Images and the glyph mask survive window replacement. After Android locks a window for CPU drawing, Vulkan recovery waits for a new window.

`android.present` and `android.drain` are the CPU and raw input paths. For portable events add `input` and `android_input`, use `android_input.drain` and return false for keys the system should handle. The example doesn't provide mobile text composition or accessibility.

## Present on Apple platforms

For a standalone macOS window use `desktop` or `appkit.Window`. If your framework already owns a dedicated `CAMetalLayer`, include `metal_frame`, `metal`, `paint`, `presenter`, `recovery` and `vulkan`. Link Foundation, Metal, QuartzCore and libobjc in the final app. Provide `metal.Metal` on the main thread.

Create a `metal_frame.Renderer` with `new()` and pass the live layer pointer to `attach(layer)`. `present(frame, width, height)` takes the same recorded frame as the desktop and Android paths. Dimensions are physical pixels. A successful submission reports `Metal` for GPU drawing or `Cpu` for software drawing followed by a Metal blit. For raw pixels alone use `metal.Presenter`.

The renderer retains and configures the layer. `detach()` releases it but keeps images and the glyph mask for the next layer. If a replacement fails to attach, the existing binding stays in place. Finish with `metal_frame.Renderer.close(move renderer)`.

Tested on Apple silicon with a live macOS window and a separate layer. Mac Catalyst was cross-linked only. The iPhone SDK and hardware have not been tested.

## What works in the Windows ui adapter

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
- Fallback and recovery have been exercised with injected faults, not a physical driver reset.
- Pressing things from a screen reader is written but untested, because Wine can't do it.
- The Windows adapter has only been checked on x86-64.

The C host doesn't do glass, full-colour icons or haptics on Windows, and neither does this.

## Licence

MIT. The code follows Blood's C host closely and includes parts of Blood, which is MIT too: see `LICENSE.blood` and `THIRD-PARTY-NOTICES.blood.md`.
