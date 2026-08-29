# openapi2ts-cli

OpenAPI 3.0 の仕様書(JSON / YAML)から、**TypeScriptの型定義**と**fetchベースのAPIクライアントコード**を自動生成するCLIツールです。

REST APIと連携する開発のたびに「型を手で書く」「APIクライアント関数を1本1本書く」といった定型作業を、コマンド1つで済ませます。

> このリポジトリは製品の紹介ページです。ソースコードは含まれていません。ソースコードは購入者向けに個別配布されます。

## 特徴

- OpenAPI 3.0 の `components.schemas` から TypeScript の `interface` / `type` を自動生成
  - `$ref`、`allOf`(交差型)、`oneOf` / `anyOf`(合併型)、`enum`、`nullable`、`additionalProperties` に対応
- 各エンドポイント(`paths`)ごとに、型付きの `fetch` ラッパー関数を自動生成
  - パスパラメータ、クエリパラメータ、リクエストボディを引数として型付け
  - レスポンスの `200`/`201` スキーマから戻り値の型を推論
- 外部ランタイム依存なし(生成コードは標準の `fetch` のみを使用)
- JSON / YAML どちらの仕様書にも対応
- `--base-url` でベースURLを上書き可能

## 使い方(購入後)

```bash
node bin/cli.js generate <OpenAPI仕様書のパス> --out <出力ディレクトリ> [--base-url <URL>]
```

実行すると、指定した出力ディレクトリに以下の2ファイルが生成されます。

- `types.ts` — スキーマから生成された型定義
- `client.ts` — 各エンドポイントに対応するAPIクライアント関数

### 生成されたクライアントの使用例

```ts
import { listPets, createPet } from "./generated/client";

const pets = await listPets({ status: "available" });
const newPet = await createPet({ name: "Pochi", species: "dog" });
```

## 制限事項

- ローカル参照(`#/components/schemas/...`)のみ対応。外部ファイル参照(`$ref: './other.yaml#/...'`)は非対応です。
- `application/json` 以外のコンテンツタイプ(`multipart/form-data` など)は現バージョンでは型生成の対象外です。
- 認証ヘッダ(APIキー・Bearerトークンなど)は生成コードの `init` 引数(`RequestInit`)経由で手動指定してください。

## 購入

📦 **購入はこちら:** https://meteor01.gumroad.com/l/erogi

## ライセンス

個人・チームでの商用利用が可能な買い切りライセンスです。再配布・転売は禁止です。

## お問い合わせ・不具合報告

このリポジトリの Issues でお気軽にご連絡ください。
