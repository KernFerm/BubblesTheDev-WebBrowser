# Global User Rights Notice

This document explains the privacy, security, transparency, and user-control principles behind BubblesTheDev Web Browser for users worldwide.

This document is informational only and does not replace legal advice.

It is not a claim of compliance with the laws of any particular country. Legal rights depend on where the user lives and on who processes the data. Statements about applicable law should be confirmed by qualified legal review.

Public support contact: support.bubblesthedev.webbrowser@gmail.com.

## Current Documentation Target

This document is aligned with the current public BubblesTheDev Web Browser documentation for version `2.3.20`, an upcoming release.

Security fixes are generally provided for the most recent stable release of the browser. Older versions are not supported for current security fixes.

## Project Scope

BubblesTheDev Web Browser is a desktop web browser project.

It is designed for users who want clearer control, privacy-focused defaults, local-first browser data handling, and visible documentation around browser behavior.

The browser is not a social media platform, marketplace, app store, cloud storage provider, advertising network, government identity service, or public content-hosting service.

## Design Commitments

These are voluntary design commitments of the browser. They are not legal rights, and they do not replace rights that may apply under local law.

* privacy-focused defaults
* transparency about browser behavior
* user control over local browser data
* clear update behavior
* user-managed site permissions
* no built-in behavioral analytics
* no built-in advertising profiles
* local ad and tracker blocking without remote URL-scanning telemetry
* profile-local privacy counters and temporary private-window privacy controls
* strict-by-default local fingerprinting protection that can be relaxed for site compatibility
* local-first features where possible
* documented diagnostics, local AI, Developer Workspace, and Virtual Machine Center behavior
* documented local utility tools such as File Converter, Universal Media Controls, Clipboard History, Per-Tab Volume Mixer, and Download Scheduler
* product feedback from trusted browser UI, including the `Ctrl+Shift+F` shortcut
* accessibility-focused improvements

## Local-First Design

The browser is designed so ordinary browser data stays on the user's device by default.

Local browser data may include:

* browser settings and preferences
* browsing history and bookmarks
* saved sign-in metadata and encrypted sign-in storage
* per-site permission settings
* profile preferences and recovery data
* one linked connected-account identity per profile where the user chooses to use it, including provider, email, display name, and avatar presentation
* supported streaming-session data
* optional Music Player and Music Downloader settings
* language and accessibility preferences
* local diagnostics data
* profile-local ad and tracker blocking counters
* install-linked metadata for custom or external-drive installs
* toolbar clock preferences and Developer Workspace preferences where the user uses those features
* optional Clipboard History settings and entries where the user enables that tool
* local Download Scheduler records where supported
* File Converter, Universal Media Controls, and Per-Tab Volume Mixer preferences where supported

Standard profiles are intended to remain isolated from one another. Guest browsing is intended to remain non-persistent. Guest and Incognito privacy counters, temporary per-site controls, and current-tab privacy reports are not written into standard profile storage.

## Storage Protection

Browser-state data is designed to remain local.

Where stronger system-backed protection is available, the browser uses it. Saved sign-in values are intended to be encrypted before being written to disk.

## Fingerprinting Protection

The browser defaults to Strict Canvas and JavaScript fingerprinting protection. These protections reduce high-entropy browser surfaces locally and can be changed to Balanced or Off by the user for site compatibility.

The browser does not upload canvas images, page contents, visited URLs, browsing history, or fingerprint values to a remote fingerprinting service.

## No Built-In Telemetry Or Analytics For Ordinary Browsing

The browser does not include built-in telemetry or analytics services for ordinary browser data collection.

It is not designed to automatically upload:

* browsing history
* bookmarks
* saved sign-in data
* website page content
* ordinary browser settings
* local AI memory contents

The browser also does not include a built-in always-on hidden auto-updater client.

## Network Activity

The browser is not offline-only.

Outbound network activity can still occur when the user:

* opens websites or web apps
* signs into websites
* uses built-in or external search features
* downloads files
* uses passkey or WebAuthn flows on supported websites
* signs into supported streaming services
* checks for or downloads updates where available
* manually exports or sends diagnostics where supported

This is part of normal browser use and should not be confused with built-in telemetry.

## Updates

The browser may include a browser-controlled installer update flow with visible progress, along with background update checks and background installer downloads. After the browser downloads a new version, the regular installer opens and the end user completes the installer prompts.

The update model is intended to remain visible and user-controlled rather than a hidden silent update service.

If the browser bundle includes the same trusted-root certificate that is already present in the current user's trusted-root store, the installer can skip repeating the certificate-install prompt. If a later build includes a different bundled replacement certificate, Windows may still require the user to confirm trust for that new certificate.

Installed update flows are also intended to preserve ordinary browser data during normal version replacement by performing an extra local save and session-flush pass before the browser closes for installation.

## Diagnostics And Runtime Checks

Diagnostics are generated locally.

Current public behavior includes:

* local runtime diagnostics
* manual encrypted diagnostics export
* optional privacy-safe reporting controls where supported
* no ordinary automatic diagnostics upload by default

Diagnostics are intended to remain on-device unless the user explicitly exports them or enables a supported privacy-safe reporting feature.

## Ad And Tracker Blocking

The built-in ad and tracker blocker uses local browser rules for known ad hosts, tracker hosts, tracking beacon paths, error-monitoring collectors, YouTube ad or tracking endpoints, and obvious ad-slot cosmetic hiding.

Blocked ad and tracker counts are local browser status counters. The blocker is not designed to upload visited URLs, page contents, or browsing history to a remote filtering service.

## Local AI Privacy

Optional local AI features, if included, are intended to support on-device behavior where available.

AI Chat, where included, is an optional local Ollama chat surface. It can run in its own panel or pop-out window and is designed to use approved local Ollama models on the user's own computer through the local loopback service only.

Current public expectations include:

* local AI processing where supported
* optional AI Chat through local Ollama where supported
* no cloud AI account required for local AI Chat
* no automatic upload of AI Chat content, browser activity, profile data, diagnostics exports, local files, or AI memory to a cloud AI service as part of local AI Chat
* profile-isolated AI memory where supported
* non-persistent AI memory for incognito or other ephemeral contexts where supported
* no cloud-sync expectation for AI memory
* local `AI & Diagnostics` and AI Chat panel state can remain available when those panels are closed and reopened within the browser

If a current-session AI health or runtime-status feature is present, it should be treated as a browser runtime indicator rather than a permanent user score.

## Developer Workspace Privacy

Developer Workspace is a local browser-controlled launcher for supported developer applications and developer websites.

Current public expectations include:

* app detection, favorites, and custom app entries stay local
* selected file or folder actions require explicit user choice
* missing-app Install buttons open official app websites and do not silently install software
* websites cannot detect installed developer apps, read local paths, launch programs, or open files and folders through Developer Workspace
* launched external applications do not receive browser cookies, saved sign-in data, browsing history, open tabs, page contents, profile folders, AI Chat data, or browser IPC access from Developer Workspace

## Accessibility And Inclusive Use

The browser includes accessibility-focused features intended to make browsing easier to use for more people.

Current public documentation includes support for features such as:

* reading-focused tools
* simplified browsing options
* reduced-motion and high-contrast support
* persistent local accessibility preferences

These features are not a claim of conformance with any accessibility standard. Version `2.3.20` refreshes the interface design and keeps all existing accessibility settings; known visual limitations are listed in the release documentation.

## User Control

Users should remain in control of their browser experience.

That may include control over:

* browser settings
* browsing history and bookmarks
* site permissions
* downloads
* saved sign-in data
* supported streaming sessions
* profile creation, switching, and recovery actions where supported
* diagnostics export and supported privacy-safe diagnostics controls
* Developer Workspace app favorites, custom app entries, and developer website shortcuts where supported
* update checks where available
* uninstall data-removal choices

If a user chooses to link a supported provider account such as GitHub, Discord, or Google to a browser profile, the user can generally revoke that provider access later from the provider's own account settings or authorized-applications page.

## Important Limitations

No browser can control every part of the internet.

Websites, internet service providers, operating systems, extensions, VPN providers, search engines, streaming services, authenticators, payment services, and other third parties may still process information depending on how the user chooses to use the web.

## Document Review

This document should be reviewed when major browser features materially change the browser's privacy, diagnostics, account, cloud, or platform behavior.

## Public Contact Notes

Public support contact: support.bubblesthedev.webbrowser@gmail.com.

Users should not send sensitive personal, account, payment, or identity information in support messages.

