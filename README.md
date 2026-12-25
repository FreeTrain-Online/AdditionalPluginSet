# AdditionalPluginSet

This is a suite of plugins for FreeTrain Online with rolling stock, stations, railway and road infrastructure, buildings, scenery, and background music. Each plugin is made up of a `plugin.xml` manifest and any assets it uses.

## Provenance

This package is adapted from the **AdditionalPluginSetV2** package distributed with the **FreeTrain EX A-version** project. The final upstream release, version **2.1.0.10**, was released on 26 September 2012. Its maintainers gathered plugins from the FreeTrain community and adjusted their parameters for EX A-version's V2 format. The source archive is `AdditionalPluginSetV2.zip` from OSDN.jp (formerly SourceForge.jp), hosted on the IIJ mirror. [Original ZIP archive](https://ftp.iij.ad.jp/pub/osdn.jp/freetrain-exav/56927/AdditionalPluginSetV2.zip) · [Upstream changelog](changelog.txt) · [Project plugin index](https://w.atwiki.jp/freetrain-exav/pages/36.html)

## Changes from AdditionalPluginSetV2 2.1.0.10

All modifications are intended to make the plugins compatible with FreeTrain Online. No material changes were made to the underlying assets.

- The desktop map-capture plugin (`jp.geocities.freetrain_ft.mapCapture`) was removed. Use **Download image of map** in FreeTrain Online's **Help** menu to export the full map as a PNG.
- The nested copies of Town Building B and Town Building E under `plugins/toaru_matibiru/` were removed. Both buildings are still included in the top-level `toaru_matibiru_b` and `toaru_matibiru_e` plugins.
- The dependencies on `jp.co.tripod.chiname.lib` and `jp.co.tripod.chiname.lib.halfvoxel` were dropped. FreeTrain Online handles road accessories, decorative vehicles, and half-tile (half-voxel) buildings natively without external libraries.
- The `plugin.xml` manifests now use UTF-8 and English source text, with Japanese translations in `<localizations>` blocks. Catalogued contributions declare their category with a direct `<category byid="…" />` element. Legacy class names select built-in behavior. [Example manifest](plugins/ymltower.hermes/plugin.xml)
- FreeTrain Online does not accept DTDs or XML entities, so the manifests no longer have `<!DOCTYPE>` blocks. Blocks that were shared through internal entities, such as `&Causeway_Def;` in `foobar.stationary`, are written out in each contribution. Fragments that were pulled in through external `SYSTEM` entities, such as the E233 and 209 formations in `1703d.E233_keiyo`, are now inline in the manifest.
- BMP sprites were converted losslessly to PNG with 8 bits per RGB channel, preserving the transparency color key and night-light markers. The manifests now reference the `.png` files.
- Buildings that came both as an original plugin and as Riorio's GenericStructure conversion (`gs.convert.*`) now load only once. The conversion is used and the original is excluded in [`plugin-set.xml`](plugin-set.xml), but its files remain in the package. The exception is `jp.co.infoseek.hp.efa-typoon.built`, where the original is used because it has content that the conversion lacks. Conversions of buildings already bundled with FreeTrain Online are also excluded.
- The conversions in use now include their own copies of the images they need, and `gs.convert.*` manifests credit the original author as `Riorio ← …`.
- The two facings of Mogami's NY-Style High-Rise Building (`jp.geocities.mogami00.NY1bilding`) are now variants of a single building instead of two separate entries. Both cost 800,000,000; the second facing was previously priced at 8,000.
- Misplaced seasonal overrides were corrected, so the multipurpose sports ground has its summer artwork and the watermill its winter artwork.
- The baseball stadium (`hinisu.baseballstadium`) now uses automatic night shading, so the whole building darkens and its floodlights light up. Its original night image, which darkened only the surrounding ground, is still in the package but unused.
- Fences and walls in `finito-web.freetrain.land`, `rk-suihei-kabe`, and `rk-kanban` are now listed in the building catalog under **Public Works › Fences and Walls** (category `8220`).
- All advertising billboard fences (`rk-kanban`) now cost 10,000; one lawn billboard was previously priced at 100,000.
- Haru's two MIDI tracks were rendered with FluidSynth for looping browser playback. **VALLEY TRAIN** uses the MuseScore General soundfont, and **Skyscrapers (摩天楼)** uses FluidR3 GM. The original `.mid` files are included, and the music manifest points to the Opus recordings and their loop metadata. [Recording notes](plugins/jp.ne.seikyou.Go-Ro.BGM/README.md)

## Included plugins and credits

The original collection was assembled by Riorio and Mogami.

Contributing authors and sites (in no particular order)

- Hima — FreeTrain General Rail Yard
<http://suzukams.at.infoseek.co.jp/FreeTrain/>
- Ayase — FreeTrain Support Site
<http://www14.big.or.jp/~ayase/freetrain/>
- T.Hara — My First FreeTrain
<http://park8.wakwak.com/~bast/freetrain/>
- C477 — FreeTrain Bureau of Urban Planning
<http://www.rocket.ne.jp/~nao/>
- Daifukyo — Daifukyo's FreeTrain International Zaibatsu
<http://www63.tok2.com/home2/sinndokusaisya/daihukyou/FreeTrain/index.html>
- Kei — The FreeTrain Trinket Shed (placeholder)
<http://www.h2.dion.ne.jp/~kei_s/freetrain/>
- qra_ra — FreeTrain Sosakukan
<http://hb4.seikyou.ne.jp/home/Go-Ro/FreeTrain/>
- HEUER — FreeTrain Construction Consultants, Ltd.
<http://freetrain.finito-web.com/>
- Itchy — The FreeTrain Plugin Depot
<http://www.geocities.jp/cyber_express_1703d/freetrain/>
- Typhoon — Plugin Warehouse for FreeTrain
<http://typhoon.s19.xrea.com/ft/index.html>
- Altima — ZeroDimensions
<http://zero-d.web.infoseek.co.jp/>
- HINOTO — The Tearful Boss’s Holiday Special Train Service
<http://www4.ocn.ne.jp/~presto/ft/>
- Shikashika — FreeTrain Branch-Line Tourism Promotion Company
<http://shikashika.hp.infoseek.co.jp/>
- Namoo — Aichi Prefecture People’s Plugin Works
<http://www.medias.co.jp/~bell8528/freetrain/index.html>
- Tomonori Takeuchi — Tomonori Takeuchi’s Homepage
<http://f4.aaa.livedoor.jp/~tomo/free_train/ft.html>
- Horitake — JOURNEY TO THE TOKYO DISNEY RESORT
<http://horitaketdr.cocolog-nifty.com/journeytdr/freetrain/index.html>
- Mogami — Kamikaze Construction
<http://www.geocities.jp/mogami00/Kamikazekensetu.html>
- Riorio — Riorio’s FreeTrain Distribution Depot
<http://www.hiyohiyo.info/~riorio/freetrain/>
- Toaru — A Certain Railway in a Certain City
<http://monatomachi-ft.jpn.org/>
- foobarbazer — foobarbazer
<http://foobar.ifdef.jp/index.htm>
- T.Umezawa — The Manor of Homebrew Games
<http://www.free.netgamers.jp/>

### Authors whose work was listed in Hima’s rolling stock archive

Hima, Kohsuke Kawaguchi, Min, qra_ra(haru), Kigami,
TAKUROU, iwasaki, T.Hara, Ayase, ima, 1500v,
Nanashi-san@Hokkaido, Ken, Mumei no Hito, Hatena-kun,
Nanashi-san no Yabou, masashi

### Authors who contributed through the original FreeTrain uploader

Kei, TAKUROU, Ken, Yua, Sakuranishi Mokeibu,
RougetsuRouya, Nanashi(kanji), haru, Shino, Nanashi-san,
Te, Mu05, Nanashi(kana), Ekio, Hanabishi, ChousenShitaHito,
Sasaki Rionne, Kozatetsu

### Authors who contributed through the EX-Av wiki plugin repository

Shirakawago no Hito, Noz, Kita no Kishaya, nanashi,
HanabishiRekka, ChousenSuruHito, Shirakawa

### Acknowledgment

Thank you to all the authors of these plugins.

Translated from the [original  readme](readmeV2.txt).

## Redistribution and copyright

The plugin manifests and assets are copyrighted by their respective authors, as recorded in each plugin manifest.

These works are redistributed under the permissions granted by the authors to the FreeTrain project and/or either of its successors. The FreeTrain Online project does not claim ownership of these works, nor does it grant any additional permissions beyond those granted by the original authors.

If you are a plugin author and would like your work removed from the FreeTrain Online distribution, please [open an issue](https://github.com/FreeTrain-Online/AdditionalPluginSet/issues) identifying the plugin. Thank you for your understanding and cooperation.

ご自身のプラグインを FreeTrain Online の配布対象から外すことをご希望の場合は、該当するプラグイン名を添えて [Issue にてご連絡いただけますと幸いです](https://github.com/FreeTrain-Online/AdditionalPluginSet/issues)。お手数をおかけしますが、よろしくお願い致します。
