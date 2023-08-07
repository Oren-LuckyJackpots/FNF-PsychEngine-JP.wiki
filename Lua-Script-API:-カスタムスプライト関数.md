# Luaスプライトの作成/追加/削除
## makeLuaSprite(tag:String, image:String, x:Float, y:Float)
アニメーションなしのLuaスプライトを、`tag`タグを使って生成します。

他のLuaスプライトが既にこのタグを使用している場合、そのスプライトは削除されます。

## makeAnimatedLuaSprite(tag:String, image:String, x:Float, y:Float)
アニメーションに対応したLuaスプライトを生成します。`tag`タグ、`image.png`、XML `image.xml`を使用し、`x`, `y`の位置に生成されます。

他のLuaスプライトが既に`tag`タグを使用している場合、そのスプライトは削除されます。

## addLuaSprite(tag:String, front:Bool = false)
指定したタグを持つLuaスプライトを、文字の前か後ろに追加します。

## removeLuaSprite(tag:String, destroy:Bool = true)
指定したタグ番号のLuaスプライトを削除します。

`tag` - Lua スプライトのタグ

`destroy` - スプライトを使用しない場合に指定します。デフォルト値は`true`です（後でスプライトを追加し直したい場合は`false`に設定します）。