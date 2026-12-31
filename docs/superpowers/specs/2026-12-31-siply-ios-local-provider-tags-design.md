# Siply для iPhone — теги файлов «На iPhone» при открытии папки

## Зачем

Папка из «На iPhone» открывается со строками по имени файла: нет обложки, артиста, длительности, номер трека берётся из имени. Теги появляются только после тапа по треку. Пользователь хочет, чтобы теги читались при открытии папки.

Причина: `Source.tagsOnDemand` считает любую папку, которая не своя и не iCloud, провайдером вроде SMB или Яндекс.Диска. Для таких папок `LibraryScanner.tracks` не читает теги, чтобы провайдер не качал файлы целиком. «На iPhone» (`…/File Provider Storage`) не помечен `isUbiquitous`, поэтому попадает в ту же ветку, хотя его файлы уже лежат на устройстве.

## Решено с пользователем

Решаем по каждому файлу, а не по источнику: лежат ли байты файла на устройстве.
- Файл на устройстве: теги, обложка и длительность читаются при открытии, как для локальных файлов.
- Заглушка провайдера (SMB, Яндекс): как сейчас, строка по имени, теги после тапа.

## Подходы

1. **Признак по каждому файлу: `totalFileAllocatedSize > 0`** (выбран). Это stat, загрузку он не запускает. У заглушки провайдера (dataless-файла) выделено 0 байт.
2. Распознавать «На iPhone» по пути `File Provider Storage`. Отклонён: у провайдеров на старом API (`NSFileProviderExtension`) путь такой же.
3. Всегда читать теги. Отклонён: на SMB открытие папки скачало бы каждый файл.

## Что делаем

1. `LibraryScanner.isOnDevice(_ url: URL) -> Bool`: `totalFileAllocatedSize > 0`, при ошибке чтения `false`.
2. `LibraryScanner.tracks(in:tagsOnDemand:)`: ветка `tagsOnDemand` делает заглушку `.onDemand` только при `!isOnDevice(url)`. Файл на устройстве идёт общим путём: `isPlayable`, затем `loadTrack` (`.local`, неиграемые отфильтрованы).
3. `FileTrackLoader.track(at:)` (восстановление очереди после перезапуска): заглушка `.onDemand` только если файл ещё и не на устройстве.
4. `tagsOnDemand` остаётся признаком источника для FolderView (серость подпапок, опрос статусов), FileOpener и поиска. Там ничего не меняем.

## Критерии приёмки (тесты)

`LibraryScannerTests`:
- `testIsOnDevice`: WAV → `true`; разреженный файл (размер 5 МБ, выделено 0) → `false`.
- `testTagsOnDemandSkipsMetadata` переделать: разреженный `01 A.mp3` + битый (не на устройстве, тоже разреженный) → заглушки `.onDemand` по имени, без длительности.
- `testTagsOnDemandReadsTagsOfFilesOnDevice`: `tagsOnDemand: true`, WAV на 2 с плюс файл с мусором → один трек, `.local`, `duration > 0`.
- `testOnDemandPlaceholdersGetCover`: заглушки делаются из разреженных файлов, обложка `cover.jpg` остаётся.

`FileTrackLoaderTests`:
- `testFileOutsideAppFolderIsOnDemandByName` и `testOnDemandPlaceholderGetsCover`: файл разреженный.
- `testFileOutsideAppFolderOnDeviceIsLoaded`: WAV вне папки приложения → `.local`, `duration > 0`.

Все остальные тесты зелёные: `xcodebuild test -scheme Siply -destination 'platform=iOS Simulator,name=iPhone 17'`.

Ручная проверка на iPhone: папка в «На iPhone» → при открытии видны обложки, артисты, длительности.

## Не делаем

- Поиск: строки строятся без чтения тегов, `.onDemand` для файла на устройстве играет сразу (координированное чтение отдаёт уже лежащий файл).
- Переименование `tagsOnDemand` и `DownloadState.onDemand`.
- Серость подпапок и опрос статусов в провайдерах.
