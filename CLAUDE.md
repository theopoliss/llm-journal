# CLAUDE.md

Expo / React Native voice journaling app (plain JS, no TypeScript). Record audio, transcribe it with OpenAI, then summarize, embed, and auto-cluster entries into "smart folders". All data lives on-device in SQLite.

## Commands

`npm start` (or `npm run ios` / `android` / `web`). There are no tests, linter, or build step. `npx expo export --platform ios --output-dir <tmp>` is a quick way to check that everything bundles; otherwise verify by running the app.

## Layout

- `navigation/AppNavigator.js`: a root stack holding the bottom tabs (Record, Journal, Search, Settings) plus the pushed screens EntryDetail and FolderDetail.
- `screens/`: one file per route.
- `components/ui/`: shared primitives (`Screen`, `LargeTitle`, `NavHeader`, `IconButton`, `Button`, `EmptyState`, `SegmentedControl`, `showActions`). Build new UI from these.
- `hooks/useRecorder.js`: expo-audio recorder with pause/resume, live metering, and a compressed waveform returned on stop.
- `hooks/usePlayback.js`: one expo-audio player per screen, with seek, skip, speed, and `playFrom`. Times are in seconds.
- `services/`: all I/O. Screens call these; services don't import screens.
  - `databaseService.js`: the only SQLite access, plus schema and migrations.
  - `entryPipeline.js`: post-recording processing (transcribe → summarize → embed → topics → maybe re-cluster).
  - `transcriptionService.js`: Whisper (`verbose_json`, so it returns `{ text, segments }`) and the solo summary.
  - `llmService.js`, `embeddingsService.js`, `clusteringService.js`, `searchService.js`: chat, embeddings/k-means, cluster folders, hybrid search.
  - `audioService.js`: audio-session modes and recording file helpers only.
- `utils/theme.js`: `useTheme()` returns `{ colors, spacing, radius, type }` and follows the system light/dark setting. Never hardcode colors. `utils/format.js` holds the duration, date, and entry-title helpers.

## Things that aren't obvious

- **Entry status is encoded in `summary`.** `null` means still processing. A value starting with `[Error] ` means processing failed, and the UI shows that text. The helpers are `isProcessing` / `isFailed` in `utils/format.js`.
- **Processing starts as soon as recording stops.** The name sheet runs alongside it. Pipeline functions are fire-and-forget, and screens poll while `summary` is null.
- **Audio-derived columns.** `duration_ms` and `waveform` (JSON, 0..1 peaks) are captured when recording. `segments` (JSON `[{start, end, text}]`) comes from Whisper and drives tap-to-seek. Entries recorded before these columns existed lack them, and the UI falls back to a plain track and plain text; "Re-transcribe" adds segments.
- **Two journaling modes.** Solo is one recording per entry. Conversational is many recordings plus assistant replies, stored in `conversation_messages`, each user message with its own `audio_path`. On finish, the conversation is flattened into `transcript` as `You:` / `Assistant:` lines.
- **Scrubber gestures.** `components/Scrubber.js` refuses responder termination so scroll views and swipe-back can't steal the drag. The player is docked outside the ScrollView on EntryDetail. Keep it that way.
- **Audio session modes.** Call `enableRecordingMode()` before recording and `enablePlaybackMode()` before playback. Otherwise iOS routes playback to the earpiece.
- **OpenAI is called directly with axios** using the key from the `settings` table (`getSetting('openai_api_key')`). Models: `whisper-1`, `gpt-4o-mini`, `text-embedding-3-small`. Whisper rejects files over 20MB.
- **Migrations** are the `migrations` list in `initDatabase()` (`ALTER TABLE ADD COLUMN`, ignoring duplicate-column errors). Add new columns there and to `UPDATABLE_ENTRY_FIELDS`.
- **Folder membership resolves in three ways.** Cluster folders match `journal_entries.cluster_id`. Rule folders evaluate `rules` JSON through `getEntriesMatchingRules()`. Manual folders use the `folder_entries` join table. Each regeneration deletes every cluster folder and recreates it, so user renames are lost. Nothing in the UI creates rule folders yet.
- **Clustering logic is duplicated** in `regenerateClusters` and `regenerateClustersWithProgress`. Change both.
- `expo-file-system` is imported from `expo-file-system/legacy`.

## Native rewrite (`native/`)

A SwiftUI + SwiftData iOS app (iOS 18+, Swift 6, no dependencies) that replaces the Expo app. New work goes here; everything above describes the Expo app, which is kept only as a reference. It has its own bundle ID (`com.theoluo.journal`) and its own data, so both apps can be installed side by side.

Build and test from the repo root (42 unit tests, 8 UI tests, about four minutes):

```
xcodebuild test -project native/Journal.xcodeproj -scheme Journal -destination 'platform=iOS Simulator,name=iPhone 16 Pro'
```

The "Journal (Sample Data)" scheme launches with `-demo`: an in-memory store with sample entries and no audio. Other launch flags are listed on `Launch` in `JournalApp.swift`.

- **Project file.** `Journal.xcodeproj` uses folder-synchronised groups, so new files under `Journal/`, `JournalTests/`, and `JournalUITests/` are picked up without editing the project.
- **Concurrency.** The app and unit-test targets are main-actor by default with Approachable Concurrency on. Anything that runs off the main actor is marked `nonisolated` (the API client, audio analysis, Codable payloads), and heavy work is `@concurrent`.
- **Layout.** `Models/` (SwiftData: `Entry`, `Theme`, `Highlight`, `Passage`, `Conversation`, `ConversationTurn`; the list the container is built from is `JournalSchema.models`), `Audio/` (`Recorder`, `Player`, `AudioAnalysis`), `Services/` (`OpenAIClient`, `Transcriber`, `Pipeline`, `AskSession`, `Prompts`, `TextTools`, `AppConfig`), `Views/`.
- **No polling.** `Pipeline` writes progress onto the `Entry` (`status`, `errorMessage`) and views observe it through SwiftData.
- **Timings are estimated.** `gpt-transcribe` returns text without timestamps. `Transcriber` cuts the recording at pauses into 15 to 35 second pieces, transcribes each, and spreads sentences across their piece by length, so a segment's start is good to a few seconds. Highlights inherit that.
- **Themes replace cluster folders.** The per-entry model files each entry under existing themes (referred to as `t1`, `t2`, … in the prompt) or proposes a new one. Themes persist, so renames and merges stick. Each theme's "where this stands" note is rewritten by the larger model when an entry is added.
- **One player.** `Player` is created once in `JournalApp` and shared through the environment so playback survives navigation.
- **Bottom bar.** `RootView` is a system `TabView` with its own bar hidden on every screen, because the system bar's width cannot be set. `BottomBar` (tabs in a full-width capsule, record button beside it) stands in for it. There is one `BottomBar`, laid over the whole `TabView`, and it slides away while `Chrome.showsTabs` is false (a screen is pushed, or the keyboard is up); it is removed, not hidden, because UI tests still find hidden views. `.bottomChrome(tab:depth:)` on a top-level screen keeps a gap for the bar and reports how many screens are pushed over it; `.bottomChrome()` on a pushed screen adds only the mini player. Apply either inside the `NavigationStack`, after the screen's own bottom insets; around a stack it does not reach the content.
- **Glass tabs.** On iOS 26+ the tabs are `GlassTabStrip`: a `UISegmentedControl` inside a glass capsule, the only way to get the system tab bar's selection lens at a chosen width (technique and some code from FabBar, MIT, credited in the file). It finds the control's private `UISegment` views to put an icon and title in each, and falls back to laying them over the control if it cannot. Before iOS 26 the tabs are the SwiftUI `TabStrip` on material, which is what the simulator and the UI tests run. The glass path has never been run here: no iOS 26+ simulator runtime is installed.
- **Ask.** A chat: messages in bubbles on the right, replies as plain text, and under each reply at most four entries it rests on (entries, not moments). The model is given numbered entries (summary plus the closest passages) and ends its reply with a line `ENTRIES: 3, 1`, which `AskReply.parse` removes, also while the reply is streaming. `AskReply.blocks` splits a reply into paragraphs and list items; bold and italics go through `AttributedString(markdown:)`. With `-demo` and no client passed, `AskSession` streams a canned reply from `DemoData`, which is what the UI test drives. The newest message is scrolled to the top with a full page of room reserved beneath it (`pageHeight`), sized from the whole page and not the visible area, which changes as the keyboard leaves. `pageHeight` is measured outside the composer and tab-bar insets (measured inside them it wobbled every frame while they animated), and the scroll is issued from a `.task(id:)`, not `onChange`, so that the message exists by the time it is asked for.
- **Saved conversations.** `AskSession` keeps the conversation on screen as in-memory `AskTurn`s and writes to SwiftData only at the edges of an exchange: the message when it is sent, the reply when it ends. A message that gets no reply (an error, or stopped before any text) is removed again, along with its conversation if that was all it held, so the saved list holds only real exchanges. A turn stores the ids of the entries under its reply, not a relationship, so a deleted entry just stops resolving. The id of the conversation on screen is kept in UserDefaults (`AskSession.currentKey`) and `restore` reopens it at launch; `-demo` neither reads nor writes it, and `-openConversation` opens the most recent one. `ConversationsView` is the list (search, swipe to delete), opened from the clock button in Ask.
- **Look.** Monochrome: the accent colour is black/white, and red (`Color.record`) means recording and nothing else. Lists are inset-grouped with Notes-style time sections (`JournalDates`). Use `Color.primary`, not `.primary`, inside button labels and list headers, where the hierarchical style resolves to the tint or to grey. Over a material background `Color.primary` itself turns translucent; use `Color(.label)` for a solid fill there.
- **OpenAI.** Called over `URLSession` with the key from the Keychain. Text goes through the Responses API with `store: false`. Default models are in `AppConfig.Default` and can be overridden in Settings. Tests swap in `StubOpenAI` (a `URLProtocol`), so they check parsing and bookkeeping, not the live API.
