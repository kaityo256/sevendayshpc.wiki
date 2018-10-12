SC07におけるGordon Bell PrizeのWinnerはLivermore Teamの625億粒子の分子動力学計算であった。

* プレスリリース
https://www.llnl.gov/news/innovative-computing-technique-facilitates-unprecedented-simulation-and-earns-livermore-team

* 論文
Extending Stability Beyond CPU Millennium
A Micron-Scale Atomistic Simulation of Kelvin-Helmholtz Instability
https://www.llnl.gov/sites/default/files/field/file/gordon_bell_journal.pdf

ちなみに著者の一人「Jim Glosli」が、仲間から「MPI Guy」と呼ばれている並列化のプロだった。

詳細は論文を読んでほしいが、論文のキモは並列化ではなく、エラー訂正にある。

 BlueGene/LのL1のParityエラーの回避モードは二つ。 一つはWrite-through modeで、L1をL3やメインメモリに書き込むことで 汚染されていないデータと比較し、修正する方法。アプリケーション側は何もしなくて良いが、 パフォーマンスが落ちる。 もう一つは例外を飛ばす方法。これをアプリケーションがキャッチして適切な対応を取る。 Livermore teamがやったのはこれ。基本的には座標と運動量のバックアップをメモリにコピーして置いて、 例外を検知したら全ノードでバックアップした地点からやりなおす。 まぁ、素直な実装で、同じシステムを使うなら僕もそうすると思う。 システム任せの場合は20%程度性能が下がったが、メモリ上でのチェックポイントリスタートでは オーバーヘッドは1%以下になったとのこと。

# メモリのパリティエラー

https://pc.watch.impress.co.jp/docs/news/event/443999.html

我々の住む地球には日々宇宙線が飛んできている。ほとんどは上空で大気に弾かれるが、一部はそのまま地表まで飛んでくる。
宇宙線はそのほとんどが陽子で、

