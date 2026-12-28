# LifeGAME04

A Java Swing learning project about Conway’s Game of Life. Draw a pattern on a 32 × 32 grid and watch all cells update together.

Java Swing でライフゲームを実装した学習記録です。32 × 32 の盤面に模様を描き、世代ごとの変化を観察できます。

![Three live cells alternate between a horizontal and a vertical line](blinker-flow.svg)

*Illustrative 5 × 5 crop of the board / 盤面の一部を5 × 5で示した説明図です。*

## Run from source / ソースから起動

Use a JDK and a graphical desktop. From the repository root, compile [LifeGameMain.java](LifeGameMain.java) into a fresh directory and run only that output.

JDK とデスクトップ環境が必要です。リポジトリ直下で新しい出力先にコンパイルし、そこに生成したクラスだけを実行します。

```sh
mkdir demo-classes
javac -encoding UTF-8 -d demo-classes LifeGameMain.java
java -cp demo-classes LifeGameMain
```

## Try a blinker / 3セルの振動を試す

1. While stopped, press **Clear**. 停止中に **Clear** で盤面を空にします。
2. Click three adjacent cells in a horizontal line near the center. Each click toggles a cell. 中央付近で横に連続した3マスをクリックします。もう一度押すと元に戻ります。
3. Press **Exec** and watch the line turn vertical, then horizontal again. **Stop** pauses the updates. **Exec** で開始すると、約1秒ごとに縦と横が入れ替わります。**Stop** で停止します。

**New** randomizes the board with a 30% chance of life per cell. **New** は各マスを30%の確率で生きた状態にします。

### Why it flips / 変化の仕組み

Of the eight neighbors, three live ones make a cell live. Two preserve its current state. All other counts make it dead. The center survives while the cells above and below it are born.

周囲8マスのうち、生きたセルが3個なら次の世代で生存、2個なら現状を維持し、それ以外なら死滅します。横一列の中央は生き残り、その上下に新しいセルが生まれます。

## Verification / 確認範囲

The diagram follows the source logic. Compilation and Swing behavior on current JDKs remain unverified.

図はソースの処理をもとに作成しました。現行 JDK でのコンパイルと Swing 画面の動作は未確認です。
