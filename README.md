# nro-45m-system-renewal-2027

国立天文台 野辺山宇宙電波観測所の 45m 鏡の計算機システムの更新の検討です。2027年に始めた検討の経緯と判断を置きます。公開の情報だけを置きます。文脈基盤のハブ [nro-context](https://github.com/nobeyama-radio-observatory/nro-context) の目録に載ります（ハブの判断記録 0014）。

## 何を検討するか

利用者に次のものを提供するための、ハードウェアと外部サービスの構成を検討します。

1. 観測計画の立案
2. 観測提案の提出
3. 観測指示書の作成
4. 観測
5. データの取得

最初は幅広い可能性を比べ、方針が固まったら、それに沿って実装し、運用に移ります。

## 名前の 2027

検討を始めた年です。更新の目標の年度ではありません。目標の年度は、予算などが決まっていないため、まだ定まっていません。次の更新の検討は、別のリポジトリ（`nro-45m-system-renewal-20XX`）で行い、このリポジトリは archive して残します。

## このリポジトリの役割

| 置くもの | 置き場所 |
|---|---|
| 検討の経緯と判断（要求、比較、評価の軸、見送った案） | このリポジトリ |
| 実装のコード | 製品リポジトリ（段 1 と段 3 は [Lettuce](https://github.com/nobeyama-radio-observatory/Lettuce)。ほかは実装が始まったら作る） |
| 部品のあいだの契約（観測指示書の形式、データの形式、API） | [nro45-interfaces](https://github.com/nobeyama-radio-observatory/nro45-interfaces) |
| 更新後のシステムの台帳と運用 | 運用リポジトリ（[nro-45m-control](https://github.com/nobeyama-radio-observatory/nro-45m-control)、[nro-user-tools](https://github.com/nobeyama-radio-observatory/nro-user-tools)、[nro-data](https://github.com/nobeyama-radio-observatory/nro-data)） |

## 書くこと、書かないこと

進め方の決まりの正本は、ハブの [CONTRIBUTING.md](https://github.com/nobeyama-radio-observatory/nro-context/blob/main/CONTRIBUTING.md) と[公開方針](https://github.com/nobeyama-radio-observatory/nro-context/blob/main/policy/disclosure.md)です。このリポジトリでは、それに加えて次を守ります。

- **書く：** 要求、利用者の流れ、選択肢の比較、評価の軸、判断とその根拠、見送った案。
- **書かない：** 具体的な業者、メーカー、製品名、金額。一般的な構成とサービスの種類だけを書きます（例：「仮想化の基盤」「認証の外部サービス」「オブジェクトストレージ」）。
- **書かない：** 既存と新しいシステムの接続先、アカウント、ネットワークの構成の詳細、認証情報。一段抽象化した記述だけを書きます（例：「制御系は所内のネットワークの内側に閉じる」）。

外に出せない情報は、非公開の置き場所に置き、ここからは所在だけを引用します。

| 情報 | 置き場所 |
|---|---|
| 既存と新しいシステムの構成、接続の情報、ネットワークの構成 | GitHub の非公開リポジトリ |
| 費用、見積、業者やメーカーとのやり取り、契約 | 所内の OneDrive |

引用した非公開の資料は、[non-public.md](non-public.md) に一覧にします。

## 構成

| 場所 | 中身 |
|---|---|
| [docs/scope.md](docs/scope.md) | 検討の範囲：利用者の流れの5段と、いまの部品、担い手、期限 |
| [docs/file-intake.md](docs/file-intake.md) | 論点：観測所へのファイルの受け取り（観測提案と観測指示書） |
| [docs/interview-questions.md](docs/interview-questions.md) | 範囲を確定するための、計算機グループへの聞き取りの問いの案 |
| [interviews/](interviews/README.md) | 検討の範囲と進め方の聞き取りの記録 |
| [decisions/](decisions/README.md) | この検討の中の判断記録 |
| [non-public.md](non-public.md) | 引用した非公開の資料の一覧（資料名と置き場所の種類だけ） |

章立て（要求、利用者の流れ、選択肢の比較など）は、検討を進めながら足します。

## 利用許諾

- コード：BSD 3-Clause License（[LICENSE](LICENSE)）
- 文書：クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0、[LICENSE-docs](LICENSE-docs)）
