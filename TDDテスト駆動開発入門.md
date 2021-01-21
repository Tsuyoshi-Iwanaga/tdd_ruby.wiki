# TDDテスト駆動開発入門
https://www.amazon.co.jp//dp/B00VFQ7WCM

## テスト駆動開発(Test Driven Development)

### 価値

* インクリメンタルな設計を促す
* チームに良いリズムを生む
* 開発に自信と信頼をもたらす

### 原則

* 実装する前にテストを作る
* 問題を放置せず少しずつ前進する
* 大事なのは完璧さよりも自信が持てること

## TDDの流れ

### Red

失敗するコードを書く(機能の追加、条件の追加、バグの再現)

### Green

テストが成功する最小限のコードを書く

### Refactor

動作を保ったまま設計を洗練させる

## ボウリングの得点計算プログラムの仕様

* 10フレーム、それぞれ2投ずつ投げる
* ストライクは直後の2投球の得点がボーナス点で入る
* スペアは直後の1投球の得点がボーナス点として入る

## テスト1 : テストとクラスの作成

まずテストを書く

```shell
touch bowling_game_test.rb
```

```ruby
require 'minitest/autorun'
require_relative 'bowling_game'

class BowlingGameTest < Minitest::Unit::TestCase
  def test_all_gutter_game
    game = BowlingGame.new
  end
end
```

実行 ⇨ BowlingGameというクラスを作ってないのでエラーになる

```shell
touch bowling_game.rb
```

```ruby
class BowlingGame
end
```

実行 ⇨ 無事成功してGreen

## テスト2 : 全てがガターになる場合のテスト

```ruby
class BowlingGameTest < Minitest::Unit::TestCase
  def test_all_gutter_game
    game = BowlingGame.new
    20.times do
      game.recode_shot(0)
    end
    assert_equal 0, game.score
  end
end
```

実行すると当然recode_shotメソッドとscoreメソッドがないのでエラー
よってまずはロジックを書かずにメソッドを追記する
また、テストを通すためにscoreメソッドは最低限0を返すように実装する

```ruby
class BowlingGame
  def recode_shot(pins)
  end

  def score
    0
  end
end
```