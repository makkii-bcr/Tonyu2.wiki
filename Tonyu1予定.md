Tonyu1でやりたいこと

* YellowMusicPlayerとスーパープロセッサをTonyu1に公式に適用して頂く
  * [YellowMusicPlayer](http://www.tonyu.jp/project/pages/viewProject.cgi?mainkey=667&)
  * [スーパープロセッサ](http://www.tonyu.jp/project/pages/viewProject.cgi?mainkey=277&)
  * YellowMusicPlayerの導入経緯
    * 以下の不具合が解消できる
      * 標準Midiplayer2.exeは起動するとTonyu1ウィンドウが非アクティブになる
        * 非アクティブのままスペースキーを押すとMidiplayer2が操作を受け付けてしまい、エラーウィンドウが表示される
        * Midiを再生したことがあると、スペースキーやカーソルキー操作によってMidiplayer2が操作を受け付けてしまい、意図しないタイミングでMidiが再生される場合がある
      * 標準Midiplayer2.exeをTonyu1未起動時に手動で起動すると、次回Tonyu1起動時に同時起動するがすぐ終了する。結果Midiが鳴らなくなる
    * 以下のメリットがある
      * Midi再生待ち時間の短縮
      * Ogg Vorbisが再生可能になる
      * その他拡張機能が使える
  * YellowMusicPlayerではOgg Vorbisが使えるが、Tonyu1で正式に対応していないため以下の現象が起きる
    * ランタイム作成時にoggファイルがランタイム側にコピーされない
    * 現象を直すにはTonyu1の修正が必要なためhoge1e3さんへお願いする
