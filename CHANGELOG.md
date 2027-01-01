# Изменения / Changelog

## MouseKey 0.32.0 · 2026-12-03

В [выпуск 0.32.0](https://github.com/DiFoxenGit/MouseKey/releases/tag/v0.32.0) входят установщик Windows x64 и Android-пульт 0.1.3. Пульт запускает именованные задачи на ПК и отображает текущий шаг.

[Release 0.32.0](https://github.com/DiFoxenGit/MouseKey/releases/tag/v0.32.0) includes the Windows x64 installer and Android Remote 0.1.3. Use the remote to start named tasks on the PC and follow the current step.

Нажмите F8 во время удалённого управления, чтобы поставить сценарий на паузу и работать мышью и клавиатурой вручную. Повторное нажатие F8 продолжит сценарий с того же места. F12 полностью останавливает сценарий.

Press F8 during remote control to pause the scenario and use the mouse and keyboard manually. Press F8 again to resume where you left off. F12 stops the scenario completely.

## MouseKey 0.31.5

При управлении через трансляцию клавиша F12 останавливает выполняющийся сценарий на удалённом ПК. После остановки можно сразу продолжить работу мышью и клавиатурой в том же сеансе. В блоке «Клик» удерживайте Shift, Ctrl, Alt или Win при выборе кнопки мыши, чтобы записать сочетание, например Shift + ПКМ.

Press F12 while controlling a stream to stop the running scenario and resume manual input in the same session. In the Click block, hold Shift, Ctrl, Alt or Win when choosing the mouse button to record a combination such as Shift + right-click.

## [0.30.1] — 2026-11-18

- RU: FDS 0.2.0-beta.6, плавные раскрытия и фирменный установщик. Исправлены скрытые заголовки разделов в узкой панели настроек блока; данные и возможности 0.30.0 сохранены.
- EN: Updated FDS components, motion and branded installer. Fixed hidden disclosure headings in the compact inspector; existing data and 0.30.0 features are retained.
- Проверены / Verified: 713 frontend tests, 189 Rust tests, native input focus/restart, actual WebView scale 150–200%, 631 unchanged profile files and the existing updater signature key.


## [0.30.0] — 2026-11-18

- Отладчик: пауза между завершёнными действиями, шаг с входом во вложенные сценарии, точки останова и значения переменных. Управление защищено от команд другого запуска и устаревшего шага.
- Разрешение конфликтов: выбор версии отдельных блоков, настроек и связей, сравнение итога; сохранение обеих версий с независимыми зависимостями. Повторные изменения аккаунта не перезаписываются молча.
- Исправлены пять проблем аудита: восстановление повреждённой библиотеки с резервной копией, случайная область вместо неиспользуемой точки, анализ переменных по связям, очистка предпросмотра при смене ПК и точное сравнение восстанавливаемого набора.
- Action-boundary debugger with stepping, breakpoints and variables; selective conflict resolution and independent copies; five audit regressions fixed. Update both clients for remote debugging; no server or ESP firmware update.



## [0.29.0] — 2026-11-18

- Проверка перед запуском: ошибки, предупреждения и переход к проблемному блоку.
- Три команды запуска над полотном: весь сценарий, с выбранного блока и только выбранный блок.
- Предпросмотр поиска/OCR из того же кадра с увеличением снимка и результатом преобразования в число.
- Сравнение текущей/исторической и локальной/облачной версий, включая связанные сценарии; изменения параметров отдельно от расположения.
- Read-only preflight, three run modes, same-frame recognition previews and dependency-aware version comparisons. Update both clients; no firmware/server migration.


Версии — [SemVer](https://semver.org/lang/ru/). Изменения до 0.2.7 включительно описаны в выпусках на GitHub.

## 0.28.0 — 2026-11-17

- RU: Компактная компоновка конструктора: карточки сверху, больше места для схемы, раскрываемые группы настроек и нижняя библиотека. Пакетное изменение диапазона и траектории движения с отменой.
- EN: Compact designer layout with top cards, more canvas space, grouped settings and a collapsible bottom library. Undoable bulk editing of cursor travel range and curve.
- RU: Исправлены пять ошибок аудита: JSON с эталонами снова импортируется; диапазон не выключается при редактировании границ; длинные имена не ломают карточки; подписи показывают диапазон, кнопку и число кликов; подсказка длительности актуальна.
- EN: Fixed reference-heavy JSON reimport, disappearing range fields, overflowing card titles, incomplete movement/click summaries and the outdated duration hint.
- [Подробности / Details](docs/releases/0.28.0.md).

## 0.27.0 — 2026-11-17

- RU: История версий и восстановление сценариев; надёжные сохранения в восьми экземплярах; левая/правая кнопка и кратность клика по изображению; плавные движения со случайной длительностью 600–1000 мс.
- EN: Scenario history and recovery; reliable saves across eight instances; image click button/count; smooth travel with random 600–1000 ms duration.
- [Описание выпуска / Release notes](docs/releases/0.27.0.md).

## 0.26.0 — 2026-11-17

- RU: Копирование блоков и групп через Ctrl+C/Ctrl+V; надёжное повторное сохранение после сбоев; исправление ложных конфликтов и различий у связанных сценариев; понятные статусы локальных и облачных правок.
- EN: Ctrl/Cmd+C/V for blocks and groups; reliable save retries; fixes for false conflicts and linked-parent differences; clear local/remote change statuses.
- [Описание выпуска / Release notes](docs/releases/0.26.0.md).

## 0.25.0 — 2026-11-17

- RU: Связанные сценарии с перетаскиванием и поиском использования; групповое выделение и операции; единая кнопка сохранения на ПК и в аккаунт с предупреждением о конфликте. Обновлённая библиотека, исправление удаления и зелёная подсветка выполнения.
- EN: Drag live scenario references and find their usages; select and operate on groups; save locally and to the account with conflict warnings. Refreshed shelves, fixed deletion layout and green execution highlighting.
- [Описание выпуска / Release notes](docs/releases/0.25.0.md).

## 0.24.1 — 2026-11-16

- RU: Масштаб полотна по 5%, без скачка при продолжении перетаскивания после колеса. Непрерывный точечный фон и отсутствие выделения текста при перемещении. Убрана нижняя надпись «Готово к настройке».
- EN: 5% canvas zoom steps without a drag jump after wheel input. Continuous dotted background, no text selection while panning, and no idle footer below the library.
- [Описание выпуска / Release notes](docs/releases/0.24.1.md).

## 0.24.0 — 2026-11-16

- RU: Миникарта схемы с перемещением мышью и клавиатурой, подсветка выполняемого блока и кнопка перехода к нему. История последних 50 ошибок и остановок сохраняется локально; из записи можно открыть сценарий и перейти к нужному блоку.
- EN: Graph minimap with pointer and keyboard navigation, current-block highlighting and a locate button. The last 50 errors and stops are stored locally; each record can open its scenario and locate the affected block.
- RU: Отслеживание работает в ветвлениях, циклах и вложенных сценариях, включая запуск с выбранного блока. Для удалённого выполнения нужно обновить обе стороны; старые версии продолжают выполнять сценарии без новой диагностики.
- EN: Tracking covers branches, loops, nested scenarios and starting from a selected block. Remote tracking requires both peers to be updated; older versions still execute scenarios without the new diagnostics.
- [Описание выпуска / Release notes](docs/releases/0.24.0.md).

## 0.23.0 — 2026-11-16

- RU: Компактный конструктор: низкая лента сценариев, параметры действия первыми, выдвижные панели на узких окнах и высота полотна по свободному месту. Имя и сохранение блока раскрываются отдельно; запуск с шага подтверждает новый запуск.
- EN: Compact designer with a shorter scenario strip, action parameters first, narrow-window drawers and canvas height fitted to available space. Block naming/saving is collapsible; starting from a step confirms a fresh run.
- RU: Поиск действий, избранные и недавние; двухстрочные подписи и подсветка связей выбранного блока. Библиотека снизу получила меню аккаунта и состояние совпадения локальной и облачной копий.
- EN: Action search, favorites and recent actions; two-line summaries and highlighted connections around the selected block. Bottom library account operations are in a menu with explicit local/cloud consistency status.
- RU: Настройки поиска изображения разделены на область, эталоны и действие после совпадения. «Допуск цвета» объясняет сравнение каналов RGB; проверка показывает схему положения совпадения и процент. Исправлена ранняя доступность служб при открытии первого окна.
- EN: Image search is grouped into search area, templates and match behavior. Color tolerance explains per-channel RGB comparison; testing shows match position and percentage. Services are registered before the first window opens.

- RU: Ошибки действий конструктора появляются справа внизу и исчезают через 6 секунд; чтение под указателем или с клавиатуры приостанавливает таймер. Полноэкранный поиск больше не упирается в фиксированный лимит сравнений: добавлен точный предварительный отсев, общий срок поиска и сохранена возможность остановки.
- EN: Builder action failures appear at the bottom right and expire after 6 seconds; hovering or keyboard focus pauses dismissal. Full-screen image search no longer exhausts a fixed comparison budget: conservative filtering, a shared deadline and cancellation preserve exact matching.
- RU: Свободное перемещение полотна зажатой ЛКМ, масштаб по 1% при ЛКМ + колесе; обычное колесо прокручивает страницу. Убраны полосы прокрутки полотна, лента сценариев использует готовое оформление FDS.
- EN: Drag empty space to pan freely; hold the left button and use the wheel to zoom by 1%. Ordinary wheel scrolling moves the page. Canvas scrollbars are removed; the scenario strip uses shared FDS scrollbar styling.

## 0.22.0 — 2026-11-16

- RU: «Мои сценарии» теперь компактная лента карточек с поиском, фильтрами и отдельными отметками сохранения на ПК и в аккаунте. Копии сравниваются по содержимому; загрузка, сохранение, переименование, копирование и удаление доступны из карточки. Удаление и замена отличающейся копии подтверждаются отдельно. Сервер допускает удаление последнего сценария, сохраняя библиотеку блоков.
- EN: “My scenarios” is a compact card strip with search, filters and separate local/account save states. Copies are compared by content; cards provide download, upload, rename, duplicate and independent deletion. Destructive actions and replacement of differing copies require confirmation. The server allows deleting the last scenario while preserving reusable blocks.
- RU: До восьми эталонов в «Найти изображение» с отдельными границами клика; совпадение с любым выбирает ветку «Совпало». Все варианты сохраняются вместе с блоком и в библиотеке аккаунта. Один захват и общий бюджет поиска.
- EN: Up to eight alternative image references with individual click bounds, preserved in reusable blocks and account backups. Any match follows the matched branch; one capture and one shared search budget.
- RU: Выбор сценария с поиском, запуск, остановка и сохранение перенесены наверх. Параметры выполнения, импорт/экспорт и сборка EXE открываются отдельным окном настроек. Внизу остаются сохранённые блоки.
- EN: Searchable scenario switching, execution and saving are above the canvas. Execution settings, import/export and EXE creation are in a settings dialog; saved blocks remain below.
- RU: Выделенный блок можно запустить как начало нового выполнения по исходящим связям. Новые действия мыши используют плавную изогнутую траекторию по умолчанию; сохранённый выбор старых блоков остаётся прежним.
- EN: Start a fresh run from a selected block along its outgoing connections. New mouse actions default to a smooth curved path; existing saved choices are retained.

## 0.21.0 — 2026-11-16

- RU: Целый сценарий сохраняется именованным блоком с эталонами и связями; заготовки сохраняются локально и в библиотеке аккаунта. Добавлены просмотр содержимого и открытие копии, обновлены библиотека под полотном и верхняя панель сохранения. Вложенные вызовы используют общие переменные, отмену и лимиты Rust-исполнителя. Сервер защищает облачные заготовки от записи старым клиентом.
- EN: Save an entire scenario as a named reusable block with reference images and routes, locally and in account backups. Inspect its contents or open an independent copy. Updated the bottom library and save toolbar; nested calls share the Rust executor's variables, cancellation and limits. Added server compatibility for older clients saving document-only backups.
- RU: Для выполнения вложенных сценариев обновите управляющий и управляемый ПК. Прошивка ESP остаётся прежней. Заготовки сразу сохраняются локально; на другом ПК войдите в аккаунт и нажмите «Загрузить из аккаунта».
- EN: Update both the controlling and controlled PC to execute nested scenarios. ESP firmware is unchanged. Presets are saved locally immediately; on another PC, sign in and select Load from account.
- [Как использовать / Usage](docs/reusable-scenarios.md)

## 0.20.0 — 2026-11-14

- RU: блок «Прокрутка» с вертикальным и горизонтальным движением колеса; сохранение схем и эталонов в аккаунт, загрузка на другом ПК и защита от конфликтов изменений. Локальное автосохранение работает без сети.
- EN: vertical/horizontal mouse-wheel block; account-backed scenarios and reference images, cross-PC loading and revision conflict protection. Local autosave remains available offline.
- RU: обновите оба ПК для выполнения нового блока. Прошивка ESP прежняя. После входа нажмите «Сохранить», на другом ПК — «Загрузить из аккаунта».
- EN: update both PCs to execute the new block; existing ESP firmware remains compatible. Sign in and select Save, then Load from account on the other PC.

## 0.19.11 — 2026-11-05

- RU: исправлены клавиатурный фокус и доступность закрытия длинных настроек; тестовые сборки изолированы от учётных данных, автозапуска и разрешения передачи экрана рабочей версии.
- EN: fixed keyboard focus and accessible closing of long settings; test builds isolate credentials, startup registration and screen-sharing preferences from production.

## 0.19.10 — 2026-10-25

- Возвращено управление после клика по трансляции с относительными движениями, совместимыми со старой прошивкой ESP. Ctrl+Space освобождает мышь и клавиатуру; в Windows-приложении Esc передаётся удалённому ПК. При потере фокуса или отключении все нажатия сбрасываются. / Restored click-to-control with relative motion compatible with existing ESP firmware. Ctrl+Space releases input; the Windows app forwards Escape to the remote PC. Losing focus or disconnecting releases all held input.

## 0.19.9 — 2026-10-24

- Ручной показ возвращён к браузерному WebRTC-потоку версии 0.16; автопоказ использует тот же захват и параметры вместо отдельного JPEG/GPU-пути. Новая адаптация качества отключена. / Restored the 0.16 browser WebRTC path for manual sharing; automatic sharing uses the same capture and settings instead of a separate JPEG/GPU path. Disabled the newer quality adaptation.
- Автоматический выбор экрана включается после перезапуска первого экземпляра с настройкой автопоказа. В этом экземпляре ручной показ тоже выбирает экран автоматически; отключение требует перезапуска. / Automatic screen selection applies after restarting the first instance with auto sharing enabled. Manual sharing in that instance also selects automatically; disabling requires a restart.

## 0.19.8 — 2026-10-24

- По запросу пользователя возвращён путь движения мыши через ESP, как до 0.18.1: абсолютные координаты снова обрабатывает ESP-бэкенд, программная установка позиции Windows удалена. / Restored pre-0.18.1 ESP mouse routing: the ESP backend handles absolute coordinates again, without Windows cursor positioning.

- Исправлен размер локального SVG-курсора; координаты и нажатие мыши передаются одной командой, отпускание остаётся независимым. Ошибки исполнения ввода больше не скрываются на управляемом ПК. / Fixed local SVG cursor dimensions; pointer position and button-down share one command, while release remains independent. Host input errors are now reported.

- Кнопка полноэкранного показа разворачивает область трансляции вместо окна приложения; выход по Esc/F11 или кнопке. / Fullscreen expands the stream area rather than maximizing the app window; exit with Esc/F11 or the button.

- Адаптация учитывает одновременный рост RTT и ожидания приёмника без потерь; стабильный высокий RTT сам по себе не снижает качество. / Adaptation detects simultaneous RTT inflation and receiver waiting without loss; stable high RTT alone does not lower quality.

## 0.19.7 — 2026-10-23

- Отозванная версия clipboard-win заменена на 5.4.3. / Replaced the yanked clipboard-win release with 5.4.3.
- Tokio обновлён до 1.53.3 для устранения RUSTSEC-2026-0386 (Unix AsyncFd). / Updated Tokio to 1.53.3 to address RUSTSEC-2026-0386 (Unix AsyncFd).
- Нативный кодировщик обрабатывает запросы ключевого кадра от приёмника для восстановления изображения после потерь; частые повторы объединяются. / The native encoder handles receiver keyframe requests for loss recovery, coalescing repeated requests.

## 0.19.6 — 2026-10-23

- При изменении только указателя GPU-захват повторно использует неизменившуюся текстуру рабочего стола без её полного копирования. / Pointer-only updates reuse the unchanged desktop GPU texture without a full copy.

## 0.19.5 — 2026-10-23

- До первого кадра частота попыток GPU-захвата ограничивается выбранным FPS; добавлен диагностический счётчик попыток. / GPU capture attempts respect the selected FPS before the first frame; an attempt counter is available for diagnostics.

## 0.19.4 — 2026-10-23

- Первый готовый GPU-кадр переключает трансляцию по событию, без ожидания очередного опроса статистики. / The first ready GPU frame activates native playback without waiting for the next stats poll.
- Отправка учитывает оставшийся срок свежести кадра вместо дополнительного полного таймаута. / Sending uses the remaining frame freshness budget instead of adding a full timeout.

## 0.19.3 — 2026-10-23

- Диагностика показывает ожидание в буфере WebRTC и обработку на приёмнике за последний интервал. / Diagnostics show interval-based WebRTC buffer waiting and receiver processing time.
- Высокий сетевой RTT без потерь и перегрузки больше не снижает качество изображения сам по себе. / High network RTT alone no longer reduces image quality without loss or overload.

## 0.19.2 — 2026-10-22

- Время захвата и подготовки GPU-кадра входит в период кадров, без дополнительной полной паузы после обработки. / GPU capture and preparation consume the frame interval instead of adding a full extra wait after processing.

## 0.19.1 — 2026-10-22

- Очередь ответов сигналинга ограничена 32 сообщениями; переполнение закрывает соединение, а не теряет отзыв доступа. / Signaling output is bounded to 32 messages; overflow disconnects instead of dropping access revocation.

- Движение мыши отправляется независимо от отрисовки; ошибка подключения освобождает WebRTC-ресурсы, а смена качества обрабатывает отказ нативного кодировщика. / Mouse motion no longer waits for rendering; failed connections release WebRTC resources and native quality failures are handled.
- Передача файлов читает порции по 16 КиБ, ограничивает буфер отправки и приём до 64 МиБ, отменяет зависшую передачу и не смешивает два файла. / File transfer reads 16 KiB slices, bounds buffering and reception to 64 MiB, times out stalled transfers and prevents interleaving.
- Исправлены запоздалые отправки буфера обмена; включена CSP, ограничены входящие SDP, каналы и сообщения ввода. / Fixed late clipboard sends; enabled CSP and bounded incoming SDP, channels and input messages.

- Возраст видеокадра учитывает время в аппаратном кодировщике; RTP-часы сохраняются при смене качества, а после пропуска запрашивается ключевой кадр. / Video age includes hardware encoder delay; RTP time survives quality changes and dropped frames trigger a keyframe request.

- Локальный курсор использует системный слой указателя, без скрытия стрелки и отдельного DOM-наложения. / Local cursor uses the system pointer plane instead of hiding it behind a DOM overlay.
- Диагностика разделяет новые кадры захвата, декодирование и показ; медленный показ при быстром декодировании возвращает совместимый поток. / Diagnostics separate fresh capture, decoding and presentation; sustained presentation stalls restore the compatible stream.
- GPU-копирование отправляется на выполнение до передачи поверхности кодировщику. / Submit GPU copies before handing the surface to the encoder.

## 0.19.0 — 2026-10-22

- Нативный видеомодуль Windows: захват рабочего стола на GPU и аппаратное кодирование H.264 без промежуточных JPEG. / Native Windows GPU desktop capture and hardware H.264 encoding without intermediate JPEG frames.
- Качество автоматически меняется для активного, обзорного и скрытого окна. При недоступности аппаратного пути восстанавливается совместимый видеорежим. / Adaptive active, overview and hidden stream quality, with compatible video fallback.
- Исправлен запуск автопоказа: настройки передаются при создании окна, зависшие и неудачные чтения повторяются. / Automatic sharing starts from window bootstrap settings and retries failed or stalled settings reads.
- Диагностика показывает используемый видеорежим. / Diagnostics identify the active video pipeline.
- Обновите обе стороны соединения. Нативный захват использует основной монитор Windows; сетевой RTT зависит от маршрута. / Update both connected computers. Native capture uses the primary Windows monitor; network RTT depends on the route.

- Автопоказ восстанавливается после завершения дорожки захвата; ручная остановка отменяет восстановление. / Automatic sharing recovers after capture ends and respects explicit stop.

## 0.18.1 — 2026-10-21

- Исправлено позиционирование рабочего стола при выбранной ESP: абсолютные координаты применяются Windows, HID-клики/колесо/клавиши остаются на плате. Сценарии не изменены. / Exact Windows desktop pointer positioning with ESP buttons, wheel and keys.
- Локальная стрелка отображается поверх видео сразу по событиям мыши, независимо от удалённого курсора. / Immediate local cursor overlay independent of the remote cursor.
- Автозахват передаёт JPEG уже уменьшенного кадра вместо многомегабайтного RGBA через WebView IPC. / Downscaled JPEG reduces local IPC traffic.
- Диагностика показывает отдельные этапы на хосте: захват/IPC, подготовку изображения, FPS и время кодирования. / Host capture and encoding telemetry separates bottlenecks.

- При устойчиво медленном автозахвате разрешение уменьшается ступенчато и восстанавливается после стабильной работы. / Capture resolution adapts to sustained host overload.
- Для всех исправлений обновите обе стороны соединения. / Update both connected computers.

## 0.18.0 — 2026-10-21

- Адаптивное качество: активное окно до 720p/30 FPS, обзор до 432p/12 FPS, скрытое до 180p/1 FPS; снижение при перегрузке и восстановление после стабильных измерений. / Adaptive active, overview and hidden stream budgets with overload hysteresis.
- Сворачиваемая диагностика FPS, битрейта, сетевого RTT, потерь, декодирования и типа соединения. / Collapsible stream statistics with explicit unknown/unsupported states.
- Автозахват без промежуточного JPEG: уменьшение перед чтением пикселей, ограниченные RGBA-кадры, один захват в обработке. / Native downscaling and bounded RGBA capture without intermediate JPEG encoding.

- F9 включает и отключает дублирование мыши и клавиатуры между подключёнными экземплярами. Задержка копий — случайные 10–45 мс с сохранением порядка; при отключении ввод отпускается. / F9 toggles input broadcasting across connected instances with ordered random 10–45 ms copy delays and release on stop.
- Убрана вторая стрелка из кадров автотрансляции: над изображением остаётся локальный курсор. / Removed the delayed captured cursor from automatic sharing; the local cursor remains visible.
- По запросу восстановлено позиционирование удалённой мыши через ESP вместо SetPhysicalCursorPos. / Restored remote pointer movement through ESP instead of SetPhysicalCursorPos.

## 0.17.0 — 2026-10-21

- Автотрансляция рисует курсор поверх рабочего стола. Абсолютное позиционирование удалённого курсора при выбранной ESP выполняется Windows без петли относительных корректировок; кнопки и клавиши по-прежнему отправляются ESP. / Startup capture includes the cursor; desktop pointer positioning avoids relative HID feedback.
- Разворачивание сохраняет шапку MouseKey; Esc восстанавливает размер окна. Удалена всплывающая панель над трансляцией. / Maximize preserves the app header; Escape restores the window, with no hover toolbar over the stream.

- Автопоказ снова становится доступным после отключения клиента: обрабатываются закрытие канала управления и потеря WebRTC-соединения; ручная остановка отменяет повторы.
- Две колонки подключения: прямой ввод слева, сохранённые ПК справа с входом и регистрацией в закрытой области.

- Временный ключ для ПК: срок от минуты до 30 дней, однократный показ, отзыв сохранённых разрешений и активного сеанса без смены основного пароля.
- Вход в аккаунт перенесён в иконку слева от настроек; сохранённые компьютеры находятся в «Подключиться к ПК», отдельная плитка убрана.


## 0.16.0 — 2026-10-21

- Управление по наведению между окнами без предварительного клика; отпускание ввода при выходе, масштабирование координат по изображению. / Hover control across windows, release on leave, letterbox-aware coordinates.
- Режим «Только экран в окне», притягивание окон во время движения и точный размер в настройках. / Screen-only window mode, live snapping and numeric window dimensions.
- Постоянный номер и пароль Windows-хоста, автоматическая трансляция при запуске с повторным подключением, сохранение ESP на хосте. / Persistent Windows host identity, startup sharing with retry, host-side ESP preferences.
- Аккаунты и синхронизация карточек компьютеров: проверка пароля при добавлении, отдельное подключение, индикатор доступности. / Accounts and synced computer cards with credential validation and availability.
- Админ-панель компьютеров на сервере подключений; смена номера/пароля отзывает сохранённые разрешения. / Device administration on the signaling server with credential revocation.

- «Свернуть все» и «Развернуть все» автоматически упорядочивают схему по новым размерам; отмена восстанавливает размеры и позиции одним шагом. / Bulk collapse/expand automatically arranges the diagram; one undo restores state and positions.

## 0.15.1 — 2026-10-21

- «Упорядочить» учитывает видимые размеры блоков: компактные столбцы и строки располагаются плотнее, большие карточки не растягивают всю сетку. / Arrange uses visible block sizes and per-column spacing for compact and mixed diagrams.

## 0.15.0 — 2026-10-21

- Кнопки «Свернуть все» и «Развернуть все»; порты больше не перекрываются ручкой размера, вертикальная риска справа удалена. / Collapse/expand all blocks; resize handles no longer cover ports or draw the right-edge hover mark.

## 0.14.0 — 2026-10-21

- Сворачивание блоков до квадрата с иконкой: связи, настройки и прежние размеры сохраняются. / Collapse blocks to icon squares while preserving connections, settings and expanded dimensions.

## 0.13.1 — 2026-10-21

- Сохранённые блоки перенесены под всё полотно конструктора и сгруппированы по назначению. Справа только параметры выбранного блока и прямое сохранение без вкладок.
- Saved blocks are grouped below the entire canvas; the inspector shows only selection settings with direct preset saving.

- Управление сценариями, импорт/экспорт и настройки запуска перенесены вниз и свёрнуты по умолчанию. Эталон изображения сохраняется вместе с заготовкой; карточка отмечает его наличие.
- Scenario management, file actions and execution settings are collapsed below the canvas. Presets retain embedded image pixels and show a reference indicator.

## 0.13.0 — 2026-10-20

- Сочетания Ctrl/Shift/Alt/Win с клавишей; корректные значения в подписях блоков и компактные маркеры растягивания без сплошной оранжевой полосы.
- Keyboard shortcuts, correctly interpolated block summaries and compact resize grips without full-edge highlighting.
- Обновлены TLS-зависимости с исправлениями RUSTSEC-2026-0382 и RUSTSEC-2026-0383. / TLS dependencies patched for RUSTSEC-2026-0382 and RUSTSEC-2026-0383.

- Именованные заготовки блоков с поиском, независимым повторным использованием и восстановлением после удаления; размеры карточек и панелей настраиваются перетаскиванием.
- Числовой результат OCR для переменных и условий, с проверкой формата и отказом от неоднозначных значений.
- Windows: автозапуск и притягивание окон, выключенные по умолчанию; самостоятельный EXE со сценарием и подключением ESP.
- Named block presets, searchable reuse and removal undo; resizable nodes and panels.
- Numeric OCR variables with strict parsing; opt-in Windows autostart/window snapping and standalone scenario EXE export.


## 0.12.0 — 2026-10-20

- Обратные связи в схемах, режимы циклов: число повторов, пока, до условия и до остановки.
- Сгруппированная левая панель, обновлённая правая панель и выражения команд на карточках. Переменные — отдельные блоки.
- Back edges, count/while/until/manual-stop loops, grouped palette, clearer inspector and action expressions on cards.
- Новые схемы требуют 0.12.0 на обоих ПК; прошивка ESP прежняя. / New graphs require 0.12.0 on both PCs; ESP firmware is unchanged.

## 0.11.0 — 2026-10-20

- Случайная точка внутри найденного изображения с границами X/Y от–до и рамкой на миниатюре.
- Область следует за найденным элементом, ограничивается размером образца; двойной/тройной клик выполняется в одной точке.
- Random points inside matched images with inclusive X/Y bounds and a thumbnail overlay. Bounds follow the match and stay within the template; click series use one point.
- Старые схемы используют центр. Обновите оба ПК; прошивка ESP прежняя. / Existing scenarios use the center. Update both PCs; ESP firmware is unchanged.

## 0.10.0 — 2026-10-20

- Фиксированный или случайный интервал между двойными/тройными кликами: диапазон 0–5000 мс, новый выбор для каждой паузы.
- Диапазон удержания выбирается для каждого клика. Клик по найденному изображению поддерживает разброс удержания и плавную траекторию наведения.
- Fixed/random double/triple-click intervals (0–5000 ms), sampled per gap; hold ranges sampled per click. Found-image actions support hold variation and curved positioning.
- Старые интервалы остаются 100 мс. Обновите оба ПК; прошивка ESP прежняя. / Old gaps remain 100 ms. Update both PCs; ESP firmware is unchanged.

## 0.9.0 — 2026-10-20

- Выбор одинарного, двойного и тройного клика в блоке «Клик» и при клике по найденному изображению.
- Наведение один раз перед серией, интервал 100 мс, остановка освобождает ввод. Старые схемы используют одинарный клик.
- Single, double and triple click selection for Click and found-image actions; one positioning step, 100 ms gaps and cancellation cleanup. Existing scenarios retain single clicks.
- Обновите оба ПК; прошивка ESP прежняя. / Update both PCs; ESP firmware is unchanged.

## 0.8.0 — 2026-10-20

- Клик по центру найденного изображения: один левый клик после наведения, только при совпадении.
- OCR сохраняет полный текст в именованную переменную перед ветвлением. Пустой результат очищает прежнее значение.
- Текстовые переменные, присваивание/копирование и условия «равно», «не равно», «содержит», «не содержит»; числовая арифметика сохранена.
- Click the center of a found image after positioning, only on a match.
- Save full OCR text to a named variable before branching, including empty results.
- Text assignment/copying and equality/contains conditions; numeric arithmetic remains available.
- Обновите оба ПК до 0.8.0, прошивка ESP прежняя. / Update both PCs to 0.8.0; ESP firmware is unchanged.

## 0.7.0 — 2026-10-20

- Выделение линий и блоков, удаление через Delete с отменой. Поля ввода защищены от случайного удаления блока; панель параметров шире, соединения сворачиваются.
- Блоки «Цикл», «Переменная» и «Если»: числовые переменные с русскими именами, присваивание, арифметика, удаление и сравнения. Значения видны после действий.
- «Найти изображение»: поиск образца в области основного экрана, отдельные ветки результата, необязательное движение к центру найденного элемента. Образец можно вырезать с экрана или загрузить из PNG/JPEG/WebP.
- «Распознать текст»: локальный OCR Windows на русском/английском, проверка наличия строки, тестовое чтение и просмотр результата. Прежнее сравнение пикселей сохранено.
- Select connections or cards and delete with Delete/undo; editable fields are protected, the inspector is wider and connections collapse.
- Loop, Variable and If blocks: numeric variables, assignments, arithmetic, removal and comparisons, with runtime values shown.
- Find Image searches a primary-display region for an original-scale template, with result branches and optional pointer movement. Capture a template or crop one from a PNG/JPEG/WebP file.
- Read Text uses local Windows OCR with Russian/English language selection, text checks, preview and result display. Existing pixel comparisons are unchanged.
- Новые блоки требуют 0.7.0 на обоих ПК. OCR требует доступного языка Windows. Прошивка ESP не меняется. / New blocks require 0.7.0 on both PCs. OCR needs an available Windows recognition language. ESP firmware is unchanged.

## 0.6.1 — 2026-10-19

- Незавершённую связь можно отменить повторным нажатием на тот же выход, кликом по свободному полотну или Esc независимо от фокуса. Созданные связи сохраняются.
- Cancel a pending connection by activating the same output again, clicking empty canvas, or pressing Escape regardless of focus. Existing connections are preserved.

## 0.6.0 — 2026-10-19

- Визуальная рабочая поверхность: перетаскивайте блоки из палитры и соединяйте их линиями, включая ветки сравнения изображения. Масштаб, перемещение полотна, автоматическая раскладка и отмена правок.
- Библиотека именованных сценариев с автосохранением, кнопкой сохранения, копированием и импортом/экспортом. Сохраняются позиции, связи и эталоны; прежний сценарий переносится автоматически.
- Несколько экземпляров Windows-приложения одновременно: отдельные настройки, сценарии и подключения ESP. Номер виден в заголовке, первый экземпляр сохраняет прежние данные.
- Visual canvas with draggable action cards, connected image-condition branches, zoom, pan, automatic layout and undo.
- Named scenario library with autosave, explicit save, duplication and import/export. Positions, connections and image references are retained; legacy scenarios migrate automatically.
- Multiple simultaneous Windows app instances with separate settings, scenarios and ESP connections. The title shows the instance number; the first instance retains existing data.
- Прошивка ESP не меняется. Новый JSON конструктора требует 0.6.0; старые JSON импортируются. / ESP firmware is unchanged. New canvas JSON requires 0.6.0; legacy JSON can still be imported.

## 0.5.0 — 2026-10-19

- Исправлено ложное отключение ESP после закрытия настроек: фоновый heartbeat и автоматическое повторное обнаружение выбранной платы. Прерванные сценарии не возобновляются автоматически.
- Fixed ESP appearing disconnected after closing settings: background heartbeats and automatic rediscovery of the selected board. Interrupted scenarios are not resumed automatically.

- Диапазон паузы перед каждым блоком и длительности клавиш, кликов, движения и ожидания; случайная точка в прямоугольнике, плавные изогнутые траектории мыши.
- Перетаскивание блоков внутри списка и между ветками условий, перенос с клавиатуры и отмена.
- Выделение области изображения до 128×128 с масштабом и точными координатами; порог 0,01%, пробное сравнение и подсветка несовпавших пикселей.
- Per-block pause ranges, variable action durations, random target rectangles and smooth curved pointer paths.
- Drag blocks within lists or across condition branches, with keyboard relocation and cancellation.
- Select image regions up to 128×128 with zoom and exact coordinates; 0.01% thresholds, test captures and pixel difference previews.
- Для новых настроек обновите оба ПК. Прошивка ESP не меняется. / Update both PCs for the new settings; ESP firmware is unchanged.

## 0.4.0 — 2026-10-19

### ✨ Новое
- Конструктор сценариев: клавиши, клики и плавное движение через выбранную ESP32, повторы, импорт и экспорт JSON.
- Выбор клавиши физическим нажатием; выбор точки и кнопки мыши по снимку, живые координаты курсора целевого ПК.
- Фиксированные и случайные паузы, ожидание времени по часам целевого ПК.
- Сравнение области экрана с эталоном и отдельные действия при совпадении и несовпадении.
- Шаг «Фокус окна»: выбор открытого окна по заголовку и классу, проверка активации перед продолжением.
- Локальное и удалённое исполнение; удалённые сценарии и снимки требуют разрешения владельца целевого ПК.

### 🛠 Исправления
- Удалена неиспользуемая обработка ZIP-обновлений с уязвимыми зависимостями. Подписанные EXE-обновления сохранены.

### ⚠️ Важно при обновлении
- Прошивка ESP не меняется. Для удалённых сценариев обновите MouseKey на обоих компьютерах.
- Исполнение и снимки поддерживаются на Windows, координаты — основной монитор. F12 останавливает сценарий.
- Обрыв связи и ошибки захвата/фокуса останавливают исполнение. Проверка на реальной ESP и в ArcheAge не проведена.

### ✨ Added
- Scenario editor: keys, clicks, smooth ESP32 pointer movement, repeats and JSON import/export.
- Physical key capture, target-screen point/button selection and live cursor coordinates.
- Fixed/random delays, target-local clock scheduling and pixel-reference match/non-match branches.
- Focus-window step selects an open window by exact title/class and verifies activation before continuing.
- Local/remote execution; remote scenarios and screenshots require explicit host permission.

### 🛠 Fixes
- Removed unused legacy ZIP update extraction and its vulnerable dependency; signed EXE updates remain supported.

### ⚠️ Updating
- ESP firmware is unchanged. Update both PCs for remote scenarios. Execution/capture require Windows and use the primary monitor.
- F12, connection loss and capture/focus errors stop execution. Real ESP hardware and ArcheAge have not been tested.


## 0.3.2 — 2026-10-16

### 🐞 Исправления
- Панель трея на Windows не закрывается от «Приостановить управление» и «Завершить сеанс»: галочка и строка
  состояния («Управление приостановлено», «Нет сеанса») меняются прямо в открытой панели, а фокус остаётся на том же
  месте. Закрывают панель только пункты, которые уводят в другое место: «Принимать подключения…» (окно с
  подтверждением), «Открыть MouseKey», «Настройки…» и «Выйти из MouseKey», а ещё Esc и щелчок мимо (Fox Brand 0.4.3).
- Обновлена библиотека TLS `rustls` (0.23.46) — исправления уязвимостей RUSTSEC-2026-0346…0349.

### 🐞 Fixes
- The Windows tray panel no longer closes on "Pause remote control" and "End session": the check mark and the status
  line ("Remote control paused", "No session") change right in the open panel, and the focus stays in place. Only items
  that take you elsewhere close the panel: "Accept connections…" (the confirmation window), "Open MouseKey",
  "Settings…" and "Quit MouseKey", as do Esc and a click outside (Fox Brand 0.4.3).
- The `rustls` TLS library is updated (0.23.46) — fixes for RUSTSEC-2026-0346…0349.

## 0.3.1 — 2026-10-11

### ⚠️ Важно при обновлении
- Обновления теперь приходят из открытой витрины MouseKey —
  [github.com/DiFoxenGit/MouseKey](https://github.com/DiFoxenGit/MouseKey): там установщики, подписи обновлений и
  список изменений. Прежний адрес обновлений был закрыт, и MouseKey 0.3.0 не мог проверить обновление.
- Если у вас 0.3.0, обновитесь один раз вручную: скачайте установщик 0.3.1 из «Выпусков» витрины и запустите его
  поверх установленного. Дальше обновления придут сами.

### ⚠️ Upgrade notes
- Updates now come from the public MouseKey showcase,
  [github.com/DiFoxenGit/MouseKey](https://github.com/DiFoxenGit/MouseKey): installers, update signatures and the
  changelog live there. The previous update address was not public, so MouseKey 0.3.0 could not check for updates.
- If you have 0.3.0, update once by hand: download the 0.3.1 installer from the showcase Releases and run it over the
  installed copy. Later updates arrive on their own.

## 0.3.0 — 2026-10-11

### ✨ Новое
- MouseKey — на общем бренде DiFoxen (пакет Fox Brand): палитры Toffee, Cocoa и Forest, светлая и тёмная тема,
  шрифт Nunito. Знак приложения — лис с мышью, везде, где приложение показывает лиса: значок приложения и
  установщика, титул-бар, «О программе» (со знаком и версией), шапка панели трея и маскот поиска плат.
- Трей. На Windows правый щелчок по значку открывает панель, на macOS и Linux — системное меню того же состава:
  строка состояния («Нет сеанса», «К этому ПК подключены», «Управление приостановлено», «Вы управляете другим ПК»),
  «Принимать подключения…», «Приостановить управление», «Завершить сеанс», «Настройки…» и «Выйти из MouseKey».
  - Из трея доступ к компьютеру не открывается: «Принимать подключения…» только показывает окно с вопросом «Открыть
    доступ к этому компьютеру?», и показ начинается лишь после «Открыть доступ».
  - Выход во время сеанса — только после подтверждения.
- «Приостановить управление» — в трее и кнопкой на экране доступа: партнёр по-прежнему видит экран, но его мышь и
  клавиатура до компьютера не доходят, а всё, что он держал нажатым, отпускается.
- «Настройки → При закрытии окна»: «Свернуть в трей» (по умолчанию) или «Выйти». При первом сворачивании — одно
  уведомление, где искать значок. Повторный запуск показывает уже открытое окно, а не вторую копию.
- Язык — «Системный», «Русский» или «English».
- Работа, конец которой заранее неизвестен, показана бегущей линией по краю: подключение к партнёру (кнопка
  «Соединение…», потом панель сеанса), начало показа экрана, окно выбора экрана ОС («Выбор экрана…») и поиск плат.
  Быстрая работа линией не мигает.
- Поиск плат ESP32 идёт 5 секунд: пока ищем — лис и «Ищем платы в сети…», потом список плат или «Платы не найдены»
  с подсказкой, что проверить, и кнопкой «Повторить».
- Экран сбоя: если интерфейс упал, окно показывает «Что-то пошло не так», «Перезапустить» и «Скопировать сведения»
  для поддержки — без имени пользователя в путях и без параметров адресов.

### 🔄 Изменения
- Окно открывается сразу в выбранной палитре и теме, без белой вспышки; наименьший размер окна — 360×560.
- Пока доступ открывается (ОС спрашивает экран, сервер выдаёт код), на карточке — линия и «Готовим код…»; пилюля
  «Ожидание подключения» появляется вместе с кодом.
- «Сменить экран» открывает одно окно выбора ОС: повторное нажатие, пока оно открыто, второго не открывает — и после
  короткого разрыва связи тоже.
- В выпуске не работают F5, печать и меню браузера по правому щелчку.
- Кнопки и переключатели читаются в тёмной теме во всех палитрах (Fox Brand 0.4.0): «Подключиться», «Открыть
  доступ», «Перезапустить» и выбранный вариант в настройках и в «Показ» — мягкая подложка с оранжевой рамкой и
  светлой подписью, а не тёмная подпись на светлом оранжевом; «Завершить сеанс» и «Выйти» — так же, в красном.
  Светлая тема не меняется.
- Недоступные кнопки — пунктир и приглушённая подпись, без прозрачности, в обеих темах: «Подключиться» без кода и
  пароля, «Копировать», пока код готовится.
- «Закрыть» в заголовке окна под указателем — насыщенный красный с белым значком, как в Windows, и в тёмной теме.
- Fox Brand 0.4.1: в режиме высокой контрастности Windows кольцо фокуса у выбранного варианта в настройках и в «Показ»
  — системным цветом выделения, а не оранжевым бренда.

### 🐞 Исправления
- Рамка фокуса у кнопок окна («Настройки», «Свернуть», «Развернуть», «Закрыть») — внутри кнопки: край окна её больше
  не обрезает. У полей ввода — рамка фокуса бренда.
- Пока открыты настройки, Tab ходит только по окну настроек: раньше он уходил под затемнение — на кнопки окна и
  карточки главного экрана, где рамку фокуса было почти не видно. При открытии фокус переходит в окно настроек, после
  закрытия возвращается на кнопку «Настройки».
- Сбой посреди сеанса останавливает удалённое управление: сеанс завершается, ввод партнёра больше не доходит до
  компьютера, нажатые клавиши отпускаются, трей показывает «Нет сеанса». Раньше интерфейс пропадал (окно оставалось
  пустым), а партнёр продолжал управлять.
- Сбой или «Назад», пока идёт подключение к партнёру или начинается показ, закрывают и то, что сеть отдаст позже:
  соединение не устанавливается за экраном, окно выбора экрана ОС не открывается.
- Поиск плат больше не висит бесконечно, когда ни одна плата не ответила.
- Экран, выбранный в окне ОС уже после конца сеанса, не попадает в новый сеанс, а его захват отпускается.
- До подключения к партнёру пустая чёрная сцена видео не занимает место на экране.

### ✨ New
- MouseKey now uses the shared DiFoxen brand (Fox Brand): Toffee, Cocoa and Forest palettes, light and dark themes,
  the Nunito font. The app mark is the fox with a mouse wherever the app shows the fox: the app and installer icon,
  the title bar, About (with the mark and version), the tray panel header and the board search mascot.
- Tray. On Windows a right click on the icon opens a panel, macOS and Linux get a native menu with the same items: a
  status line (No session, Someone is connected to this PC, Remote control paused, You are controlling another PC),
  Accept connections…, Pause remote control, End session, Settings… and Quit MouseKey.
  - The tray never opens access to the computer: Accept connections… only shows the window asking “Give access to
    this computer?”, and sharing starts only after Give access.
  - Quitting during a session asks first.
- Pause remote control — in the tray and as a button on the access screen: the partner still sees the screen, but their
  mouse and keyboard no longer reach the computer, and anything they held down is released.
- Settings → When the window is closed: Minimize to tray (default) or Quit. The first time the window goes to the tray,
  one notification shows where the icon is. Launching the app again shows the open window instead of a second copy.
- Language: System, Русский or English.
- Work of unknown length shows the brand's running line along the edge: connecting to the partner (the Connecting…
  button, then the session panel), starting to share the screen, the OS screen picker (Choosing a screen…) and
  the board search. Quick work does not flash the line.
- The ESP32 board search runs for 5 seconds: while searching you see the fox and “Searching for boards…”, then the
  list of boards or “No boards found” with what to check and a Try again button.
- Crash screen: if the interface fails, the window shows “Something went wrong”, Restart and Copy details for
  support — without the user name in paths and without URL parameters.

### 🔄 Changes
- The window opens in the chosen palette and theme right away, without a white flash; the smallest window size is
  360×560.
- While access opens (the OS asks for the screen, the server issues the code), the card shows the line and
  “Preparing code…”; the “Waiting for connection” pill appears together with the code.
- Change screen opens one OS picker: pressing it again while the picker is open does not open a second one, even
  after a short connection drop.
- Release builds ignore F5, printing and the browser context menu.
- Buttons and toggles read clearly in the dark theme in every palette (Fox Brand 0.4.0): Connect, Give access,
  Restart and the selected option in Settings and View get a soft fill with an orange border and a light label
  instead of a dark label on light orange; End session and Quit do the same in red. The light theme is unchanged.
- Disabled buttons show a dashed border and a muted label without transparency, in both themes: Connect without a
  code and password, Copy while the code is being prepared.
- Close in the window title bar turns saturated red with a white icon under the pointer, like Windows, in the dark
  theme too.
- Fox Brand 0.4.1: in Windows high contrast mode the focus ring of the selected option in Settings and View uses the
  system highlight colour instead of the brand orange.

### 🐞 Fixes
- The focus ring of the window buttons (Settings, Minimize, Maximize, Close) stays inside the button, so the window
  edge no longer cuts it off. Input fields use the brand's focus ring.
- While Settings is open, Tab moves only through the Settings window. Before, it went under the dimmed background to
  the window buttons and the home screen cards, where the focus ring was barely visible. Opening Settings moves focus
  into it, and closing returns focus to the Settings button.
- A crash in the middle of a session stops remote control: the session ends, the partner's input no longer reaches
  the computer, held keys are released and the tray shows No session. Before, the interface disappeared, leaving a
  blank window, while the partner kept control.
- A crash or Back while connecting to the partner or while sharing starts also closes what the network returns later:
  the connection is not set up behind the screen, and the OS screen picker does not open.
- The board search no longer hangs forever when no board answers.
- A screen chosen in the OS picker after the session ended no longer goes into a new session, and its capture is
  released.
- Before the partner connects, the empty black video stage no longer takes up space.
