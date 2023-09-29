Linux で MirakTest を使用すると、画面が緑色になることがあります。

[![Image from Gyazo](https://i.gyazo.com/953f7d24bd09c943a94381c53d8c6533.png)](https://gyazo.com/953f7d24bd09c943a94381c53d8c6533)

これは libVLC の mpeg2video 用のハードウェア支援が壊れているためで、映像を再生するためには MirakTest に何かしらの方法で mpeg2video 用のハードウェア支援を無効化した libVLC を読み込ませる必要があります。<br>
方法は主に2つあります。

1. ハードウェア支援が無効な libVLC を導入する<br>
  どこからかハードウェア支援が無効な設定でビルドされた libVLC を導入します。システムワイドに影響が出ます。
1. vlc-miraktest をビルドし参照する<br>
  お手元の環境で vlc-miraktest をビルドしてそれを参照する方法です。字幕が出るようになり、システムワイドな影響も出ませんが、面倒です。<br>
  参考ページ<br>
    - [Linux で MirakTest 向け libVLC をビルドしようとした - rokoucha | scrapbox.io](https://scrapbox.io/rokoucha/Linux_%E3%81%A7_MirakTest_%E5%90%91%E3%81%91_libVLC_%E3%82%92%E3%83%93%E3%83%AB%E3%83%89%E3%81%97%E3%82%88%E3%81%86%E3%81%A8%E3%81%97%E3%81%9F)<br>
    - [feat: Linux build vivid-lapin/vlc-miraktest#4](https://github.com/vivid-lapin/vlc-miraktest/pull/4)