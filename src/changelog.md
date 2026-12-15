---
layout: layouts/changelog.njk
title: Changelog
description: Notable changes, improvements, and fixes to MicroChat.
lastUpdated: 2026-12-15

permalink: /changelog/
---

## 2026-12-15 - Version 2.8.0

- Changed: sign in and registration updated
- Changed: translation fixes and regionalized languages

## 2026-11-24 - Version 2.7.0

- Added: chat shows prompt suggestions, optional for for session chats
- Added: session chats lock and unlock in real time based on session status and credit balance
- Added: accessibility improvements
- Fixed: prompt via query param persistence
- Fixed: stale content when switching between session user's chat
- Changed: hex files are deleted after 24 hours
- Fixed: various fixes

## 2026-11-12 - Version 2.6.0

- Changed: launcher can create chats with extensions already turned on
- Added: session invite links autofill the join code and can be shared as a QR code
- Added: problematic messages are detected and flagged for session manager review
- Added: session overview shows each user's join time and message count
- Added: session overview has a session activity panel
- Fixed: in-progress message requests can be cancelled
- Fixed: web page footer text matches the selected style preset
- Fixed: fixed extra whitespace at the bottom of tables
- Changed: updated to the latest version of fwd-all-blocks extension
- Added: admins can mark users as bug bounty testers and soft delete users
- Added: users can choose which extensions are included, and the OpenSciEd extension was added to chats and the tutorial builder
- Fixed: the tutorial builder page stretching and scrolling while a draft preview is prepared

## 2026-10-30 - Version 2.4.4

- Changed: generated web pages get default styling, a choice of 3 alternative style presets, and a "Made with MicroChat" footer
- Changed: generated web pages can use images from a curated image library
- Fixed: program generation for servos
- Fixed: joining an inactive session shows a clearer error message
- Added: added a tooltip with best practices for rejoin code administration

## 2026-10-29 - Version 2.4.3

- Changed: messages a teacher sends in a student's session chat are labelled "Sent by Session Administrator"
- Changed: replaced the beta feedback message with separate messages for running out of credits and expired access
- Added: set up a distinct message for session users whose session manager's access has expired
- Changed: generated programs that fail to compile show an accurate error message and the failure is tracked
- Changed: the tutorial generator tells students to connect modules through the Breakout Board and to charge and switch it on
- Changed: session overview shows how many times each rejoin code was used, the last message column was removed, and the table is sorted by alias alphabetically
- Changed: chat title generation avoids personal information
- Added: improved security

## 2026-10-19 - Version 2.4.2
- Added: user avatars made from initials, moved account link from sidebar to topbar
- Added: the account page shows the access expiry date, is centered and has account controls
- Added: new chat layout for narrow screens
- Added: teachers can expand hidden text in user messages, for example in the explain code prompt
- Fixed: web type appearance in my chats table
- Added: improved security

## 2026-10-09 - Version 2.4.0
- Added: Web chat mode, builds web interfaces that receive micro:bit data
- Added: Improved security

## 2026-10-06 - Version 2.3.1
- Added: upgraded AI model
- Added: added CodeCTRL Apps to the launcher
- Added: modes share a combined My Sessions page, plus updates to session overview and new session pages
- Added: added daily animated doodles to the dashboard
- Added: updated tours and added new ones
- Added: added a back to dashboard button to the launcher chat
- Added: Apps mode has optional extensions
- Added: extension inclusion no longer carries a beta feature warning
- Added: fixed the workspace not resetting on logout
- Added: hid sidebar session info on short screens
- Added: fixed headings to align with accessibility standards
- Added: improved security

## 2026-09-29 - Version 2.1.0

- Added: CodeCTRL Apps as a supported target, building display shield apps with AI in chats and sessions
- Added: fixed session block view always using the micro:bit context and the MakeCode view breaking in sessions
- Added: chats get an AI-generated title based on the first message
- Added: centred the docs link in the sidebar

## 2026-09-24 - Version 2.1.0

- Added: Guided chats (used in email and support)
- Added: Improved loading of code and conversations
- Added: Various fixes, small improvements, and security fixes
  
## 2026-09-10 - Version 2.0.1

- Added: A session-wide rejoin code in addition to join code and alias
- Added: A session status panel in the sidebar
- Added: A tour system with tours for existing features / pages
- Added: Users can name their chats
- Fix: Listed Tutorial Builder under apps for teachers and refined Tutorial Builder UX
- Fix: Launcher scroll on short and narrow screens
- Added: help links at the live help centre
- Added: security controls to backend

## 2026-09-04 - Version 2.0.0

- Added MakeCode Arcade as a supported target
- Added a launcher page with it's own AI chat mode
- Added changes to sidebar menu
- Upgraded supporting AI model
- Added back button to return to session overview when viewing session chats
- Added language dropdown to public pages and moved it from sidebar to topbar
- Fixed buy now button
- Fixed numerous security issues and bugs

## 2026-08-21 - Version 1.7.0

- Added tutorial builder beta feature
- Added policy documents link to sidebar
- Added starter prompt option for sessions
- Synced blocks preview with language selection

## 2026-08-10 - Version 1.6.0

- Localization improvements (PT, ES, DE, FR)
- Fixes for Extensions
- Added new Forward modules

## 2026-08-04 - Version 1.5.1

- Added email verification step to registration
- Added new security controls in infrastructure
- Minor bug fixes


## 2026-07-24 - Version 1.5.0

- Extension inclusion determined by ui toggle
- Added security controls to backend infrastructure

## 2026-07-16 - Version 1.4.9
- Add extension infrastructure
- Added micro:bit radio and microphone extensions as core extensions (can't be turned off)
- Changed leave session redirect to /join instead of /login
- Security hardening
- Added awareness Forward Education products
- Improvements to OTP and SSO
- Added localization infrastructure
- Added download link for session information table
- Modified the welcome email
- Added security controls

## 2026-06-25 - Version 1.4.8
- Fix to payment platform
- Fixed data not reliably updating in sessions
- AI prompt optimizations

## 2026-06-24 - Version 1.4.7

### Added

- Improved makecode compilation handling
- Refined AI system prompt
- Fixed "new conversation" button not working
- Improved error handling
- Security fixes

## 2026-06-16 - Version 1.4.5

### Added
- Improved alerting/error messages
- Login page is now mobile friendly
- Warning messages for mobile and tablet users
- Fixed: promo codes
- Fixed: styling and copy
- Security and bug fixes
  
## 2026-06-04 - Version 1.4.4

### Added
- made micro:bit connection state global so that the connection is maintained during site navigation
- added an archive button as a column in the current sessions table
- added back pairing instruction images with proper responsiveness
- changed session join error to be more specific but still not divulgent
