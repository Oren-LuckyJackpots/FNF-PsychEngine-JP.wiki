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

* [プレキャッシュ関数](https://github.com/Shun-Yukkuri/FNF-PsychEngine-JP/wiki/Lua-Script-API:-プレキャッシュ関数)
# スクリプト例
### 重要

[全てのコールバックを説明したテンプレートスクリプト](https://github.com/ShadowMario/FNF-PsychEngine/blob/main/docs/TemplateScript.lua)

上のドキュメントはソースコードの`example_mods/modTemplate.zip`にもあるよ
### カットシーン例
[カットシーン/ダイアログの例(Bopeebo(ストーリーモード)のカットシーンとダイアログが含まれてます)](https://drive.google.com/file/d/1o6B9Vq00a8Jo8-PtSqSo6_3PSbT5HhXg/view?usp=share_link)

[ダイアログスクリプトのD&D(data/[曲フォルダ]/に入れてね)](https://drive.google.com/file/d/15SMMmz5xpNompGne6S7GgEjfqEOu48xx/view?usp=sharing)
### ノートの種類とイベント
[カスタムイベント例: 対戦相手のフェード](https://drive.google.com/file/d/1ysrKh-C7u9hb-uF2HUDs2fo8ch1QszPe/view?usp=sharing)

[カスタムノートtxtファイルの例(custom_notetypes/Orange Note.txtとしてください)](https://pastebin.com/raw/Uh3gs2db)
### ステージ
[カスタムステージ例: ベースゲームのステージをLuaで再現](https://drive.google.com/file/d/1BRfDxMsImUYedF4wTRn0Y3HYU_hv7zrF/view?usp=share_link)
### その他
[Tween例: プレイヤーが自分のターンで大きくなる](https://pastebin.com/raw/qtNwJ3vu)

[スプライトアニメーション例: 頭を叩くだけのDadの後ろにいるDadのクローン](https://pastebin.com/raw/QcB5zXYx)

[setPropertyFromClassの使い方: ゲームオーバーの修正](https://pastebin.com/raw/0bGRzRzA)