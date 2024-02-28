[RFC1459 日本語訳](https://pentan.info/doc/rfc/j1459.html)

[RFC1459 日本語訳](https://jbpe.tripod.com/rfcj/rfc1459.j.sjis.txt)

[RFC1459 日本語訳](https://solareenlo.com/rfc1459/)

[RFC 2810 - Internet Relay Chat: Architecture 日本語訳](https://tex2e.github.io/rfc-translater/html/rfc2810.html)

[RFC2810 日本語訳](https://solareenlo.com/rfc2810/)

[RFC 2811 - Internet Relay Chat: Channel Management 日本語訳](https://tex2e.github.io/rfc-translater/html/rfc2811.html)

[RFC2811 日本語訳](https://solareenlo.com/rfc2811/)

[RFC 2812 - Internet Relay Chat: Client Protocol 日本語訳](https://tex2e.github.io/rfc-translater/html/rfc2812.html)

[RFC2812 日本語訳](https://solareenlo.com/rfc2812/)

[RFC 2813 - Internet Relay Chat: Server Protocol 日本語訳](https://tex2e.github.io/rfc-translater/html/rfc2813.html)

[RFC2813 日本語訳](https://solareenlo.com/rfc2813/)

[IRCの概要から簡易クライアント作成(Python3)まで](https://qiita.com/takesyhi/items/cfde655f5769286a770a)

[RFC から読めない IRC](https://yoshino.tripod.com/73th/data/irccode.htm)


[irc v3の公式っぽいやつ](https://ircv3.net/)

[Modern IRC Client Protocol](https://modern.ircdocs.horse/#pass-message)

[cap](https://hackage.haskell.org/package/irc-core-2.12/docs/Irc-Message.html#t:CapCmd)
→irc v3の実装において使われるコマンドっぽい

form GPT3
> IRCv3のCAPコマンドは、クライアントとサーバー間で新機能を後方互換性を保ちつつ交渉するために使用されます。これにより、プロトコルの深い部分でどのように動作するかを変更する新機能も、古いクライアント/サーバーとの互換性を損なうことなく導入できます。CAPコマンドは、クライアントが接続時にサーバーとの間で有効にしたい機能をリクエストするために使用され、サーバーはこれらのリクエストに応答して機能を有効または無効にします。古いサーバーでも、CAPコマンドがサポートされていない場合は、機能交渉がスキップされ、標準の登録プロセスが進行します。これにより、新旧のクライアントとサーバーがスムーズに共存できるようになっています（[IRCv3](https://ircv3.net/specs/extensions/capability-negotiation.html)）。