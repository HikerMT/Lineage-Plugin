Russian: # Lineage — плагин генетического наследования для Minecraft

## Что реализовано
- Гены (63 варианта бафов + 33 варианта дебафов на 9 характеристик), пул настраивается в `genes.yml`
- Новый игрок без ожидающего "плода" получает случайный набор генов — точно так же, как и все остальные игроки при первом входе
- Шанс потери одного гена при рождении (`gene_loss_chance` в `genes.yml`, по умолчанию 12%) — наследственность несовершенна, об этом пишется в сообщении о рождении
- `/pair <ник>` → `/pair accept` / `/pair decline`, сердечки на 5 секунд, создание "потомка"
- Активация потомка при первом входе нового игрока: наследование генов, сообщение о рождении
- Оповещение в общий чат при создании потомка
- Инцест: поиск общего предка (глубина настраивается), эскалация штрафа по поколениям
- Редкие мутации (уникальные способности, не наследуются) — `mutations.yml`
- Перки за чистоту крови (46 вариантов) — `mutations.yml`
- Выбор пола при первом входе через GUI (`/lineage gender` не нужен — GUI открывается автоматически)
- Семьи: `/family <ник> <название>` (только если есть общий потомок), `/family accept|decline`
- `/familytree` — GUI-сетка семьи (головы игроков с информацией)
- `/lineagetop fertility|purity|incest`
- `/lineage reset [ник]`
- In-memory кэш генетических профилей (`GenomeCache`) для горячих путей (урон/опыт/голод), чтобы не дёргать SQLite на каждое событие
- Работает на Paper / Purpur / Spigot / Bukkit, с поддержкой Folia через раздельный планировщик задач (`compat/FoliaScheduler`)

## Сборка
```
mvn clean package
```
Готовый jar появится в `target/Lineage-1.0.0.jar`.

## Важно проверить перед продакшеном

1. **Версия Paper API в `pom.xml`.** Сейчас указана `1.21.4-R0.1-SNAPSHOT`.
   Для сборки под 26.1 / 26.1.1 / 26.1.2 / 26.2 замените `<paper.version>`
   на актуальный артефакт с `repo.papermc.io` для нужной версии — по мере
   выхода 26.x там появляются новые SNAPSHOT/R0.1-версии API.

2. **Attribute API.** Модификаторы характеристик используют классические
   константы (`Attribute.GENERIC_MAX_HEALTH` и т.д.). Начиная с определённой
   версии Paper/Mojang начали переводить `Attribute` с enum на
   registry-based интерфейс с новыми именами без префикса `GENERIC_`.
   Если сборка под 26.x выдаст ошибку компиляции на этих константах —
   замените на актуальные из `org.bukkit.Registry.ATTRIBUTE` для той версии
   Paper API, с которой собираете.

3. **Только Bukkit-семья.** Как обсуждали — Fabric/Forge/NeoForge и
   прокси (Velocity/BungeeCord/Waterfall) исключены из этой версии: у них
   принципиально другой API, отдельные проекты. Этот jar покрывает
   Paper/Purpur/Spigot/Bukkit/Folia, как вы и просили в последнем сообщении.

4. **DB-вызовы в слушателях урона/опыта.** `GeneEffectListener` сейчас
   делает синхронный `playerDAO.load()` на каждое срабатывание событий
   урона — это упрощение для первой версии. На нагруженном сервере лучше
   завести in-memory кэш `UUID -> PlayerGenome`, обновляемый при входе/сохранении,
   чтобы не дёргать SQLite на каждый удар. Это следующий шаг оптимизации.

5. **Перки чистоты крови.** В `mutations.yml` уже 46 вариантов — дальше
   можно расширять по тому же шаблону (`id`, `display`, `attribute`, `value`).

6. **Пол игрока при первом входе.** Реализован через GUI
   (`gui/GenderSelectionGUI` + `listeners/GenderSelectionListener`),
   открывается автоматически при первом входе, пока игрок не выберет. 

English: # Lineage — Genetic Inheritance Plugin for Minecraft

## Implemented Features
- Genes (63 buff variants + 33 debuff variants across 9 stats), configurable pool in `genes.yml`
- New players without a pending "offspring" receive a random gene set — same as any other player on first join
- Gene loss chance at birth (`gene_loss_chance` in `genes.yml`, default 12%) — inheritance is imperfect, mentioned in birth message
- `/pair <player>` → `/pair accept` / `/pair decline`, hearts for 5 seconds, creates an "offspring"
- Offspring activation on first join of a new player: gene inheritance, birth message
- Global chat announcement when an offspring is created
- Incest: common ancestor search (configurable depth), escalating penalty across generations
- Rare mutations (unique abilities, not inherited) — `mutations.yml`
- Blood purity perks (46 variants) — `mutations.yml`
- Gender selection on first join via GUI (no `/lineage gender` needed — GUI opens automatically)
- Families: `/family <player> <name>` (only if they share an offspring), `/family accept|decline`
- `/familytree` — GUI grid of family members (player heads with info)
- `/lineagetop fertility|purity|incest`
- `/lineage reset [player]`
- In-memory genome profile cache (`GenomeCache`) for hot paths (damage/exp/hunger) to avoid SQLite queries on every event
- Works on Paper / Purpur / Spigot / Bukkit, with Folia support via separate task scheduler (`compat/FoliaScheduler`)

## Building

The built jar will be in `target/Lineage-1.0.0.jar`.

## Important Checks Before Production

1. **Paper API version in `pom.xml`.** Currently set to `1.21.4-R0.1-SNAPSHOT`.
   To build for 26.1 / 26.1.1 / 26.1.2 / 26.2, replace `<paper.version>`
   with the actual artifact from `repo.papermc.io` for the version you need — as 26.x
   releases come out, new SNAPSHOT/R0.1 API versions appear there.

2. **Attribute API.** Attribute modifiers use classic
   constants (`Attribute.GENERIC_MAX_HEALTH`, etc.). Starting from certain
   Paper/Mojang versions, `Attribute` is being migrated from enum to
   registry-based interface with new names without the `GENERIC_` prefix.
   If compiling for 26.x fails on these constants —
   replace them with the current ones from `org.bukkit.Registry.ATTRIBUTE` for the
   Paper API version you're building against.

3. **Bukkit-family only.** As discussed — Fabric/Forge/NeoForge and
   proxies (Velocity/BungeeCord/Waterfall) are excluded from this version: they have
   fundamentally different APIs, separate projects. This jar covers
   Paper/Purpur/Spigot/Bukkit/Folia, as you requested.

4. **DB calls in damage/exp listeners.** `GeneEffectListener` currently
   does a synchronous `playerDAO.load()` on every damage event trigger —
   this is a simplification for the first version. On a loaded server it's better
   to have an in-memory cache `UUID -> PlayerGenome`, updated on join/save,
   to avoid SQLite queries on every hit. This is the next optimization step.

5. **Blood purity perks.** `mutations.yml` already has 46 variants — you can
   extend them further using the same template (`id`, `display`, `attribute`, `value`).

6. **Player gender on first join.** Implemented via GUI
   (`gui/GenderSelectionGUI` + `listeners/GenderSelectionListener`),
   opens automatically on first join until the player makes a choice.