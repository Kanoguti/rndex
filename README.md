# rndex
HSP3言語用の疑似乱数(Xorshift)生成モジュール

# リファレンス

## randomizeex

```
randomizeex p1
p1:乱数のシード値。0だと現在の時刻に設定。
```

乱数のシード値を設定します。引数`p1`を0または省略すると、シード値は現在の時刻に設定されます。rndex.hspを`#include`した時点で自動的にこの命令を引数を省略して実行されます。

## rndex

```
value=rndex(p1)
p1:乱数の最大値(int型)。必ず0以上の値を入力すること。
value:取得した乱数の値(int型)。
```

0以上`p1`未満の範囲の疑似乱数を整数で取得します。

## rndexf

```
value=rndexf(p1)
p1:乱数の最大値(double型)。必ず0以上の値を入力すること。
value:取得した乱数の値(double型)。
```

0以上`p1`未満の範囲の疑似乱数を小数で取得します。この命令はおまけです。

# 作者
Kanoguti

# ライセンス
Unlicense