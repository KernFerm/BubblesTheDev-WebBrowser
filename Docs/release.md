# BubblesTheDev Web Browser 2.3.24

Release documentation for version `2.3.24`.

See the published release for its download link and installer checksum.

`2.3.24` includes the refreshed toolbar and tab strip and a security fix for a build dependency.

## Overview

This release updates the look of the browser window with a cleaner, modern desktop design. The redesign is implemented entirely as additions to the browser interface stylesheet.

The interface refresh does not change browser features, privacy protections, networking, data handling, keyboard shortcuts, settings, or profiles.

## Build Dependency Security

* Updated `plist` to `5.2.2` to address `GHSA-rwwr-mcmf-whxp`, without downgrading Electron Builder
* After the dependency update, npm audit reported zero known vulnerabilities; XML and binary plist smoke tests passed

## Improvements

### Tab Strip

* Rounded tab tops, lighter inactive tabs, and an accent line on the active tab
* Sleep and Wake controls with moon and sun icons
* Larger tab close buttons with an icon instead of a text label
* Refreshed new-tab button and slanted Bubbles menu button

### Toolbar

* Line-style Back, Forward, Reload, and Home icons with consistent sizing and a dimmed disabled state
* Rounded address bar with an accent focus ring
* Compact HOME, PAGE, LOCK, and WARN page indicator
* Restyled user-agent dropdown with a chevron
* Go button restyled in place with an accent tint
* Compact clock with evenly spaced digits
* Protection and Performance indicators with shield and gauge icons

### Themes And Layout

* Refreshed Graphite theme palette, which applies only when no accessibility contrast mode or preset is active
* Toolbar layout that stays on fewer rows in narrow windows and at higher zoom levels
* Clearer spacing in left and right vertical-tab layouts so controls are not covered by the menu button
* Tab close buttons and Sleep and Wake controls of at least 24 by 24 pixels
* New interface transitions are disabled when reduced motion is requested, and forced-colors styling is provided for the new icons
* All existing themes and accessibility settings remain available

## Visual Corrections Made During The Redesign

* Navigation buttons briefly showed their text labels instead of icons; this was corrected before release
* Simplified UI showed a duplicate new-tab button symbol and overlapping navigation labels; both were corrected, including the overlap that existed before this release
* The page indicator, Sleep and Wake controls, and some Ocean theme toolbar text lost contrast after the redesign; their contrast was restored

## Verification

The interface refresh was checked with the project's automated checks and a simulated visual review. The results below describe those UI checks, not a full installer test of `2.3.24`.

* Browser feature checks: 17 verification groups passed when run with line-ending normalization. The unmodified run still fails because of a pre-existing line-ending mismatch in the check.
* Security checks: 8 verification groups passed
* Feedback checks: 12 verification groups passed
* Localization checks still fail on a pre-existing locale manifest hash mismatch that is unrelated to this release
* Runtime trust-manifest verification: 22 of 22 entries match
* Simulated visual review of 99 combinations of window size, zoom level, theme, and accessibility mode:
  * single-row toolbar layouts increased from 33 to 83
  * layouts needing three or four toolbar rows fell from 10 to 3
  * layouts with overlapping controls fell from 14 to 0
  * layouts with below-threshold tab close-button contrast fell from 87 to 0
  * no tab close or Sleep controls smaller than 24 by 24 pixels remain
  * no new below-threshold contrast results remain

The visual review used simulated offscreen rendering with approximate contrast sampling. It is not a live-application test, a native Windows display-scaling test, or an accessibility certification.

## Known Limitations

* Live keyboard focus, hover, and pressed states, and Windows high-contrast (forced colors) mode, still need manual verification
* Native Windows display scaling was not directly tested
* The Performance indicator has low text contrast in the Sky and Ocean themes (pre-existing)
* In Focus mode, the dimmed page title is below the contrast threshold. Its contrast decreased slightly in this release but was already below the threshold before
* Back and Forward arrows are not mirrored in right-to-left layouts (pre-existing)
* Accessibility contrast presets do not fully override the selected theme's colors (pre-existing)
* Native operating-system menus, such as the Tools menu, are not styled by the browser

## Still In Place

* Bubbles Search continues to link to the official Bubbles Browser Android listing with a bundled icon
* Google Play image compatibility, path-specific privacy filtering, and website verification compatibility remain in place
* The bundled Windows media tools remain FFmpeg, ffprobe, and yt-dlp
* File Converter remains available from Tools > File Converter
* Universal Media Controls remain available from Tools > Media Controls
* Per-tab volume controls remain available from the Media Controls panel and tab context menu
* Clipboard History remains optional, local, and off by default
* Download Scheduler remains available for supported public HTTP and HTTPS downloads
* Privacy Protection remains local-first
* Subscription Tracker remains local and profile-based
* Virtual Machine Center remains a guide, not a VMware control bridge
* Developer Workspace remains a launcher, not a command runner
* AI Chat remains optional and local-Ollama based when the user enables it
* Local PDF tools, website apps, link safety, permission indicators, toolbar clock controls, and gaming or streaming performance controls remain available

Public support contact: support.bubblesthedev.webbrowser@gmail.com.

## Upgrade Notes

* The visual refresh does not change saved settings, themes, profiles, or accessibility preferences
* Standard profiles remain isolated with their own sessions, history, permissions, settings, and restored tabs
* Guest Mode remains non-persistent
* Optional profile PIN protection remains available
* Local AI processing, AI Chat, privacy-safe diagnostics controls, and accessibility preferences continue to work as part of the local-first browser model
* Managed updates continue to use the installer-based update model
* Disable Hardware Acceleration still requires a browser restart before Chromium GPU acceleration changes
* Developer Workspace remains a launcher, not a command runner or browser-control bridge
* Virtual Machine Center does not install VMware, create VMs, run Linux commands, or read VM files
* Subscription Tracker records are profile-local and unavailable in Guest or Incognito windows
* Existing OAuth account connections remain protected because sign-in parameters are not stripped by tracking URL cleanup
* Stronger cookie modes keep targeted authentication compatibility so normal sign-in and OAuth account connections can continue working

## Carried Forward From Earlier Releases

These features remain available in `2.3.24`, but they were introduced in earlier releases:

* File Converter, Universal Media Controls, Clipboard History, Per-Tab Volume Mixer, and Download Scheduler
* Privacy Protection Engine, Privacy Request Inspector, local privacy counters, tracking-parameter cleanup, cookie protections, CNAME tracker detection, malicious-request protection, and cryptomining protection
* Subscription Tracker and the Local Subscription Service Catalog
* Virtual Machine Center for VMware Workstation Pro and Linux virtual machine setup guidance
* Send Feedback shortcut with `Ctrl+Shift+F`
* AI Chat with optional local Ollama support
* Local PDF tools, website apps, link safety, permission indicators, toolbar clock controls, and gaming or streaming performance controls

## Virtual Machine Center Security Notes

Virtual Machine Center is a guide, not a virtualization bridge.

* VMware launches only after explicit user action
* VMware remains outside the browser trust boundary
* Linux guests do not receive browser cookies, passwords, history, open tabs, profile folders, AI Chat data, or browser IPC access
* Websites cannot detect VMware through Virtual Machine Center
* Websites cannot select ISO files, calculate ISO hashes, read local VM files, launch VMware, or execute host or guest commands
* The browser does not install VMware, run VMware installers, create virtual machines, automate VMware, or disable Windows security
* ISO hash calculation uses only the user-selected `.iso` file and does not upload ISO contents or hashes

## Subscription Tracker Security Notes

Subscription Tracker is a local profile tool.

* Manual records are stored in encrypted profile data
* Guest and Incognito windows cannot use the tracker
* Normal websites cannot access tracker IPC
* Normal Google profile sign-in does not request Gmail mailbox scopes
* Gmail discovery requires a separate explicit Gmail read-only consent flow before mailbox scanning can be used
* Gmail scan results remain unconfirmed until the user reviews them
* Gmail tokens remain encrypted in profile storage and are not exposed to the renderer
* The browser does not connect to banks, credit cards, payment services, cancellation services, cloud AI analysis, or a remote BubblesTheDev subscription database

## Package

Installer name defined by the build configuration:

`BubblesTheDev Web Browser_Installer_2.3.24.exe`

SHA-256:

Published separately with the final release artifact.

## Privacy And Security Notes

* The 2.3.24 visual refresh does not change how the browser stores, processes, or sends data
* No built-in telemetry or analytics services are part of the normal browser runtime
* Privacy Protection Engine statistics are local aggregate counters, not a remote browsing-history feed
* Diagnostics can remain local unless the user explicitly exports them or enables privacy-safe reporting
* Optional AI Chat uses local Ollama on the user's computer when enabled
* Optional anonymous feedback uses only the user's selected category, typed message, and optional basic technical details
* Public documentation avoids private setup details and focuses on what users need to know
