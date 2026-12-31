# Теги файлов «На iPhone» при открытии папки: план

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** в источниках без iCloud-статуса («На iPhone», SMB, Яндекс) файл, который уже лежит на устройстве, получает теги, обложку и длительность сразу при открытии папки. Заглушки провайдера остаются строками по имени.

**Architecture:** признак `LibraryScanner.isOnDevice(url)` (`totalFileAllocatedSize > 0`) проверяется в ветке `tagsOnDemand` в `LibraryScanner.tracks` и в `FileTrackLoader`. UI и `Source.tagsOnDemand` не меняются.

**Tech Stack:** Swift, Foundation, AVFoundation, XCTest. XcodeGen (`*.xcodeproj` в .gitignore; новых файлов нет).

**Spec:** `docs/superpowers/specs/2026-12-31-siply-ios-local-provider-tags-design.md`

## Global Constraints

- Репо `~/projects/siply-ios`, ветка `main`. macOS-репо `~/projects/siply` не трогать.
- Заглушку провайдера в тестах имитирует разреженный файл: `FileHandle.truncate(atOffset: 5_000_000)` на пустом файле. На APFS у него `fileSize = 5000000`, `totalFileAllocatedSize = 0` (проверено).
- Без новых зависимостей. Комментарии в коде по-русски, как в проекте.
- Тесты: `xcodebuild test -scheme Siply -destination 'platform=iOS Simulator,name=iPhone 17' -derivedDataPath /private/tmp/claude-501/s/950030635720/scratchpad/dd-sim`; на диске только `TempDir`.
- Не запускать и не трогать установленный у пользователя Siply, не трогать UserDefaults пользователя.
- Коммиты без `Co-Authored-By` и других трейлеров атрибуции.
- Системные установки (симуляторы, SDK, brew) не делать: нужно → остановиться с BLOCKED.

## Review Focus

- Заглушка провайдера (выделено 0 байт) не читается AVFoundation при открытии папки: иначе SMB качает всю папку.
- Файл на устройстве в `tagsOnDemand`-источнике проходит `isPlayable` и `loadTrack`, получает `.local`.
- `FileTrackLoader`: файл вне папки приложения, но на устройстве → полный трек; заглушка → `.onDemand` с обложкой папки.
- Остальные места с `tagsOnDemand` (FolderView, FileOpener, SearchView) не изменены.

## Task 1: `isOnDevice` и его применение

**Files:**
- Modify: `Siply/Library/LibraryScanner.swift`
- Modify: `Siply/Player/PlaybackState.swift` (`FileTrackLoader`)
- Modify: `SiplyTests/TempDir.swift` (хелпер разреженного файла)
- Modify: `SiplyTests/LibraryScannerTests.swift`
- Modify: `SiplyTests/FileTrackLoaderTests.swift`

- [ ] **Step 1: хелпер в `TempDir`**

```swift
    /// Файл заданного размера без выделенных блоков: так выглядит нескачанная заглушка провайдера.
    @discardableResult
    func sparse(_ name: String, size: UInt64 = 5_000_000) -> URL {
        let u = file(name)
        let h = try! FileHandle(forWritingTo: u)
        try! h.truncate(atOffset: size)
        try! h.close()
        return u
    }
```

- [ ] **Step 2: тесты (падают)**

`LibraryScannerTests`:

```swift
    func testIsOnDevice() throws {
        let tmp = TempDir()
        let wav = tmp.url.appendingPathComponent("a.wav")
        try AudioFixtures.writeWav(to: wav)
        XCTAssertTrue(LibraryScanner.isOnDevice(wav))
        XCTAssertFalse(LibraryScanner.isOnDevice(tmp.sparse("b.mp3")))
    }

    func testTagsOnDemandReadsTagsOfFilesOnDevice() async throws {
        let tmp = TempDir()
        try AudioFixtures.writeWav(to: tmp.url.appendingPathComponent("01 A.wav"), seconds: 2)
        tmp.file("02 Bad.mp3", Data("not audio".utf8))
        let tracks = await LibraryScanner.tracks(in: tmp.url, tagsOnDemand: true)
        XCTAssertEqual(tracks.map { $0.url.lastPathComponent }, ["01 A.wav"])
        XCTAssertEqual(tracks.first?.download, .local)
        XCTAssertGreaterThan(tracks.first?.duration ?? 0, 0)
    }
```

`testTagsOnDemandSkipsMetadata` переписать на заглушки: `tmp.sparse("01 A.mp3")`, `tmp.sparse("02 B.mp3")` → 2 трека, первый `title == "01 A"`, `artwork == nil`, `duration == 0`, все `.onDemand`.

`testOnDemandPlaceholdersGetCover`: вместо двух WAV `tmp.sparse("01 A.mp3")`, `tmp.sparse("02 B.mp3")`; ассерты те же.

`FileTrackLoaderTests`:
- `testFileOutsideAppFolderIsOnDemandByName` и `testOnDemandPlaceholderGetsCover`: `other.sparse("03 Глава.mp3")` вместо файла с мусором.
- новый:

```swift
    func testFileOutsideAppFolderOnDeviceIsLoaded() async throws {
        let app = TempDir(), other = TempDir()
        let file = other.url.appendingPathComponent("a.wav")
        try AudioFixtures.writeWav(to: file)
        let t = await FileTrackLoader(appFolder: app.url).track(at: file)
        XCTAssertEqual(t?.download, .local)
        XCTAssertGreaterThan(t?.duration ?? 0, 0)
    }
```

Прогнать тесты, убедиться, что новые падают (не компилируется `isOnDevice` — тоже ок).

- [ ] **Step 3: реализация**

`LibraryScanner`:

```swift
    /// Байты файла лежат на устройстве. У нескачанной заглушки провайдера (SMB, Яндекс.Диск) выделено 0 байт.
    /// Это stat: загрузку не запускает.
    static func isOnDevice(_ url: URL) -> Bool {
        ((try? url.resourceValues(forKeys: [.totalFileAllocatedSizeKey]).totalFileAllocatedSize) ?? 0) > 0
    }
```

В `tracks(in:tagsOnDemand:)`: `if tagsOnDemand && !isOnDevice(url) { …заглушка .onDemand… }`; обновить doc-комментарий функции («На iPhone» и уже скачанные файлы провайдера читаются сразу).

`FileTrackLoader.track(at:)`: условие заглушки дополнить `!LibraryScanner.isOnDevice(url)`; поправить комментарий.

- [ ] **Step 4: все тесты зелёные** — команда из Global Constraints, весь набор.

- [ ] **Step 5: коммит**

```bash
git add Siply SiplyTests
git commit -m "fix: теги файлов «На iPhone» читаются при открытии папки"
```
