```mermaid
flowchart LR
    Root[ChatGPT × Redmine MCP連携] --> A(1. 目的と構成)
    Root --> B(2. 必須コンポーネント)
    Root --> C(3. 構築と検証手順)
    Root --> D(4. 障害調査と切り分け)
    Root --> E(5. セキュリティと運用設計)

    %% 1. 目的と構成
    A --> A1(自然言語でのチケット・Wiki操作)
    A --> A2(外向きTunnel利用 / インバウンド不要)
    A --> A3(経路: ChatGPT -> Tunnel -> MCP -> Redmine)

    %% 2. 必須コンポーネント
    B --> B1(ChatGPT: Business版等 / Dev Mode)
    B --> B2(Redmine: REST API有効 / APIキー)
    B --> B3(Tunnel: 関連付け済ID / Runtime Key)

    %% 3. 構築と検証手順
    C --> C1(Step 1: Redmine API直結確認)
    C --> C2(Step 2: Tunnel/MCP起動と /readyz 確認)
    C --> C3(Step 3: 一意な名前で新規アプリ作成・スキャン)
    C --> C4(Step 4: Draft状態での読み取りテスト)
    C --> C5(Step 5: 書き込み用アプリの分離作成)

    %% 4. 障害調査と切り分け
    D --> D1(事象: ローカル90ツール / ChatGPT側0件)
    D --> D2(原因: Ready未達 / 権限不足 / ツール固定仕様)
    D --> D3(原則: 下位層から確認 / 旧アプリ使い回しNG)

    %% 5. セキュリティと運用設計
    E --> E1(Business版は設定変更時にアプリ再作成が必須)
    E --> E2(APIキー共通化による権限リスクの考慮)
    E --> E3(ALLOW / DENYパターンによる操作公開制限)

    %% 見栄えを少し整えるためのスタイル
    classDef root fill:#2563eb,stroke:#1d4ed8,color:#fff,font-weight:bold,rx:10,ry:10;
    classDef section fill:#f3f4f6,stroke:#9ca3af,color:#1f2937,font-weight:bold,rx:5,ry:5;
    classDef item fill:#ffffff,stroke:#d1d5db,color:#374151,rx:5,ry:5;
    
    class Root root;
    class A,B,C,D,E section;
    class A1,A2,A3,B1,B2,B3,C1,C2,C3,C4,C5,D1,D2,D3,E1,E2,E3 item;
```