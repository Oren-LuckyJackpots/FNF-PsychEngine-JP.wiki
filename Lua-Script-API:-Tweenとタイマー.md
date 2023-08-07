# Strum/RecepterのTween関数
## noteTweenX(tag:String, note:Int, value:Dynamic, duration:Float, ease:String)
Recepterの`X`位置をTweenする

* `tag` - Tweenが終了したら、`onTweenCompleted(tag)`のコールバックを行う。
* `note` - 相手のノートはそれぞれ 0, 1, 2, 3 です。プレイヤーのノートはそれぞれ4、5、6、7です。
* `value` - Tween終了時の目標値。
* `duration` - Tweenが終了するまでの時間です。
* `ease` - 使用するTweenメソッド、例: `linear`, `circInOut`. このページの最初の行にあるノートのリンクを確認してください。
## noteTweenY(tag:String, note:Int, value:Dynamic, duration:Float, ease:String)
RecepterのY位置をTweenする

## noteTweenAngle(tag:String, note:Int, value:Dynamic, duration:Float, ease:String)
Recepterの角度に関するTweenを行う

## noteTweenAlpha(tag:String, note:Int, value:Dynamic, duration:Float, ease:String)
Recepterのアルファ値に対してTweenを行う

`noteTweenX`と全く同じように動作します。