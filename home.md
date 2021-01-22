## TDDテスト駆動開発入門

https://www.amazon.co.jp//dp/B00VFQ7WCM

## 第一章

### TDD(Test Driven Development)とは

#### 価値

* インクリメンタルな設計を促す
* チームに良いリズムを生む
* 開発に自信と信頼をもたらす

#### 原則

* 実装する前にテストを作る
* 問題を放置せず少しずつ前進する
* 大事なのは完璧さよりも自信が持てること

### TDDの流れ

#### Red

失敗するコードを書く(機能の追加、条件の追加、バグの再現)

#### Green

テストが成功する最小限のコードを書く

#### Refactor

動作を保ったまま設計を洗練させる

### 今回の課題、ボウリングの得点計算プログラムの仕様

* 10フレーム、それぞれ2投ずつ投げる
* ストライクは直後の2投球の得点がボーナス点で入る
* スペアは直後の1投球の得点がボーナス点として入る

### テスト1: テストとクラスの作成

まずテストのファイルを作成して最低限必要な記述を書く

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

### テスト2 : 全てがガターになる場合のテスト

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

## 第二章

### YAGNI(You ain't gonna need it)

機能は実際に必要になるまで実装しないほうがよい

* あとで必要になるだろうと思って予測で作ったものの90%は無駄になる
* 予測できない事態に伴う変更に対しては設計を単純化することで対処ができるが、今必要な機能以上のものを追加すると設計が複雑になってしまう
* 今必要がない機能を追加すると、実装に使った時間、他の人がそれを読んで理解する時間、ソースや仕様書に閉める領域など全てが無駄になってしまう
* コードを素早く実装し、バグを減らすために最適な方法は「あまりコードを書かないこと」である

### テスト3 全てが1本だけ倒した場合のテスト

※ここからは追記したり修正したメソッドのみ記載

全ての投球で1本だけ倒した時のテストを書く

```ruby
class BowlingGameTest < MiniTest::Unit::TestCase
  def test_all_gutter_game
    game = BowlingGame.new
    20.times do
      game.record_shot(0)
    end
    assert_equal 0, game.score
  end

  def test_all_1pin_game
    game = BowlingGame.new
    20.times do
      game.record_shot(1)
    end
    assert_equal 20, game.score
  end
end
```

実行するともちろん失敗する
これのテストが通るようにクラスの方を実装する(@scoreで値を保持する形に修正)

```ruby
class BowlingGame
  def initialize
    @score = 0
  end

  def record_shot(pins)
    @score += pins
  end

  def score
    @score
  end
end
```

テストが無事に通るようになった

### リファクタリング

リファクタリングとは**振る舞いを変えずに設計を改善する**こと
もちろんテストコードもリファクタリングの対象となりうる

以下のような**不吉な匂い**がしたタイミングで行うのが良い

* 重複したメソッド
* 長すぎるメソッド
* 多すぎる引数

今のテストコードだとgameインスタンスの生成を行なっているところが重複しているので1つにまとめたい。

```ruby
class BowlingGameTest < MiniTest::Unit::TestCase
  def setup
    @game = BowlingGame.new
  end

  def test_all_gutter_game
    20.times do
      @game.record_shot(0)
    end
    assert_equal 0, @game.score
  end

  def test_all_1pin_game
    20.times do
      @game.record_shot(1)
    end
    assert_equal 20, @game.score
  end
end
```

変更したらテストを実行、Greenのままなので問題なさそう
(リファクタリングを行ってよいのはGreenの時だけ)

また、20.times do 〜 endのところも重複しているので1つのメソッドに抽出する

```ruby
class BowlingGameTest < MiniTest::Unit::TestCase
  def setup
    @game = BowlingGame.new
  end

  def test_all_gutter_game
    record_many_shots(20, 0)
    assert_equal 0, @game.score
  end

  def test_all_1pin_game
    record_many_shots(20, 1)
    assert_equal 20, @game.score
  end

  def record_many_shots(count, pins)
    count.times do
      @game.record_shot(pins)
    end
  end
end
```