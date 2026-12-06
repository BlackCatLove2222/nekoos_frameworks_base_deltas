# nekoos_frameworks_base_deltas

frameworks/base 内に含まれるため独立プロジェクトとして切り出せない、
nekoOS 2.0 の変更分を、ツリー内パス構造のまま収録したリポジトリです。

- `frameworks/base/packages/SettingsProvider`
  既定値シード：アクセントカラー #F77CA9、アイコン形状 Meow などを
  初期 DB 作成時に投入する DatabaseHelper / defaults.xml の変更を含みます。
- `frameworks/base/packages/overlays/FontNekoBarlowOverlay`
  Barlow フォントを使う nekoOS 用フォントオーバーレイです。
  Barlow は SIL Open Font License 1.1 のオープンソースフォントです。

適用方法は nekoos_manifest リポジトリ（local manifest の copyfile で
主要ファイルを配置します）を参照してください。

ベースは LineageOS / AOSP (frameworks/base) です。
上流のライセンス表記を継承します。
