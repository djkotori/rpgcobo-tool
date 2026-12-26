# RPG-Cobo MCPマップ編集設計

この文書は、[mcp-mapedit.md](./mcp-mapedit.md) の要求を実装可能なAPI契約へ落とし込んだ設計案です。元の要求文書は仕様の上位概念として残し、この文書には実装詳細を記載します。

マップ生成時の具体的な品質ルールは、[mcp-mapedit-generation-guide.md](./mcp-mapedit-generation-guide.md) を必ず参照します。API設計だけでなく、道と植生のメリハリ、地域別植生、侵食崖、階段、窓裏地、画面外20%補完の共通基準をまとめています。

## 設計方針

1. AIがエンジン内部の整数表現を組み立てなくても使えるAPIにする。
2. 1回の編集バッチを1つのundo単位にし、編集途中の状態を保存しない。
3. 変更前に、対象・座標・リソースID・出力上限をすべて検証する。
4. 読取、編集、画像確認を分離し、編集後に必ず同じリビジョンを再確認できるようにする。
5. 既存の `BlockOperation`、`MapEditor`、`MapCanvas`、`MapToolSel` の処理を再利用し、UI操作を模倣しない。
6. マップデータを任意のSakanaコードで操作させない。`rpgcobo_runtime_execute` は設計・診断用に限り、通常のマップ編集経路には使わない。
7. AI向けの派生情報は `work/ai/`、共有可能な配置知識は `docs/doc-ai/` に分ける。

## 実装ファイル

- `project/plugin/rpgtools/mcp/MCPServerMapTools.sk`
  - MCPツール登録と入力検証
- `project/plugin/rpgtools/mcp/MapMCPAdapter.sk`
  - MapEditor、BlockWorld、BlockOperationの薄いアダプター
  - 読取形式、編集形式、バリデーション、リビジョン管理
- `project/plugin/rpgtools/mcp/MapMCPRender.sk`
  - カメラ指定、複数視点の描画、PNG生成
- `project/plugin/rpgtools/mcp/load.sk`
  - `MapMCPAdapter.sk`、`MapMCPRender.sk`、`MCPServerMapTools.sk` のロード
- `work/ai/map-catalog.json`
  - 実行時に生成されるプロジェクト固有のブロックメタデータ

初期実装では `MapMCPAdapter.sk` と `MapMCPRender.sk` を作成し、既存ファイルへの変更はロード、MapEditorのリビジョン更新、必要最小限のヘルパーに限定する。

## 実装状況

初期実装として次のAPIを実装済みです。

- `rpgcobo_editor_map_open`
- `rpgcobo_editor_map_get_generation_guide`
- `rpgcobo_editor_map_get_context`
- `rpgcobo_editor_map_query`
- `rpgcobo_editor_map_catalog`
- `rpgcobo_editor_map_catalog_refresh`
- `rpgcobo_editor_map_catalog_annotate`
- `rpgcobo_editor_map_catalog_preview`
- `rpgcobo_editor_map_edit`
- `rpgcobo_editor_map_history`
- `rpgcobo_editor_map_select`
- `rpgcobo_editor_map_capture`
- `rpgcobo_editor_map_validate`
- `rpgcobo_editor_map_repair`
- `rpgcobo_editor_map_save`
- `rpgcobo_editor_map_asset_create`
- `rpgcobo_project_map_create`

`edit` のfill、clear、set、copyRegion、moveRegion、placeAsset、resize、freeBlock操作、undo/redo、1回の実行内で複数operationを積む処理まで対応しています。

後続の拡張対象は、MapGeneratorを使う新規マップ生成、構造的な配置品質の自動評価、バックアップ復元UIです。

## MCP実装上の制約

現在の `MCPServer.mcpToolsListMethod` は、`argdef` からJSON Schemaの `type`、`description`、`default`、配列の `items` だけを転送します。`oneOf`、判別共用体、配列長、数値範囲、ネストした必須項目はtools/listのスキーマに現れません。

したがって、operation配列、ブロック参照、boxなどの複合値は次の2段階で検証します。

1. tools/listでは `object` / `array` と分かりやすいdescriptionを提示
2. MCPツールの先頭で専用validatorに通し、全項目を正規化

AIクライアントはスキーマだけで完全なoperation構造を推論できないため、各ツールの説明には短い入力例と代表的な制約を含めます。将来MCPServerがJSON Schemaの詳細フィールドを転送できるようになった場合も、サーバー側検証を削除しません。

IPCの1メッセージ上限は8MBです。画像はPNGのBase64化後もこの上限を超えないよう、描画前に画像寸法と最大view数から上限を見積もります。

MCPコマンドは別スレッドで処理されるため、変更系APIは `MapMCPAdapter` 内の編集ロックで直列化します。ロック取得後にexpectedRevisionを再確認します。2番目の変更要求がロック待ちで古い状態を適用することを避け、すでに変更中なら `MAP_EDITOR_BUSY` を返す方針とします。

## 共通データ契約

### 座標

すべての座標はボクセル単位の整数配列 `[x, y, z]` です。

- Y軸: 高さ
- 0.5m: 1ボクセル
- 1m: 2ボクセル

RPG-Coboはデフォルメ表現のため、実際の建築寸法は既存マップと建築要素の寸法を優先します。座標を物理単位へ自動変換するAPIは設けません。

範囲は半開区間で表します。

```json
{
  "min": [0, 0, 0],
  "max": [32, 16, 32]
}
```

`max` 座標自体は含まれません。

### ブロック参照

通常ブロック:

```json
{
  "kind": "block",
  "typeId": 2,
  "variantId": 7,
  "rotation": 0,
  "state": 0
}
```

フリーブロック:

```json
{
  "kind": "freeBlock",
  "typeId": 30,
  "variantId": 3,
  "size": [2, 8, 2],
  "rotation": 0,
  "state": 0
}
```

- `typeId` と `variantId` はカタログから取得した値を使う。
- `size` は可変寸法の柱、坂、屋根だけに指定する。
- `rotation` は0〜3の4方位回転。
- `placeFreeBlock.position` は壁面への設置アンカーです。map_voxの `push` は回転方向に変換して自動適用し、窓や扉を壁内部へ埋めます。既に補正済みのエンジン座標を使う場合だけ `applyPush: false` を指定します。
- `updateFreeBlock.position` とqueryから取得した `position` はエンジン座標です。既定でpushを再適用しません。壁面アンカーで指定する場合だけ `applyPush: true` を指定します。
- `state` は開閉などのバリエーション状態。
- エンジン内部のビットパック済み `blk`、`fbparam` はMCP入力に公開しない。
- 空気は `{ "kind": "air" }` とする。

内部変換はアダプターに閉じ込め、無効な型、バリアント、寸法は変換前に拒否します。

### マップ参照

マップIDを使える箇所では `mapId: "M123"` を使います。編集中のマップを対象とする場合は `target: "active"` を使えます。

```json
{
  "target": {
    "kind": "active"
  }
}
```

または:

```json
{
  "target": {
    "kind": "map",
    "mapId": "M123"
  }
}
```

変更系APIは `active` または指定した既存マップエディターだけを対象にします。別マップの読取、スクリーンショット、領域コピーは対象を切り替えずに読み取れる設計にします。

### リビジョン

変更系APIは `expectedRevision` を必須とします。MapEditorは次の状態変化でリビジョンを増やします。

- MCP編集
- UIによる編集
- undo
- redo
- マップサイズ変更
- マップ生成結果の適用
- 別ブロック構成への差し替え

`expectedRevision` が一致しない場合は、部分変更せず `MAP_REVISION_CONFLICT` を返します。AIは `rpgcobo_editor_map_get_context` を再実行して最新状態を取得します。

## API一覧

### 1. `rpgcobo_project_map_create`

テンプレートまたは既存マップから新規マップを登録します。

入力:

```json
{
  "mapId": "M123",
  "name": { "ja": "山岳村", "en": "Mountain Village" },
  "groupId": 1,
  "source": {
    "kind": "template",
    "mapId": "M980"
  },
  "open": true
}
```

`source.kind`:

- `template`: 既存のテンプレートマップをコピー
- `map`: 既存マップをコピー
- `blank`: 指定サイズの空マップを作成

`mapId` を省略した場合は空きIDを自動選択します。

このAPIは `map.json`、`mapdata/<id>.bw`、`mapdata/<id>.webp`、グループ参照を一括で作ります。既存IDの上書きは禁止します。MapGeneratorを使う `generated` は後続拡張です。

### 2. `rpgcobo_editor_map_open`

指定したマップまたはマップアセットをMapEditorで開きます。既存の `rpgcobo_editor_open_data` と同じ経路を使いますが、戻り値にマップのサイズとリビジョンを含めます。

入力:

```json
{
  "target": { "kind": "map", "mapId": "M123" }
}
```

### 3. `rpgcobo_editor_map_get_context`

現在の編集対象と、次の編集・描画に必要な概要を返します。

戻り値:

```json
{
  "mapId": "M123",
  "assetId": null,
  "path": "/.x/map/M123",
  "revision": 42,
  "size": [128, 64, 128],
  "selection": {
    "min": [10, 0, 20],
    "max": [30, 64, 40]
  },
  "dirty": true,
  "undoable": true,
  "redoable": false,
  "camera": {
    "target": [64, 8, 64],
    "hpb": [0, 36, 0],
    "fovy": 32,
    "viewport": 15
  },
  "mapProperties": {
    "camwork": {},
    "renderSettingId": "pbr_fw",
    "backgroundType": "physical",
    "hasWeather": false
  },
  "limits": {
    "maxEditOperations": 512,
    "maxTouchedCells": 100000,
    "maxQueryCells": 1000000,
    "maxCaptureViews": 6
  }
}
```

カメラワーク、イベント、レンダー設定の完全なデータは `detail` オプションで取得します。概要取得時は大きな配列を返しません。

### 4. `rpgcobo_editor_map_query`

マップのブロック構成を読取ります。

入力:

```json
{
  "target": { "kind": "active" },
  "box": {
    "min": [0, 0, 0],
    "max": [32, 24, 32]
  },
  "detail": "summary",
  "filter": {
    "kinds": ["block", "freeBlock"],
    "typeIds": [2, 3, 30]
  }
}
```

`detail`:

- `summary`
  - 使用ブロック別セル数
  - 高さマップ
  - フリーブロック一覧
  - 地面、壁、水、光源の大まかな分布
- `rle`
  - X軸方向の連続同値ブロックをランレングス圧縮
  - AIによる既存構造の再構成やパッチ編集に使用
- `cells`
  - `{position, block}` の明示配列
  - 小領域の精密編集だけに使用

フリーブロックの結果にはUID、型、バリアント、寸法、現在位置、壁面アンカー、回転後のpush、境界、回転、状態を含めます。通常ブロックの `blockUsage` には参照、素材パーツ、回転別個数を含め、内部の16進bit表現を解釈しなくても素材を選べます。

### 5. `rpgcobo_editor_map_catalog`

利用可能な通常ブロック、フリーブロック、マップアセットを取得します。

入力:

```json
{
  "kind": "freeBlock",
  "query": "wood window",
  "limit": 20
}
```

各項目:

```json
{
  "ref": {
    "kind": "freeBlock",
    "typeId": 3,
    "variantId": 14
  },
  "name": {
    "ja": "木の窓",
    "en": "Wooden Window"
  },
  "class": "simple",
  "categories": ["exterior"],
  "bounds": [4, 4, 1],
  "resizable": false,
  "placement": "wall",
  "flags": ["solidFreeBlock"],
  "tags": ["window", "wood"],
  "usage": ["interior-wall", "exterior-wall"],
  "metadataStatus": "reviewed"
}
```

数値的に取得できる寸法、配置面、フラグ、可変寸法能力は実装から生成します。用途、材質、建築部位などの意味情報は `work/ai/map-catalog.json` に保存し、次回利用します。

`catalog` は寸法、配置面、カテゴリ、クラスなどのテキスト情報を返します。視覚比較が必要な場合は `rpgcobo_editor_map_catalog_preview` がblock、freeBlock、map assetの最大16点を同一条件でPNGコンタクトシート化します。

### 6. `rpgcobo_editor_map_catalog_refresh`

ライブの `blks`、`fblks`、map_vox定義、VoxelDataからカタログを再生成します。

入力:

```json
{
  "preserveAnnotations": true
}
```

戻り値には追加、削除、変更された参照と、エンジン由来の警告を含めます。リソース定義が変わった後に呼び出すことで、古いIDやメタデータの混在を検出します。

AIが推定したタグや用途を記録する場合は、同じツールの `annotations` 引数ではなく、別の明示的な `rpgcobo_editor_map_catalog_annotate` を使います。参照、寸法、フラグなどエンジン由来フィールドの上書きは禁止します。

### 7. `rpgcobo_editor_map_catalog_annotate`

カタログへ意味情報を追記します。

```json
{
  "ref": {
    "kind": "freeBlock",
    "typeId": 3,
    "variantId": 14
  },
  "annotations": {
    "tags": ["window", "wood"],
    "usage": ["interior-wall", "exterior-wall"],
    "notes": "2ブロック幅の壁に合わせる"
  },
  "source": "ai-inferred"
}
```

`engine` の寸法、配置面、フラグは変更できません。注釈は `work/ai/map-catalog.json` だけに保存され、プロジェクトのボクセルリソースやmap_vox定義を変更しません。

### 8. `rpgcobo_editor_map_edit`

マップ変更の中心APIです。複数operationを1回の呼び出しで検証し、1つのundo単位として適用します。

入力:

```json
{
  "target": { "kind": "active" },
  "expectedRevision": 42,
  "label": "村の中央広場を作成",
  "dryRun": false,
  "operations": [
    {
      "op": "fill",
      "box": {
        "min": [40, 8, 40],
        "max": [64, 9, 64]
      },
      "block": {
        "kind": "block",
        "typeId": 2,
        "variantId": 7
      },
      "mode": "replace"
    },
    {
      "op": "placeFreeBlock",
      "block": {
        "kind": "freeBlock",
        "typeId": 2,
        "variantId": 1,
        "state": 1
      },
      "position": [50, 9, 48],
      "rotation": 0
    }
  ]
}
```

operation:

| operation | 内容 |
|---|---|
| `set` | 複数セルへブロックを直接設定 |
| `fill` | 範囲を1種類のブロックで埋める |
| `clear` | 範囲を空気にする |
| `replace` | 範囲内で指定ブロック参照またはフリーブロック参照に一致するものだけを一括置換 |
| `copyRegion` | 範囲を同じマップ内の位置へコピー |
| `moveRegion` | 範囲を移動 |
| `placeFreeBlock` | フリーブロックを配置 |
| `updateFreeBlock` | UID指定で位置、回転、寸法、状態を変更。positionは既定でエンジン座標 |
| `deleteFreeBlock` | UID指定で削除 |
| `placeAsset` | マップアセットを位置、回転、反転設定で配置 |
| `resize` | マップをリサイズし、イベントと初期位置も同時に移動 |

共通ルール:

- 先に全operationを検証し、1件でもエラーなら何も変更しない。
- フリーブロックがマップと全く交差しない配置は拒否する。境界を跨ぐ配置は、ゲームで見える部分があるため許可する。
- `placeAsset` の空気セルは既定で既存地形を消さない。
- 空気も含めて置換する場合は `replaceAir: true` を明示する。
- フリーブロックUIDの再利用、重複配置、存在しないUIDを検出する。
- 操作順は配列の順序とする。
- 編集後にイベントとフリーブロックの関連位置を同期する。

`dryRun` は変更を適用せず、正規化済みoperation、推定変更セル数、生成されるUID、警告を返します。

`replace` の例:

```json
{
  "op": "replace",
  "box": {
    "min": [80, 0, 50],
    "max": [116, 24, 86]
  },
  "kind": "block",
  "from": { "kind": "block", "typeId": 3, "variantId": 22 },
  "to": { "kind": "block", "typeId": 3, "variantId": 46 }
}
```

`from` を省略すると、空気以外の通常ブロック、または範囲と交差する全フリーブロックが対象です。`to.kind` を `air` にすると削除です。フリーブロックの置換では位置、回転、可変寸法、状態を既定で保持し、旧参照の `push` から新参照の `push` へ置換して壁面アンカーを維持します。

成功時:

```json
{
  "revision": 43,
  "changeLabel": "村の中央広場を作成",
  "operationResults": [
    { "opIndex": 0, "changedCells": 576 },
    { "opIndex": 1, "createdFreeBlockUid": 1024 }
  ],
  "changedCells": 577,
  "createdFreeBlocks": 1,
  "warnings": []
}
```

### 9. `rpgcobo_editor_map_history`

入力:

```json
{
  "action": "undo",
  "expectedRevision": 43
}
```

`action` は `undo` または `redo` です。成功時は新しいリビジョンと、可能かどうかの状態を返します。

MCP編集1回を複数のundo操作に分割しません。

### 10. `rpgcobo_editor_map_select`

UI上の選択範囲を設定、取得、解除します。`box` を省略すると現在の選択を返します。

AIが自然言語の指定から領域を解釈した場合も、このAPIでユーザーに選択範囲を見せられます。実際の編集は `box` を明示するため、画面上の選択状態に依存しません。

### 11. `rpgcobo_editor_map_capture`

編集前後、室内外、各方位からマップを描画します。画面キャプチャではなく、MapEditorの3Dシーンを指定寸法で描画します。

入力:

```json
{
  "target": { "kind": "active" },
  "expectedRevision": 43,
  "cameras": [
    { "name": "game", "preset": "Field Map" },
    { "name": "north", "lookAt": [64, 4, 64], "offset": [0, 40, -48] },
    { "name": "top" }
  ],
  "box": {
    "min": [0, 0, 0],
    "max": [128, 64, 128]
  },
  "width": 640,
  "height": 360,
  "render": {
    "settingId": "pbr_mapedit",
    "sky": true,
    "weather": "linked",
    "grid": false,
    "gizmos": false
  }
}
```

カメラ:

- `game`: マップの `camwork` と同じ見え方
- `top`: 領域全体の上空正射影
- `front`, `back`, `left`, `right`, `threequarter`
- 明示カメラ: `lookAt`, `offset`, `fovy`

戻り値は先頭に画像manifest、後続にPNGを返します。manifestには対象リビジョン、カメラ、画像順序、実際の描画設定、見切れ警告を含めます。

デフォルトは1画像です。複数画像は最大6枚とし、リビジョンを付けることで編集後の旧画像との混同を防ぎます。プレビュー用のカメラや天候上書きは、元のMapEditor状態へ復元されます。

`expectedRevision` を省略した単独captureも可能ですが、直前に編集した成果を確認する場合は必ず指定します。

### 12. `rpgcobo_editor_map_asset_create`

指定範囲をマップアセットとして保存します。

```json
{
  "target": { "kind": "active" },
  "expectedRevision": 43,
  "box": {
    "min": [20, 0, 20],
    "max": [40, 16, 40]
  },
  "assetId": "auto",
  "name": { "ja": "村人の家", "en": "Villager House" },
  "groupId": 0,
  "tags": ["house", "village"]
}
```

通常編集のundoとは独立したリソース登録であるため、適用前にユーザー確認を要求します。既存assetIdの上書きは禁止します。

### 13. `rpgcobo_editor_map_validate`

マップを開かずにも実行できる検証APIです。

検出項目:

- 未定義のブロック型、バリアント
- マップと全く交差しない、完全に範囲外のフリーブロック
- 重複フリーブロック
- 可変寸法パラメータの範囲違反
- イベントから参照されるフリーブロックUIDの欠落
- マップデータとBlockWorldサイズの不一致
- `mapdata/<id>.bw` が読み込めない
- `MapCanvas` のメッシュ生成に失敗する可能性がある構成
- マップ境界、光源、水面、天空設定の不整合

戻り値:

```json
{
  "valid": false,
  "revision": 43,
  "errors": [],
  "warnings": [],
  "repairSuggestions": []
}
```

`rpgcobo_editor_map_repair` は、提案IDを指定した修復だけを適用します。現在は `removeDuplicateFreeBlocks` と `removeOutsideFreeBlocks` に対応し、適用結果はundoできます。

### 14. `rpgcobo_editor_map_save`

未保存の変更を保存し、任意で安全なバックアップを作成します。

```json
{
  "target": { "kind": "active" },
  "expectedRevision": 43,
  "backup": true
}
```

保存前に `rpgcobo_editor_map_validate` 相当を実行します。重大エラーがある場合は保存しません。

保存は一時ファイルへ書き、検証後に置換します。バックアップは `work/ai/map-backups/<mapId>/` に保存し、失敗した場合に復元できるよう、直前のBWとマップ設定を組にします。

## MCPエラー

MCP入力と状態エラーを区別します。

| code | 名称 | 例 |
|---|---|---|
| -32602 | INVALID_PARAMS | 座標形式、型、必須引数が不正 |
| -32001 | MAP_EDITOR_NOT_READY | マップエディター以外がアクティブ |
| -32002 | MAP_REVISION_CONFLICT | 編集途中にUIで変更された |
| -32003 | MAP_OPERATION_LIMIT | セル数やoperation数が上限を超えた |
| -32004 | MAP_RESOURCE_NOT_FOUND | ブロック、アセット、マップが存在しない |
| -32005 | MAP_VALIDATION_FAILED | 検証未通過、修復なしでは保存できない |
| -32006 | MAP_RENDER_FAILED | メッシュ生成または描画に失敗 |
| -32007 | MAP_EDITOR_BUSY | 別の変更系MCPツールが処理中 |

error.dataには `mapId`、`revision`、`operationIndex`、`field`、`expected`、`actual` を可能な範囲で含めます。成功に見える部分結果を返しません。

## メタデータキャッシュ

`work/ai/map-catalog.json` は次の情報を保持します。

```json
{
  "formatVersion": 1,
  "sourceRevision": "hash-of-map-vox-and-vox-resources",
  "entries": {
    "freeBlock/30/3": {
      "engine": {
        "class": "column",
        "categories": ["column"],
        "bounds": [2, 8, 2],
        "resizable": ["height"]
      },
      "annotations": {
        "names": {
          "ja": "石柱"
        },
        "tags": ["pillar", "stone", "ruins"],
        "usage": ["entrance", "colonnade"],
        "notes": "高さ4〜31"
      }
    }
  }
}
```

`engine` は常に実リソースから再生成されます。`annotations` は同じ参照が存在する限りrefresh時に保持します。削除された参照のannotationは古い値として別領域に退避し、誤って別リソースへ再利用しません。

## 編集・確認ループ

AIは次の順序で使います。

1. `get_context` で対象、寸法、リビジョン、選択、カメラを取得
2. `catalog` で使えるブロック、アセット、寸法を取得
3. `query` と `capture` で既存地形と見え方を確認
4. `edit` を `dryRun: true` で検証
5. `edit` を適用し、返却リビジョンを記録
6. `capture` をゲーム視点、俯瞰、必要な近接視点で取得
7. スクリーンショットから問題を特定し、同じ対象へ追加編集
8. `validate`
9. `save`

全ての `capture` と `edit` にリビジョンを付け、旧画像を新しい地形の確認結果として扱わないようにします。

## 品質基準

### 自動評価

`rpgcobo_editor_map_evaluate` は美的完成度の単一点ではなく、次のカテゴリを別々に評価します。

| カテゴリ | 判定内容 | 信頼度 |
|---|---|---|
| validation | 未定義参照、重複、範囲外、サイズ不一致 | 高 |
| routeTopology | 指定開始点から終了点までのボクセル連結、段差、高さ | 中・参考 |
| architecture | ドア、窓、階段、光源、建築部の数と配置寸法 | 中 |
| composition | 対象範囲の占有率、重心、高さ分布、建物密度 | 中 |
| collision | BlockWorldとFreeBlockを統合したコリジョン形状、露出面、形状別セル数 | 高・参考 |
| visibility | 画像の露出、暗部、白飛び、局所コントラスト | 中 |

画像指標は構図の美しさや参考画像との意味的類似度を判定しません。routeTopologyも、意図した道や階段がボクセル上で連続しているかを見る参考診断です。キャラ半径、ジャンプ力、イベント扉、移動ロジックは再現しないため、経路不通を保存失敗やゲームプレイ不可能とは解釈しません。総合スコアとreadyForSaveはvalidationと明示的なarchitecture要件だけで決め、routeTopologyと画像評価には影響させません。

collisionは `BlockColiderInterface.collectCollisions` を使い、ブロックとフリーブロックを実際の衝突形状として統合します。C++側の固定バッファを超えないよう1チャンク最大8×8×8に分割し、評価グリッドの配列上限も考慮して1評価最大98,304セルとします。入力ボックスが上限を超える場合は推測せずエラーにします。

推奨する評価契約:

```json
{
  "box": {"min":[80,0,44],"max":[118,30,86]},
  "criteria": {
    "minWindows": 8,
    "minDoors": 1,
    "minStairs": 1,
    "requireBuiltStructure": true,
    "routes": [
      {
        "from": [99,3,48],
        "to": [99,5,72],
        "maxStep": 2,
        "clearance": 2
      }
    ]
  },
  "cameras": [
    {"name":"game"},
    {"name":"front","lookAt":[99,8,66],"offset":[0,16,-28]}
  ]
}
```

各カテゴリは `score`、`status`、根拠となる実測値、失敗項目を返します。routeTopologyは `connected` / `disconnected`、画像評価は露出上の問題を返します。総合スコアは参考値であり、AIは必ず根拠と画像を併読します。

自動生成の評価で最低限確認する項目:

- ゲームのカメラから主要構造物が見える
- ドア、窓、階段、屋根が適切な向きと寸法で配置されている
- 建物への進入経路が連続している
- 壁や屋根の内部に不要な空洞がない
- 水面、植物、光源が意図しない干渉をしていない
- 暗いマップではゲーム視点でも必要な構造物が視認できる
- 既存地形を壊す編集は、指示に対応する範囲内である
- マップ境界外や未定義リソースを参照していない

可能な限り `summary` と画像を併用し、数だけで品質を判定しません。

## 実装フェーズ

### フェーズ1: 読取基盤

- `MCPServerMapTools.sk` のロード
- MapEditor対象の判定
- `get_context`
- `query(summary)`
- カタログのエンジン由来情報
- 指定カメラの1視点capture
- リビジョン管理

完了条件: 既存マップを変更せずに、寸法、使用ブロック、フリーブロック、ゲーム視点画像を取得できる。

### フェーズ2: 可逆な直接編集

- `edit` のfill/clear/set
- フリーブロック配置、移動、削除
- expectedRevisionとdryRun
- 1バッチ1undo
- undo/redo
- `validate` の基本項目

完了条件: 直接編集、undo、再captureが同じMapEditor上で連続して動作する。

### フェーズ3: 大規模構造

- resize
- copy/move region
- placeAsset
- asset create
- 新規マップ作成
- 複数視点capture
- カメラ、天候、レンダー一時上書き

完了条件: 建物相当のまとまりを既存マップから切り出し、別マップへ再利用できる。

### フェーズ4: 品質・復旧

- `work/ai/map-catalog.json`
- カタログ注釈とrefresh
- 共有配置ガイド
- save前検証と自動バックアップ
- 壊れたマップの読取、診断、限定修復

完了条件: 無効リソースが検出され、ユーザー確認なしに破壊的な修復が走らない。

## 既存実装との対応

| 設計項目 | 再利用する実装 |
|---|---|
| undo可能なブロック編集 | `BlockOperation` |
| フリーブロックの可変寸法 | `FreeBlock.hasWHD` と `reshape*` |
| リサイズ時のイベント移動 | `MapEditor.resizeMap` |
| アセット化 | `MapToolSel.registerToAsset` の保存経路 |
| ゲーム視点カメラ | `MapToolSel.camworks` と `RPGCameraworkMarker` |
| カメラ移動 | `MapCanvas.moveCameraData` |
| 上空画像 | `MapCanvas.captureMapShot` |
| PNG/MCP画像返却 | `MCPServerRenderTools` の画像content生成 |
| 確認を伴う永続変更 | `MCPServer.processChange` |

## 初期実装で公開しないもの

- 任意Sakana式の実行
- エンジン内部のビットパック済みブロックID
- 未圧縮のマップ全体ダンプ
- 選択状態だけを暗黙の編集対象にする操作
- バッチ途中の未保存状態
- 全ての検出エラーを無条件に修復するAPI
- 複数マップを同時に開いたまま曖昧に更新するAPI
