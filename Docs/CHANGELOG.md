# Changelog

This changelog summarizes notable release changes through version `2.3.24`.

## 2.3.24

### Security

- Updated the `plist` build dependency to `5.2.2` to address `GHSA-rwwr-mcmf-whxp` without downgrading Electron Builder.
- A fresh npm audit after the dependency update reported zero known vulnerabilities.

### Included

- Includes the toolbar, tab strip, and Graphite theme refresh documented in the `2.3.20` draft below.

## 2.3.20

Draft release notes for the visual refresh carried into `2.3.24`.

### Changed

- Refreshed the browser toolbar and tab strip with a modern visual design. The redesign is implemented entirely as stylesheet additions and does not change browser features, security, privacy, networking, or data handling.
- Tabs: rounded tab tops, an active-tab accent line, Sleep and Wake controls with icons, and icon-based close buttons.
- Toolbar: line-style Back, Forward, Reload, and Home icons; a rounded address bar with a focus ring; a compact HOME, PAGE, LOCK, and WARN indicator; a restyled user-agent dropdown and Go button; a compact clock; and Protection and Performance indicators with icons.
- Refreshed the Graphite theme palette. It does not apply when an accessibility contrast mode or preset is active.
- Improved responsive toolbar layouts for narrow windows and higher zoom levels, and spacing for left and right vertical-tab layouts.
- Increased tab close and Sleep or Wake control sizes to at least 24 by 24 pixels and improved close-button contrast.
- All existing themes and accessibility settings remain available.

### Fixed

- Fixed navigation buttons showing text labels instead of icons during the redesign.
- Fixed a duplicate new-tab button symbol in Simplified UI and the existing overlap of navigation labels in that mode.
- Restored text contrast for the page indicator, Sleep and Wake controls, and Ocean theme toolbar text after the redesign.

### Verification

- Browser feature checks passed 17 verification groups when run with line-ending normalization; the unmodified run still fails because of a pre-existing line-ending mismatch in the check.
- Security checks passed 8 verification groups, and feedback checks passed 12 verification groups.
- Localization checks still fail on a pre-existing locale manifest hash mismatch.
- Runtime trust-manifest verification matched 22 of 22 entries.
- A simulated visual review of 99 layouts increased single-row toolbar layouts from 33 to 83, reduced layouts needing three or four rows from 10 to 3, reduced overlapping controls from 14 to 0, and reduced below-threshold close-button contrast from 87 to 0. This review used simulated rendering and is not a live-application test or an accessibility certification.

### Known Limitations

- Live keyboard focus, hover, and pressed states, Windows high-contrast mode, and native Windows display scaling still need manual verification.
- The Performance indicator has low text contrast in the Sky and Ocean themes.
- In Focus mode, the dimmed page title is below the contrast threshold.
- Back and Forward arrows are not mirrored in right-to-left layouts.
- Accessibility contrast presets do not fully override the selected theme's colors.
- Native menus, such as the Tools menu, use operating-system styling.
- The dimmed Focus mode page title lost a little contrast in this release; it was already below the threshold before.

## 2.2.01

### Security

- Updated `semver` to `7.8.6` and `5.7.3` to address a range-parsing denial-of-service advisory.
- Kept Electron Builder at `26.18.0`. The npm dependency audit reported zero known vulnerabilities after the update.

## 2.1.85

### Updated

- Updated to Electron `45.7.0` with Chromium `156.0.8078.129`.
- Aligned the Chromium fallback and verified the runtime trust manifest.

## 2.1.70

### Updated

- Updated the browser runtime to Electron `45.6.0`.
- Updated the bundled Windows FFmpeg and ffprobe tools to `9.1` and yt-dlp to `2026.11.23`.
- Patched build dependencies by updating cross-spawn to `7.1.2` and tar to `8.1.0`. The npm dependency audit reported no known vulnerabilities after the update.

## 1.5.20

### Updated

- Updated Electron to `45.4.1` and aligned browser-owned Chromium fallback metadata with Chromium `156.0.8078.100`.
- Refreshed runtime trust-manifest hashes and security verification for the current runtime files.
- Kept the existing browser feature set and local-first privacy controls in place.

## 1.5.10

### Fixed And Updated

- Added the Android promotion icon as a packaged root runtime asset so it loads in installed and protected builds.
- Verified the promotion HTML and icon are present together in the protected release stage.
- Updated Electron to `45.3.2`.
- Kept the Google Play image compatibility and path-specific privacy-rule correction from `1.5.04`.

## 1.5.04

### Fixed

- Fixed the bundled Bubbles Browser icon not loading in the Android promotion on the Bubbles Search Engine page.
- Removed the close button and dismissal behavior from the Android promotion.
- Kept the official Google Play destination and no-referrer link behavior in place.
- Fixed Google Play Store app icons and screenshots being blocked after opening the Android listing.
- Corrected ABP host-plus-path rule handling so path-specific tracker rules no longer block an entire content-delivery domain.
- Added regression coverage confirming legitimate Google Play images load while matching tracker paths remain blocked.

## 1.5.02

### Updated

- Updated Electron to `45.3.1` and aligned browser-owned Chromium fallback metadata with its Chromium 156 runtime.
- Updated JavaScript Obfuscator to `5.10.1`, sanitize-html to `2.18.2`, and tldts to `7.4.28`.
- Added a compact, dismissible Bubbles Browser for Android promotion to the Bubbles Search Engine page using the official Google Play listing.
- Kept the app promotion local to the browser profile and configured its store link to omit referrer information.
- Refreshed runtime trust-manifest hashes and security verification for the current runtime files.

### Still In Place

- Retained the Cloudflare verification compatibility fixes and active-tab Privacy Protection counter handling from `1.4.65`.
- Kept the existing local-first privacy, profile, utility, accessibility, and optional local AI features.

## 1.4.65

### Fixed

- Fixed Cloudflare Challenge and Turnstile pages that could remain stuck after human verification.
- Replaced the global Chromium Canvas-readback block with per-document Canvas protection so security verification pages can temporarily use native browser signals.
- Added a narrow Cloudflare verification compatibility rule that preserves required challenge scripts, request headers, and cookies.
- Preserved Chromium-generated Client Hints instead of independently spoofing values that could conflict with the page's JavaScript environment.
- Normalized Electron 45 web-request metadata so blocked ads and trackers are assigned to the correct active-tab Privacy Protection counters.
- Updated runtime trust-manifest hashes and regression checks for the compatibility changes.

## 1.4.60

### Security And Maintenance

- Updated Electron to `45.2.1`.
- Updated vulnerable transitive dependencies, including `follow-redirects`, `glob`, `minimatch`, and `brace-expansion`, without downgrading Electron Builder or JavaScript Obfuscator.
- Refreshed package-lock dependency metadata; `npm audit` reports zero known vulnerabilities.
- Verified the security, privacy protection, end-user utility, packaging, ASAR, and obfuscation dependency paths.
- Kept the existing browser feature set in place with no new headline browser features.

## 1.4.30

### Fixed

- Restored automatic update checks while the welcome and Profile Manager screen is open.
- Kept slower profile-only background services deferred until a profile is selected, preserving responsive profile startup.
- Added a security verification check to prevent update initialization from moving behind profile selection again.

## 1.4.25

### Updated

- Updated Electron Builder to `26.18.0`.
- Applied available transitive dependency fixes for `ip-address` and `undici` and removed the obsolete vulnerable `zod` dependency chain.
- Refreshed package-lock dependency metadata; `npm audit` reports zero known vulnerabilities.
- Kept the existing browser feature set in place with no new headline browser features.

## 1.4.10

### Updated

- Updated Electron to `45.0.0` and aligned browser-owned Chromium fallback metadata with the Chromium 156 release line.
- Updated sanitize-html to `2.18.1` and tldts to `7.4.19`.
- Refreshed package-lock dependency metadata for the current build.
- Verified the bundled FFmpeg `9.0.2`, ffprobe `9.0.2`, and yt-dlp `2026.08.19` Windows tools and refreshed their local integrity records.
- Confirmed the current source tree reports zero issues in Snyk Code static analysis.
- No new browser features are included in this general maintenance update.

## 1.3.150

### Updated

- Updated Electron to `44.7.1`.
- Updated Electron Builder to `26.17.0`.
- Updated DOMPurify to `3.4.17`.
- Refreshed package-lock dependency metadata for the current build.
- No new browser features are included in this general maintenance update.

## 1.3.145

### Updated

- Updated Electron to `44.7.0`.
- Updated Axios to `1.20.0`.
- Updated `tldts` to `7.4.18`.
- Refreshed package-lock dependency metadata for the current build.
- No new browser features are included in this dependency maintenance update.

## 1.3.140

### Updated

- Updated Electron to `44.5.1`.
- Updated JavaScript Obfuscator to `5.9.0`.
- Updated sanitize-html to `2.18.0`.
- Updated `tldts` to `7.4.16`.
- Removed the unused vulnerable node-forge dependency.
- Updated Electron Builder's download dependency path to `@electron/get 5.1.0`, removing the vulnerable transitive `sprintf-js` chain.
- Refreshed package-lock dependency metadata; `npm audit` reports zero known vulnerabilities.
- No new browser features are included in this dependency and security maintenance update.

## 1.3.130

### Updated

- Updated Electron to `44.4.5`.
- Updated DOMPurify to `3.4.16`.
- Updated JavaScript Obfuscator to `5.8.0`.
- Updated `tldts` to `7.4.15`.
- Updated the bundled FFmpeg and ffprobe tools to `9.0.2`.
- Updated the bundled yt-dlp tool to `2026.08.19`.
- Refreshed package-lock dependency metadata for the current build.
- No new browser features are included in this dependency maintenance update.

## 1.3.120

### Updated

- Refreshed dependency metadata for the current packaged build.
- Refreshed the Electron dependency line to the current Electron 44 line used by this build.
- Refreshed the local dependency audit state; `npm audit` reports zero known vulnerabilities.
- No new headline browser feature is included in this maintenance update.

## 1.3.115

### Updated

- Updated public documentation and release-facing version references for the `1.3.115` line.

## 1.3.110

### Security

- Completed a Snyk Code cleanup pass for the current source tree; static analysis now reports zero open issues.
- Hardened local browser page rendering against DOM XSS by avoiding unsafe HTML insertion for user-controlled location and search data.
- Hardened Send to Device private-LAN routing, mobile share page rendering, and same-network destination validation.
- Hardened OAuth desktop loopback callback handling with stricter localhost host checks and state validation.
- Hardened Privacy Protection rule compilation against unsafe object-key use from downloaded or bundled rule data.
- Hardened optional Ollama setup helpers with safer temporary-file path validation and guarded loopback-only readiness checks.
- Updated runtime trust-manifest hashes for the changed security-sensitive runtime files.

### Updated

- Updated public documentation for the `1.3.110` release line while keeping personal, local-machine, token, and account details out of release docs.

## 1.3.105

### Added

- Added `Tools > File Converter` for local file conversion with file picker access, detected file families, valid shared output format choices for mixed batches, output-folder selection, batch-safe limits, visible queued/converting/completed/failed/cancelled progress, cancellation, image width/height resize, quality and bitrate options, metadata-removal guidance, transparency warnings for JPG output, local text, markup, XML, YAML, RTF, CSV, TSV, DOCX text-extraction, and ODT text-extraction conversion, ffmpeg-backed audio/video conversion where the bundled local converter is available, local PDF copy handling, and unsupported-file messaging.
- Expanded File Converter support with local XLSX and ODS text/table extraction outputs, plus ZIP archive manifest conversion to TXT or JSON without extracting or executing archive contents.
- Expanded File Converter archive inspection with TAR, TGZ, and GZIP manifest output, and added ffmpeg-backed image output choices for WebP, BMP, GIF, TIFF, AVIF, and ICO where the bundled local converter supports them.
- Added File Converter controls for sample rate, audio channels, frame rate, and rotation options for applicable local media conversions.
- Added a per-result File Converter `Show File` action so users can reveal a completed converted file directly in the operating system file manager.
- Added `Tools > Media Controls` as a browser-owned Universal Media Controls panel for active media tabs with local tab title/site display, site-provided media title/artist where available, play or pause, previous/next where supported, mute, per-tab volume, and Go to Tab.
- Added per-tab volume controls through the shared media state system and tab context menu, including 0-100% levels, visible slider and numeric percentage controls, reset to 100%, mute/unmute behavior, and session-lifetime volume state without changing Windows master volume.
- Added `Tools > Clipboard History` with Off, 10 item, 25 item, and 50 item modes, Session only, 1 hour, 24 hours, 7 days, and Keep until removed retention choices, local profile storage where persistence is allowed, Copy Again, Pin, Delete, Clear All, and Hide Clipboard Previews for streaming or screen-sharing privacy.
- Added clearer Clipboard History off-state guidance and a one-click Turn On action so users understand that copied text is saved only after the local tool is enabled.
- Added `Tools > Download Scheduler` for local scheduled HTTP/HTTPS downloads with URL, local scheduled time, optional destination folder, Download Now, status, Start Now, Reschedule, Cancel Schedule, and Remove actions.
- Added Download Scheduler quick time choices and custom per-item reschedule date/time controls.
- Added verification coverage for missed scheduled downloads so persisted due items are picked up after the scheduler service restarts.
- Added focused `npm run test:end-user-utilities` verification coverage for the new end-user utilities.
- Added broader automated verification for Clipboard History limits, pinned entries, profile isolation, Guest and Incognito non-persistence, Download Scheduler profile isolation, File Converter batch limits, oversized-file handling, malformed document handling, safe output naming, and original-file preservation.

### Security

- Added `npm run security:scan` as a single local scan command for dependency audit plus browser feature security verification.
- Updated transitive dependency overrides so the current npm audit reports zero known vulnerabilities.
- File Converter uses trusted OS file and folder pickers, bounded batch size, bounded source-file size, safe output naming, and local conversion only.
- File Converter now limits excessive active conversion jobs and verifies generated output paths remain inside the selected output folder.
- ZIP archive handling rejects unsafe archive entry paths and only writes a local manifest/list output.
- TAR/TGZ archive handling also rejects unsafe archive entry paths and writes a manifest/list only.
- Clipboard History defaults off, excludes sensitive-looking clipboard text where detectable, and suppresses capture from password-style fields observed by the browser preload.
- Download Scheduler stores schedules locally in encrypted profile data, validates optional local destination folders, is unavailable in Guest and Incognito windows, rejects non-HTTP(S) source URLs, blocks localhost/private-network background download targets, and starts scheduled downloads through Chromium's existing browser download path.
- Download Scheduler only accepts known schedule states, rejects arbitrary status values, updates scheduled records when Chromium reports completed, cancelled, or failed downloads, and keeps cancelled or removed records local to the active browser profile.
- Media Controls, per-tab volume controls, Clipboard History, File Converter, and Download Scheduler now use per-tool IPC rate limits in addition to trusted browser UI checks.
- Media Controls and per-tab volume controls are exposed only through trusted browser UI and narrow IPC, so ordinary websites cannot enumerate other tabs, read other tab titles, or control another tab.
- The new utility preload bridge does not expose generic shell, command, eval, arbitrary file read, or arbitrary file write APIs.
- YouTube playback compatibility was tightened so YouTube-owned playback, media, API, thumbnail, and asset requests are preserved while obvious ad-network blocking remains separate.

### Updated

- Replaced Desktop update-note folder creation with a local in-browser `bubbles://whats-new` tab that opens once after a newly installed version launches.
- Added a manual `Menu Bar > What's New` entry so users can reopen bundled release notes later without creating Desktop folders or extra note files.
- Updated runtime trust-manifest coverage for the new utility service and changed browser runtime/preload surfaces.
- Expanded end-user utility verification for safe text-format conversion, clipboard retention pruning, scheduler cancel/remove behavior, unsupported conversion failures, local-only profile isolation, temporary-context behavior, and File Converter failure safety.
- Updated release-facing documentation for version `1.3.105`.

## 1.3.045

### Added

- Added a centralized local Privacy Protection Engine for ad blocking, tracker blocking, tracker classification, tracking URL parameter cleanup, source metadata, bootstrap tracker entities, and privacy-report details.
- Added local filter-source metadata for EasyList, EasyPrivacy, AdGuard filters, Peter Lowe's list, DuckDuckGo Tracker Radar, URLHaus, Fanboy optional lists, and NoCoin-compatible cryptomining protection sources.
- Added URLHaus-style host-file parsing and dedicated malicious-request and cryptomining-request counters for security and NoCoin-compatible sources.
- Added chunked async parsing for maintained privacy-list updates so large list compilation can yield back to the app instead of blocking the UI for one long parse.
- Added network-rule and cosmetic-rule deduplication with source attribution preserved when the same rule appears in multiple lists.
- Added non-sensitive engine diagnostics for duplicate rules merged, last compilation time, and compiled database size.
- Added OAuth-safe tracking parameter cleanup so known tracking parameters can be removed without stripping legitimate sign-in parameters such as `state`, `code`, `client_id`, `redirect_uri`, `nonce`, or PKCE values.
- Added a narrow browser compatibility allowlist for sign-in, CAPTCHA, payment, streaming, and release-download flows so privacy blocking is less likely to break common sites.
- Added a Privacy & Security Ad & Tracker Protection status card showing loaded protection rules, tracker entities, configured source lists, and local aggregate privacy counters.
- Added local privacy counter ranges for Today, 7 Days, 30 Days, and All Time without storing full browsing history.
- Added profile-local privacy counter storage so each standard browser profile keeps its own ad, tracker, fingerprinting, cookie, cleanup, CNAME, cosmetic, compatibility, malicious-request, and cryptomining totals.
- Added visible privacy counter scope in Privacy & Security so users can tell whether counters are saved for the current profile or temporary for the current private window.
- Added profile-local privacy list controls so optional lists can be enabled or disabled from Privacy & Security before the next list update.
- Added privacy update status fields for last successful update, next automatic update, and update interval.
- Added bounded cosmetic filtering so supported `domain##selector` rules can hide obvious ad containers locally after page load.
- Added WebRTC local IP protection settings with recommended and strict modes, plus restart handling for Chromium's WebRTC IP policy.
- Added WebGL vendor/renderer masking and `WEBGL_debug_renderer_info` protection inside the existing JavaScript fingerprinting protection path.
- Added advanced JavaScript fingerprinting reductions for DNT/GPC request headers, media-device enumeration labels, screen color depth, OfflineAudioContext, strict-mode timezone normalization, and sensor-style browser APIs.
- Added profile-local cookie protection modes: allow cookies, block known tracking cookies, block third-party cookies, or block all non-auth cookies.
- Added custom local privacy allow/block rules for advanced users.
- Added per-site privacy exceptions with a Reload Without Protection action for broken-site recovery.
- Added temporary Guest and Incognito site privacy controls so a broken page can be relaxed for the current private window without saving a permanent profile exception.
- Added per-site privacy controls for ads, trackers, tracking-parameter cleanup, cookie protection, and cosmetic ad-placeholder hiding.
- Added grouped Known Tracking Companies details in Site Privacy Report with local request counts, domains, categories, reasons, and matched rules.
- Added a local Privacy Request Inspector for the current tab so users can review recent blocked requests, compatibility allow rules, tracking-parameter cleanup, cookie protections, cosmetic filtering, fingerprinting protections, matched rules, and source lists without displaying full query strings.
- Added first-party or third-party labels, rule-priority labels, and local risk labels to Privacy Request Inspector entries so users can understand why a request was handled.
- Added a local Protection Self-Test in Privacy & Security for checking ad blocking, tracker blocking, tracking-parameter cleanup, and OAuth compatibility without browsing to or uploading test URLs.
- Upgraded the toolbar protection indicator into an anchored browser-owned Privacy Protection pop-out with local profile or temporary-session counters and direct access to Site Privacy Report and Privacy & Security.
- Added Chromium-style local QR code generation for page sharing with medium error correction, version and format bits, data block interleaving, and mask scoring.
- Added Export Local Privacy Summary in Privacy & Security so users can save a privacy-safe JSON summary of local protection settings, counters, list health, and host-only site exceptions.
- Added a Saved Site Exceptions And Controls dashboard in Privacy & Security so users can see which local site exceptions or per-site control changes are saved for the current profile.
- Added Clear Site Exceptions And Controls for removing only saved per-site privacy relaxations without deleting custom privacy rules, counters, bookmarks, passwords, profiles, downloads, accounts, or other browser data.
- Added visible compatibility-rule counts and compatibility-protection counters in privacy reporting.
- Added non-blocking CNAME tracker alias detection and local tracking-cookie stripping for known tracker responses.
- Added Reset Privacy Protection Settings so a profile can clear custom privacy rules and site exceptions without deleting bookmarks, passwords, profiles, downloads, accounts, or other browser data.

### Security

- Privacy Protection Engine data remains local-first and does not upload browsing history, URLs, tracker detections, cookies, user identifiers, OAuth data, or privacy statistics to BubblesTheDev Web Browser servers.
- Filter parsing treats list data as untrusted text, ignores unsupported rules safely, avoids code execution, limits list size, deduplicates domain rules, and falls back to bootstrap protection when no cache is available.
- Runtime diagnostics redaction now covers sensitive-looking bearer tokens, authorization/cookie lines, sensitive key-value pairs, sensitive URL parameters, and error stack text before diagnostic details are stored.
- Downloaded privacy lists are sanity-checked before activation, including maximum size, maximum rule count, supported-rule ratio, approved HTTPS source host, and total compiled-rule limits.
- Security and cryptomining protection rules are not bypassed by ordinary per-site ad or tracker relaxations.
- Cosmetic selectors are filtered for unsafe selector text and capped per page before browser-owned CSS injection is used.
- WebRTC protection uses Chromium's IP handling policy instead of fully disabling WebRTC, so calls and conferencing can remain usable.
- WebGL protection returns generic Chromium-style renderer details instead of exact GPU strings.
- Strict JavaScript fingerprint protection normalizes or removes high-entropy browser surfaces while Balanced keeps compatibility-sensitive APIs more available.
- Privacy list loading now tries the current compiled cache, then the previous known-good compiled cache, then the bundled bootstrap protection list.
- Cookie protection keeps authentication compatibility so normal sign-in flows can continue working.
- Per-site privacy controls are origin-scoped, profile-local, and do not expose site-control choices to normal websites.
- Site Privacy Report now shows richer local-only protection details such as domain, known entity, category, decision, reason, matched rule, and source list where available.
- Privacy Request Inspector uses current-tab in-memory report data and does not upload request details or create a permanent request-history database.
- Protection Self-Test uses built-in sample requests locally and does not browse, download, upload, or contact those sample sites.
- Local Privacy Summary export does not include browsing history, full URLs, query strings, cookies, passwords, tokens, page content, tab events, or feedback messages.
- Saved site-control dashboard entries show host-level information only and stay inside the current browser profile.
- Guest and Incognito windows do not save permanent custom privacy rules, permanent site exceptions, privacy counters, or request-report history.
- Temporary Guest and Incognito site-control changes remain available only for the current private window and are not written into standard profile storage.

### Updated

- Updated runtime trust-manifest and security verification coverage for the Privacy Protection Engine and privacy filter source metadata.
- Updated the Chromium runtime fallback metadata to the Electron 44 / Chromium 152 release line.
- Updated toolbar protection verification coverage for the anchored Privacy Protection pop-out toggle flow.
- Updated QR code verification coverage for the local Chromium-style QR generator.
- Updated Privacy & Security verification coverage for local privacy summary export and saved site-control clearing.
- Updated Privacy & Security verification coverage for the local protection self-test and richer inspector labels.
- Added `npm run test:privacy-engine` verification coverage.

## 1.3.005

### Added

- Added `Tools > Subscription Tracker` for local recurring-service tracking.
- Added encrypted profile-local manual subscription records with service name, category, status, price, currency, billing frequency, renewal date, trial end date, account email, manage URL, website, and notes.
- Added dashboard counts for active subscriptions, trials, upcoming renewals, price changes, possible duplicates, and estimated monthly/yearly costs by currency.
- Added subscription search, status filtering, category filtering, sorting, editing, deletion, privacy blur, and CSV export.
- Added a visible optional Gmail discovery section that keeps Gmail read access separate from normal Google profile identity sign-in.
- Added a separate Gmail read-only OAuth flow for Subscription Tracker.
- Added bounded manual Gmail scanning with local deterministic classification and a user review queue.
- Added multiple email-address management and selected-subscription savings calculation.
- Added a bundled Local Subscription Service Catalog that improves service-name recognition with public provider-reference data.

### Security

- Subscription Tracker data is stored in a dedicated encrypted profile-data bucket instead of the OAuth connected-account secret bundle.
- Subscription Tracker is blocked in Guest, Incognito, locked-profile, and untrusted-renderer contexts.
- Normal Google profile sign-in does not request Gmail mailbox scopes.
- Gmail discovery remains behind a separate explicit Gmail read-only consent requirement.
- Gmail tokens remain in encrypted profile storage and are not exposed to renderer-facing APIs.
- Subscription Tracker does not connect to banks, credit cards, payment services, cancellation services, cloud AI analysis, or a remote BubblesTheDev subscription database.
- The Local Subscription Service Catalog contains public service metadata only and is not a user subscription database.

### Updated

- Added Subscription Tracker documentation.
- Added Subscription Tracker verification coverage.
- Added Local Subscription Service Catalog validation coverage.
- Updated runtime security checks for Subscription Tracker IPC, encrypted storage, Gmail-scope separation, and catalog integrity.

## 1.3.001

### Added

- Added Virtual Machine Center inside Developer Workspace for beginner VMware Workstation Pro guidance, official Broadcom links, approved Ubuntu 26.04 LTS and Linux Lite 8.0 ISO choices, local host architecture guidance, local ISO SHA-256 calculation, Linux setup instructions, safe VM defaults, storage guidance, and troubleshooting.
- Added `Tools > Virtual Machine Center` as a direct menu entry so the VM guide can open without going through Developer Workspace first.
- Added per-ISO-card `Verify ISO` actions with local SHA-256 match / mismatch results where expected hashes are configured.
- Added visible storage warning guidance for ISO files, VM disks, and snapshot growth.
- Added pop-out Virtual Machine Center installation guides with an `OK` close button.
- Added pop-out Linux command lists with OS selection for Ubuntu and Linux Lite commands.
- Added `Ctrl+Shift+F` as a Send Feedback shortcut.
- Added the Send Feedback shortcut reminder and feedback button inside Virtual Machine Center.

### Security

- Virtual Machine Center does not install VMware, automate VMware, create virtual machines, execute guest commands, read guest files, read VM memory, disable Windows security, create firewall rules, or expose ISO selection, VMware detection, host architecture, local hashes, or VM details to normal websites.
- VMware Workstation Pro remains an external Windows application, and Linux guests remain isolated from browser internals.
- ISO verification runs locally from a user-selected `.iso` file and does not upload ISO contents or hashes.
- Command Prompt and PowerShell remain removed from Developer Workspace.

### Updated

- Updated the shortcut key guide with the `Ctrl+Shift+F` Send Feedback shortcut.
- Updated release-facing documentation and EULA wording for version `1.3.001`, including third-party software license guidance.
- Updated `build/LICENSE.txt` and `docs/EULA.md` so the installer license and docs EULA match.
- Updated the website copy for version `1.3.001`.

## 1.2.500

### Added

- Added Developer Workspace under `Tools > Browser Features` for launching supported local developer applications and developer websites from trusted browser UI.
- Added official install-page buttons for supported developer apps that are not found locally. These buttons open the official website and do not silently download or install anything.
- Added Visual Studio Code actions for opening an explicitly selected file, selected folder, or the normal Downloads folder.
- Added local custom developer app management with add, rename, remove, and favorite controls.
- Added Developer Workspace web tools for developer websites such as GitHub, github.dev, vscode.dev, MDN, npm, StackBlitz, CodeSandbox, CodePen, JSFiddle, and Replit.
- Added `Tools > Browser Features > Toolbar Clock` for choosing local time or UTC and normal 12-hour or military 24-hour time.
- Added a `Restart Browser` button and restart prompt when Disable Hardware Acceleration has a pending browser restart.

### Fixed

- Fixed main `index.html` startup loading reliability by sanitizing renderer query values and retrying through a trusted fallback load path before showing a load error.
- Fixed Developer Workspace selected-file and selected-folder launch result handling so the UI receives the completed launch result instead of an unresolved promise.
- Refined toolbar navigation icon sizing so back, forward, refresh, and home controls are visually closer in size.
- Removed heavy visible card backgrounds from the toolbar navigation controls and clock.

### Security

- Developer Workspace launches external applications outside the browser trust boundary.
- Developer Workspace does not expose browser cookies, passwords, profile folders, browsing history, open tabs, page contents, AI Chat data, browser IPC, or browser internals to launched applications.
- Websites cannot use Developer Workspace to detect installed developer apps or launch local programs.
- No command runner, shell execution API, remote debugging channel, local browser-control server, process injection, or app-to-browser command channel was added.

### Updated

- Updated release-facing documentation for version `1.2.500`.
- Updated the runtime trust manifest after browser runtime and preload changes.

## 1.2.430

### Added

- Added broader gaming support detection for many current, EA-published, Steam-distributed, and future-facing PC games.
- Added clearer public gaming-support wording that explains the browser does not bypass anti-cheat, modify games, inject into game processes, or interfere with gaming security systems.
- Added release-facing documentation for the Performance panel controls that let users disable Chromium hardware acceleration after a browser restart or use Lower GPU Usage Mode during active sessions.

### Fixed

- Smoothed the performance policy flow for multi-monitor users who keep the browser open while Fortnite, OBS, or Streamlabs are running on other monitors.
- Reduced repeated native frame-rate, background-throttling, and process-priority calls when the browser performance policy has not actually changed.
- Kept game and streaming detection active when the game is running but OBS, Streamlabs, or the browser is the focused window.
- Patched the vulnerable transitive `nanoid` dependency resolved by the npm audit report.

### Updated

- Bundled `yt-dlp.exe` was updated to version `2026.07.06`.
- Updated the runtime trust manifest after browser runtime performance changes.
- Updated release-facing documentation for version `1.2.430`.

### Notes

- `npm audit` reports zero known vulnerabilities after this update.
- Game launchers alone do not activate gaming optimization; a detected game process, fullscreen/borderless game window, or relevant game/streaming context is still required.
- Gaming support does not bypass anti-cheat, modify games, inject into game processes, or interfere with gaming security systems.
- Disable Hardware Acceleration and Lower GPU Usage Mode remain available in the Performance panel.
- AI Chat remains optional and disabled after install.

## 1.2.425

### Added

- Added a visible Disable Hardware Acceleration toggle in the Performance panel for users who stream, record, or play games while the browser is open.
- Added current-launch hardware acceleration status in the Performance panel so users can see whether Chromium GPU acceleration is currently enabled or disabled.
- Added restart-required messaging when the saved hardware acceleration choice differs from the current running browser session.

### Updated

- The saved hardware acceleration setting is now applied during startup before browser windows are created.
- Added a non-sensitive startup fallback for the hardware acceleration preference so the setting can still apply early when the encrypted browser state is not available yet.
- Updated release-facing documentation for version `1.2.425`.

### Notes

- Hardware acceleration changes require a browser restart.
- Lower GPU Usage Mode remains available as a separate live performance setting.
- AI Chat remains optional and disabled after install.

## 1.2.420

### Fixed

- Fixed optional Ollama installer verification so the downloaded official Ollama setup file is checked correctly before it is run.
- Improved optional Ollama setup failure handling so the Retry prompt can show a safe reason for the failure.
- Repaired the Windows installer path for machines with a stale BubblesTheDev uninstall entry where the old uninstaller file is missing.
- Reduced installer dashboard clipping by moving Ollama Runtime and AI Models near the top and compacting the row layout.

### Updated

- Kept Ollama installer helper files out of protected obfuscation so installer-time setup remains reliable.
- Improved live optional Ollama setup progress state updates.
- Updated release-facing documentation for version `1.2.420`.

### Notes

- AI Chat remains optional and disabled after install.
- AI models are still downloaded later from `Tools > AI Chat`, not during installation.
- The installer-based update workflow remains unchanged.

## 1.2.411

### Fixed

- Removed the unhandled installer dashboard Retry button from the optional Ollama setup view.
- Clarified the optional Ollama setup failure prompt so Retry runs setup again and Cancel continues installing the browser without AI.
- Kept optional Ollama setup separate from AI Chat enablement and model downloads.

### Updated

- Updated the Ollama installer verification test so fake dashboard action buttons are rejected.
- Updated release-facing documentation for version `1.2.411`.

### Notes

- AI Chat remains optional and disabled after install.
- AI models are still downloaded later from `Tools > AI Chat`, not during installation.
- The installer-based update workflow remains unchanged.

## 1.2.410

### Added

- Added a standalone AI Chat panel and AI Chat pop-out window for optional local Ollama chat.
- Added a visible responding status above the AI Chat prompt that names the local model currently generating an answer.
- Added optional official Ollama installer setup with HTTPS source allowlisting, DNS/private-network checks, PE validation, Authenticode verification, signer verification, and fail-closed execution.
- Added safe Ollama setup and model-download progress rows with byte progress where available, retry/failure states, and a model-download cancel action.
- Added native NSIS integration that invokes the same narrow Ollama setup helper only after optional AI consent, with Retry or Continue Without AI behavior.
- Added a clearer multi-row Windows installer dashboard for browser setup, optional Ollama setup, skipped model download, and final verification.
- Added category-specific placeholder formats in the feedback message box for Bug Report, Feature Suggestion, Accessibility Feedback, Privacy Feedback, Performance Feedback, Website Compatibility Issue, General Feedback, and Other.
- Added disclosure when AI Chat uses an installed local Ollama model tag instead of a recommended starter tag.

### Updated

- Open Ollama now uses a hidden browser-managed local server process when the browser starts Ollama for the user.
- The browser now stops its managed Ollama process on quit so the browser does not leave its own local AI server process running after close.
- AI Chat failure messages are shown in the transcript as local notices so users can see what happened.
- The Windows installer dashboard spacing was adjusted so component rows are easier to read.
- The Chromium user-agent fallback was refreshed to match the current Electron 43 / Chromium 150 runtime line.
- The runtime trust manifest was refreshed after the browser runtime update.
- Feedback documentation now describes the message format examples without adding contact fields or private reporting data.
- Public Markdown docs now list support.bubblesthedev.webbrowser@gmail.com as the public support email.

### Notes

- Local AI still uses local loopback Ollama only and does not require a cloud AI account or automatic browser-content upload.
- The NSIS installer builds successfully with the native Ollama helper bridge. Manual Windows install checks should still be completed before publishing final end-to-end installer verification.
- Feedback remains anonymous from the browser UI perspective and does not attach browser activity, profile data, local files, diagnostics, crash reports, linked identity state, or AI memory.

## 1.2.300

### Added

- Added an optional anonymous feedback panel opened from the Help menu.
- Added local feedback validation, sensitive-data scanning, local cooldown, honeypot support, and a mocked `npm run test:feedback` verifier.

### Notes

- Feedback does not request a name, email address, reply-to value, or account handle.
- Feedback does not attach browser activity, profile data, local files, diagnostics, crash reports, linked identity state, or AI memory.
- Basic browser version, Windows major version, CPU architecture, CPU type, RAM, and GPU type are included only when the user opts in.
- Feedback is separate from diagnostics, analytics, telemetry, profile backups, and AI memory, and is not stored as a local feedback history.

## 1.2.250

### Added

- Added local profile-scoped tab layout controls for top tabs plus left or right vertical tabs, including a collapsed vertical state.
- Added local tab groups with naming, colors, collapse/expand controls, tab assignment, group close, and recent group reopen support.
- Added local saved workspaces for the current profile, including create, rename, duplicate, update, delete, and restore actions.
- Added local tab search with title, URL, group, workspace, pinned, audio, and active-window context.
- Added local duplicate-tab detection with a per-profile setting and a switch-or-open prompt.
- Added privacy presets that apply existing Canvas and JavaScript fingerprint protection settings with confirmation and rollback.
- Added visible vertical-tab state indicators for loading, audio, muted, sleeping, split-view, Guest, and incognito states with accessible labels.
- Added a direct tab-search mute/unmute action and a theme-compatible tab-group color picker.
- Added `npm run test:browser-features` to verify the local tab/workspace/privacy feature wiring, preload APIs, renderer controls, CSS states, and locale keys.
- Added local per-site privacy reports fed by observed blocker and permission events.
- Added local website app records with profile-scoped install, launch, shortcut, and uninstall actions.
- Added a configurable local sidebar profile setting with left/right placement and collapsed mode.
- Added local PDF byte-level editing through packaged local libraries, including Save As/Save Copy, text, notes, highlights, drawing, simple shapes, page transforms, form-field updates, and local verification support.
- Added browser-managed Picture-in-Picture controls, local link-safety inspection, and permission-use indicators.

### Notes

- New tab organization and workspace metadata is stored in the existing profile session snapshot path and is not persisted for Guest or incognito windows.
- No cloud sync, telemetry, analytics, remote workspace service, or organization dashboard was added.
- Brokered connected-account flows remain disabled unless configured locally, which keeps profile tests aligned with the no-remote-default policy.
- PDF editing uses `pdf-lib` for local byte updates, `pdf.js-extract` for independent local text verification, and `pdf-to-png-converter` with `@napi-rs/canvas` for rasterized replacement of pages that contain permanent redactions. Visual Cover remains separate from Permanent Redaction. Permanent redaction is verified by local extraction and raster-pixel checks in the PDF test suite.

## 1.2.212

### Updated

- The package version was advanced to `1.2.212`.
- Release-facing documentation was updated for the planned `1.2.212` update.
- Protected release builds now leave `browserview_preload.js` unobfuscated so page-injected privacy functions can run reliably in packaged installers.

### Fixed

- Fixed a protected-build-only issue where JavaScript fingerprint protection could work during `npm start` but fail on another PC after installing the protected build.
- Kept the BrowserLeaks JavaScript privacy preload serializable so Client Hints, plugins, Web Audio, and other high-entropy JavaScript surfaces are reduced in packaged builds.

### Notes

- Version `1.2.212` is the next documented release planned for publication this week.
- Version `1.2.211` was the documented public release before `1.2.212`.

## 1.2.211

### Updated

- The package version was advanced to `1.2.211`.
- Release-facing documentation was updated for the planned `1.2.211` update.
- Security settings now include a versioned privacy-default marker so upgraded installs can receive new fingerprinting defaults reliably.

### Fixed

- Fixed upgraded PCs that already had saved browser settings so missing JavaScript fingerprint protection now migrates to `Strict` on first launch after update.
- Persisted migrated privacy defaults back to disk so the Strict JavaScript protection state survives browser restarts on other PCs.

### Notes

- Version `1.2.211` was the documented public release before `1.2.212`.
- Version `1.2.210` was the documented public release before `1.2.211`.

## 1.2.210

### Updated

- The package version was advanced to `1.2.210`.
- Release-facing documentation was updated for the planned `1.2.210` update.
- JavaScript fingerprint protection is now tracked as its own Privacy & Security setting and defaults to `Strict`.
- New tabs now receive separate Canvas and JavaScript fingerprint protection modes so older profiles normalize missing JavaScript protection to `Strict`.
- Privacy & Security now includes a separate JavaScript fingerprint protection dropdown with Strict, Balanced, and Off modes.

### Fixed

- Fixed older installs that could keep JavaScript fingerprint protection from defaulting to `Strict` after an update.
- Added Twitch media-site compatibility so Twitch player modules, pause controls, and volume controls can keep working while privacy protection remains enabled.
- Kept Twitch-owned resources out of the generic ad/tracker blocking path to avoid breaking the Twitch player UI.

### Notes

- Version `1.2.210` was the documented public release before `1.2.211`.
- Version `1.2.200` was the documented public release before `1.2.210`.

## 1.2.200

### Updated

- The package version was advanced to `1.2.200`.
- Release-facing documentation was updated for the planned `1.2.200` update.
- Gaming and streaming performance behavior was tuned to reduce browser-side background pressure while OBS, Streamlabs, or a fullscreen game is active.
- Memory pressure handling now sleeps inactive background tabs earlier and trims browser-owned caches more aggressively.
- Local AI runtime reviews now run less frequently during normal browser use.
- Built-in ad and tracker blocking was expanded with broader local host, path, beacon, error-monitoring, and ad-asset rules.
- Canvas fingerprint protection was added with Strict as the default mode, plus Balanced and Off options in Privacy & Security.
- JavaScript fingerprinting surfaces were reduced for `navigator`, Client Hints, Battery, Network Information, Web Bluetooth, WebGPU, WebUSB, Web Serial, WebHID, WebXR, plugins, speech voices, Web Audio, and ad-auction APIs.
- Dependency audit cleanup was completed with targeted overrides for vulnerable build-tool transitive dependencies.

### Fixed

- Reduced OBS/Streamlabs detection polling frequency to avoid unnecessary periodic PowerShell sampling during live sessions.
- Avoided GPU counter sampling during heavy game-plus-stream contexts so the browser is less likely to create extra GPU/driver pressure.
- Kept browser performance optimization active while making its background checks less aggressive.
- Lowered the default memory pressure target from about `850 MB` to about `650 MB` so cleanup starts before the browser approaches `1 GB`.
- Added cosmetic hiding for obvious ad slots and blocked banner shells.
- Added local Canvas readout protection for `toDataURL`, `toBlob`, and `getImageData`.
- Added same-origin `iframe.contentWindow` coverage for JavaScript privacy patches.
- Fixed the current dependency audit state so `npm audit` reports zero vulnerabilities.
- Cleaned up the toolbar More Tools dropdown so it keeps the full menu categories while removing the duplicated long action list.

### Notes

- Version `1.2.200` was the documented public release before `1.2.210`.
- Version `1.2.160` was the documented public release before `1.2.200`.

## 1.2.160

### Updated

- The package version was advanced to `1.2.160`.
- Release-facing documentation was updated to reflect version `1.2.160`.
- Bundled `yt-dlp.exe` is now version `2026.07.05`.
- Secure DNS settings now show provider DNS addresses in the security panel.
- Password breach warnings are enabled by default for newly normalized security settings.
- The Privacy & Security panel now includes clearer Secure DNS provider details, password breach warning controls, and restart guidance for DNS changes.
- Local Send to Device support now uses same-Wi-Fi LAN discovery without Google account dependency or telemetry, with clearer panel notes that both devices need BubblesTheDev WebBrowser installed.
- Page sharing now includes QR code generation and a `Create Shortcut` option for saving the current page as a Windows shortcut.
- The Profile Manager page has a cleaner desktop layout and friendlier end-user wording for profiles, PINs, and local data.
- The Profile Manager now opens in a larger default window and uses a more polished grey desktop background with stronger blue/orange neon panel accents.
- The main browser toolbar layout was refined so the clock, Tools button, navigation controls, address bar, user-agent selector, Go button, and status pills sit in a cleaner primary row.
- The keyboard shortcuts guide now documents `Ctrl+Shift+P` for Profile Manager, `F10` for Focus Mode, and `Alt+F4` for exiting the browser on Windows.

### Fixed

- Fixed pinned sites so they can use the site's icon instead of falling back to a single-letter tile, and pinned sites persist across browser restarts.
- Fixed the bookmarks menu so users can see and scroll their saved bookmark list from the menu.
- Added a restart-browser prompt after Secure DNS changes so users can apply DNS settings without guessing what to do next.
- Fixed QR code generation reliability so page-share QR codes scan correctly on phones, with safer QR popup copy-button handling.
- Fixed the toolbar Tools button so it uses a round icon-only control while keeping the existing toolbar actions available.

### Notes

- Version `1.2.160` was the documented public release before `1.2.200`.

## 1.2.145

### Updated

- The package version was advanced to `1.2.145`.
- Bundled `yt-dlp.exe` is now version `2026.07.04`.
- Release-facing documentation was updated to reflect version `1.2.145`.

### Fixed

- Fixed Streaming Hub provider connect pages so isolated streaming tabs and hardened sign-in popups now open at normal `100%` zoom instead of appearing zoomed out.
- Fixed browser zoom behavior so ordinary websites no longer inherit the browser-wide accessibility page zoom by default.
- Fixed manual page zoom carry-over so a zoom change in one tab now stays scoped to the current site instead of making unrelated websites appear zoomed out in the same tab.
- Fixed stale saved tab zoom overrides so older zoomed-out state is cleared automatically when it no longer matches the current site.

### Notes

- Version `1.2.145` was the documented public release before `1.2.160`.

## 1.2.140

### Updated

- The package version was advanced to `1.2.140`.
- Release-facing documentation was updated to reflect version `1.2.140`.

### Notes

- Version `1.2.140` was the documented public release before `1.2.145`.

## 1.2.130

### Updated

- The package version was advanced to `1.2.130`.
- Locked dependencies were refreshed for the current packaged build.
- Release-facing documentation was updated to reflect version `1.2.130`.
- The top menu structure is now also accessible from `More tools` for easier in-app access.

### Changed

- The `Update Installation` card was removed from the performance panel because the current updater flow already runs in automatic installer-handoff mode.
- `More tools` now includes a top-menu visibility toggle so the native menu bar can be enabled or disabled from inside the browser.
- Zoom controls are now available from `More tools` and from the page right-click context menu.
- The page right-click context menu now surfaces `Cut`, `Copy`, and `Paste` actions more clearly.

### Release

- The `1.2.130` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.130.exe`.

### Notes

- Version `1.2.130` was the documented public release before `1.2.140`.

## 1.2.115

### Updated

- The package version was advanced to `1.2.115`.
- Locked dependencies were refreshed for the current packaged build.
- Release-facing documentation was updated to reflect version `1.2.115`.
- Package author metadata was normalized to a cleaner npm-compatible format while keeping the same name, brand, and support email.

### Installer

- Desktop and Start Menu shortcuts were updated so future rebuilt Windows installers can create shortcuts with the hover description `Access the Internet with privacy.`

### Release

- The `1.2.115` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.115.exe`.

### Notes

- Version `1.2.115` was the documented public release before `1.2.130`.

## 1.2.110

### Updated

- The package version was advanced to `1.2.110`.
- Release-facing documentation was updated to reflect version `1.2.110`.
- The Bubbles Search Engine now blends real on-page results from DuckDuckGo and Google instead of relying on a single-provider-first flow.
- Search results rendered on `bubbles://home` now show which provider supplied each result card.

### Features

- Added the lightweight animated `Aurora Drift` shell theme.
- Removed the older `Casual` shell theme from the current built-in theme list.
- Improved the custom local-image banner theme flow so banner images present more cleanly across the browser shell.
- Refined the Bubbles home search experience so `Bubbles` mode uses both DuckDuckGo and Google together.

### Release

- The `1.2.110` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.110.exe`.

### Notes

- Version `1.2.110` was the documented public release before `1.2.115`.

## 1.2.105

### Updated

- The package version was advanced to `1.2.105`.
- The Electron dependency line was refreshed to `43.1.0`.
- Bundled `yt-dlp.exe` was updated to `2026.07.04`.
- Bundled `ffmpeg.exe` and `ffprobe.exe` were updated to `8.1.2`.
- Release-facing documentation was updated to reflect version `1.2.105`.

### Features

- Added more built-in shell themes, including `Aurora Glow`, `Ember Night`, and `Ocean Mist`.
- Added a custom local-image banner theme so the user can choose a picture from their own computer.
- Improved custom theme image fitting so uploaded images present more cleanly across the browser shell.

### Release

- The `1.2.105` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.105.exe`.

### Notes

- Version `1.2.105` was the documented public release before `1.2.110`.

## 1.2.100

### Updated

- The package version was advanced to `1.2.100`.
- Release-facing documentation was updated to reflect version `1.2.100`.
- Public update documentation was clarified so normal browser clients can still receive updates without shipping a shared client update secret in the browser files.
- Public security and privacy documentation was refreshed to describe direct provider sign-in by default and the reduced update-check data posture in simpler language.

### Security And Privacy

- The browser no longer ships a default shared client update secret in public configuration.
- Public-facing docs now reflect that ordinary installed browser clients can still check for updates while admin-only release management remains separate.
- Public-facing docs continue to focus on user-visible behavior and avoid personal information.

### Release

- The `1.2.100` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.100.exe`.

### Notes

- Version `1.2.100` was the documented public release before `1.2.105`.

## 1.2.85

### Updated

- The package version was advanced to `1.2.85`.
- Release-facing documentation was updated to reflect version `1.2.85`.
- Locked dependencies were refreshed for the current packaged build.

### Security And Privacy

- This maintenance release keeps the browser's current local-first privacy posture with no new public-facing telemetry or analytics behavior documented for this release.

### Release

- The `1.2.85` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.85.exe`.

### Notes

- Version `1.2.85` was the documented public release before `1.2.100`.

## 1.2.83

### Updated

- The package version was advanced to `1.2.83`.
- Release-facing documentation was updated to reflect version `1.2.83`.
- Locked dependencies were refreshed for the current packaged build.

### Security And Privacy

- This maintenance release keeps the browser's current local-first privacy posture with no new public-facing telemetry or analytics behavior documented for this release.

### Release

- The `1.2.83` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.83.exe`.

### Notes

- Version `1.2.83` was the documented public release before `1.2.85`.


### Fixed

- Fixed browser history import so supported local Edge, Chrome, Brave, Opera, and Firefox history sources are read from temporary safe copies of their databases instead of the live database path.
- Fixed browser history import source discovery so supported Chromium profile-based history locations can be found beyond a single default profile.
- Fixed extension import scanning so supported Chromium browser profiles are searched more broadly for importable extensions.
- Fixed manual extension import so the user can select an extension file and the browser resolves the owning extension root from its `manifest.json`.

### Updated

- Updated the browser-side extensions panel copy to use simpler end-user wording for scan and manual import behavior.
- Updated the manual extension import flow to guide the user toward the extension `manifest.json` file instead of a generic folder-only instruction.
- Updated the shipped `locales` folders so current module-level locale packs are fully translated instead of relying on broad English placeholder coverage.

## 1.2.80

### Updated

- The package version was advanced to `1.2.80`.
- Release-facing documentation was updated to reflect version `1.2.80`.
- Public release documentation was aligned with the current `1.2.80` release.

### Security And Privacy

- The browser continues its local-first privacy posture with no new public-facing telemetry or analytics behavior documented for this release.

### Release

- The `1.2.80` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.80.exe`.

### Notes

- Version `1.2.80` was the documented public release before `1.2.83`.

## 1.2.15

### Updated

- The package version was advanced to `1.2.15`.
- Release-facing documentation was updated to reflect version `1.2.15`.
- Locked dependencies were refreshed for the current packaged build.
- Bundled `yt-dlp.exe` was updated to `2026.6.9`.

### Security And Privacy

- This maintenance release remains focused on dependency and bundled-binary updates.
- The browser continues its local-first privacy posture with no new public-facing telemetry or analytics behavior.

### Release

- The `1.2.15` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.15.exe`.

### Notes

- Version `1.2.15` is a maintenance release focused on dependency updates and the bundled `yt-dlp.exe 2026.6.9` refresh, with no new headline browser features.

## 1.2.13

### Updated

- The package version was advanced to `1.2.13`.
- Release-facing documentation was updated to reflect version `1.2.13`.
- Locked dependencies were refreshed for the current packaged build.

### Security And Privacy

- This maintenance release is focused on dependency security updates.
- The browser continues its local-first privacy posture with no new public-facing telemetry or analytics behavior.

### Release

- The `1.2.13` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.13.exe`.

### Notes

- Version `1.2.13` is a dependency security maintenance release with no new headline browser features.

## 1.2.10

### Updated

- The package version was advanced to `1.2.10`.
- Release-facing documentation was updated to reflect version `1.2.10`.
- Locked dependencies were refreshed for the current packaged build.

### Security And Privacy

- This maintenance release is focused on dependency security updates.
- The browser continues its local-first privacy posture with no new public-facing telemetry or analytics behavior.

### Release

- The `1.2.10` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.10.exe`.

### Notes

- Version `1.2.10` is a dependency security maintenance release with no new headline browser features.

## 1.2.8

### Updated

- The package version was advanced to `1.2.8`.
- Release-facing documentation was updated to reflect version `1.2.8`.
- The managed update install handoff now returns to the regular installer flow instead of the newer silent-wrapper path.

### Fixed

- Automatic update installs now fall back to the older installer-driven behavior that was working more reliably in practice.

### Security And Privacy

- This maintenance release keeps the browser's local-first privacy posture with no new public-facing telemetry or analytics behavior.

### Release

- The `1.2.8` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.8.exe`.

### Notes

- Version `1.2.8` is a maintenance release focused on restoring the earlier installer-based update behavior.

## 1.2.7

### Updated

- The package version was advanced to `1.2.7`.
- Release-facing documentation was updated to reflect version `1.2.7`.
- Project dependencies were refreshed for the current packaged build.

### Security And Privacy

- This maintenance release is focused on dependency security updates and keeping the packaged browser build current.
- The browser continues its local-first privacy posture with no new public-facing telemetry or analytics behavior.

### Release

- The `1.2.7` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.7.exe`.

### Notes

- Version `1.2.7` is a dependency security maintenance release with no new headline browser features.

## 1.2.5

### Updated

- The package version was advanced to `1.2.5`.
- Release-facing documentation was updated to reflect version `1.2.5`.
- Managed update installs now save the user's preferred install behavior for future updates: `Install updates automatically when possible` or `Ask before installing updates`.
- Managed updates now support both automatic and prompt-based post-download install paths while keeping that saved choice local to the device for future updates.
- The browser now surfaces a clearer end-of-update message that the new version is ready to open.
- Managed update behavior now pauses background updater activity while `OBS` or `Streamlabs` is active, reducing the risk of updater traffic competing with active streaming sessions.
- The browser now surfaces a visible update-status indicator when managed updates are paused because `OBS` or `Streamlabs` is active.

### Fixed

- `OBS` or `Streamlabs` close detection now clears the update-pause state faster so the browser does not appear stuck in a paused-update state for an extended period after streaming software closes.

### Security And Privacy

- This maintenance release continues the browser's local-first privacy posture with no new public-facing data collection behavior.

### Release

- The `1.2.5` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.5.exe`.

### Notes

- Version `1.2.5` keeps the current browser feature set while refining update behavior, saved install preferences, and streaming-aware updater safety.

## 1.2.4

### Updated

- The package version was advanced to `1.2.4`.
- Release-facing documentation was updated to reflect version `1.2.4`.
- Managed update behavior now saves the user's preferred install behavior for future updates: `Install updates automatically when possible` or `Ask before installing updates`.
- Managed update installs now support both automatic and prompt-based post-download install paths while keeping that choice local to the device for future updates.
- Managed update behavior now defers background update activity while `OBS` or `Streamlabs` is active, reducing the risk of updater traffic competing with active gaming or streaming sessions.
- The browser now surfaces a visible update-status indicator when managed updates are paused because `OBS` or `Streamlabs` is active.

### Fixed

- `OBS` or `Streamlabs` close detection now clears the update-pause state faster so the browser does not appear stuck in a paused-update state for an extended period after streaming software closes.
- Managed update completion messaging now ends with a clearer end-user notification that the new browser version is ready to open.

### Security And Privacy

- This maintenance release continues the browser's local-first privacy posture with no new public-facing data collection behavior.

### Release

- The `1.2.4` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.4.exe`.

### Notes

- Version `1.2.4` keeps the current browser feature set while refining update behavior around active streaming and gaming workflows.

## 1.2.3

### Updated

- The package version was advanced to `1.2.3`.
- Locked dependencies were refreshed for the current packaged build.
- Release-facing documentation was updated to reflect version `1.2.3`.
- Managed update installs were refined so installed builds can show download and install progress, hand off to a silent installer run, and notify the user when the new version is ready to open.
- Current-user trusted-root certificate handling was refined so installs can skip the repeated certificate prompt when the same bundled certificate is already trusted, while still prompting Windows confirmation for a newly bundled replacement certificate.

### Fixed

- Managed update installs now run an extra local save and session-flush pass before the browser closes for installation so normal user data is better preserved during updates.
- The `AI & Diagnostics` panel now preserves its local draft, preview, summary, and scroll state when the panel is closed and reopened.
- Managed update installs now keep the bundled license visible during installation and close that license window when install completion is confirmed.

### Security And Privacy

- This maintenance release continues the browser's local-first privacy posture with no new public-facing data collection behavior.

### Release

- The `1.2.3` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.3.exe`.

### Notes

- Version `1.2.3` is a dependency-update maintenance release with no new headline browser features, while also refining the installed update experience.

## 1.2.1

### Updated

- The release-facing documentation was refreshed to reflect version `1.2.1`.
- Connected-account profile cards were improved so linked identities can surface the account display name and avatar more clearly.
- The profile sign-in flow was cleaned up so account linking behaves more predictably for end users.
- Profile-management actions such as edit, backup, and delete guidance were refined so the current profile experience is clearer for end users.
- The newer profile and auth surfaces remain routed through the browser localization pipeline and current supported locale coverage.

### Security And Privacy

- The browser keeps the local-first profile protections introduced in recent releases.
- Public documentation for this release continues to focus on user-visible behavior and avoid personal information.

### Release

- The `1.2.1` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.1.exe`.

### Notes

- Version `1.2.1` refines the profile-system release with smoother connected-account behavior and clearer end-user profile identity handling.

## 1.2.0

### Added

- Added a broader browser profile system with isolated profile storage, profile switching, and per-profile session restoration.
- Added Guest Mode with non-persistent cleanup behavior on close.
- Added optional profile PIN protection, clearer lock or unlock handling, and profile edit or delete flows.
- Added encrypted profile secrets, encrypted profile session snapshots, restore points, and safer profile backup or restore behavior.
- Added a profile security surface with visibility into sessions, permissions, recovery, and import-related profile actions.
- Added broader profile recovery, profile repair, and session-restore behavior aimed at safer restarts after failures.

### Updated

- The release-facing documentation was refreshed to reflect version `1.2.0`.
- Profile and auth browser UI strings were routed through the browser localization pipeline instead of relying on hardcoded English-only text.
- The browser-side import and recovery surfaces were expanded for the newer profile model.
- The new profile and auth UI strings were synced across the supported locale set, with broader direct translation coverage added for major language families.

### Security And Privacy

- Browser profiles now keep more browser state isolated by default instead of relying only on the earlier shared-session model.
- Guest Mode remains non-persistent and profile secrets remain encrypted in browser-controlled storage.
- The profile identity flow was refined to keep local profile handling clearer and more isolated.
- Public documentation for this release continues to focus on user-visible behavior and avoid personal information.

### Performance

- Profile session restoration and browser-state recovery were tightened so switching and relaunching profiles does less repeated setup work.
- The newer profile-management and localization surfaces were tuned so the expanded multilingual profile UI adds less live runtime churn.

### Documentation

- Refreshed `README`, release, architecture, privacy, security, changelog, rights, performance, and update documentation for the `1.2.0` profile-system release.

### Release

- The `1.2.0` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.2.0.exe`.

### Notes

- Version `1.2.0` turns the newer local-first browser profile system into the headline browser-management feature while keeping the existing multilingual, accessibility, diagnostics, streaming isolation, local AI, and Windows protection work in place.

## 1.1.33

### Updated

- The release-facing documentation was refreshed to reflect version `1.1.33`.
- Installer-side update-note handling was refined for a clearer Windows install experience.
- Active visible streaming tabs are no longer throttled as aggressively during OBS/Streamlabs-oriented performance optimization, reducing the risk of stream-source stutter while the browser is unfocused.

## 1.1.32

### Added

- Added a stronger main-process localization architecture with a centralized locale registry, locale metadata model, and locale inheritance-aware fallback handling.
- Added stronger built-in language coverage checks to help keep translations more complete and consistent.
- Added locale-aware formatter utilities for dates, times, numbers, currencies, plural rules, relative time, and list formatting.
- Improved startup reliability so the browser can recover more cleanly from unusual launch environments.
- Added more internal performance testing to improve startup and language-switch responsiveness.
- Added large multilingual expansion waves that brought the browser to `679` supported locale packs and `453` base language families.

### Updated

- The release-facing documentation was refreshed to reflect version `1.1.32` and the current multilingual architecture.
- The current user-facing docs were updated to better explain the installer-based update path.
- Localization handling was improved for language, script, region, and right-to-left display differences.
- Language tools and formatting support were expanded without changing the browser's local-first design.
- The localization startup path now defers heavier registry diagnostics so the first browser window can open sooner.
- Language switching now feels faster and smoother during live use.

### Security And Privacy

- Language packs remain local-only and now include stronger safety checks and more reliable fallback behavior.
- Localization diagnostics remain on-device and do not upload locale choices, language usage, or accessibility-related multilingual state.

### Performance

- Localization performance was tuned so broader language coverage adds less startup and runtime overhead.
- Service-level localization profiling now shows fast startup, low first-switch cost, and negligible memory growth under repeated locale changes.
- Additional internal testing was added to verify startup speed and language-switch performance.

## 1.1.16

### Updated

- The package version was advanced to `1.1.16`.
- Release-facing documentation was refreshed to reflect the current version number and protected installer package name.
- The `AI & Diagnostics` panel behavior was refined so section changes and setting interactions behave more smoothly.

### Security And Privacy

- The release packaging flow was refined for a more reliable installer preparation process.
- The earlier local AI, privacy-safe diagnostics, pinned binary verification, and hardened update checks remain in place.

### Release

- The `1.1.16` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.1.16.exe`.

### Notes

- Version `1.1.16` is a follow-up refinement release built on the broader accessibility, installer, startup, and media-tool work introduced in `1.1.15`.

## 1.1.15

### Added

- Added a broader `Accessibility` panel experience with clearer user guidance and more reading-focused options in one place.
- Added `Reader mode`, `Read aloud`, `Selection Tools`, and `Reading ruler` improvements for easier reading support.
- Added `Focus mode` and `Simplified browser UI` support aimed at reducing clutter and making controls easier to use.
- Added persistent local accessibility preferences that reapply automatically at startup.
- Added installer-side registration improvements so new installs can attempt managed update registration during setup.

### Updated

- The package version was advanced to `1.1.15`.
- Release-facing documentation was refreshed to reflect the current version number and feature set.
- The Accessibility panel wording was softened and clarified to be more user-friendly and less technical.
- Desktop and Start Menu shortcut icon handling was refined for more consistent Windows behavior.
- Bundled media tools were updated to the current verified build.

### Performance

- Startup work was reorganized so the main window can open sooner while slower initialization continues in the background.
- The Music window now opens faster by returning an immediate loading state while the music library scan continues in the background.
- Browser-side state refresh behavior was tightened to reduce unnecessary Accessibility panel churn and repeated re-renders.

### Security And Privacy

- Accessibility page helpers now avoid running reading and selection tools on unsupported or internal page types.
- Installer registration and update handling were refined for more reliable setup behavior.
- Bundled media tools continue to use verified binaries before they run.

### Release

- The `1.1.15` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.1.15.exe`.

### Notes

- Version `1.1.15` builds on the earlier `1.1.x` local AI and diagnostics work while shifting the main user-facing improvements toward accessibility, installer reliability, startup speed, and media-tool maintenance.

## 1.1.10

### Updated

- The package version was advanced to `1.1.10`.
- Release-facing documentation was refreshed to reflect the current version number.
- The `AI & Diagnostics` panel continues to include the newer `Refresh Status` action for live runtime checks while browsing.

### Performance

- The lighter background performance polling and reduced Task Manager refresh pressure remain in place for the current release.

### Release

- The `1.1.10` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.1.10.exe`.

### Notes

- Version `1.1.10` carries forward the local AI, privacy-safe diagnostics, installer UX, and runtime optimization work introduced in the recent `1.1.x` releases.

## 1.1.7

### Updated

- The package version was advanced to `1.1.7`.
- Release-facing documentation was refreshed to reflect the current version number.
- The `AI & Diagnostics` panel continues to include the newer `Refresh Status` action for live runtime checks while browsing.

### Performance

- The lighter background performance polling and reduced Task Manager refresh pressure remain in place for the current release.

### Release

- The `1.1.7` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.1.7.exe`.

### Notes

- Version `1.1.7` carries forward the local AI, privacy-safe diagnostics, installer UX, and runtime optimization work introduced in the recent `1.1.x` releases.

## 1.1.5

### Added

- Added an `AI & Diagnostics` panel to the browser UI.
- Added a `Refresh Status` button under the `AI & Diagnostics` panel title so users can request a fresh runtime status snapshot while browsing.
- Added encrypted profile-isolated local AI memory for standard profiles.
- Added non-persistent AI memory handling for incognito sessions.
- Added offline local summarization and isolated local AI runtime analysis.
- Added current-session AI health monitoring.
- Added automatic current-session AI health recovery reset behavior after severe low-health conditions.
- Added privacy-safe diagnostics preview, manual send, test send, and optional severe-event reporting controls.

### Performance

- Reduced background performance polling overhead so routine browser monitoring does less work during normal use.
- Lowered Task Manager refresh pressure by using a slower refresh cadence and skipping unnecessary hidden-window updates.
- Smoothed frequent browser-state updates so runtime status panels do less unnecessary churn during active browsing.

### Security And Privacy

- Improved local AI safety and reliability safeguards.
- Improved local AI memory protection and recovery behavior.
- Strengthened privacy-safe diagnostics protections.
- Kept public documentation focused on user-facing behavior.

### Installer

- Updated the NSIS finish flow so post-install work is shown in a visible branded progress window.
- Improved the finish window messaging so users can see what step is happening during the completion process.
- Hid the blank PowerShell console from the visible post-install flow.
- Extended the completion state so the result remains visible briefly before the window closes automatically.

### Documentation

- Refreshed `README`, release, architecture, privacy, security, changelog, and comparison documentation for version `1.1.5`.
- Updated public privacy and comparison documentation to describe the new local AI and privacy-safe diagnostics behavior without exposing sensitive infrastructure details.

### Release

- The `1.1.5` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.1.5.exe`.

### Notes

- Version `1.1.5` expands the browser's local-first privacy model with on-device AI features while keeping diagnostics user-controlled and privacy-safe by default.

## 1.0.65

### Updated

- The package version was advanced to 1.0.65.
- Locked dependency versions were refreshed for the current packaged build.
- Release, README, privacy, security, comparison, changelog, architecture, and project update documentation were refreshed for 1.0.65.

### Release

- The 1.0.65 Windows installer package name is BubblesTheDev Web Browser_Installer_1.0.65.exe.
- SHA-256 of the 1.0.65 installer after the final installer build: `ED32325BF17EE6F63B45329275515019654A1AD92235014647125F22B9DBE3FF`.

### Notes

- Version 1.0.65 is a security-focused maintenance release with no new headline browser features.

## 1.0.61

### Updated

- The package version was advanced to `1.0.61`.
- Release, README, privacy, comparison, changelog, and architecture documentation were refreshed for `1.0.61`.
- The browser's normal UI state pipeline was adjusted so everyday browser-state updates no longer rebuild full performance summaries every time.

### Performance

- Routine browser updates now do less background performance work unless the user opens or refreshes the Performance panel.
- App metrics and performance summaries now use short-lived caching so repeated tab, title, or audio-state updates do less background work.
- The Performance panel now keeps detailed results more smoothly during normal browsing updates.

### Release

- The `1.0.61` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.0.61.exe`.

### Notes

- Version `1.0.61` keeps the Streaming Hub, isolated streaming sessions, Windows-native download protection, AMC+ support, diagnostics tooling, and the hardened Music Downloader from `1.0.60`.

## 1.0.60

### Updated

- The package version was advanced to `1.0.60`.
- Architecture, privacy, security, README, release, and comparison documentation were refreshed for `1.0.60`.
- The browser now includes a dedicated Streaming Hub for isolated in-browser access to supported streaming services.
- The `1.0.60` documentation set now consistently describes the current Streaming Hub behavior, Windows-native download protection path, and local-first privacy model.

### Streaming Hub

- Added a new Streaming Hub entry in the browser UI for Disney+, Hulu, Max, Netflix, Paramount+, Prime Video, Apple TV+, AMC+, Peacock, Crunchyroll, YouTube TV, Sling TV, Pluto TV, The Roku Channel, Plex, Discovery+, ESPN+, MGM+, STARZ, and Tubi.
- Each supported streaming service now uses its own dedicated isolated session instead of the shared default browser session.
- Streaming tabs can now be reopened from the hub and their isolated service session can be cleared directly from the browser UI.

### Security

- Streaming views now use stronger built-in isolation and safer embedded-browser protections.
- Streaming navigation is now more tightly limited to trusted service destinations.
- Streaming sign-in popups now use dedicated hardened windows with one-popup-per-service enforcement and popup cooldown protection to reduce abuse.
- Streaming sessions now use tighter download, permission, and session protections.
- Streaming controls now use stricter browser-side safety rules.
- `Bubbles Safe Browsing` was simplified from the earlier custom-list model into a Windows-native download protection stack.
- Download protection now detects Windows-registered antivirus products through Windows Security Center and surfaces that status in Runtime Checks.
- Download save and open flows now work more closely with Windows security checks before sensitive file actions continue.
- Downloaded files now receive Mark of the Web tagging alongside the existing Windows Defender, Authenticode, and heuristic protection chain.

### Notes

- Version `1.0.60` keeps the existing gaming and streaming performance manager, Music Downloader hardening, diagnostics tooling, and passkey compatibility.
- Version `1.0.60` shifts the streaming story from performance-only tuning toward a privacy-first embedded streaming architecture with stronger session isolation and navigation controls.

## 1.0.52

### Updated

- The package version was advanced to `1.0.52`.
- Architecture, privacy, security, README, release, and release-note documentation were refreshed for `1.0.52`.
- The Music Downloader URL validation was refined to better handle normal single-video YouTube watch-page links.

### Music Downloader

- Certain YouTube watch URLs that include auto-added radio parameters such as `list=RD<videoId>&start_radio=1` are now normalized back to the canonical single-video watch URL.
- This keeps support focused on approved single-video audio downloads rather than enabling playlist or bulk-download behavior.
- Playlist-only, channel, Shorts, livestream, malformed, and bulk-style URLs remain blocked.

### Performance

- The fresher performance-panel refresh behavior and stronger OBS fallback detection path from `1.0.50` remain in place.
- Performance mode continues using improved OBS detection and more forgiving borderless-game detection from `1.0.49`.

### Release

- The `1.0.52` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.0.52.exe`.

### Notes

- Version `1.0.52` keeps the earlier installer and release-flow polish added in `1.0.48`.
- Version `1.0.52` builds on the gaming and streaming optimization work introduced in `1.0.45` and the downloader hardening introduced in `1.0.37`.

## 1.0.50

### Updated

- The package version was advanced to `1.0.50`.
- Release, README, and release-note documentation were refreshed for `1.0.50`.
- The performance-mode status flow was adjusted so the UI requests a fresh detector sample instead of only showing cached state.

### Performance

- Opening the Performance panel or using `Refresh Status` now forces a new detection pass.
- OBS detection was improved so streaming activity is recognized more reliably.
- Performance mode should now surface OBS activity more reliably in the UI while keeping the earlier `1.0.49` detection improvements in place.

### Release

- The `1.0.50` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.0.50.exe`.

### Notes

- Version `1.0.50` keeps the earlier installer and release-flow polish added in `1.0.48`.
- Version `1.0.50` builds directly on the detection reliability work added in `1.0.49`.

## 1.0.49

### Updated

- The package version was advanced to `1.0.49`.
- Release, README, architecture, privacy-comparison, security, and release-note documentation were refreshed for `1.0.49`.
- The gaming and streaming detection layer was adjusted to better match real OBS and Fortnite-style gameplay sessions.

### Performance

- OBS detection was broadened to catch more real-world process-name variants.
- Process discovery was made more reliable so active streaming sessions are less likely to be missed.
- Borderless-window detection was made more forgiving for games that do not present as strict fullscreen windows.
- Performance mode should now activate more consistently during active OBS and borderless gaming sessions.

### Release

- The `1.0.49` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.0.49.exe`.

### Notes

- Version `1.0.49` keeps the earlier installer and release-flow polish added in `1.0.48`.
- Version `1.0.49` continues the gaming and streaming optimization work introduced in `1.0.45` and refined in `1.0.46` through `1.0.48`.

## 1.0.48

### Updated

- The package version was advanced to `1.0.48`.
- Architecture, privacy, comparison, README, release, and release-note documentation were refreshed for `1.0.48`.
- The installer flow was refined to feel more like a normal mainstream-browser install experience.

### Installer And Updates

- The installer and browser now work together for a more Chrome-like update feel.
- Fresh installs now have a smoother post-install follow-up experience after the installer finishes.
- The installer and browser release flow remain aligned for installed builds.
- The installer continues to require the license page and separate legal acknowledgement before setup continues.

### Notes

- Version `1.0.48` keeps the lighter adaptive gaming and streaming detector behavior introduced in `1.0.47`.
- Version `1.0.48` also keeps the stronger OBS-aware throttling and borderless-window gaming support added across `1.0.45` and `1.0.46`.

### Release

- The `1.0.48` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.0.48.exe`.

## 1.0.47

### Updated

- The package version was advanced to `1.0.47`.
- Architecture, privacy, comparison, and changelog documentation were refreshed for `1.0.47`.
- The gaming and streaming performance detector was tuned to sample less aggressively during active sessions.

### Performance

- Detection now runs less often overall to reduce overhead during gameplay.
- Heavy polling is reduced once a gaming or streaming session is already detected.
- Expensive GPU counter sampling no longer runs every cycle.
- The browser now shifts into a lighter "do less checking" mode while gaming is active to reduce hitching and frame-drop risk.

### Release

- The `1.0.47` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.0.47.exe`.

### Notes

- Version `1.0.47` continues refining the adaptive gaming and streaming optimization work introduced in `1.0.45` and extended in `1.0.46`.

## 1.0.46

### Updated

- The package version was advanced to `1.0.46`.
- Release, README, privacy, architecture, and changelog documentation were refreshed for `1.0.46`.
- The current `1.0.46` release documentation reflects the latest gaming and streaming optimization additions, including stronger OBS-aware throttling, stream-stability controls, and borderless-window gaming detection.

### Release

- The `1.0.46` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.0.46.exe`.

### Notes

- Version `1.0.46` continues the adaptive gaming and streaming optimization work introduced in `1.0.45`.

## 1.0.45

### Added

- A Windows-focused gaming and streaming performance manager was added to detect OBS Studio, Streamlabs Desktop, fullscreen-like and borderless-window foreground apps, and sustained CPU or GPU pressure through local system checks only.
- A new Performance panel and status indicator were added so users can see when optimization mode is active and adjust gaming or streaming behavior from the browser UI.
- New user-facing settings were added for gaming optimization mode, streaming optimization mode, aggressive tab sleeping, lower GPU usage mode, stream-stability prioritization, reduced background activity, auto-detection for OBS and Streamlabs, and performance notifications.

### Performance

- Hidden-tab frame rates, tab sleeping thresholds, and background activity are now adjusted dynamically during gaming or streaming sessions.
- Renderer-process priority behavior is now reduced more safely for inactive tabs during heavier sessions to help lower browser interference.
- Browser memory safeguards now integrate with the performance manager so tab suspension and background work can react more aggressively under streaming or gameplay pressure.
- The browser now backs off more aggressively during active OBS or Streamlabs sessions, including lower background browser FPS caps intended to reduce frame drops while gaming.

### Security

- The performance optimization layer stays local-only and uses Windows-safe process and foreground-window monitoring rather than hooking games, injecting into processes, or interfering with anti-cheat systems.
- Performance controls remain browser-managed rather than page-managed.

### Release

- The package version was advanced to `1.0.45`.
- Release, README, privacy, architecture, and security documentation were updated to match the `1.0.45` feature set.
- The `1.0.45` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.0.45.exe`.

### Notes

- Version `1.0.45` builds on the hardened Music Downloader from `1.0.37` while adding a new adaptive performance layer for gamers and streamers.
- Existing browser capabilities remain in place, including bookmark bar support, split-view browsing, ad and tracker blocking, trusted-source-aware downloads, diagnostics tools, passkey compatibility, VPN tools, and the local-only Music Player.

## 1.0.37

### Added

- A hardened Music Downloader was added for approved YouTube single-video audio downloads only.
- Bundled media download and conversion support was added with verified tool integrity checks.
- A dedicated queue manager was added with a maximum of 3 concurrent downloads, duplicate blocking, abuse controls, and persisted cooldown state.
- Responsible-use consent gating, approved-folder selection, and isolated temp-directory processing were added to the Music Downloader flow.

### Security

- The Music Downloader now uses a more restricted and safer browser-controlled execution path.
- The Music Downloader was restricted to approved YouTube single-video audio flows and continues blocking playlists, channels, livestreams, Shorts, malformed links, and bulk-style use.
- Media validation and cleanup were added to make downloads more consistent and safer.

### Privacy

- Music Downloader processing remains local-first with no telemetry, no analytics, and no cloud-side media processing.
- Downloader state such as consent, approved folder, queue metadata, and cooldown timing is stored locally and restored across restarts.

### Release

- The package version was advanced to `1.0.37`.
- Release documentation and installer-facing version references were refreshed for `1.0.37`.

### Notes

- The Music Downloader is intentionally controlled and restricted rather than acting like a bulk downloader, scraper, or unrestricted ffmpeg front end.

## 1.0.32

### Updated

- The package version was advanced to `1.0.32`.
- Release documentation and installer-facing version references were refreshed for `1.0.32`.
- Project dependencies were refreshed to the current locked versions used by this build.
- The packaged dependency tree was updated for the `1.0.32` release.
- No major user-facing workflow changes were introduced in this maintenance release.

### Security

- Version `1.0.32` ships as a dependency security update focused on package freshness and lower-risk maintenance.
- A local `npm audit` pass reported `0` known vulnerabilities in the current dependency tree for version `1.0.32`.
- Supporting libraries for networking, sanitization, cookie handling, parsing, and secure storage remain updated in the packaged app.

### Release

- The `1.0.32` Windows installer package name is `BubblesTheDev Web Browser_Installer_1.0.32.exe`.

### Notes

- Existing browser features remain in place, including bookmark bar support, split-view browsing, ad blocking, download protection, saved sign-in data, passkey compatibility, VPN tools, diagnostics, and the local-only Music Player.
- The browser continues to follow a local-first privacy approach with no built-in telemetry or analytics services configured.

## 1.0.65

### Updated

- The package version was advanced to `1.0.65`.
- The browser runtime was updated to the current supported Electron base.
- Release documentation and installer-facing version references were refreshed for `1.0.65`.
- The installer no longer presents a manual-update-only setup choice. Automatic updates are now the standard setup behavior for installed builds.
- Manual `Check for Updates` remains available from the app menu for user-initiated version and status checks.

### Performance

- Browser UI update churn was reduced by coalescing autocomplete, task-manager refresh, tab-strip rerender, and split-view drag work more aggressively.
- Browser-state synchronization was refined to reduce unnecessary high-frequency updates during normal browsing.
- Heavy media pages such as Twitch and YouTube now use a softer browser-state debounce path for noisy tab metadata updates.

### Memory

- Background tab sleeping now activates earlier under memory pressure and trims more tabs per pass to reduce long-session memory growth.
- In-memory history, downloads, diagnostics, and search caches were capped more aggressively to keep retained browser state smaller over time.

### Notes

- Trusted-source-aware downloads, passkey compatibility, external-drive install handling, and diagnostics tools remain part of the current browser build.
- Existing browser features remain in place, including bookmark bar support, split-view browsing, site permissions, ad blocking, download protection, sleeping tabs, runtime diagnostics, password storage, VPN tools, and the local-only Music Player.

## 1.0.27

### Added

- The shell theme menu now supports multiple muted built-in color themes: `Graphite`, `Slate Blue`, `Forest Ash`, and `Mocha`.
- A persistent toolbar-visibility state was added so users can hide the main shortcut row while keeping the address bar and quick-access `»` menu available.
- Keyboard shortcuts were added for `Toggle Bookmark Bar` (`Ctrl+Shift+B`) and `Toggle Toolbar` (`Ctrl+Alt+T`), and the shortcut guide was updated to match.

### Updated

- The `Bookmarks` and `»` toolbar menus now use native popup menus instead of in-page dropdown overlays.
- The toolbar layout was refined so hidden-toolbar mode still keeps the omnibox accessible and the quick-access menu visible.
- The `Theme` app menu was expanded from a single dark-mode toggle into a muted multi-theme selector with `Ctrl+Shift+D` cycling between themes.
- `ARCHITECTURE.md` and `Browser-Privacy-Comparison.md` were updated to reflect the current browser behavior.

### Security

- Managed updates now use stricter validation before an installer can be launched.
- Imported extensions now load without local file access, reject symlinked folders, require Manifest V2 or V3 structure, and warn the user before importing extensions with broad or higher-risk permissions.
- Password save and reveal behavior is now limited to safer secure contexts.
- Built-in browser page security rules were tightened.
- Several browser UI paths were cleaned up for safer and more reliable behavior.

### Dependency Audit

- A local `npm audit` pass reported `0` known vulnerabilities in the current dependency tree.

## 1.0.25

### Updated

- The package version was advanced to `1.0.25`.
- Release and README documentation were updated to match the `1.0.25` installer package name and current feature set.
- Download handling was refined so files from trusted sources such as GitHub can complete more reliably while browser security protections remain in place.
- The page context menu and tab context menu were refined toward a cleaner Chromium-style workflow.
- Passkey and WebAuthn sign-in compatibility for supported websites was improved.
- Install-path handling was updated so external-drive installs can move install-linked browser data off `C:` and onto the selected external drive.

### Performance

- Memory usage was reduced on streaming-heavy sites such as Twitch and Kick to improve responsiveness and stability.

### Notes

- `Automatic updates` remains the default installer selection, while `Manual updates only` remains available.

# 1.0.17
- Dependency Security Update

  ## Highlights

- Encrypted saved-password vault with on-demand reveal, manual add and remove controls, and strong-password generation
- Bookmark import from Edge, Chrome, Brave, Opera, or a user-chosen bookmark file with explicit consent gating for path scans and manual file access
- Chromium extension import support for Edge, Chrome, Brave, and Opera profile folders plus manual folder import
- VPN manager support for NordVPN, ExpressVPN, ProtonVPN, and WireGuard with Proton profile import support
- Browser-session public IP testing with separate IPv4 and IPv6 checks in the VPN panel
- Installer update-mode choice with `Automatic updates` and `Manual updates only`
- Clearer installer-time update preference handling during setup
- Manual `Check for Updates` entry in the app menu with clearer version and status feedback
- Improved uninstall flow with custom install-path tracking, external-drive install support, and better cleanup of stale install metadata
- Uninstall options that let users choose which local data categories should be removed or kept
- Existing browser shell features remain in place, including bookmark bar, split-view browsing, site permissions, ad blocking, download protection, sleepable tabs, and runtime diagnostics

## What's New In 1.0.17

- Sign-in capture from supported login forms now stores encrypted entries locally and keeps saved values hidden until the user explicitly reveals them.
- The browser can suggest strong sign-in values from the sign-in panel and on supported sign-in forms.
- Bookmark import now separates consent for browser-path scanning and manual bookmark-file browsing.
- Extension import scans supported Chromium profile locations and restores imported extensions into the persistent main session.
- VPN integration now includes installed-client detection, external app launch shortcuts, local Proton profile import, and browser network refresh support.
- Public IP testing now surfaces both IPv4 and IPv6 results so users can verify whether the browser session is going through the expected network path.
- Installer builds can now record whether the user selected `Automatic updates` or `Manual updates only` and keep that local preference available after setup.
- Release handling was tightened so administrative actions stay more restricted.
- Users can now manually run `Check for Updates` from the app menu and see installed-versus-available version feedback.
- Custom install locations now better support external HDDs, external SSDs, and USB flash drives.
- Uninstall now cleans up tracked custom install paths more reliably, lets users choose which local data categories to remove, and suppresses false leftover warnings when cleanup finishes successfully.
- `Automatic updates` is now the default installer selection, while `Manual updates only` remains available as an opt-out choice.

# 1.0.15 

## Highlights

- Encrypted saved-password vault with on-demand reveal, manual add and remove controls, and strong-password generation
- Bookmark import from Edge, Chrome, Brave, Opera, or a user-chosen bookmark file with explicit consent gating for path scans and manual file access
- Chromium extension import support for Edge, Chrome, Brave, and Opera profile folders plus manual folder import
- VPN manager support for NordVPN, ExpressVPN, ProtonVPN, and WireGuard with Proton profile import support
- Browser-session public IP testing with separate IPv4 and IPv6 checks in the VPN panel
- Installer update-mode choice with `Automatic updates` and `Manual updates only`
- Clearer installer-time update preference handling during setup
- Manual `Check for Updates` entry in the app menu with clearer version and status feedback
- Improved uninstall flow with custom install-path tracking, external-drive install support, and better cleanup of stale install metadata
- Uninstall options that let users choose which local data categories should be removed or kept
- Existing browser shell features remain in place, including bookmark bar, split-view browsing, site permissions, ad blocking, download protection, sleepable tabs, and runtime diagnostics

## What's New In 1.0.15

- Sign-in capture from supported login forms now stores encrypted entries locally and keeps saved values hidden until the user explicitly reveals them.
- The browser can suggest strong sign-in values from the sign-in panel and on supported sign-in forms.
- Bookmark import now separates consent for browser-path scanning and manual bookmark-file browsing.
- Extension import scans supported Chromium profile locations and restores imported extensions into the persistent main session.
- VPN integration now includes installed-client detection, external app launch shortcuts, local Proton profile import, and browser network refresh support.
- Public IP testing now surfaces both IPv4 and IPv6 results so users can verify whether the browser session is going through the expected network path.
- Installer builds can now record whether the user selected `Automatic updates` or `Manual updates only` and keep that local preference available after setup.
- Release handling was tightened so administrative actions stay more restricted.
- Users can now manually run `Check for Updates` from the app menu and see installed-versus-available version feedback.
- Custom install locations now better support external HDDs, external SSDs, and USB flash drives.
- Uninstall now cleans up tracked custom install paths more reliably, lets users choose which local data categories to remove, and suppresses false leftover warnings when cleanup finishes successfully.
- `Automatic updates` is now the default installer selection, while `Manual updates only` remains available as an opt-out choice.

## 1.0.13

### Added

- A manual `Check for Updates` menu entry was added so users can trigger update checks on demand and see clearer version/status feedback.
- Custom install locations now explicitly support external HDDs, external SSDs, and USB flash drives during setup.
- Uninstall now prompts the user to choose whether local browser data should be removed or kept for a future reinstall or update.

### Updated

- The package version was advanced to `1.0.13`.
- Current release documentation and installer-facing version references were updated to `1.0.13`.
- Installer metadata tracking was expanded to record install root and drive-type details for custom install paths.
- Update preference persistence now keeps custom install-path metadata in sync after launch.

### Fixed

- Uninstall cleanup now better targets tracked custom install directories instead of relying only on default locations.
- Ghost-install cleanup was improved by removing stale install metadata and validating remaining leftovers after uninstall.

# 1.0.1-0.10
- Security Update Dependency

# 1.0.1-0.7
- Security Update Dependency

# 1.0.1-0.5
- Security Update Dependency

# 1.0.1-0.3
- Security Update Dependency

# 1.0.10-01
- Security Update Dependency

## 1.0.10
- Security Update Dependency
- minor updates

## 1.0.8

### Updated

- The package version was advanced to `1.0.8`.
- Current release documentation and installer-facing version references were updated to `1.0.8`.

## 1.0.6

### Added

- Installer-time update preference handling was added for installs that choose `Automatic updates`.

### Updated

- The package version was advanced to `1.0.6`.
- Current release documentation and installer-facing version references were updated to `1.0.6`.
- Release handling now separates end-user update access from administrative actions.

## 0.9.23

### Added

- Encrypted saved-password storage was added with manual add, reveal, remove, and strong-password generation flows.
- Bookmark import was expanded to supported Chromium browser paths plus manual bookmark-file import.
- Separate consent gating was added for browser bookmark-path scanning and manual bookmark-file access.
- Chromium extension import support was added for Edge, Chrome, Brave, and Opera profile folders.
- VPN tooling was added for installed-client detection, Proton profile import, and browser-session IP checks.
- Installer update-mode selection was added for `Automatic updates` and `Manual updates only`, along with a clearer installer-based release path for end users.

### Updated

- Release, README, privacy, and architecture documentation were refreshed for version `0.9.23`.
- Update documentation was revised to describe the installer-based release flow in simpler public terms.
- Browser persistence behavior was updated so uninstall no longer deletes app data by default.
- Startup logging was reduced so blocked tracker noise and low-level Chromium network spam do not flood the terminal.

### Fixed

- Bookmark import consent rules now apply correctly to both browser-path scanning and manual bookmark-file browsing.
- VPN `.conf` scanning was tightened so there is no automatic common-folder scan path.

## 0.6.3

### Added

- Bookmark bar support was added to the main browser shell with persistent saved-page chips, one-click navigation, and inline removal.
- Chrome-style tab context actions were added for new tab, duplicate tab, close tab, and split-view replacement.
- Split-view browsing was added so two tabs can be displayed side-by-side with a draggable divider.
- Site permission controls were added from the address bar shell for camera, microphone, notifications, location, popups, clipboard, automatic downloads, and fullscreen.
- The Bubbles home page now keeps provider results on-page while switching between Bubbles, Google-backed, and DuckDuckGo-backed result sources.

### Updated

- Download protection now uses multiple Windows-aware safety checks with fallback protection behavior.
- Ad-block diagnostics now show loaded-rule status and per-page blocked counters in addition to the existing Bubbles home verification page.
- Full-screen handling now uses a clean `F11` toggle path plus an in-shell exit control.
- Local browser state and exported diagnostics now use compressed local storage, with OS-backed protection when available.
- A runtime checks panel was added to the browser shell so users can inspect security, download protection, ad blocking, executable path, and performance state in-app.

### Fixed

- Full-screen exit reliability was improved so the window can still be closed or exited cleanly while full-screen is active.

### Performance

- Hidden tabs now use background throttling so inactive pages use less CPU and memory during normal browsing.
- Background tabs can now be put to sleep automatically under memory pressure, and the Task Manager can manually sleep or wake eligible tabs.

## Version Range Summary

- Start version: `0.0.24`
- Intermediate milestones found in repository history: `0.0.35`, `0.0.50`
- End version: `0.1.5`

## 0.0.24 -> 0.0.35

### Added

- Exportable diagnostics and local crash logging were introduced.
- A documented crash-report workflow was added through `Tools > Export Diagnostics Report` with a private support contact path.
- `Data-Collection-and-Privacy-Notice.md` was added to formalize the browser's no-telemetry and no-analytics position.

### Updated

- The installer package advanced from `0.0.24` to `0.0.35` with updated package naming and install instructions.
- The project README was rewritten to better reflect the browser's real feature set and design.
- System requirements were tightened toward Windows 11 x64 packaging.
- Security documentation was expanded to better explain the browser's privacy and safety protections.

### Changed

- Feature wording was cleaned up for task manager behavior, shortcuts, and packaging details.
- Manual update guidance was clarified for installer-based upgrades.

### Notes

- An `info` status file was introduced as a simple project update marker.

## 0.0.35 -> 0.0.50

### Added

- Download protection for risky file types was added, including optional Windows Defender scan integration after downloads complete.
- A clear recent downloads action was added to the Downloads window.
- `ARCHITECTURE.md` was added to document the browser's overall design, local storage, diagnostics, and security model.
- `Browser-Privacy-Comparison.md` was added to explain privacy posture versus mainstream browsers.
- `SECURITY.md` was added with vulnerability reporting guidance and support policy.
- A privacy-proof section was added to the README to show that diagnostics and browser data remain local unless exported manually.

### Updated

- The main README was renamed from `Readme.md` to `README.md`.
- Installer naming changed to the `0.0.50` setup package format.
- Install and update instructions were revised to explicitly remove `0.0.35` before installing `0.0.50`.
- Privacy and data-collection documentation links were added to the README.

### Fixed

- A formatting issue in the diagnostics directory helper (`ensureDiagnosticsDir`) was corrected.

### Notes

- The temporary `info` file was renamed to `UPDATES`.
- The repository became much more documentation-driven in this release, especially around privacy, security, and architecture.

## 0.0.50 -> 0.1.5

### Added

- `bubbles://home` became the default home page.
- Bubbles Search Engine support was added, with background DuckDuckGo results and Google suggestions.
- Direct URLs and bare domains remained separate from search input in the address bar.
- Live home-page counters were added for ads blocked, trackers blocked, bookmarks saved, and history count.
- Ad and tracker request filtering was expanded, including YouTube-focused blocking behavior.
- Popup-based login compatibility was improved for sign-in flows used by sites such as Google, Twitch, and Facebook.
- A local-only Music Player window was added with explicit user opt-in before any folder scan begins.
- Edit menu roles and a shortcut/help guide were added for common browser actions.

### Updated

- Download management messaging was updated to reflect recent-download management.
- The architecture documentation was rewritten to better match the browser's real structure and feature set.
- The privacy comparison document was revised to better distinguish local-first behavior from normal web traffic and search-provider traffic.
- The data collection notice was expanded to document local storage for history, bookmarks, homepage settings, and Music Player settings.
- Update instructions were generalized to uninstall any older installed version before installing `0.1.5`.

### Changed

- The project README shifted from a general browser package description to a release overview centered on search, privacy, popup auth compatibility, and local-only media features.
- Security documentation now calls out ad and tracker filtering as part of the browser protection model.
- Privacy language was refined to explicitly state that the browser avoids first-party telemetry while still making normal website and search-provider requests when the user initiates those actions.

### Notes

- The official `0.1.5` release notes describe this release as the point where the browser's identity moved from a general Electron browser package to a branded Bubbles search-and-privacy focused desktop browser.

## Overall Changes From 0.0.24 To 0.1.5

### Added Across The Range

- Exportable diagnostics and local crash logging
- Download protection with Windows Defender integration
- Privacy, architecture, and security documentation
- Bubbles Search Engine and default internal home page
- Ad and tracker filtering with live counters
- Popup login compatibility improvements
- Local-only Music Player with explicit opt-in
- Edit menu roles and shortcut/help coverage

### Updated Across The Range

- Installer naming, packaging language, and upgrade instructions
- System requirement messaging toward Windows 11 x64
- README and release documentation quality and depth
- Privacy disclosures to better reflect actual app behavior

### Fixed Across The Range

- Diagnostics helper formatting issues
- Login-flow handling around popup-based authentication

## Source Basis

This file was reconstructed from:

- the repository compare history for `0.0.24 -> 0.0.35`, `0.0.35 -> 0.0.50`, and `0.0.50 -> 0.1.5`
- the in-repo `release.md` for version `0.1.5`
- the repository's tagged README and documentation diffs
