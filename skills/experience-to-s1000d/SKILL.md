---
name: experience-to-s1000d
description: 体験型マニュアル（experiential-manual-model の JSON。Topic・画面・ホットスポットを持つ）を、S1000D の CSDB（データモジュール・パブリケーションモジュール・ICN）に変換する手順。s1000d-writer-mcp の convert_manual で採番・組み立て・検証を行い、残った修正は候補の中から利用者に選んでもらい、s1000d-verify-mcp の verify_csdb で CSDB 全体を確かめて、Conversion Report を返す。ユーザーが「この体験型マニュアルを S1000D にして」「manual.json を DM に変換して」「券売機のマニュアルを CSDB に出力して」「体験型マニュアルから S1000D のデータモジュールを作りたい」「マニュアルの JSON を CSDB に入れて検証まで」などに言及したら、単発の convert_manual 呼び出しで済ませず必ずこの Skill を使う。XML は書かず、S1000D への準拠は判定しない。
---

# experience-to-s1000d — 体験型マニュアルから CSDB への変換

体験型マニュアル（experiential-manual-model の JSON）を、S1000D の CSDB に変換する手順書。
自前の変換・検証の処理は持たない。変換は s1000d-writer-mcp、検証は s1000d-verify-mcp の応答を根拠にする。

共通の原則:

1. **XML を書かない。** XML は writer が組み立てる。この手順に、LLM が XML を書く工程は無い
2. **判定はサーバーが下し、Skill は説明する。** XSD・BREX・参照の判定、修正の候補は MCP の応答をそのまま根拠にする。応答を読んで利用者に説明し、次の操作を決めるだけで、判定を上書きしない
3. **候補の外の値を使わない。** 修正は `fixes[]` の候補から選ぶ。`confidence: none` のときと、`valueForm` が `range` / `pattern` のときは利用者に聞く
4. **書き込む前に確かめる。** `write: true` は、利用者が書き込み先を確認してからにする
5. **検証状態を必ず報告に書く。** `schema-not-found` と `not-run` を「合格」と書かない。S1000D への準拠は判定しない
6. **前提の MCP が無いときは止まる。** 必須の MCP が接続されていなければ、その旨と接続の方法を伝えて止まる。任意の MCP が無いときは、報告の該当項目に「未実施（ツール未接続）」と書く

> [!NOTE]
> この Skill は ASD とは無関係の個人プロジェクトの一部。S1000D® は ASD の登録商標。S1000D の仕様書・XSD・既定 BREX は同梱されておらず、利用者が入手して `S1000D_SPEC_DIR` で指定する。

## 前提 MCP

| MCP | 必須/任意 | 最低版 | 役割 |
|---|---|---|---|
| s1000d-writer-mcp | **必須** | 0.4.0 | `convert_manual`（採番・組み立て・検証・書き込み）、`apply_fixes`（選んだ修正の適用） |
| s1000d-verify-mcp | **必須** | 0.6.1 | `verify_csdb`（CSDB 全体の検証）、`check_references`（参照の内訳） |
| s1000d-brex-mcp | 任意 | 0.4.0 | `list_notations`（図の形式を BREX が許すか）、`lookup_value`（機密区分などの許可値） |
| s1000d-reader-mcp | 任意 | 0.7.1 | `read_data_module`（変換結果を構造として読んで見せる） |

writer か verify が未接続なら、変換は成立しない。次を伝えて停止する。

- `/plugin install s1000d-writer-mcp@shuji-bonji` と `/plugin install s1000d-verify-mcp@shuji-bonji`
- または `npx @shuji-bonji/s1000d-writer-mcp` と `npx @shuji-bonji/s1000d-verify-mcp`
- XSD 検証には、利用者が s1000d.org から入手した配布物の展開先を `S1000D_SPEC_DIR` に指定する必要がある（Claude Desktop の plugin では環境変数が渡らないので `~/.config/s1000d-stack/config.json` の `specDir` に書く）
- 出力先の CSDB は起動時の設定（`S1000D_CSDB_DIR`、または設定ファイルの `csdbDirs`）だけで決まる。マニュアルの JSON と素材を置いたフォルダーは、入力の置き場所（`S1000D_INPUT_DIRS`、または設定ファイルの `inputDirs`。読むだけ）に設定する。CSDB の検証のレポートをファイルに書き出すなら、レポートの出力先（`S1000D_REPORT_DIR`、または `reportDir`）も設定する。書いたら MCP を起動し直す。ツールの引数で `csdbDirs`・`reportPath` は渡せない（writer 0.21.0・verify 0.20.0 以降。渡すと `argument-removed`）。設定の外のファイルを読ませるための別の道は探さず、利用者に設定を頼む

## 手順

### Phase 0 — 入力と出力先の確認

次を利用者に確かめる。推測で埋めない。

| 項目 | 引数 | 確かめること |
|---|---|---|
| マニュアルの JSON | `manualPath` | 絶対パスか、入力の置き場所を基準にした相対パス（例 `kenbaiki/manual.json`）。入力の置き場所か CSDB の中に限る。相対の素材パス（`Asset.source.path`）は、このファイルの場所から解決され、素材も同じ範囲の中に限る |
| 出力先の CSDB | （設定の `csdbDirs` / `S1000D_CSDB_DIR`。引数は無い） | 1 件目が書き込み先。**設定されていないと、参照を解決できず、書き込みもできない**（応答に `No CSDB folders` の注記が付く）。無ければ利用者に設定と MCP の起動し直しを頼む |
| 機密区分 | `securityClassification` | **必須。** マニュアルに持ち主が無いので利用者に聞く。値は解釈されず、そのまま書かれる。プロジェクトの BREX が許す値は brex の `lookup_value`（`target: "securityClassification"`）で読める |
| 言語 | `language` | 省略するとマニュアルの `language`（`ja` は `ja-JP`）。地域が必要なら BCP 47 で渡す |
| 責任企業・作成者 | `responsiblePartnerCompany`、`originator` | 省略すると ICN の CAGE コード |
| 素材の置き場所 | `assetBaseDir` | 図の原本（PNG など）。無いと ICN の参照が解決できない |
| 一部だけ変換するか | `topics` | Topic の id の配列。省略すると全部（用語集の DM は全部のときだけ作られる） |
| S1000D の版 | `issue` | 新しく作る DM・PM の S1000D の版。利用者が指定したときだけ渡す。省くと、利用者の設定の版、設定が無ければ Issue 7（下の「作る DM の S1000D の版」） |

マニュアルの JSON の検査（`validateManual` 相当）は `convert_manual` が行う。この Skill は行わない。

#### 作る DM の S1000D の版（`issue`）

新しく作る DM・PM の S1000D の版（Issue 7、4.2 など）は、プロジェクトが決める。**Skill は決めない。**（s1000d-writer-mcp 0.15.0 以降）

1. 利用者が版を指定したときだけ、`issue` に渡す（`"4.2"`。パッチの版は英字まで書く: `"4.1.A"`）
2. 指定が無ければ `issue` を省く。省くと、利用者の設定（環境変数 `S1000D_DEFAULT_ISSUE`、または設定ファイル `~/.config/s1000d-stack/config.json` の `defaultIssue`）の版で作られる。設定も無ければ Issue 7 になる
3. 出力先の CSDB に DM が既にあるときは、reader の `list_data_modules` の `issue`（DM ごとの S1000D の版）を見る。`convert_manual` の前に、CSDB にある版と、これから作る版（利用者の指定。無ければ設定か Issue 7）を利用者に伝え、その版でよいかを確かめる。CSDB の版に合わせて `issue` を勝手に渡さない。CSDB には版の違う DM が同居でき、どの版で作るかはプロジェクトの決定である
4. 応答の `_notes` の `issue:` で始まる文に、作った版と、それが引数・設定・組み込みの既定のどれで決まったかが書いてある。報告にその版を書く。設定の誤り（`"defaultIssue" … it is ignored`）が `_notes` にあれば、設定した版ではなく Issue 7 で作られているので、利用者に伝えて止まる
5. 設定は利用者のもの。Skill は設定ファイルや環境変数を書き換えない。既にある DM を別の版に書き換えることもしない（その操作は無い）

`input-error` の `detail` の末尾に `This was to be built for S1000D Issue …` とあるときは、設定の版に置けないものを、マニュアルから作った下書きが含んでいる。マニュアルのその箇所を直すか、別の版で作るかを利用者に聞く。

### Phase 1 — 採番の規則を決める

**[references/allocation.md](references/allocation.md) を読み、そこにある聞き方で利用者に聞く。** モデル識別コード・システム差異コード・SNS・種類ごとの情報コード・CAGE コード・品目位置コードを決める。

- **情報コードの既定は無い。** 省略は入力の誤り（`input-error`）として返る。意味はプロジェクトが決めるので、利用者が登録したコードを聞く
- 試作なら券売機の見本の値を示してよい。ただし「試作用の値で意味を持たない。実納品では登録したコードを使う」と必ず添える
- 渡す情報コードの種類は、マニュアルの Topic の種類で決まる（allocation.md の対応表）

### Phase 2 — 台帳を決める

`ledger` は、sourceId（Topic や画面の id）から DMC への対応と、素材から ICN への対応。writer は状態を持たないので、保管は呼び出す側（この Skill）の仕事になる。

- 前回の変換の `ledger` があれば `allocation.ledger` に渡す。**渡さないと、同じ Topic でも分解コードが進んで別の DMC になる**（既存の DM と衝突したように見える）
- 前回の ICN の続きは `allocation.icn.next` に、前回の応答の `icnNext` を渡す
- 初回は空でよい。変換後に、応答の `ledger` を `<manual>.ledger.json`（マニュアルの隣）に保存するよう提案する（書くのは利用者の確認の後）

### Phase 3 — 書かずに変換する

`convert_manual` を `write: false`、`includeXml: false` で呼ぶ。引数は Phase 0〜2 で決めたもの。

`input-error` が返ったら `error.path` と `error.detail` を利用者に伝え、直して呼び直す（例: `/allocation/rules/infoCodeByKind/fault` は故障探求の情報コードが無い）。何も書かれていない。

### Phase 4 — 結果を読んで報告する

応答のこれらを読む。

| 項目 | 読むこと |
|---|---|
| `dataModules[]` | `role`（topic / screen / glossary）、`dmCode`、`fileName`、`verification`、`fixes[]`、`byConfidence` |
| `publicationModule` | PM の `pmCode`、`verification` |
| `summary` | `schema` / `brex` / `references` の状態の集計、`remainingFixes`、`failedToBuild` |
| `assets[]` | 素材と ICN の対応。**`sourceExists: false` の素材は ICN の参照が解決できない** |
| `notRepresented[]` | 表せなかったもの。**[references/not-represented.md](references/not-represented.md) に従って利用者に伝える** |
| `_notes` | 補った値（地域、`すべて` の適用性、未知の形式の NOTATION など）。省かず確かめる |

報告は [references/report.md](references/report.md) の雛形に沿う。ここでの報告は途中経過で、この時点では何も書いていない。

検証状態の書き方（原則 5）:

| 応答 | 書くこと | 書いてはいけないこと |
|---|---|---|
| `schema.state: valid` | 「XSD の検証で違反なし」 | 「S1000D 準拠」 |
| `schema.state: schema-not-found` | 「XSD が見つからず、XSD 検証は行われていない」。`S1000D_SPEC_DIR` の設定を案内 | 「合格」「問題なし」 |
| `schema.state: schema-not-found` で、`schema.missingIssue` がある | 「この文書は S1000D Issue <needed> だが、置かれている XSD は Issue <found> だけで、XSD 検証は行われていない」。**作業を止め**、足りない版を伝える（下の「文書の版の XSD が無いとき」） | 「合格」「問題なし」。別の版の XSD で確かめたことにする書き方 |
| `brex.state: passed` | 「機械で検査できる BREX のルールで違反なし。`manualChecks` は人の確認が要る」 | 「BREX 準拠」 |
| `brex.state: incomplete` / `not-run` | 「BREX は未確認」 | 「合格」 |
| `brex.missingIssue` がある（`brex.state` は `incomplete`） | 「この文書は S1000D Issue <needed> だが、BREX の連鎖は Issue <found> の既定 BREX（`brex.mismatchedDefaultBrex`）につながっていて、既定 BREX には照合されていない」。利用者に伝える（下の「既定 BREX に照合していないとき」） | 「BREX は合格」「既定 BREX に通った」 |
| `brex.layerIssues[]` に `newerIssue`・`requestedNotFound`・`inWork` のどれかがある（`brex.state` は `passed` でもあり得る） | 「発行番号 <used> の BREX に照合した」と、当てはまる事実（下の「照合した BREX の発行番号」） | 「最新の BREX に合格」 |
| `brex.defaultBrexReached` が `false`（`brex.state` は `passed` でもあり得る） | 「連鎖の <layers> 層に照合した。連鎖は S1000D の既定 BREX に届いておらず、既定 BREX の決まりには照合していない」 | 「既定 BREX に照合して違反なし」 |
| `references.state: unresolved` | 内訳を確かめて書く（次の注意） | 一括で「参照切れ」「問題なし」 |

#### 文書の版の XSD が無いとき（`schema.missingIssue`）

`verification.schema.missingIssue`（例: `{ "needed": "4.0", "found": ["7"] }`）は、文書の版（`needed`）の XSD が無く、XSD 検証を行っていないことを表す（s1000d-writer-mcp 0.14.0・s1000d-verify-mcp 0.13.0・s1000d-reader-mcp 0.19.0 以降）。Issue 4.0 の文書が Issue 7 の XSD に通っても、Issue 4.0 に沿っていることは分からないので、MCP は別の版の XSD では検証しない。s1000d-writer-mcp は、このとき `write: true` でも書かない（`writeSkipped.reason` が `schema-issue-mismatch`。`allowInvalid: true` でも書かない）。

1. **作業を止める。** `write: true` での書き込みや `verify_csdb`に進まない。`allowInvalid: true` を渡したり、verify の `validate_schema` の `issue` に別の版を渡したりして、通ったことにしない
2. 利用者に、文書の版（`needed`）、見つかった XSD の版（`found`）、足りない版を伝える。応答の `_notes` の先頭の文に、配布物を置くまでの操作がある。そのまま伝える: [S1000D Downloads](https://users.s1000d.org/) で `needed` の版の配布物を入手する → 「XML Schema Package」の zip を `S1000D_SPEC_DIR` の下に展開する（複数の版を並べて置ける） → verify の `list_schemas` で確かめる
3. 配布物は、この Skill では入手しない（利用条件により再配布できない。入手するのは利用者）
4. 利用者が置いたら、verify の `list_schemas` で `needed` の版が一覧に出ることを確かめ、止めたところからやり直す
5. 利用者が「その版の XSD 無しで進める」と言ったときは、`write: false` で変換の結果を返すところまでを行い、報告の XSD の欄に「未検証（Issue <needed> の XSD なし）」と書く。CSDB には書き込めず、原本（ICN）もコピーされない

`verification.schema.issueNotCompared`（`document` / `schema` / `both`）があるときは、文書の版と XSD の版を比べられないまま検証している。`valid` でも、使った XSD が文書の版のものかは確かめられていない。報告の XSD の欄にそう書き、文書の版を利用者に確かめる。

> [!NOTE]
> 仕様書の章への `dmRef`（モデル識別コード `S1000D`）は、プロジェクトの CSDB に無いのが通常で、誤りではない。`verification.references` に `specificationReferences`（件数）が付く版では、これは `unresolvedCount` に入らず、仕様書への参照だけが残っていても `references.state` は `resolved` になる。そのときは「参照はすべて解決。仕様書への参照 N 件は CSDB の外」と書く。`specificationReferences` が付かない古い版では、`references.state` が `unresolved` でも、原因が仕様書への参照だけのことがある。`fixes[]` が空で `omitted.specificationReferences` が `unresolvedCount` と同じなら、残りは仕様書への参照だけなので、「仕様書への参照のみ未解決」と書く。内訳に迷ったら verify の `check_references` で確かめる。

#### 既定 BREX に照合していないとき（`brex.missingIssue`・`brex.defaultBrexReached`）

s1000d-writer-mcp 0.16.0・s1000d-verify-mcp 0.15.0・s1000d-reader-mcp 0.21.0 以降は、既定 BREX を文書の S1000D の版に合わせて扱う。既定 BREX は、その版の仕様書の決まりを書いたもので、版ごとに DMC が違う（Issue 7 は `S1000D-J-04-10-0301-00A-022A-D`、Issue 4.2 は `S1000D-F-…`）。

- **`brex.missingIssue` があるとき**（例: `{ "needed": "4.2", "found": ["7"] }`）: 文書か、連鎖の中の BREX が、文書と違う版の既定 BREX を `brexDmRef` で指している。MCP は、その既定 BREX には照合しない（違う版の決まりに通っても、文書の版の決まりに沿っていることは分からない）。`brex.state` は `incomplete` になる。利用者に、文書の版（`needed`）、連鎖がつながっていた既定 BREX（`brex.mismatchedDefaultBrex`）とその版（`found`）を伝える。**どの BREX に従うかはプロジェクトの決定なので、`brexDmRef` を勝手に書き換えない。** 版は、パッチを外した元の版で比べられている（`4.1` の文書と、`S1000D_4-1-A` を宣言する既定 BREX は同じ版）
- **`brex.defaultBrexReached` が `false` のとき**: 照合した層の中に、S1000D の既定 BREX が無い。連鎖が、自分自身を参照する自作の BREX で終わっている場合などである。`brex.state` は `passed` のままのことがある。報告には「連鎖の層に照合した。既定 BREX の決まりには照合していない」と書く。`_notes` にも同じ内容の文がある
- BREX の `incomplete` は、書き込みを止めない（書き込みの条件は XSD の結果）。書く前に、上の内容を利用者に伝えて確かめる

#### 照合した BREX の発行番号（`brex.layerIssues`）と、`brexDmRef` の無い文書（`brex.noBrexDmRef`）

s1000d-writer-mcp 0.17.0・s1000d-verify-mcp 0.16.0・s1000d-reader-mcp 0.22.0 以降は、`brexDmRef` に発行番号（`issueInfo`）が書かれていれば、その発行番号の BREX に照合する。ここでの発行番号は、BREX のデータモジュール自身の版（`004-00` の形）で、S1000D の Issue とは別のものである。

`verification.brex.layerIssues[]` に、照合した層ごとの BREX の DMC（`brex`）、`brexDmRef` が指した発行番号（`requested`）、照合に使った発行番号（`used`）が入る。**報告の「照合した BREX」の欄に、層ごとに DMC と `used` をいつも書く。** 次の 3 つは `brex.state` に出ない（`passed` のままのことがある）。当てはまる層があれば、同じ欄に必ず書く。

| 応答（`layerIssues[]` の項目） | 報告に書くこと |
|---|---|
| `newerIssue` がある | 「発行番号 <used> の BREX に照合した。CSDB には、もっと新しい <newerIssue> がある。新しい版の決まりに沿っているかは確かめていない」 |
| `requestedNotFound` が `true` | 「`brexDmRef` は発行番号 <requested> を指しているが、その BREX は見つからず、<used> で照合した」 |
| `inWork` が `true` | 「作業中の版（<used>）の BREX に照合した。決まりは発行されておらず、変わり得る」 |

- どの BREX のどの発行番号に従うかはプロジェクトの決定なので、`brexDmRef` の書き換えを提案しない。事実を伝えるだけにする
- 照合した層のルールを `explain_brex`・`lookup_value` で読むときは、`brex` にその層の DMC、`brexIssue` に `used` を渡す（s1000d-brex-mcp 0.11.0 以降）。`brexIssue` を省くと、発行番号のいちばん大きい BREX が説明され、照合した BREX と違うことがある
- **`brex.state` が `not-run` で、`brex.noBrexDmRef` があるとき**（s1000d-writer-mcp 0.18.0・s1000d-verify-mcp 0.17.0・s1000d-reader-mcp 0.23.0 以降）: 文書に `brexDmRef` が無く、BREX に照合していない。`optional`（ICN メタデータファイル。XSD が `brexDmRef` の省略を認めている）と `not-in-schema`（S1000D Issue 4.0 系の、データモジュール以外の文書。XSD に `brexDmRef` を置く場所が無い）は、誤りではない。「BREX には照合していない（`brexDmRef` の無い ICN メタデータファイル）」のように書き、不備として挙げない。`missing` は、XSD が `brexDmRef` を求めている文書である。`verify_csdb` の `totals.brexRequestedIssueNotFound`・`brexNewerIssueAvailable`・`brexInWork` が 1 以上なら、その件数も報告に書く

### Phase 5 — 残った修正を片付ける

`fixes[]` の各項目を `confidence` で分ける。

| `confidence` | 意味 | 扱い |
|---|---|---|
| `exact` | 候補が 1 つで値も決まっている | サーバーが自動で適用済み（`appliedFixes[]`）。報告に載せるだけ |
| `several` | 候補が複数 | 各候補の `value` と `description`、`source` を示して、利用者に選んでもらう |
| `none` | 候補を決められない | `problem` と `note` をそのまま伝えて、利用者に聞く。値を作らない |

候補の `valueForm` が `range` / `pattern` のときは値ではなく**制約**。範囲や正規表現を示し、合う値を利用者が決める。

**素材が無いことによる `none`（ICN のファイルが CSDB に無い）は、修正の問題ではない。** 原本を `assetBaseDir` に置いて Phase 3 からやり直すか、素材なしで先へ進むかを利用者に聞く。進むなら、報告の「未解決」に残す。

選んでもらった修正は `apply_fixes` で適用する。

- `selections[]` に、`fixes[]` の `location` と**候補 1 つ**（`action`、`target`、`value`。候補に `position` があればそれも）を写す。写し漏れがあると `candidate-not-offered` で断られる。`position` を受け取るのは writer 0.4.0 以降。0.3.1 までは、`position` が付いた候補（兄弟を前に足す候補）は適用できないので、利用者に伝える。候補の外の値や、範囲に合わない値は `rejected[]` に理由付きで返る
- `apply_fixes` は**既存の文書**（`path` か `xml`）を受ける。まだ書いていない DM は、`topics` をその Topic だけにして `includeXml: true` で変換し直し、`xml` を渡す。書いた後なら `path` を渡す
- `action: "provide"` の候補は、文書ではなく製品の値（`product`）を与えるもの
- 適用後に再検証される。`verification` を読み直して報告する

### Phase 6 — 書き込む

1. 書き込み先（設定の CSDB の 1 件目）、書く DM と PM の数、素材のコピーの有無を利用者に示し、**確認を得る**
2. `convert_manual` を `write: true` で呼ぶ。`overwrite` は既定の `false` のまま。`write-conflict` が返ったら、同じ名前のファイルがあるので、上書きするかを利用者に聞く
3. XSD に違反する DM は書かれない（`schema-invalid`）。`allowInvalid: true` は、利用者が明示したときだけ。文書の版の XSD が無い DM も書かれない（`schema-issue-mismatch`。原本もコピーされない。`allowInvalid: true` でも書けない）。Phase 4 の「文書の版の XSD が無いとき」に従う
4. 各 DM の `written`（書いたパス）と `summary.written`（件数）を控える
5. 応答の `ledger` と `icnNext` を保存する提案をする（Phase 2）

### Phase 7 — CSDB 全体を確かめる

`verify_csdb` を呼ぶ（対象は設定の CSDB）。`totals`（`schemaValid`、`schemaInvalid`、`schemaNotFound`、`brexPassed`、`brexViolations`、`brexIncomplete`、`referencesUnresolved`、`unreadable`）を、Phase 4 の書き方で報告する。

- **書いた直後のファイルが見えること。** verify 0.6.1・reader 0.7.1 以降は、サーバーを起動した後に書いたファイルも次の呼び出しから見える。それより古い版は、起動時に作った CSDB の索引を使い続けるので、書いた直後の DM・PM が見えない（見つからない、件数に入らない）ことがある。その場合は、該当の MCP（verify・reader）を起動し直してからやり直す。`totals.verified` が Phase 6 で書いた件数より少ないときは、まずこれを疑う
- 件数が多いときは `offset` / `limit` で分けて読む。全件の詳細は `reportFile`（レポートの出力先 `S1000D_REPORT_DIR` の中のファイル名。例 `2026-12-12/csdb.json`。サブフォルダーはサーバーが作る）で JSON に書き出せる。同じ名前のファイルがあると `report-exists` で断られる。上書きは利用者が明示したときだけ `overwrite: true`
- 違反があれば、`suggest_fixes` でその DM の候補を得て Phase 5 に戻る
- **`totals` を読むときの注意（spec モード: 配布物の既定 BREX を使うとき）。** 既定 BREX は仕様書の配布物（`S1000D_SPEC_DIR`）の中にあり、CSDB のフォルダーには無い。CSDB に書き込み先だけを設定していると、DM の `brexDmRef` が指す既定 BREX への参照が、未解決（`referencesUnresolved`）として数えられることがある（core 0.8.1 以降、つまり verify 0.6.1 では、BREX の工程でたどれた層は解決済みになる）。逆に、CSDB の設定に既定 BREX のフォルダーまで入れると、既定 BREX 自身の DM も検証の対象に入り、`verified`・`brexPassed` などの件数に加わる。変換した DM の件数と合わせるときは、`results[]` の `path` で分けて数え、残った未解決は `check_references` の内訳で確かめる
- reader があれば、`read_data_module`（`section: "outline"`）で変換結果を構造として見せられる。機密区分が付いているので、本文を引用する前に利用者に確かめる

### Phase 8 — Conversion Report

[references/report.md](references/report.md) の雛形で最終報告を出す。未接続の任意 MCP の項目には「未実施（ツール未接続）」と書く。

## やらないこと

- XML を書く、または DMC・ICN・BREX の参照を自分で作ること
- 情報コードの値を、利用者に聞かずに決めること
- 候補の外の値で修正すること
- `schema-not-found` と `not-run` を合格と書くこと
- `valid` と `passed` を「S1000D に準拠している」と書くこと
- ホットスポットの座標など、`notRepresented` に出たものを「変換できた」と書くこと
- ACT・CCT・PCT を作ること（writer は作らない。適用性は、マニュアルの `scopes` から DM ごとの表示文を作るだけ）
