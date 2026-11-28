# XCOM 2 WOTC + Long War of the Chosen — Ukrainian localization

Ukrainian translation mods for **XCOM 2: War of the Chosen** and **Long War of the Chosen (LWOTC)**.
The game runs with English selected, so the mods ship `.int` files (the English slot) that hold Ukrainian text.
English is the primary source for translations. The `.rus` files in the ENG folder are only for reference.

## Layout

| Path | What it is |
|---|---|
| `XCOM2-ENG-for-changes-tracking/` | **Original English** files (read-only reference). Update them when the game or mod updates, then `git diff` them to see what changed. |
| `…/XCom2-WarOfTheChosen/XComGame/...` | Base game + DLC English → maps to `XCOM2-UKR-Mod/Localization/XCom2-WarOfTheChosen/XComGame/...` |
| `…/XCom2-Mods/<Mod>-<WorkshopId>/Localization/...` | Third-party mods English → maps to `XCOM2-UKR-Mod/Localization/XCom2-Mods/<Mod>-<Id>/Localization/...` |
| `…/XCom2-Mods/LongWarOfTheChosen-2683996590/Localization/...` | LWOTC English → maps 1:1 to `XCOM2-UKR-Mod-LongWarOfTheChosen/Localization/...` |
| `XCOM2-UKR-Mod/` | WOTC Ukrainian mod (`UKR_WOTC`, Workshop id 3301210592). Includes the Cyrillic font (`Content/*.upk`, `Config/XComEngine.ini`) and `CHDLCRunOrder` RunAfter list (`Config/XComGame.ini`). |
| `XCOM2-UKR-Mod-LongWarOfTheChosen/` | LWOTC Ukrainian mod (`UKR_LWOTC`, Workshop id 3629198206). It needs `LongWarOfTheChosen` + `UKR_WOTC`. |
| `*.vdf`, `upload-readme.txt` | steamcmd Workshop upload (`workshop_build_item <vdf>`). `changenote` is in the vdf. Upload only when the user asks. |
| `chat-gpt-rules.txt` | Old glossary/prompt. Partly out of date: see the glossary below. |
| `fix-words.txt` | User's open questions and notes about terms. |
| `assembly-app/` | Old Java helper (merges `.int` files). It is git-ignored and not part of the normal workflow. |
| `steamcmd/`, `target/`, `.idea/` | Git-ignored tooling. Don't touch. |
| `tools/check_localization.py` | Read-only validator (see below). |

## HARD RULES: file encoding (current state works in game, do not change it)

- **Every Ukrainian `.int` file is UTF-16 LE with BOM (`FF FE`) and CRLF line endings.**
  One exception: `XCOM2-UKR-Mod/Localization/XCom2-Mods/ModConfigMenu-667104300/Localization/ModConfigMenu.int` is UTF-16 LE BOM with **LF**. Keep it that way.
- Never re-encode, convert, normalize line endings or strip the BOM. A wrong encoding makes the text display wrongly in game.
- Other files: `.ini` = ASCII CRLF, `.XComMod` = UTF-8 BOM CRLF, `ReadMe.txt`/mod `.txt` = mostly UTF-8 BOM CRLF. Keep these as they are too.
- **Editing:** the Edit/Write tools keep UTF-16 LE BOM + CRLF (checked on a scratch copy). Prefer Edit for changes.
  - Never pipe `.int` content through `sed`, `awk`, PowerShell `Set-Content`/`Out-File` or bash redirection. They break UTF-16.
  - Plain `grep` on `.int` files doesn't work (UTF-16). Use the Grep tool, or Python with `b.decode('utf-16')`.
  - If a script has to write a file, keep the original bytes' BOM and EOL: `open(p,'w',encoding='utf-16',newline='')` and keep the original `\r\n`.
  - Bash console output mangles Cyrillic. Write script output to a UTF-8 file in the scratchpad and Read it.
  - Bash heredocs in this environment can turn `\\` into `\`, so `'\\n'` becomes a real newline in the file. Put Python that handles backslashes (`\n`, `\"`) in a script file written with the Write tool, not in a heredoc.
- **After every edit, run** `python -I tools/check_localization.py <edited files>`. It must report 0 problems.

## HARD RULE: Latin "i" instead of Cyrillic "і"

The game font shows Cyrillic **і/І (U+0456/U+0406)** wrongly, so the translation uses **Latin `i`/`I` (U+0069/U+0049)** in Ukrainian words. Examples: `Кiнець`, `перехоплення вiд`, `ДIТИ`. There are currently 0 Cyrillic і/І in the mods. Keep it that way.
- `ї`, `Ї`, `є`, `Є`, `ґ` are normal Cyrillic and are used. Don't replace them.
- Glossary text from `chat-gpt-rules.txt` or any new translation must have `і`→`i` and `І`→`I` converted before you insert it.
- Exception: `README.md` (GitHub/Steam description, not loaded by the game) uses real `і`.

## NOTE: subtitle/voice files use an even smaller font

There are two font systems, and I checked their glyph tables:
- **Interface text** (Scaleform, `Content/advancedfontlib.upk`, fonts Alpha / AF Carplates Medium / Lucida Console / Arial) has the full Ukrainian alphabet, including і ї є ґ.
- **Subtitles** (Unreal font `UEBetterFont_Cyrillic.SubtitleFont`, set in `Config/XComEngine.ini`) have only Latin-1 + Russian Cyrillic. **і І ї Ї є Є ґ Ґ are missing** (so are Ф, Ъ, Ё). A missing letter is drawn from a fallback font, which is the "looks like a capital" glitch.
- Subtitle/voice files are those whose name contains `Subtitles`, `SoundSpeech` or `WaveData` (keys like `SpokenText`, `CIN_*`). They already contain about 3,000 ї, 3,300 є and 8 ґ. **The user keeps these as they are: never mass-replace them.**
- **Rule for new or changed text in these files (user's decision, 2026-11-27):** don't use і І ї Ї є Є ґ Ґ.
  - і/І → Latin i/I;
  - ї/Ї → Latin-1 ï/Ï (U+00EF/U+00CF);
  - ґ → г;
  - є/Є → reword the sentence to avoid the letter (e.g. "є" → "це"/"маємо"…).
  - apostrophe → plain `'`, never `’` (the font lacks U+2019; all voice files were converted on 2026-11-27).
  - Existing lines stay untouched unless the user asks.
- If the user ever wants a workaround, the Latin-1 letters **ï / Ï** look identical to ї / Ї and exist in both fonts. There is no look-alike for є, and ґ → г would be a respelling.
- `tools/check_localization.py` prints an info note with the count of affected lines; it does not report them as problems.
- The real fix is to rebuild the subtitle font with the full Ukrainian alphabet (WotC SDK → UnrealEd → import TrueType font).

## .int file format and translation rules

- INI-like: `[TemplateName X2SomeTemplate]` sections, then `Key="Value"` lines, and `;` comments.
- **Keep the structure exactly:** same sections, keys, order, array indices (`Foo[0]=`), and the same blank and comment lines as the English file where possible. Translate only the text inside the quotes.
- Never translate or change: section names, keys, `<Ability:…/>`, `<Bullet/>`, `<br/>`, `<font …>`, `%NAME%`-style tokens and `<XGParam:…/>` placeholders, numbers and stat values, or `LONG WAR`.
- Quotes inside a value must be escaped as `\"`. The common style for names is `\"Адвент\"` or `«Адвента»`. An unescaped `"` ends the string early in game.
- Markers the user uses to flag untranslated or uncertain blocks (copied from WOTC and still needing LWOTC-specific wording):
  `; LWOTC потребує перекладу` … `; Кiнець перекладу` (and variants `; Потрiбен переклад LWOTC`, numbered `(2)`, `(3)`). When you translate such a block, ask the user before removing the markers.
- Write translations in the context of XCOM 2 / LWOTC game mechanics. Use natural Ukrainian, not word-for-word. Use the forms "ви/ваш" when addressing the Commander.
- Look at existing translations of the same term (Grep the UKR folders) before you choose a word, so the wording stays consistent.

## Glossary (as actually used in files; this overrides `chat-gpt-rules.txt`)

Overwatch → **Перехоплення** (not "Спостереження") · Avenger → Месник · Chosen → Обраний · Reaper → Жнець · Warlock → **Чародiй** · Assassin → Вбивця ·
Chryssalid → **Крiсалiд** · Sidewinder → Гримучник · Muton → Мутон · Naja → Ная · Faceless → Безликий · Scramgun → Гiперпiстолет ·
Gunner → Кулеметник (also Стрiлець in places; see `fix-words.txt`) · Grenadier → Гранатометник · Rocketeer → Ракетник · Demolitionist → Пiдривник ·
Skirmisher → **Застрiльник** (renamed from Заступник on the user's choice; "заступник" now only means "substitute") · Templar → **Тамплiєр** (not Храмiвник) · Firebrand (the female Skyranger pilot's call sign) → **Firebrand**, kept in English with feminine verb forms ·
Rupture → **Розрив**, Rend → **Розсiкання** · Double Tap → **Подвiйний пострiл**, Chain Shot → **Ланцюговий пострiл** · Waylay → **Пiдстерiгання** ·
Retribution → **Вiдплата**, Revenge and Vengeance → **Помста** (user's choice) · Spectre → **Привид**, Wraith → **Дух** (Костюм \"Дух\", call sign \"Дух-один\"), Ghostwalker → **Примарний крок** ·
SPARK → **Iскра** (feminine: "Iскра пошкоджена", "її здоров'я"; caps "IСКРА"; never "SPARK" in Ukrainian text) ·
hit (noun) → **влучання** (never попадання) · hook → **гак** (never крюк) · Lost Brute → Бродяга-Амбал · Bladestorm → М'ясорубка · Return Fire → Вогонь у вiдповiдь ·
HP → ОЗ · Ablative → Броня · SMG → Пiстолет-кулемет · damage → **шкода** (never "урон") · ability/perk → здiбнiсть (здатнiсть also appears) ·
resistance → Опiр · haven → Сховище · intel → Розвiдданi · infiltration → проникнення · turn → хiд · tile → клiтинка ·
aim → точнiсть · upgrade → удосконалення · squad → загiн · Covert Actions → Таємнi операцiї · ADVENT → Адвент.
The full older list is in `chat-gpt-rules.txt` (convert `і`→`i`). If a term there disagrees with what the files use, follow the files and mention it to the user.

## Common workflow: game or mod update

1. The user copies the new English files over `XCOM2-ENG-for-changes-tracking/...`.
2. `git diff -- XCOM2-ENG-for-changes-tracking` shows the changed English lines. git shows UTF-16 as binary, so use `git diff --text` or compare with Python.
3. Apply the matching additions, removals and changes to the mapped Ukrainian file, keeping the structure.
4. `python -I tools/check_localization.py --keys <file>` lists keys that differ from the English file.

## Validator

`python -I tools/check_localization.py [--keys] [--quotes] [files…]` is read-only. It checks the BOM, line endings against git HEAD and that there are no Cyrillic і/І.
`--quotes` reports unescaped inner quotes. `--keys` compares section/key sets with the English counterpart. Some of the differences it reports already existed (name pools, credits, commented-out entries).

`python -I tools/review_translation.py "$(pwd -W)" <report.txt>` compares every Ukrainian string with its English original: `<Ability:…>` tags, numbers, untranslated text, Russian letters and Russianisms. The tag differences matter most, because a wrong or broken tag makes the game show a wrong or blank value.
A wrong key or section name (a typo, a translated section header, `FriendlyName` vs `LocFriendlyName`) makes the game silently show the English text. Check the key names with `--keys`.
For many edits at once, use a Python script that splits on `\r\n`, edits specific line numbers with an exact-match check, and writes back `FF FE` + UTF-16 LE. Do a dry run first.

## Git

- Commit messages are short, e.g. `Typo fixes`. Commit or push only when the user asks.
- Git warns about CRLF→LF for text files. Don't run any command that renormalizes line endings.
