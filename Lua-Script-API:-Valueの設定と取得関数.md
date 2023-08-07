# 一般的なゲッター(?)
## getProperty(variable:String)
`PlayState`の名前から現在の変数を返す。

`PlayState`やLuaスプライト内のオブジェクトから変数を取得することもできる。

例：現在の体力を取得したい場合は、`getProperty('health')`を使用する。

例2: ボーイフレンドの現在のキャラクターを取得したい場合は、`getProperty('boyfriend.curCharacter')`を使用する。

## getPropertyFromGroup(obj:String, index:Int, variable:Dynamic)
`PlayState`の配列/グループから変数を取得する。

* `obj` - グループ/配列変数
* `index` - メンバー ID
* `variable` - 値を取得する変数

例: 次のイベントノートの演奏時間を取得するには、`getPropertyFromGroup('eventNotes', 0, 0)` を使用する。

例2: 次の``unspawnNotes``の `noteData` を取得するには、`getPropertyFromGroup('unspawnNotes', 0, 'noteData')` を使用します。

## getPropertyFromClass(classVar:String, variable:String)
`getProperty`と似た働きをするが、`PlayState`以外のClass内の変数にアクセスするために使用できる。

例: 最後のフレームからの経過時間（ミリ秒）を取得するには、`getPropertyFromClass('flixel.FlxG', 'elapsed').`を使用します。

***

# 一般的なセッター
## setProperty(variable:String, value:Dynamic)
`getProperty`と同じように動作するが、変数に新しい値を設定する。

また、変数の新しい値を返します。

例: プレイヤーの現在の体力を100%に設定するには、`setProperty('health', 2)` を使用します。

## setPropertyFromGroup(obj:String, index:Int, variable:Dynamic, value:Dynamic)
`PlayState`の配列/グループから変数に新しい値を設定する。

* `obj` - グループ/配列変数
* `index` - メンバー ID
* `variable` - 値を取得する変数。
* `value` - 設定する新しい値。
## setPropertyFromClass(classVar:String, variable:String, value:Dynamic)
`setProperty`と似たような働きをするが、`PlayState`以外のクラス内の変数にアクセスするために使用することができる。

例: マウスを見えるようにするには、`getPropertyFromClass('FlxG', 'mouse.visible', true)`を使用します。