![Trait Workshop](images/banner.png)

# Trait Workshop

Mods for **Civilization IV: Beyond the Sword 3.19** that make traits much more powerful to mod.

| Mod | What it is |
|---|---|
| **Trait Workshop** | A framework for modders: hundreds of new XML tags and Python hooks for traits (and for promotions, civics, buildings and more), with a manual. |
| **Trait Workshop: Civilizations** | An example mod built on it: each of the 48 civilizations gets a civilization trait (fourteen of them are new civilizations), and the 90 leaders get a third, unique trait, with a few exceptions (thirty-eight of them are new). It includes the framework. |

## What the civilizations get

Each of the 48 civilizations has a trait of its own, and so has each of the 90 leaders. A few examples:

- **America** starts as a colony, the vassal of a far-away Mother Country, and breaks free in a war of independence.
- **Egypt** is the only civilization that can make rivers: dig canals into the desert.
- **China** decides which of the Hundred Schools thinkers lives in which city.
- **The Vatican** (a new civilization) is a country of a single city, and the Pope rules the Apostolic Palace: excommunications and crusades.
- **The Huns** (a new civilization) eat the land and move on: their cities pick up and move.
- **Hawaii** (a new civilization) is the only one that starts at sea, in double-hulled canoes.
- **The Minoans** (new in 3.0): declare war on Minos, and his land becomes a labyrinth.
- **Ryukyu** (new in 3.0) is the vassal of several masters at the same time, and better off with each of them.
- **Austria** (new in 3.0) marries into other countries and inherits their cities.
- **Japan** has two new leaders in 3.0: a typhoon strikes the fleets that attack Hojo Tokimune, and Oda Nobunaga can erase a religion from the world.

[Every civilization, leader and trait in one table](docs/manual/en/civilizations.md) ([Japanese version](docs/manual/ja/civilizations.md)).

## Download

**Just want to play?** Take `Trait_Workshop_Civs_3.0.1_en.zip` (it includes the framework). **Mod author?** Take `Trait_Workshop_3.0.1_en.zip`. Both need Beyond the Sword 3.19.

Get the zip files from [Releases](../../releases). Each mod comes in two editions:

- `_en.zip`: the English edition (Steam or disc, BtS 3.19)
- `_ja.zip`: the Japanese edition (CyberFront, BtS 3.19)

Trait Workshop: Civilizations also comes as `_ja-steam.zip`: Japanese text for the English Steam edition with the unofficial Japanese patch from civ4multi.info (start the game with `Civ4BeyondSword_japan.exe`).

Updating from 3.0: delete the folder of 3.0 before you extract 3.0.1. Your saved games of 3.0 still work. 3.0.1 fixes turns that never end and a crash, so please update.

Updating from 2.0: delete the folder of 2.0 before you extract 3.0.1, and start a new game. Saved games of 2.0 and older cannot be used.

Extract the zip into the `Mods` folder of Beyond the Sword and load the mod from Advanced > Load a Mod. The `README.txt` and the `Manual` folder in the zip tell the rest.

## Source

This repository holds the source of Trait Workshop:

- `CvGameCoreDLL/`: the DLL source (the BtS SDK with the Unofficial 3.19 Patch 1.6, and the changes of this mod)
- `Assets/`: the XML and Python of the mod. It also holds test entries (`*_TEST*`), which `tools/package.py` removes from the release.
- `docs/manual/`: the manual for modders (English and Japanese)
- `tools/`: `build.bat` is the entry point of the build; `tools/package.py` makes the release zip

The DLL builds with the Visual C++ Toolkit 2003 and the Platform SDK for Windows Server 2003 SP1, like other BtS DLL mods. Set their folders and the game folder at the top of `build.bat`. The default build is the Japanese edition; `build.bat en` builds the English one.

## License

You are free to use, change and redistribute the work of this mod (the changes to the DLL source, the XML, the Python and the manual), also as a part of your own mods. Please give credit to Trait Workshop.

This does not apply to the parts made by others: the DLL source is based on the SDK of Civilization IV: Beyond the Sword by Firaxis Games and is subject to its terms; the Unofficial 3.19 Patch belongs to its authors (jdog5000, denev and the other contributors); the files of the game copied into the mod belong to Firaxis Games, 2K Games and CyberFront.

## Credits

- Firaxis Games: Civilization IV: Beyond the Sword and its SDK
- jdog5000, denev and the contributors: the Unofficial 3.19 Patch
- denev: the rules of Multiple Production come from the Multiple Production Mod
- Kael and the team of Fall from Heaven 2: the spell system, the names of several tags, and the 3D models of the genie (their Djinn) and the typhoon (their Air Elemental, without its arms) in Trait Workshop: Civilizations
- ex, the author of CivGoldEmpires: the 3D model of the double canoe in Trait Workshop: Civilizations (taken from that mod)
- The team of Caveman2Cosmos: the names of several tags
- Most of the new images of Trait Workshop: Civilizations were made with OpenAI Codex

Discussion and bug reports: [the thread on civfanatics](https://forums.civfanatics.com/threads/trait-workshop-civilizations-a-unique-trait-for-every-civ-and-leader-trait-workshop-a-trait-framework-for-modders.705595/)

Contact: [jyoan on civfanatics](https://forums.civfanatics.com/members/jyoan.292259/)

---

## 日本語

Civilization IV: Beyond the Sword（3.19）用の Mod です。

- **Trait Workshop（トレイトワークショップ）**: 志向などに使える XML のタグと Python のフックを大きく増やす、Mod 作者向けの枠組みです。マニュアル付き。
- **Trait Workshop: Civilizations**: その上に作った Mod です。48 の文明（うち 14 は新しい文明）に文明の志向、90 人の指導者（うち 38 人は新しい指導者）に、一部を除いて 3 つ目の固有の志向が付きます。枠組みは同梱しています。

### 文明の例

48 の文明のすべてと、90 人の指導者の全員に、固有の志向があります。たとえば:

- **アメリカ**: 植民地から始まる唯一の文明。独立の時期を選ぶ駆け引きが序盤を作ります。
- **エジプト**: 川そのものを作れる唯一の文明。砂漠に運河を引いて、新しいナイルを広げます。
- **中国**: 誰をどの都市に置くかで国の形が決まる、諸子百家。
- **バチカン**（新しい文明）: たった 1 都市の国。教皇が使徒宮殿の決議を動かし、破門と十字軍を使います。
- **フン**（新しい文明）: 土地を食い尽くして次へ移る民。都市が丸ごと移動します。
- **ハワイ**（新しい文明）: 海の上から始まる唯一の文明。
- **ミノア**（3.0 の新しい文明）: 宣戦されると、領土が迷宮に変わります。
- **琉球**（3.0 の新しい文明）: 同時に何か国もの属国になり、宗主国が増えるほど得をします。
- **オーストリア**（3.0 の新しい文明）: 婚姻を結んで、相手の都市を継承します。
- **日本**: 3.0 の新しい指導者は 2 人。北条時宗に攻め込む船団は台風に襲われ、織田信長は聖都を征服すると、その宗教を世界から消せます。

[全文明・全指導者の一覧](docs/manual/ja/civilizations.md)（英語版は [docs/manual/en/civilizations.md](docs/manual/en/civilizations.md)）

**遊ぶだけなら** `Trait_Workshop_Civs_3.0.1_ja.zip` をダウンロードしてください（枠組みを含みます）。Mod を作る方は `Trait_Workshop_3.0.1_ja.zip` です。

[Releases](../../releases) から zip をダウンロードしてください。日本語版（サイバーフロント版）は `_ja.zip`、英語版は `_en.zip` です。Steam 英語版に非公式日本語化パッチ（civ4multi.info）を入れた環境では、Trait Workshop: Civilizations の `_ja-steam.zip` を使い、`Civ4BeyondSword_japan.exe` で起動します。Beyond the Sword(J) の Mods フォルダに展開し、「アドバンス」→「MODをロード」で選びます。詳しいことは zip 内の README.txt と Manual フォルダにあります。

3.0 から更新するときは、3.0 のフォルダを削除してから 3.0.1 を展開してください。3.0 のセーブデータはそのまま使えます。3.0.1 は、ターンが終わらなくなる不具合や強制終了を修正した版なので、更新をおすすめします。

2.0 から更新するときは、2.0 のフォルダを削除してから 3.0.1 を展開し、新しいゲームを始めてください（2.0 以前のセーブデータは使えません）。
