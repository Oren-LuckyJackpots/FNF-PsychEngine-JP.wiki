# Visual Studio Code 拡張機能
関数を覚える必要がないので、LUAでのコーディングが超簡単になります。

[Funkin Script API](https://marketplace.visualstudio.com/items?itemName=Paidyy.funkin-script-autocomplete)

DotZZのLua Script APIを使用してHeld_der_Zeit氏によって作成されました。

# スクリプトの実行
実行できるLuaスクリプトは6種類あります

* ステージの.jsonファイルと同じ名前で、`mods/stages/`の中にあります。

* ノートタイプスクリプトは、そのノートタイプがチャートで使用されている場合にのみ実行されます。

* イベントスクリプト: そのイベントがチャートで使用されている場合にのみ実行されます。

* 曲のみのスクリプトは曲のdataフォルダ内に保存してください。難易度やステージ、その他に関係なく、特定の曲でのみ実行されます。

* キャラクタースクリプトは、指定されたキャラクターが現在の曲で使用されている場合にのみ実行されます。変数`dadName`、`boyfriendName`、`gfName`を使って、現在使用されているキャラクターの名前をチェックできます。(例えば、`dadName=='pico'`の場合）。

* グローバルスクリプトは`mods/scripts/`に保存してください。
# MODフォルダテンプレート
* [Mod テンプレートダウンロード](https://github.com/Shun-Yukkuri/FNF-PsychEngine-JP/raw/Stable/docs/modTemplate.zip)
# APIドキュメント
* [変数](https://github.com/Shun-Yukkuri/FNF-PsychEngine-JP/wiki/Lua-Script-API:-変数)

* [一般関数](https://github.com/Shun-Yukkuri/FNF-PsychEngine-JP/wiki/Lua-Script-API:-一般関数)

* [Tweenとタイマー](https://github.com/Shun-Yukkuri/FNF-PsychEngine-JP/wiki/Lua-Script-API:-Tweenとタイマー)

* [Valueの設定と取得関数](https://github.com/Shun-Yukkuri/FNF-PsychEngine-JP/wiki/Lua-Script-API:-Valueの設定と取得関数)

* [ダイアログとカットシーン用関数](https://github.com/Shun-Yukkuri/FNF-PsychEngine-JP/wiki/Lua-Script-API:-ダイアログとカットシーン用関数)

* [カスタムスプライトとオブジェクト](https://github.com/Shun-Yukkuri/FNF-PsychEngine-JP/wiki/Lua-Script-API:-カスタムスプライトとオブジェクト)

* [プレキャッシュ機能](https://github.com/Shun-Yukkuri/FNF-PsychEngine-JP/wiki/Lua-Script-API:-プレキャッシュ機能)