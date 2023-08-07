## startDialogue(dialogueFile:String, song:String = null)
`mods/data/[曲名]/`内のファイルを読み込んでダイアログを開始します。

* `dialogueFile` - 読み込む.TXTファイルです。
* `song` - ダイアログ中のBGMのためのオプション値です。
例: mods/data/bopeebo/dialogue.txtにポーズメニューの曲(Breakfast)を読み込む場合、次のようにします`startDialogue('bopeebo/dialogue', 'breakfast')`

注：ダイアログが終了すると、`startCountdown()`を呼び出します。

注2: `onNextDialogue(line)`コールバックは、渡されたダイアログ行ごとに呼び出されます。

## startVideo(videoFile:String)
カットシーンを開始する

mods/videos/ の中にある必要があります。

例: `mods/videos/ughCutscene.mp4` を再生したい場合、 `startVideo('ughCutscene')` を使う必要があります。

## startCountdown()
歌の前のカットシーンのためにカウントダウンを強制的に停止した場合、手動でカウントダウンを開始します。

## endSong()
歌の後のカットシーンなどで強制的に曲を終了させた場合、手動で曲を終了させる。