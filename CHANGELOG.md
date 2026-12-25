# Changelog

## v0.4.8

- Follow news narration with floating captions.
- Read email and review summaries more easily. The assistant now distinguishes FoneClaw Calendar from the Android system calendar.

## v0.4.7

- Follow news as it is read aloud and jump to the matching detail.
- Get more reliable email syncing, continue after interruptions, and select multiple messages more easily.
- Reschedule an eligible recurring task after it fails without losing its previous run history.

## v0.4.6

- Connect a mailbox to read full messages, summarize email, and review suggested events or to-dos before adding them.
- In direct-download editions, connect text messages after granting access, then browse and summarize them. Review drafts before continuing in your messaging app.
- Find recommended scheduled-task templates and restore eligible synced tasks after signing in again.
- Resume online news narration after an interruption.

## v0.4.5

- View events and to-dos in Calendar, ask the assistant to add an event for your confirmation, and set countdown reminders.
- Edit and resend an earlier message, or start a suggested conversation from a plugin and continue it later.
- In FoneClaw Lite on Google Play, enable the floating assistant to ask about what’s on screen. You approve each screen capture.

## v0.4.3

- Open the redesigned Message Center from the bell, filter by source or read status, and return to the screen you were on
- Switch between home tabs and chats more smoothly, and see the selected model more clearly
- Select and delete multiple items in Information Inbox. Refreshing email headers no longer clears saved previews
- Scroll more smoothly in the Marketplace
- Select all matching recordings or collections from the list toolbar
- In the direct-install editions, eligible screenshot to-do replies in chat now offer a shortcut to Notes

## v0.4.2

- Continue eligible scheduled tasks in the app, see clearer status messages, and review partial results when available
- Start listening to news reports opened from notifications, with more reliable playback
- See when a chat reply was cut off, and experience less flicker in the message bar
- When web search is enabled, supported chat models can search the web directly
- In the direct-install editions, the floating assistant adjusts its position when you rotate the screen or switch displays on a foldable phone

## v0.4.1

- Find and favorite reusable prompts in the new What I Can Do tab
- See when chats finish or need your approval in the notification center
- Organize unscheduled to-dos with custom categories and ask the assistant to find saved travel plans
- In the direct-install editions, with screen capture permission, use the floating assistant to summarize or translate what’s on screen, extract text, or draft a to-do

All notable changes to the FoneClaw public repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

No unreleased changes.

## [v0.4.0] - 2026-11-27

### Added and improved

- To-do Center: clearer daily/list grouping, completion and restoration, manual and assistant-aided entry, and improved editing.
- Smart memory: conversation review and similar-suggestion handling in the enabled mode, plus personal-memory review, editing and conflict feedback.
- Scheduled news: stronger source and publication-time checks, shortfall reporting and conditional supplemental search when an explicitly requested count falls short.
- Direct/CN camera and gallery: optional in-app fallback when an explicitly requested lens cannot be confirmed in the system camera, and access to app-saved photos even with limited gallery permission.

### Scope and compatibility

- Smart memory requires its setting, a compatible model and available services. News source availability and requested story counts are not guaranteed. Online models continue to require HTTPS.
- Camera/gallery changes are limited to direct/CN implementations; Google shares the other improvements, not direct-only camera fallback, floating controls or external APK plugins. CN uses separate services and updates without Firebase; Lebest remains discontinued.
- Companion backend model-level speech/voice routing is configuration- and deployment-dependent, not evidence of production availability. Backend schema migrations V56–V63 need separate verification.
- Memory Room schema v3 includes forward migration from v2; downgrade has not been verified. Candidate artifacts, Play submission, Play review and production deployment are separate milestones.

## [v0.3.9] - 2026-11-25

### Added and improved

- Domestic trip reference details: attraction visiting information (regular hours, confirmed closures, last admission, official booking guidance), walking and driving estimate comparisons between nearby stops, and train/flight reference links (reference only).
- Free-form attraction visit questions answered as web-search summaries with cited sources, with unverified details clearly marked.
- Weather forecast status and data-time labels (available, partial, past date, too early, no data) with stale-forecast notices.
- Richer chat message actions: copy, text selection, quoted follow-ups with removal, like/dislike on replies, and edit-a-message into the composer.
- Step-by-step execution view with per-step status, plus a per-conversation stop button shared by the assistant panels.
- Custom news, artist updates and competition updates share one task workspace and execution chain with real per-run failure reasons, interrupted and skipped states, and in-place refetch.
- Stricter time-range filtering for scheduled news with honest omission notices, tap-to-edit run times with repeat rules, and optional one-card feature links appended to replies.

### Scope and compatibility

- Travel visiting, weather and route references require the companion backend travel service deployed and configured with its providers. Train and flight links contain no live availability or prices; route estimates are not navigation promises.
- Message actions change local presentation and the next request only; tool permissions and approval rules are unchanged. Stopping acts on the current conversation's run only.
- Online research, models, voice and sharing require network access, account eligibility, permissions and enabled services. HTTPS remains required for online models.
- Google keeps its legacy startup guide overlay and the web-research travel path; dedicated backend travel interfaces stay unavailable on that channel. CN retains shared flows with independent domestic services and no Firebase/FCM token provider. Lebest remains discontinued.
- Backend source delivery is not production deployment; no unconditional service availability is asserted.

## [v0.3.8] - 2026-11-20

### Added and improved

- More stable pet visuals: fixed avatar flicker when navigating back and smoother animation loop seams.
- Switching pet companions in the startup guide now switches the reply style to that companion’s default (refreshed guide builds).
- Clearer reply style names (for example, “Playful and cute”) synced across all languages.
- Starting a voice recording on the home screen pauses playing speech automatically and resumes it afterwards.
- News notes convert to to-dos with more accurate leading-date recognition, smoother to-do updates and jumps.
- The direct-distribution download package is about 40 MB while keeping pet animations fully offline.

### Scope and compatibility

- Companion appearance and reply style do not change permissions or approvals. Bundled animation is not offline AI. Playback pausing applies only to active, pausable speech.
- Backend travel capabilities (domestic scenic search/details, cited web-evidence fallback, weather/ticket references, licensed photos) remain in development-environment acceptance and provider configuration, are not integrated into the Android web-research travel workflow, and do not establish production availability. No complete booking, ticketing or route-matrix service is claimed.
- Search, voice and models require network, permissions and account access. HTTPS remains required for online models.
- Google retains its legacy startup guide and shared built-in flows, not direct floating controls or external APK plugin execution. CN retains shared flows with independent domestic services and no Firebase. Lebest remains discontinued.

## [v0.3.7] - 2026-11-18

### Added and improved

- Five locally animated pet companions with names and independent reply styles, a refreshed direct-distribution startup guide and a personal first greeting for newly completed onboarding.
- Clearer Ask entry points, streamed replies, reasoning and news-table presentation, with less tool-protocol text exposed.
- Confirmed chat-based changes between quick news summaries and standard research. Quick mode searches once without opening articles.
- Improved article-body extraction, search-failure handling and task-record navigation.
- Removing an active news report also requests a stop for its exact execution without deleting task history.
- Clearer failed voice-memo summary/chapter retries and safer cancellation before deleting multiple travel drafts.

### Scope and compatibility

- Pet presentation does not change permissions or approvals. News presets stay off by default. Memory-driven recommendations and proactive companion notifications are not claimed as newly shipped.
- Existing public sharing remains gated by content eligibility, enabled services and review. Publication creation/worker default to off with runtime controls. Public-page Listen, Report and Subscribe remain download guidance.
- Article access, cloud services, voice and models depend on network, permissions and account access. HTTPS remains required for online models.
- Backend travel queries require deployment/configuration and are not integrated into the current Android web-research travel workflow. Development acceptance is not production availability. No complete booking, ticketing or route-matrix service is claimed.
- Google retains its legacy startup guide and shared built-in flows, not direct floating controls or external APK plugin execution, and is denied by dedicated backend travel APIs. Play submission and rollout are independent.
- CN retains shared built-in flows with independent domestic services and no Firebase/FCM token provider. Offline speech is not offline AI. Lebest remains discontinued.

## [v0.3.6] - 2026-11-13

### Added and improved

- Share news reports or individual stories as text, or as public links for eligible structured content when the publication service is enabled.
- More reliable reading of historical news formats, retaining unclear content as original text. Refetches use earlier successful results for the same occurrence as exclusion context, without a duplicate-free guarantee.
- Clearer model-waiting feedback and handling of interrupted streamed replies.
- Confirmation before opening subscription purchases, with attachment drafts retained after subscription or points errors.
- More reliable travel-plan saving and targeted edits, preserving unrequested content.
- Grouped task-result notifications that resolve currently posted results and distinguish old dismissals from newer results.
- Eligible Free allowances can renew after the active Free entitlement expires when enabled, not on exhaustion of an unexpired allowance and not as unlimited usage.

### Scope and compatibility

- Public links require matching backend deployment, storage and runtime configuration. Creation and worker processing default to off with runtime overrides, and guest creation has its own control. Recovered original-text news is not necessarily eligible for publication.
- Public-page Listen, Report and Subscribe actions remain download guidance only.
- Managed waiting feedback, Responses streaming/tool continuation and Free renewal depend on matching services, provider configuration and verified entitlement eligibility. App distribution does not establish backend deployment.
- Online models continue to require HTTPS, as introduced in 0.3.5. Backend V47 migration and downgrade compatibility require separate verification.
- Google shares these built-in flows, not external Android APK plugin execution or direct-only floating controls. AAB submission and Play rollout are separate.
- CN uses independent domestic services and updates with no Firebase. Offline synthesis does not make online services offline. No seamless process-restart recovery or device-acceptance result is asserted. Lebest remains discontinued.

## [v0.3.5] - 2026-11-11

### Added and improved

- News workspace with bookmarks, notes and source-linked To-do Center entries. Fetch reports again without replacing earlier results.
- Independent, remembered model selection for each conversation.
- Unified Message Center with search, read/unread filters, read acknowledgements and selected-item removal.
- Spoken-reply and news pause/resume, playback speed and supported navigation controls, including media notifications.
- Public sharing of one completed question-and-answer pair when the publication service is enabled, excluding reasoning, tool traces and attachments.

### Breaking change

- Online-model endpoints require HTTPS, including localhost and local-network servers. Migrate existing HTTP endpoints before upgrading an HTTP-only setup.

### Scope

- Publication creation and its worker default to disabled and require backend deployment/configuration. News webpage support does not establish a complete Android news-sharing entry flow.
- Public-page Listen, Report and Subscribe controls open download guidance only, not browser playback, report submission or subscription creation.
- Configurable voice point waivers default to off and do not promise permanently free voice services or bypass account/model access checks.
- Google includes shared news, Message Center and recording surfaces, not direct-only floating controls or external-plugin execution. Play review and rollout are independent.
- CN uses independent domestic services and updates with a domestic toolbox catalog and shared GitHub plugin repository. GitHub access is network-dependent, and the CN APK is not a default public GitHub asset.
- Offline speech does not make network-backed features offline. Seamless lock-screen playback or recovery after process termination is not guaranteed. Lebest remains discontinued.

## [v0.3.4] - 2026-11-06

### Added and improved

- Prepare trips from links or selected photos, save planning drafts, and organize multi-city itineraries.
- Explore destination weather and attraction photos, edit stops and preparation lists, and ask follow-up questions with trip context.
- Read and edit voice memos with clearer text alignment, elapsed times and steadier scrolling; open linked to-dos at their actual location.
- Stop spoken replies from media-style notifications.
- Navigate between existing conversations, sign-in and purchase pages more reliably.
- Improved tool-result presentation, conversation status and news research response handling.

### Scope

- Travel research depends on enabled plugins, model capabilities, network and service configuration.
- Shared recording UI and services are included in the Google build, subject to permissions and services; this version does not inherit the earlier copy-only recording exclusion.
- Media notifications expose stop, not pause/resume, without a guarantee of uninterrupted lock-screen playback.
- Backend deployment is separate; static publication and its worker default to disabled, and travel-community designs are not a shipped community.
- CN has independent domestic infrastructure and explicit privacy choices; its APK is not a default GitHub asset. Google AAB remains a separate Play submission candidate.

## [v0.3.3] - 2026-11-04

### Added and improved

- A new Assistant page in the sidebar centralizes the avatar, name, personality, floating assistant, voice output and model choice.
- What the assistant remembers is organized as basic info, daily habits and communication style, with add, edit, delete and on/off controls.
- Voice memo details are easier to read: unified spacing and link styles, crossed-out completed action items, and cleaner editing; re-summarizing refreshes action items while keeping real to-dos.
- Adding and completing to-dos no longer causes layout flicker, and a failed navigation save keeps the draft for retry.
- Task lists show a clear "finished · not completed" state and remind you of unfinished tasks before a new run.
- Manual voice playback no longer depends on the auto-play setting.
- Switching models keeps conversations compatible automatically; notifications and managed speech playback are more reliable.

### Scope

- Service-dependent conversation-history adaptation, moderation and member-gifting behavior require matching backend configuration and deployment; production deployment is not claimed here.
- Floating-assistant controls are contributed by the FoneClaw and domestic distribution slots and are not part of the Google Play source set.
- Google Play notes intentionally exclude recording features; the Play candidate remains subject to source-set and Play review gates.

## [v0.3.2] - 2026-10-29

### Added and improved

- Voice memo collections can be reviewed by chapter, with chapter action items, background transcript-file notifications, and detail-page export.
- Voice selection recommends voices for the device language, adds more voices and filters, and supports independent previews and volume control.
- New plugin and scheduled-task results can show lightweight red-dot reminders and be marked read item by item.
- FoneClaw confirmed GUI action segments support keyboard input and submit/send actions within the existing approval boundary.
- News reading and streaming chat presentation are smoother.
- Flash chat runs without tools, while standard model roles expose only capabilities supported by the selected model.

### Scope

- Google Play notes intentionally exclude FoneClaw-only GUI actions and recording features; the Play candidate remains subject to source-set and Play review gates.
- Backend-dependent routing, reminders, and model capability data require matching service configuration and deployment; production deployment is not claimed here.
- Seamless lock-screen playback and uninterrupted resume after process/system termination are not promised.


## [v0.3.1] - 2026-10-23

### Added and improved

- Customize news briefings with AI, sports and economy presets, all disabled by default.
- Configure news tasks manually or with AI assistance, and delete multiple tasks at once.
- Continue follow-up questions in dedicated news conversations, with model selection and spoken-reply controls.
- Share answers as readable plain text with clearer headings, lists, tables and source links.
- Long-press conversation history entries to rename or delete them.
- See clearer task execution status and error messages.

### Scope

- Prepared locally, not published. Device, upstream-provider and database migration acceptance remain unverified.
- Server-dependent capabilities require deployment and configuration; availability is not guaranteed by this preparation.
- Google APK/AAB remain Play submission candidates; Lebest remains a locally signed OEM candidate.
- Domestic distribution bucket is unconfirmed; no domestic upload is planned until resolved.
- VirusTotal snapshot covers only the FoneClaw Online APK: 0/67 flagged engines, not a safety guarantee.

## [v0.3.0-fix] - 2026-10-21

### Changed

- Unified the home-screen brand slogan as “Say it. Done.” across all languages.

### Improved

- Built-in tool compatibility.

### Scope

- Scope is limited to the brand slogan and built-in tool compatibility; no broader fault resolution or full device regression is claimed.
- Google APK/AAB remain Play submission candidates; Lebest remains a locally signed OEM candidate.
- The Domestic channel has not officially launched and its distribution bucket remains unconfirmed.
- VirusTotal snapshot for the FoneClaw Online APK only: 0/68 flagged engines. This is not a safety guarantee and does not cover other artifacts.

## [v0.3.0] - 2026-10-21

### Added

- Conversation-title search in the redesigned sidebar.
- Categories, favorites, and recently used entries in the refreshed Plugin Marketplace.
- Modify saved travel plans through chat, with clearer generation progress and retries.

### Improved

- Fallback handling for unavailable web search and page retrieval, with corrected source-link presentation.
- Text highlighting during speech playback and smoother continuous playback of long responses.
- Scheduled-task exception reminder synchronization when the supporting service is available.
- Clearer insufficient-points prompts and recording-transcription failure messages.

### Scope

- Prepared locally, not published; production deployment of service changes is unverified.
- Google APK/AAB remain Play submission candidates; Lebest remains a locally signed OEM candidate.
- New Domestic channel has not officially launched, has no Firebase or Gmail integration, and has no confirmed distribution bucket.
- Security assessment is pending; no clean scan result is claimed.

## [v0.2.9] - 2026-10-16

### Added

- Toolbox with curated scenario samples for daily briefings, travel plans, and more
- Full travel-planning workflow with unified editing, recording, and public page interaction
- Content moderation and memory safeguards for safer agent interactions
- Model source presets loaded from backend for easier setup

### Improved

- Scheduled task execution for news and RSS with clearer result presentation
- Todo and email generation language constraints

### Fixed

- Session jump positioning to first line of body
- Home page icons and toolbox icon loading style

## [v0.2.8] - 2026-10-10

### Added

- Review and update saved shortcuts when their underlying actions change.
- A recording guide for adding the Quick Settings button and checking permissions.
- Account deletion requests with email verification and eligibility checks.

### Improved

- Search and manage scheduled tasks with clearer Run now status.
- Control spoken responses from Home and start a new conversation from its top bar.
- Improved online speech playback and more reliable handling of service responses.

### Scope

- Google APK/AAB are Play submission candidates; purchasing is not claimed live in Production.
- Lebest APK remains a locally signed OEM candidate.

## [v0.2.7] - 2026-10-05

### Added

- Provider presets and image/tool capability choices when configuring online AI models.
- Update notes shown in the available language matching your device settings.

### Improved

- Large uploaded photos are resized, optimized and oriented correctly when needed.
- Sidebar content scrolls together while key actions stay accessible at the bottom.

### Scope

- Google APK/AAB are Play submission candidates until the target version is live in Production.
- Lebest APK remains a locally signed OEM candidate, not a final OEM package.

## [v0.2.6] - 2026-09-29

### Improved

- Improved tool approval flow with clearer permission prompts and more reliable callback handling
- Improved voice recording interaction with better accessibility support
- Fixed floating assistant permission name display and improved complex app operation planning

### Fixed

- Fixed agent failure reason display with proper multilingual messages
- Hidden Google information inbox from settings

## [v0.2.5] - 2026-09-23

### Improved

- Improved dark mode contrast across the app for more comfortable viewing.
- Unified sidebar highlighting so the current page is always clear, with clearer confirmation when saving recording edits.
- Made error messages simpler and easier to understand when a task runs into problems.

### Added

- Added AI-assisted reply and navigation shortcuts for messages in the Information Inbox.

### Fixed

- Fixed an issue that could make model selection behave unexpectedly.

## [v0.2.4] - 2026-09-22

### Added
- Push notifications for background reminders and important updates
- Quick Settings tile to start or stop voice-note recording
- Agent behavior styles (Precise, Balanced, Creative) and an in-app FAQ

### Changed
- Redesigned Discord connection setup with clearer status and step-by-step guidance
- Clearer transcription layouts for easier voice-note review and editing
- Improved error messages and faster conversation switching

### Scope
- Google APK/AAB remain submission candidates until Play review and rollout complete
- Lebest APK remains an OEM re-signing candidate and is not a final OEM package

## [v0.2.3] - 2026-09-20

### Added
- Redesigned Telegram connection experience with localized setup guidance
- Scheduled Automations with local execution, cloud recovery, and notifications
- Richer voice notes, transcription summaries, and Discord connectivity

### Changed
- Improved social-channel approval, progress, and delivery handling
- Improved To-do Center, plugin workspace, model picker, subscriptions, and agent messaging

### Scope
- Google APK/AAB remain submission candidates until Play review and rollout complete
- Lebest APK remains an OEM re-signing candidate and is not a final OEM package

## [v0.2.2-fix] - 2026-09-17

### Fixed
- Preserved reasoning context across multi-tool continuation requests
- Shortened and normalized tool-call identifiers for stricter AI providers
- Normalized legacy tool references across approvals, workflows, and shortcuts

### Scope
- Google APK/AAB remain submission candidates until Play review and rollout complete
- Lebest APK remains an OEM re-signing candidate and is not a final OEM package

## [v0.2.2] - 2026-09-16

### Added
- Redesigned getting-started guide with interactive examples
- Plugin Marketplace and improved model-selection navigation
- Telegram connection support for linked-bot conversations

### Changed
- Improved live response display, navigation, To-do Center, and calendar presentation
- More reliable scheduled tasks with cloud recovery and missed-run notifications
- Precise email searches preserve filters and no longer broaden failed queries

### Scope
- Google APK/AAB remain submission candidates until Play review and rollout complete
- Lebest APK remains an OEM re-signing candidate and is not a final OEM package

## [v0.2.1] - 2026-09-11

### Added
- Redesigned To-do Center with an Unscheduled section and date-based organization
- Clearer points, subscription-plan, and purchase-recovery guidance

### Changed
- More accurate email Inbox/Sent summaries with useful previews and fewer duplicate reads
- Clearer waiting, cancellation, recovery, and completion handling for long-running cloud tasks
- Improved entitlement synchronization and compatibility for existing guest and member accounts

### Scope
- Google APK/AAB remain submission candidates until Play review and rollout complete
- Lebest APK remains an OEM re-signing candidate and is not a final OEM package

## [v0.2.0] - 2026-09-07

### Added
- Live delegated-task progress and cleaner worker results
- Dedicated custom AI model section with direct editing
- Clearer SMS result tables and consolidated web source presentation

### Changed
- Clearer upgrade pricing, current-plan credit, availability, and renewal information
- More reliable guided Gmail account setup
- More predictable one-step messaging and personal-organization actions

### Scope
- Google APK/AAB remain submission candidates until Play review and rollout complete
- Lebest APK remains an OEM re-signing candidate and is not a final OEM package

## [v0.1.9] - 2026-09-01

### Added
- Coordinated domain agents for specialized parts of complex requests, with visible progress and conversations
- Clearer subscription-plan, remaining-points, reset-time, and upgrade information

### Changed
- Improved floating-assistant conversations, voice input, long replies, copying, retrying, and feedback
- Improved screen navigation with directional scrolling and fresh-screen verification
- Improved AI-response reports with relevant conversation context
- Improved supporting subscription and AI-response services

### Scope
- Google APK/AAB remain submission candidates until Play review and rollout complete
- Lebest APK remains an OEM re-signing candidate and is not a final OEM package

## [v0.1.7] - 2026-08-26

### Added
- Persistent Information Inbox for notifications, SMS, call logs, calendar events, and mail
- Complete Memo management with search, editing, status switching, and multi-select deletion
- FoneClaw Plus entitlement and iCart purchase flows with pending-upgrade recovery

### Changed
- Improved Home, floating assistant, recordings, shortcuts, Markdown rendering, and dark-theme consistency
- Separated member endpoints by build type and aligned bootstrap-based capability access
- Improved SysInfo persistence and collection reliability across supported sources
- Hardened deterministic release metadata, artifact verification, remote checks, and rollback planning

### Fixed
- Notification icon rendering, reply copy actions, image attachment resolution, approval interactions, recording cleanup, and ASR behavior

### Scope
- Google and Lebest production OSS metadata are not part of this FoneClaw release

## [v0.1.6] - 2026-08-21

### Added
- Reliable image attachment and captured-image reanalysis using stable file URLs
- Structured screenshot and camera results for follow-up Agent tasks
- Comprehensive LLM event diagnostics with sensitive-content protection

### Changed
- Improved multimodal request preparation, image token budgeting, prompt compression, and attachment renewal
- Improved cross-app progress feedback and reasoning visibility for longer tasks
- Bounded mail-list execution and blocked failed OSS attachments before LLM requests
- Improved public Tool Catalog wording and regional Chinese localization consistency
- Hardened the project-managed multi-channel release workflow and rollback contracts

### Known Issues
- Google Play publication and metadata remain gated on the version becoming live
- Lebest publication remains gated on OEM re-signing and device upgrade verification
- A fresh full-device regression was not performed during this release run

## [v0.1.5] - 2026-08-19

### Added
- Member system and notification updates with backend API v1 integration
- Distribution-specific builds for FoneClaw, Google Play, and Lebest platforms
- Skill usage feedback review with exponential backoff for endpoint failures

### Changed
- Improved home page UI with refined neutral chat chrome and settings page visual unification
- Fixed voice state initialization before collection and terminal ASR polling failures
- Optimized recording experience with fixes for horizontal bar flashing and duplicate prompts
- Enhanced extension refresh and release metadata management
- Stabilized recorder cleanup after merge
- Updated documentation with v0.1.5 release candidate hashes and build constraints

### Known Issues
- Plugin/Skill routing remains an initial implementation and needs complete corpus, Tool V2, installation recovery, and device validation
- GitHub-download plugin discovery and YouTube delivery device flow remains pending
- Existing App/Core full-test source-contract blockers remain tracked

## [v0.1.3] - 2026-08-14

### Added
- User action bar and user action controller for enhanced assistant interaction
- GUI page with drag support, permission recovery, and GUI foreground permission interception
- SkillImportPreviewer with related unit tests for better skill management
- Direct vs Google Play distribution isolation at compile time

### Changed
- Improved floating assistant overlay behavior with better top bar display cutout insets and transparency
- Enhanced reply content with free-range copy selection, and added copy, feedback, and share retry buttons to floating window
- Improved system screenshot summary monitoring and cross-app/screenshot planning with failure message formatting
- Unified assistant interaction experience with improved recording and shortcut functionality
- Improved analytics with intent and permission outcome classification, and floating assistant task entry tracking
- Optimized global three-button white background logic, shortcut/recording sliding effects, and approval card UI

### Known Issues
- Plugin/Skill routing remains an initial implementation and needs complete corpus, Tool V2, installation recovery, and device validation
- GitHub-download plugin discovery and YouTube delivery device flow remains pending
- Existing App/Core full-test source-contract blockers remain tracked

## [v0.1.2-fix] - 2026-08-07

### Added
- Initial Plugin and Skill capability-routing foundation with Manifest v2 matching and context metadata
- Local AutoAttach, Suggest, and Fallback routing that does not execute Tools or bypass approvals
- Plugin activation review, Pending Activation handling, and atomic capability snapshots
- Explicit Skill learning with preview and confirmation before saving a disabled draft

### Changed
- Improved floating-assistant window sizing, keyboard handling, outside-touch collapse, and permission recovery
- Upgraded the YouTube Downloader Plugin to `0.0.3 (3)` and its Manifest/Skill v2 contract
- Strengthened runtime task and approval consistency plus backup and data-extraction boundaries

### Known Issues
- Plugin/Skill routing remains an initial implementation and needs complete corpus, Tool V2, installation recovery, and device validation
- GitHub-download plugin discovery and YouTube delivery device flow remains pending
- Existing App/Core full-test source-contract blockers remain tracked

## [v0.1.2] - 2026-08-07

### Added
- Floating assistant with a movable bubble and compact cross-app conversation panel
- One-tap current-screen attachment that excludes FoneClaw overlays and uses app-private cache
- Initial quick actions for discovering and starting common tasks

### Changed
- Improved task continuity, approvals, stopping, and permission recovery between Home and the floating assistant
- Improved Do Not Disturb, volume, meeting-mode shortcut, and screenshot state confirmation
- Expanded privacy-safe product analytics without collecting prompts, messages, personal content, screenshots, or account identifiers
- Updated all 15 Tool Catalog locales to document private-cache screenshot handling

### Known Issues
- Focused App and Core unit-test tasks are blocked at test-source compilation by stale test calls
- A fresh release-run full-device regression was not performed; current floating-assistant evidence comes from development checks
- Android versions below 11 and secure windows cannot use AccessibilityService screenshot capture
- OEM background and power-saving policies may require additional setup for the floating assistant

## [v0.1.1] - 2026-08-05

### Added
- Multi-conversation management with recent sessions, switching, renaming, clearing, and unread state
- Strict cross-conversation FIFO task queue with independent running and waiting indicators
- Continuous history loading and improved long-conversation browsing

### Changed
- Reorganized the Home execution flow for more reliable completion, cancellation, and recovery
- Improved mail presentation, long-text actions, URL recognition, and custom shortcut feedback
- Strengthened session-bound approvals, task isolation, permission recovery, voice input, and tool image handling
- Updated the 15-locale Tool Catalog description for fresh mail-list and search requests

### Known Issues
- App and Core focused unit-test tasks are blocked by stale test-source calls; ten earlier failures remain accepted release exceptions
- Cross-app screen reading policy remains a P0 review item
- The trusted-plugin path for YouTube links remains provisional and is not the final solution
- Full multi-device regression remains pending

## [v0.1.0] - 2026-07-31

### Added
- Per-tool management with search, categories, enable controls, availability states, and approval overrides
- Deterministic device-time calibration and cross-source personal overviews
- Clickable Markdown links across Home headings, paragraphs, lists, and tables
- Generated public Tool Catalog JSON aligned with the human-readable Markdown catalog

### Changed
- Consolidated mail, SMS, phone, map, SysInfo, camera, screenshot, and system-panel tool contracts
- Expanded mail account setup, pagination, references, reply/forward, attachments, and deletion workflows
- Improved recordings, transcription, accessibility guidance, and online model endpoint presets
- Updated File Manager Plugin to `0.0.4 (4)` and YouTube Downloader Plugin to `0.0.2 (2)`

### Fixed
- Permission recovery uses current client status instead of stale missing-permission conclusions
- Completed tasks and unknown external-effect results avoid unsafe duplicate tool execution
- Trusted plugin install proposals and continuation requests survive Home state recreation

### Known Issues
- Released as a GitHub Pre-release; not submitted to Google Play
- P0 failure-sample and complete multi-device regression gates remain incomplete
- Plugin / Skill Capability Routing MVP is design-only in this release
- YouTube plugin format, cancellation, recovery, storage, and license validation remains incomplete

## [v0.0.9] - 2026-07-24

### Added
- `sysinfo_notification_query` for recent, yesterday, ordered, and update-history notification queries
- FoneClaw host permission status reporting
- Device time status checks with local time zone and optional NTP drift information
- Home UI Markdown controls for prompt, permission, and device-control actions
- Preview YouTube downloader plugin package in the plugin repository for separate validation

### Changed
- Notification summaries now route through the Agent and SysInfo tools instead of a direct notification handler
- Permission recovery now performs return-to-app status checks before continuing the original task
- SMS context, summaries, Xiaomi empty-list permission guidance, and draft-send handling were refined
- Public relay requests are trimmed more safely when conversation history exceeds request limits
- Online model configuration and connectivity errors are presented more clearly

### Fixed
- Notification listener recovery is safer during connect, reconnect, and active-notification replay
- Tool arguments are validated before execution
- Date and time settings can open without relying on Accessibility
- Home input stays locked while active cards are still running

### Known Issues
- GitHub release publication is still pending for this prepared package
- YouTube downloader plugin uses a public test signing certificate and still needs production signing, host trust configuration, full-format device validation, and license review before production rollout
- Member guest-login and member relay code remains disabled by default

## [v0.0.8] - 2026-07-22

### Added
- Modular privacy-safe Firebase Analytics integration
- Permission recovery flow that opens the relevant settings and can resume the original task
- Model vision capability controls and refreshed temporary image access for attachments

### Changed
- Upgraded Koog to 1.1.1 and Java runtime to 21
- Improved image, attachment, camera, screenshot, and image-summary reliability
- Hardened OpenAI-compatible tool-call argument compatibility

### Fixed
- Repeated send-and-cancel cleanup no longer stalls the next Agent request
- Unreadable local images are not replayed into later model image parameters
- Image and provider errors receive clearer local presentation

### Known Issues
- Released as a GitHub pre-release and not submitted to Google Play
- Broader permission matrix and full Top scenario regression remained later release gates

## [v0.0.7] - 2026-07-17

### Added
- Top scenario acceptance list and structured failure sample library
- Task-list based Agent execution guards for multi-step tasks
- Local L1 personal memory foundation with settings, Room storage, retrieval, migration, and prompt injection
- Smart Memory outbox and receipt handling for recoverable background extraction

### Changed
- Improved Agent error presentation and sanitized display text for Home, copy, share, and TTS
- Improved approval cards and tool execution terminal states
- Improved camera, screenshot, cross-app page reading, calendar, feedback, image summary, and model configuration reliability

### Fixed
- Internal JSON, HTML error pages, provider failures, and protocol fragments are no longer directly exposed to users
- Memory and Agent data are excluded from Android backup and device migration paths

### Known Issues
- L1 memory remained a local foundation; broader long-term memory types were not included
- Full Top scenario and multi-device regression continued into later versions

## [v0.0.6] - 2026-07-09

### Added
- Official Plugin and Extension foundation with marketplace search, install proposals, APK verification, trusted plugin refresh, and dynamic tool registration
- File Manager Plugin example with file CRUD, search, batch rename, delete, and HTTPS download tools
- Agent checkpoint and history compaction for long conversation stability
- Tool Approval Mode with Auto approve, Follow tool policy, and Deny all options

### Changed
- Workflows, shortcuts, notification panel actions, and direct tool paths now honor tool approval decisions more consistently
- Mail account parsing and IMAP/SMTP timeout handling were improved

### Known Issues
- Plugin repository metadata is not a trust root; host-side trusted fingerprints remain required
- Checkpoints reduce long-context pressure but are not user-controlled long-term memory

## [v0.0.5] - TBD

### Added
- Cross-app screenshot flow that opens or switches to a target app before capturing the screen
- Failure samples for JSON exposure and Agent fallback regression tracking

### Changed
- Improved Agent reply cleanup for JSON artifacts, internal placeholders, and reasoning artifacts
- Improved local display handling for screenshot, camera, calendar, memo, mail, SMS, contacts, Wi-Fi, and workflow tool results
- Improved approval cards with clearer titles, action labels, and target details
- Updated onboarding visuals

### Fixed
- Support Center feedback submission configuration for FoneClaw
- Feedback screenshot upload signing and response parsing

## [v0.0.4] - TBD

### Added
- Community skills repository with 8 initial skills: bluetooth, daily-device-brief, mail, navigation, openApp, shopping, webResearch, wifi
- GitHub-safe HTTPS Skill install entry for hosted `SKILL.md` links
- Skill template for community contributions
- Workflow template and examples (check-work-email, home-wifi-connect)
- Product documentation: overview, architecture, core scenarios
- Tool policy system documentation
- Skill and workflow format specifications
- Issue templates: bug report, feature request, skill submission
- Contributing guidelines

## [v0.0.2] - 2026-06-17

### Added
- Voice input with transcription
- Intelligent suggestion chips (3-5 per agent reply)
- Google Play auto-install via Accessibility Service
- Notification summary feature
- Shortcut command system (agent prompts, direct tools, auto-recommendation)
- Homepage UX optimization
- HMAC-SHA256 backend API request signing

### Known Issues
- Limited error recovery without retry
- Mixed-language suggestion chip detection
- Domestic manufacturer compatibility pending

## [v0.0.1-alpha] - 2026-06-10

### Added
- Initial alpha release
- Chat interface with Material 3 design
- Core agent pipeline (ClawRuntime → Koog → LLM → Tools)
- 60+ built-in tools across 8 categories
- Accessibility Service integration for device control
- Room-based chat history persistence
- Multi-language support (4 core locales)
- Mail, SMS, contacts, calendar, navigation, Wi-Fi, Bluetooth tools
- Skill system with Markdown format
- Workflow recording and replay
- Tool policy with risk levels and approval system
