# FrameGuide

**Frame your screenshot before you take it.** Set a transparent frame over any Windows app, then click and scroll through it until the content lines up. Click **Save** to capture just the area inside the frame.

[**Download FrameGuide.exe for Windows x64**](https://github.com/stjnu/FrameGuide/releases/latest/download/FrameGuide.exe) · [Release notes](https://github.com/stjnu/FrameGuide/releases/latest) · [简体中文](README.zh.md)

![FrameGuide framing a mountain landscape at 1200 × 675 pixels, with the size display above and the toolbar below](assets/preview-en.png)

## Take a 1200 × 675 screenshot

1. On an x64 PC running Windows 11 or [Windows 10 version 1703 or later](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setprocessdpiawarenesscontext#requirements), double-click `FrameGuide.exe`. No installation is required.
2. Open **Menu → Fixed Size…**, select **1200 × 675**, and click **OK**. Drag the border to place the frame. You can also right-click the border or tray icon to open the same menu.
3. Scroll the page or move the window underneath. Click **Save** and choose a location for your PNG or BMP. FrameGuide hides its controls and takes the screenshot before the file dialog opens.

## Choose what stays fixed

| What you need | Choose in the menu | How it works |
| --- | --- | --- |
| A wide cover, square avatar, or vertical post | **Aspect Ratio** → **16:9**, **1:1**, **9:16**, or another preset | Drag an edge or corner to resize while keeping the shape. Choose **Custom…** for your own ratio. |
| A set of screenshots with identical dimensions | **Fixed Size…** | Choose **800 × 600**, **1200 × 675**, or a custom size in pixels. Move the frame to a different part of the screen for each shot. |
| A before-and-after pair with matching edges | **Fixed Position…** | Confirm the current coordinates and dimensions or enter your own. Change the content underneath and click **Save** again. |

FrameGuide includes 13 preset ratios. Choosing **16:9 (1920x1080)** locks the ratio. The resolution in parentheses is an example. For a file exactly **1920 × 1080** pixels, enter those dimensions in **Fixed Size…**.

Only one lock can be active at a time. Click the highlighted padlock to release it. The app remembers the frame and lock mode when you exit.

## Move and adjust the frame

| Action | How |
| --- | --- |
| Move the frame | Drag the top handle or empty space on the bottom bar, or hold `Alt` and drag the border. Fixed Position keeps the frame in place. |
| Fine-tune an edge | Hover over an edge or corner and press an arrow key for 1 pixel, or hold `Shift` for 10. Available in free and ratio-locked modes. |
| Hide or show the frame | Press `Ctrl+Shift+H`. You can also click the tray icon to bring it back. |
| Save when the toolbar is off-screen | Right-click the border or tray icon and choose **Save Screenshot…**. |
| Change the appearance or language | Open **Menu** to choose the border color and thickness, toggle size information or always-on-top mode, or switch between English and Chinese. |

Fixed dimensions use physical screen pixels, with a minimum of **96 × 96**. The primary display starts at `(0, 0)`. Displays to its left or above can have negative coordinates. The whole capture area must fit on the connected screens. If you disconnect a monitor, use the tray menu to adjust the area or choose **Reset**.

## Downloads, settings and privacy

- **Download verification.** The executable is unsigned. Run `Get-FileHash .\FrameGuide.exe -Algorithm SHA256` in PowerShell from the download folder and compare the result with [SHA256SUMS.txt](https://github.com/stjnu/FrameGuide/releases/latest/download/SHA256SUMS.txt).
- **Local files.** FrameGuide saves screenshots to the folder you choose and does not upload them. It stores preferences in `FrameGuide.ini` beside the executable, with `%APPDATA%\FrameGuide\` as a fallback.
- **Network access.** Screenshots work offline. The toolbar displays a text ad. FrameGuide requests updates from `simplespc.cn/frameguide/ad.json` over HTTPS when the cache is missing, unusable, or 24 hours old. Offline, it uses cached or built-in ads. Clicking the ad opens its link in your browser.

FrameGuide is closed-source software. This repository hosts downloads, documentation and [issue reports](https://github.com/stjnu/FrameGuide/issues). GitHub’s automatic “Source code” archives contain only the documentation and preview images.
