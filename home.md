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

### テストとクラスの雛形を作成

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

### テスト1 : 全てがガターになる場合のテスト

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

### テスト2: 全てが1本だけ倒した場合のテスト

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

## 第三章

### テスト3: スペアの時のテスト

```ruby
  def test_get_spare
    @game.record_shot(3)
    @game.record_shot(7) #10 + 4 = 14
    @game.record_shot(4)
    record_many_shots(17, 0)
    assert_equal 18, @game.score
  end
```

ボーナスを加味していないので現状はもちろんエラーになる

### 設計の変更方針

* 目の前の問題(スペアを計算できないこと)を引き起こしている原因は何か?
* その問題はどうしたら解決できるか?
* 変更する時の手順はどうするか

### スペアフラグの導入

スペアフラグを設定してみる
records(pins)メソッドに合計値が10になったらフラグを立てる、
スペアフラグがtrueであれば直前にスペアをとっているので今の投球のピン数をさらに加算する

```ruby
class BowlingGame
  def initialize
    @score = 0
    @spare = false
    @lastpins = 0
  end

  def record_shot(pins)
    @score += pins

    if @spare
      @score += pins
      @spare = false
    end

    if @score == 10
      @spare = true
    end
  end

  def score
    @score
  end
end
```

これでテストを実行するとスペアのテストはうまくいくが、前書いた全て1ピン倒す場合のテストが失敗する。
原因は5フレーム目で合計スコアが10になってしまいスペアでもないのにボーナスが入ってしまうから。

### 直前の投球内容を管理できるように変更

そこで直前の投球を内部で管理できるように変更してみる

```ruby
class BowlingGame
  def initialize
    @score = 0
    @spare = false
    @lastpins = 0
  end

  def record_shot(pins)
    @score += pins

    if @spare
      @score += pins
      @spare = false
    end

    if @lastpins + pins == 10
      @spare = true
    end

    @lastpins = pins
  end

  def score
    @score
  end
end
```

今度は全てのテストがパスするようになった

### テスト4: スペア成立条件のテスト(同一フレーム内の判定)

下記のテストを追加してみる

* 第1投目: 2ピン倒す
* 第2投目: 5ピン倒す
* 第3投目: 5ピン倒す
* 第4投目: 1ピン倒す
* 残り16投: すべてガター

```ruby
def test_spare_is_madeup_only_evenshot
  @game.record_shot(2)
  @game.record_shot(5)
  @game.record_shot(5) #直前の投球との合計は10だがフレームが異なるのでスペアではない
  @game.record_shot(1)
  record_many_shots(16, 0)
  assert_equal 13, @game.score
end
```

このテストを追加して実行するとエラーになる
理由は3投目の時に直前の2投目との合計は10ピンだが、フレームが異なるのでスペアは成立しないのに現状ではそのケースをスペア判定してしまうから。

新しくフレームの何投目かを管理する変数を定義して正しくスペア判定ができるように変更してみる

```ruby
class BowlingGame
  def initialize
    @score = 0
    @spare = false
    @lastpins = 0
    @shot_no = 1
  end

  def record_shot(pins)
    @score += pins

    if @spare
      @score += pins
      @spare = false
    end

    if @shot_no == 2 && @lastpins + pins == 10
      @spare = true
    end

    @lastpins = pins

    if(@shot_no == 1)
      @shot_no = 2
    else
      @shot_no = 1
    end
  end

  def score
    @score
  end
end
```

今度は無事にテストが通るようになった。

## 第四章

### テスト5: ストライクの時のテストを追加する

ストライクの時を以下のようなケースで想定してテストを書いてみる

* 第一投目: 10ピン倒す(ストライク)
* 第一投目: 3ピン倒す
* 第一投目: 3ピン倒す
* 第一投目: 1ピン倒す
* 第一投目: 全てガター

```ruby
def test_get_strike
  @game.record_shot(10) #10 + 3 + 3
  @game.record_shot(3)
  @game.record_shot(3)
  @game.record_shot(1)
  record_many_shots(15, 0) #全体では15投になる
  assert_equal 23, @game.score
end
```

テストが失敗することを確認

### ストライクの仕様を満たすためのコードを記述

@strike_bornus_countという変数を追加し、現在の投球がストライクのボーナス適用対象かどうかを判定できるように変更する。

例えばストライクをとる(pinsが10の投球)で@strike_bornus_countに2をセットし、@strike_bornus_countが0以上であればボーナス適用対象の投球とみなすようにする。

つまり次の投球ではボーナスを適用と同時に@strike_bornus_countをデクリメント、次の投球でも同様に処理する

```ruby
class BowlingGame
  def initialize
    @score = 0
    @spare = false
    @lastpins = 0
    @shot_no = 1
    @strike_bornus_count = 0
  end

  def record_shot(pins)
    @score += pins

    if @spare
      @score += pins
      @spare = false
    end

    if @shot_no == 2 && @lastpins + pins == 10
      @spare = true
    end

    if @strike_bornus_count > 0
      @score += pins
      @strike_bornus_count -= 1
    end

    if pins == 10
      @strike_bornus_count = 2
    end

    @lastpins = pins

    if(@shot_no == 1)
      @shot_no = 2
    else
      @shot_no = 1
    end
  end

  def score
    @score
  end
end
```

この状態でテストを実行すると全てパスする

### リファクタリング

メソッドの抽出を行って、リファクタリングする

```ruby
class BowlingGame
  def initialize
    @score = 0
    @spare = false
    @lastpins = 0
    @shot_no = 1
    @strike_bornus_count = 0
  end

  def record_shot(pins)
    @score += pins
    calc_spare_bonus(pins)
    calc_strike_bonus(pins)
    @lastpins = pins
    proceed_next_shot
  end

  def score
    @score
  end

  private

  def proceed_next_shot
    if(@shot_no == 1)
      @shot_no = 2
    else
      @shot_no = 1
    end
  end

  def calc_strike_bonus(pins)
    if @strike_bornus_count > 0
      @score += pins
      @strike_bornus_count -= 1
    end

    if pins == 10
      @strike_bornus_count = 2
    end
  end

  def calc_spare_bonus(pins)
    if @spare
      @score += pins
      @spare = false
    end

    if @shot_no == 2 && @lastpins + pins == 10
      @spare = true
    end
  end
end
```

テストを実行してGreenのままであれば問題なく修正できている

### テスト6: 連続ストライク(ダブル)の時のテストを追加する

連続ストライクを実装するために下記のテストを記述する

* 第1投目: 10ピン倒す(ストライク)
* 第2投目: 10ピン倒す(ストライク)
* 第3投目: 3ピン倒す
* 第4投目: 1ピン倒す
* 残り14投: 全てガター

```ruby
def test_get_double
  @game.record_shot(10) #10 + 10 + 3
  @game.record_shot(10) #10 + 3 + 1
  @game.record_shot(3)
  @game.record_shot(1)
  record_many_shots(14, 0) #全体では18投になる
  assert_equal 41, @game.score
end
```

### 連続ストライクを実装する

ダブルの時は@strike_bornus_countが1残っているにも関わらず、calc_strike_bornusにて2にリセットされてしまうため、1回目のストライクに対応する2回目のボーナスが現状のロジックだと加算されない問題がある

@double_bornus_count変数を別途用意して対応してみる

```ruby
class BowlingGame
  def initialize
    @score = 0
    @spare = false
    @lastpins = 0
    @shot_no = 1
    @strike_bornus_count = 0
    @double_bornus_count = 0
  end

  def record_shot(pins)
    @score += pins
    calc_spare_bonus(pins)
    calc_strike_bonus(pins)
    @lastpins = pins
    proceed_next_shot
  end

  def score
    @score
  end

  private

  def proceed_next_shot
    if(@shot_no == 1)
      @shot_no = 2
    else
      @shot_no = 1
    end
  end

  def calc_strike_bonus(pins)
    if @strike_bornus_count > 0
      @score += pins
      @strike_bornus_count -= 1
    end

    if @double_bornus_count > 0
      @score += pins
      @double_bornus_count -= 1
    end

    if pins == 10
      if @strike_bornus_count == 0
        @strike_bornus_count = 2
      else
        @double_bornus_count = 2
      end
    end
  end

  def calc_spare_bonus(pins)
    if @spare
      @score += pins
      @spare = false
    end

    if @shot_no == 2 && @lastpins + pins == 10
      @spare = true
    end
  end
end
```

無事にテストが通ればOK

### テスト7: 3連続ストライク(ターキー)のテストケースを追加する

同じくターキーの場合のテストケースを実装する

* 第一投: 10ピン倒す(ストライク)
* 第二投: 10ピン倒す(ストライク)
* 第三投: 10ピン倒す(ストライク)
* 第四投: 3ピン倒す
* 第五投: 1ピン倒す
* 残り12投: 全てガター

```ruby
def test_get_turkey
  @game.record_shot(10) # 10 + 10 + 10
  @game.record_shot(10) # 10 + 10 + 3
  @game.record_shot(10) # 10 + 3 + 1
  @game.record_shot(3)
  @game.record_shot(1)
  record_many_shots(12, 0) #全体では17投になる
  assert_equal 71, @game.score
end
```

この場合は既存の処理を修正しなくても問題なくテストはパスする

## 第五章

これまでやってきたのは主に「振る舞い」「事前条件/事後条件(結果)」を扱う**動的設計**で、
今回からは「インターフェース」や「名前」といった**静的設計**にシフトしていく

### テスト8: スペアとストライクの複合テストケース(動的設計の総仕上げ)

以下のテストケースを実装する

* 第一投: 10ピン倒す(ストライク)
* 第二投: 5ピン倒す
* 第三投: 5ピン倒す(スペア)
* 第四投: 3ピン倒す
* 残り15投: 全てガター

```ruby
def test_composite_case_spare_strike
  @game.record_shot(10) # 10 + 5 + 5
  @game.record_shot(5)
  @game.record_shot(5) # 5 + 3
  @game.record_shot(3)
  record_many_shots(15, 0) #全体では19投になる
  assert_equal 36, @game.score
end
```

テストを実行すると失敗する。
原因はスペアとなる3投目だが、1投目でストライクを取ったことで@shot_noがずれてしまっている
（フレーム内では2投目だが1投目として判定されておりスペアが成立していない）

スペアの判定の時にストライクのボーナスを確認、2の時は強制的に1にしてみる
(@strike_bornus_countが2の時はストライク直後のはずなので、フレームにおける1投目になるはず)

```ruby
def proceed_next_shot
  if(@shot_no == 1 && @strike_bornus_count < 2)
    @shot_no = 2
  else
    @shot_no = 1
  end
end
```

これでテストは通る

### テスト9: 連続ストライク(ダブル)とスペアの組み合わせをテストする

続けて連続ストライクとスペアが発生する場合のテストを考えてみる

```ruby
def test_composite_case_spare_double
  @game.record_shot(10) # 10 + 10 + 5
  @game.record_shot(10) # 10 + 5 + 5
  @game.record_shot(5)
  @game.record_shot(5) # 5 + 3
  @game.record_shot(3)
  record_many_shots(13, 0) #全体では18投になる
  assert_equal 61, @game.score
end
```

テストを実行するとエラーになる
テスト8との違いを考えてみると、単発ストライクか連続ストライクかの違いなので@double_bornus_countが怪しいことがわかる

以下のように修正してテストが通るようになる

```ruby
def proceed_next_shot
  if(@shot_no == 1 && @strike_bornus_count < 2 && @double_bornus_count < 2)
    @shot_no = 2
  else
    @shot_no = 1
  end
end
```

### リファクタリング

テストが通る状態になったのでリファクタリングを行う

* スペアとストライクの判定条件をメソッドに切り出し
* ストライクと連続ストライクのボーナスカウントロジックをメソッドに切り出し

```ruby
class BowlingGame
  def initialize
    @score = 0
    @spare = false
    @lastpins = 0
    @shot_no = 1
    @strike_bornus_count = 0
    @double_bornus_count = 0
  end

  def record_shot(pins)
    @score += pins
    calc_spare_bonus(pins)
    calc_strike_bonus(pins)
    @lastpins = pins
    proceed_next_shot
  end

  def score
    @score
  end

  private

  def proceed_next_shot
    if(@shot_no == 1 && @strike_bornus_count < 2 && @double_bornus_count < 2)
      @shot_no = 2
    else
      @shot_no = 1
    end
  end

  def calc_strike_bonus(pins)
    add_strike_bonus(pins)
    add_double_bonus(pins)

    if strike?(pins)
      recognize_strike_bonus
    end
  end

  def calc_spare_bonus(pins)
    if @spare
      @score += pins
      @spare = false
    end

    if spare?(pins)
      @spare = true
    end
  end

  def spare?(pins)
    @shot_no == 2 && @lastpins + pins == 10
  end

  def strike?(pins)
    pins == 10
  end

  def recognize_strike_bonus
    if @strike_bornus_count == 0
      @strike_bornus_count = 2
    else
      @double_bornus_count = 2
    end
  end

  def add_strike_bonus(pins)
    if @strike_bornus_count > 0
      @score += pins
      @strike_bornus_count -= 1
    end
  end

  def add_double_bonus(pins)
    if @double_bornus_count > 0
      @score += pins
      @double_bornus_count -= 1
    end
  end
end
```

修正前と変わらずテストが通るのでうまくいっている

### テスト10: フレーム単位での得点を取得する処理を追加する

まずは全ての投球がガターの時に、第1フレームの点数を返すテストを書いてみる

```ruby
def test_1st_frame_score_all_gutter
  record_many_shots(20, 0)
  assert_equal 0, @game.frame_score(1)
end
```

テストを通すためだけにとりあえず0を返すメソッドを実装する

```ruby
def frame_score(frame_no)
  0
end
```

この後は全ての投球で1ピンのみ倒した時を...
とやっていくと第一章からの繰り返しになってしまう...

### 静的設計の見直し

TDDをやっているとこのように「手詰まり感」が出てくることがある
そんな時は一度静的設計を見直してみると解決することがある

現状はBowlingGameクラスだけしか使われていないが、新しくFrameクラスを導入して各フレームの得点数やボーナス点を記録できるようにしてみる

* BowlingGameクラスの内部にFrameクラスのインスタンスを10個格納する@framesを作る
* Frameクラスは@scoreと@bonusでフレームの得点数やボーナス点を管理する
* BowlingGameのscoreは10個のFrameのscoreを合算して返すようにする
* BowlingGameのrecord_shotは現在のFrameのrecord_shotを呼び出すようにする
* BowlingGameのframe_scoreは指定されたFrameのscoreを返す

### テスト11: Frameクラスとテストの導入

frame.rbとframe_test.rbファイルを作成し、簡易的なテストと実装を追加する

```ruby
require 'minitest/autorun'
require_relative 'frame'

class FrameTest < MiniTest::Unit::TestCase
  def test_all_shots_gutter
    frame = Frame.new
    frame.record_shot(0)
    frame.record_shot(0)
    assert_equal 0, frame.score
  end
end
```

```ruby
class Frame
  def record_shot(pins)
  end

  def score
    0
  end
end
```

新しいテストを実行して問題なくパスすればOK

### テスト12: Frameクラスで2投とも1ピンずつ倒した時のテスト

2投とも1ピンずつ倒した時のテストケースを作成する

```ruby
def test_all_shots_get_1pin
  frame = Frame.new
  frame.record_shot(1)
  frame.record_shot(1)
  assert_equal 2, frame.score
end
```

テストが通るように実装する

```ruby
class Frame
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

問題なくテストが通ることを確認できたら次に進む

### FrameクラスをBlowlingGameクラスに組み込む

BlowlingGameクラスはFrameクラスのインスタンスを保持するのでその構造を作る
最低限テストが通るように変更していく

* BowlingGameクラスにフレームを格納する変数を用意
* BowlingGameクラスのフレームに投球の内容を記録するロジックを追加
* BowlingGameクラスのframe_scoreメソッドの修正する

```ruby
require_relative 'frame' #Frameクラスを読み込み

class BowlingGame
  def initialize
    @score = 0
    @spare = false
    @lastpins = 0
    @shot_no = 1
    @strike_bornus_count = 0
    @double_bornus_count = 0
    @frame = Frame.new #まずは1つだけ格納する。あとで配列にするので一旦このまま
  end

  def record_shot(pins)
    @frame.record_shot(pins) #frameのスコアに内容を格納する
    @score += pins
    calc_spare_bonus(pins)
    calc_strike_bonus(pins)
    @lastpins = pins
    proceed_next_shot
  end

  def score
    @score
  end

  def frame_score(frame_no)
    @frame.score #指定フレームのスコアを返す
  end
  
  #(中略)
end
```

テストを実行してこれまで通りパスすればOK
最低限の繋ぎこみができた

続けて親であるBowlingGameクラスにある処理のうち、子のFrameクラスに移すものを整理する

* 投球内容の記録
* フレーム完了判定
* 投球結果判定(ストライクやスペアなど)
* ボーナスの保持
* 記録した点数を返す

コツはMECE(Mutually Exclusive and Collectively Exhaustive)に考えること。
つまり「もれなくダブりなく」で、クラスの役割が重複していないか漏れていないかという視点で確認していく。

## 第六章

第五章までのポイント

* TDDを進めていると「手詰まり感」が出てくることがある。そのタイミングでは一度静的な設計を見直してみると解決することがある
* TDDを行う際には「動的設計」と「静的設計」を交互に行き来することで全体的な設計を洗練していく

### テスト12: Frame内の完了を判定する

1フレームは2回投げたら完了になるのでそのテストを記述する

```ruby
def test_finished?
  frame = Frame.new
  frame.record_shot(1)
  refute frame.finished?, "2投目が可能"
  frame.record_shot(1)
  assert frame.finished?, "2投したので終了"
end
```

**refute**は第一引数がfalseとなる場合にテストが通る
**assert**は第一引数がtrueとなる場合にテストが通る

Frameクラス内でフレームに投げた回数を保持できるように処理を実装する

```ruby
class Frame
  def initialize
    @score = 0
    @shot_count = 0 #投げた回数を保持する変数
  end

  def record_shot(pins)
    @score += pins
    @shot_count += 1 #shotごとに1加える
  end

  def score
    @score
  end

  def finished?
    @shot_count > 1 #1より大きければフレームは終了している
  end
end
```

テストが問題なく通るか確認する

### テスト13: ストライクの対応を行う

単純に10ピンを倒したらフレーム終了となる
テストを記述する

```ruby
def test_finish_frame_get_strike
  frame = Frame.new
  frame.record_shot(10)
  assert frame.finished?, "10ピン倒したので終了"
end
```

フレームの終了条件に10ピン以上倒した時を加える

```ruby
def finished?
  @score >= 10 || @shot_count > 1
end
```

これでテストがパスすればOK

### テスト14: BowlingGameクラス内でFrameを複数管理できる形に変更する

BowlingGameは以下の機能を持っている必要がある

* 現在のフレームをBowlingGameは知っている
* 投球を適切なFrameに記録させることができる

フレームはFrameインスタンスを格納する配列として管理すれば良さそう。
「現在のフレーム」は都度新しいフレームになったらインスタンスを生成して配列の末尾に追加するようにすれば一番後ろのものが最新だとわかる。

以上の機能を実装するため、まずは「全ての投球を1にして全てのフレームの点数が2となる」テストを記述してみる

```ruby
def test_all_shots_get_1pin_all_frame_score_2
  record_many_shots(20, 1)
  10.times do |i|
    frame_no = i + 1
    assert_equal 2, @game.frame_score(frame_no)
  end
end
```

このテストをパスするために下記のコードを記述する

```ruby
class BowlingGame
  def initialize
    @score = 0
    @spare = false
    @lastpins = 0
    @shot_no = 1
    @strike_bornus_count = 0
    @double_bornus_count = 0
    @frames = [ Frame.new ]#配列でFrameのインスタンスを格納
  end

  def record_shot(pins)
    frame = @frames.last #フレーム配列のうち末尾のものを現在のフレームとして取得
    frame.record_shot(pins) #現在のフレームにピンの数を記憶させる
    @score += pins
    calc_spare_bonus(pins)
    calc_strike_bonus(pins)
    @lastpins = pins
    proceed_next_shot
    if frame.finished?　#現在のフレームが終了していたら新しいフレームを追加
      @frames << Frame.new
    end
  end

  def score
    @score
  end

  def frame_score(frame_no)
    @frames[frame_no - 1].score #指定したフレームのスコアを返す
  end
  #(中略)
end
```

テストが無事に通ればOK

### テスト15: 投球結果の判定をFrameに実装する

Frame側でそのフレームがスペアとストライクかを判定するためのテストを記述する

```ruby
def test_when_spare_on_second_shot_in_frame
  frame = Frame.new
  frame.record_shot(5)
  refute frame.spare?, "1投目なのでスペアではない"
  frame.record_shot(5)
  assert frame.spare?, "2投目かつ10ピンになったのでスペア"
end

def test_when_strike_in_frame
  frame = Frame.new
  refute frame.strike?, "投げる前はストライクにはならない"
  frame.record_shot(10)
  assert frame.strike?, "1投目に10ピン倒しているのでストライク"
end
```

Frameクラスにメソッドを実装する

@scoreが10以上で初回の投球であればストライク、2回目の投球であればスペアとして実装

```ruby
def spare?
  @score >= 10 && @shot_count > 1
end

def strike?
  @score >= 10 && @shot_count == 1
end
```

テストを再度実行してみてパスすればOK

また、BowlingGameクラスの方でスペアとストライクを判定していたメソッドもこのFrameのものを代わりに使うように修正してシンプルにする(委譲)

それに伴っていらなくなった変数や関数なども適宜削除していく
(下記のコメント部分は全ていらなくなった処理なので削除)

```ruby
require_relative 'frame'

class BowlingGame
  def initialize
    @score = 0
    @spare = false
    # @lastpins = 0
    # @shot_no = 1
    @strike_bornus_count = 0
    @double_bornus_count = 0
    @frames = [ Frame.new ]
  end

  def record_shot(pins)
    frame = @frames.last
    frame.record_shot(pins)
    @score += pins
    calc_spare_bonus(pins)
    calc_strike_bonus(pins)
    # @lastpins = pins
    # proceed_next_shot
    if frame.finished?
      @frames << Frame.new
    end
  end

  def score
    @score
  end

  def frame_score(frame_no)
    @frames[frame_no - 1].score
  end

  private

  #def proceed_next_shot
  #  if(@shot_no == 1 && @strike_bornus_count < 2 && @double_bornus_count < 2)
  #    @shot_no = 2
  #  else
  #    @shot_no = 1
  #  end
  #end

  def calc_strike_bonus(pins)
    add_strike_bonus(pins)
    add_double_bonus(pins)

    if @frames.last.strike? #strike?(pins)
      recognize_strike_bonus
    end
  end

  def calc_spare_bonus(pins)
    if @spare
      @score += pins
      @spare = false
    end

    if @frames.last.spare? #spare?(pins)
      @spare = true
    end
  end

  #def spare?(pins)
  #  @shot_no == 2 && @lastpins + pins == 10
  #end

  #def strike?(pins)
  #  pins == 10
  #end

  def recognize_strike_bonus
    if @strike_bornus_count == 0
      @strike_bornus_count = 2
    else
      @double_bornus_count = 2
    end
  end

  def add_strike_bonus(pins)
    if @strike_bornus_count > 0
      @score += pins
      @strike_bornus_count -= 1
    end
  end

  def add_double_bonus(pins)
    if @double_bornus_count > 0
      @score += pins
      @double_bornus_count -= 1
    end
  end
end
```

こうした適宜いらなくなった処理はザクザク削ってなるべくDRYになるように心がける
テストがちゃんと整備されていればこういったリファクタリングも行いやすくなる

## 第七章

ボーナス点の保持と記録した点数を返す責務をFrameクラスに委譲し、そのあとでリファクタリングを行う

### テスト16: ボーナスの点の管理部分をFrameクラスに任せる

BowlingGameクラスにある@spare, @strike_bonus, @double_bonus_countをFrameに渡していく

```ruby
def test_add_bonus
  frame = Frame.new
  frame.record_shot(5)
  frame.record_shot(5)
  frame.add_bonus(5)
  assert_equal 15, frame.score
end
```

```ruby
class Frame
  def initialize
    @score = 0
    @shot_count = 0
    @bonus = 0 #bonusを管理するための変数を追加
  end

  def record_shot(pins)
    @score += pins
    @shot_count += 1
  end

  def score
    @score + @bonus #scoreはボーナスを加算したものを返す
  end

  def finished?
    @score >= 10 || @shot_count > 1
  end

  def spare?
    @score >= 10 && @shot_count > 1
  end

  def strike?
    @score >= 10 && @shot_count == 1
  end

  def add_bonus(bonus) #追加
    @bonus += bonus
  end
end
```

テストを実行してみて問題なければひとまずはOK

### テスト17: Frameに組み込んだボーナス管理機能をBowlingGameクラスと連携する

まずはテストケースから考える

* 第一投: 3ピン倒す
* 第二投: 7ピン倒す
* 第三投: 4ピン倒す
* 残り17投げる: 全てガター

合計点はすでにテストを実装済なので、追加で第1フレームの点数が14点になるテストを追加する

```ruby
def test_get_spare
  @game.record_shot(3)
  @game.record_shot(7)
  @game.record_shot(4)
  record_many_shots(17, 0)
  assert_equal 18, @game.score
  assert_equal 14, @game.frame_score(1), "frame:1" #追記
end
```

このテストが通るようにBowlingGameクラスを変更する

```ruby
@spare_frame = nil #spareとなったフレームを格納する

#(中略)

def calc_spare_bonus(pins)
  if @spare
    @score += pins
    @spare = false
    @spare_frame.add_bonus(pins) #spareのフレームにボーナスを加算
    @spare_frame = nil #spareフレームを空にする
  end

  if @frames.last.spare?
    @spare = true
    @spare_frame = @frames.last #現在のフレームがspareになったら参照を保持しておく
  end
end
```

テストが通ったらOK

同じようにストライク及びダブルの時のテスト作成とソース修正も行う

```ruby
def test_get_strike
  @game.record_shot(10) 
  @game.record_shot(3)
  @game.record_shot(3)
  @game.record_shot(1)
  record_many_shots(15, 0) 
  assert_equal 23, @game.score
  assert_equal 16, @game.frame_score(1), "frame:1"# 追記
end

def test_get_double
  @game.record_shot(10)
  @game.record_shot(10)
  @game.record_shot(3)
  @game.record_shot(1)
  record_many_shots(14, 0)
  assert_equal 41, @game.score
  assert_equal 23, @game.frame_score(1), "frame:1" #追記
  assert_equal 14, @game.frame_score(2), "frame:2" #追記
end
```

```ruby
@strike_frame = nil
@duble_frame = nil

#(中略)

def recognize_strike_bonus
  if @strike_bornus_count == 0
    @strike_bornus_count = 2
    @strike_frame = @frames.last #追加
  else
    @double_bornus_count = 2
    @double_frame = @frames.last #追加
  end
end

def add_strike_bonus(pins)
  if @strike_bornus_count > 0
    @score += pins
    @strike_bornus_count -= 1
    @strike_frame.add_bonus(pins) #追加
  end
end

def add_double_bonus(pins)
  if @double_bornus_count > 0
    @score += pins
    @double_bornus_count -= 1
    @double_frame.add_bonus(pins) #追加
  end
end
```

テストが問題なくパスすればOK

### テスト18: ボーナスの必要性判定処理を入れる

Frameにボーナスの必要性有無を判定できる処理を導入する
※スペアでもストライクでもないフレームは常にfalseを返すメソッド

まずはテスト

```ruby
def test_open_frame_isnot_need_bonus
  frame = Frame.new
  frame.record_shot(3)
  frame.record_shot(3)
  refute frame.need_bonus?
end
```

これを満たす簡易的な実装をしてテストを通す

```ruby
def need_bonus?
  false
end
```

テストが通ったら次にスペアの時のテストケースを用意する

```ruby
def test_spare_frame_need_bonus
  frame = Frame.new
  frame.record_shot(5)
  frame.record_shot(5)
  assert frame.need_bonus? #ボーナス付与前はtrueになっている
  frame.add_bonus(5)
  refute frame.need_bonus? #ボーナス付与後はfalseになっている
end
```

テストが通るように実装する

```ruby
def add_bonus(bonus)
  @bonus += bonus
  @bonus_count += 1 #追加 ボーナスが付加された回数を記録
end

def need_bonus?
  if spare?
    @bonus_count < 1
  else
    false
  end
end
```

続いてストライクの場合も同様にテストを記述

```ruby
def test_strike_frame_need_bonus
  frame = Frame.new
  frame.record_shot(10)
  frame.add_bonus(5)
  assert frame.need_bonus?, "ボーナス付与1回目"
  frame.add_bonus(5)
  refute frame.need_bonus?, "ボーナス付与2回目"
end
```

テストが通るようにストライクの処理を追加する

```ruby
def need_bonus?
  if spare?
    @bonus_count < 1
  elsif strike? # 追加
    @bonus_count < 2
  else
    false
  end
```

ボーナスの管理機能をFrameクラスに移すことができた

### テスト19: 記録した点数を返す機能をFrameへ委譲

点数を返す処理は各フレームに実装し、BowlingGameクラスはそれを受け取って合算するようにする

```ruby
class BowlingGame
  def initialize
    # @score = 0
    @spare = false
    @spare_frame = nil
    @strike_frame = nil
    @duble_frame = nil
    @strike_bornus_count = 0
    @double_bornus_count = 0
    @frames = [ Frame.new ]
  end

  def record_shot(pins)
    frame = @frames.last
    frame.record_shot(pins)
    # @score += pins
    calc_spare_bonus(pins)
    calc_strike_bonus(pins)
    if frame.finished?
      @frames << Frame.new
    end
  end

  def score
    # @score
    # 以下を代わりに追加
    total = 0
    @frames.each do |frame|
      total += frame.score
    end
    total
  end

  def frame_score(frame_no)
    @frames[frame_no - 1].score
  end

  private

  def calc_strike_bonus(pins)
    add_strike_bonus(pins)
    add_double_bonus(pins)

    if @frames.last.strike?
      recognize_strike_bonus
    end
  end

  def calc_spare_bonus(pins)
    if @spare
      # @score += pins
      @spare = false
      @spare_frame.add_bonus(pins)
      @spare_frame = nil
    end

    if @frames.last.spare?
      @spare = true
      @spare_frame = @frames.last
    end
  end

  def recognize_strike_bonus
    if @strike_bornus_count == 0
      @strike_bornus_count = 2
      @strike_frame = @frames.last
    else
      @double_bornus_count = 2
      @double_frame = @frames.last
    end
  end

  def add_strike_bonus(pins)
    if @strike_bornus_count > 0
      # @score += pins
      @strike_bornus_count -= 1
      @strike_frame.add_bonus(pins)
    end
  end

  def add_double_bonus(pins)
    if @double_bornus_count > 0
      # @score += pins
      @double_bornus_count -= 1
      @double_frame.add_bonus(pins)
    end
  end
end
```

テストは問題なく通る

### BowlingGameクラスをリファクタリング

既存のテストを使ってストライクやスペアの判定などを変更していく

```ruby
class BowlingGame
  def initialize
    @spare_frame = nil
    @strikes = []
    @frames = [ Frame.new ]
  end

  def record_shot(pins)
    frame = @frames.last
    frame.record_shot(pins)
    calc_spare_bonus(pins)
    calc_strike_bonus(pins)
    if frame.finished?
      @frames << Frame.new
    end
  end

  def score
    total = 0
    @frames.each do |frame|
      total += frame.score
    end
    total
  end

  def frame_score(frame_no)
    @frames[frame_no - 1].score
  end

  private

  def calc_strike_bonus(pins)
    add_strike_bonus(pins)

    if @frames.last.strike?
      recognize_strike_bonus
    end
  end

  def calc_spare_bonus(pins)
    if @spare_frame && @spare_frame.need_bonus?
      @spare_frame.add_bonus(pins)
    end

    if @frames.last.spare?
      @spare_frame = @frames.last
    end
  end

  def recognize_strike_bonus
    @strikes << @frames.last
  end

  def add_strike_bonus(pins)
    @strikes.each do |strike|
      if strike.need_bonus?
        strike.add_bonus(pins)
      end
    end
  end
end
```

### rakeファイルを使って、複数のテストを同時実行できるようにする

```ruby
require 'rake/testtask'

task default: [:test]

Rake::TestTask.new do |test|
  test.test_files = Dir['*_test.rb']
  test.verbose = true
end
```

```shell
rake test
```

これで複数のテストファイルを同時実行できるようになった

### エラー処理

ピンは1〜10本の間、かつフレーム内で10本を越えることはないので、そういった場合はエラーを発生させる。

```ruby
def test_pin_is_greaterThan_0
  assert_raises(ArgumentError) do
    @frame.record_shot(-1)
  end
end

def test_pin_is_lessThan_10
  assert_raises(ArgumentError) do
    @frame.record_shot(11)
  end
end

def test_registable_pins_are_10
  assert_raises(ArgumentError) do
    @frame.record_shot(5)
    @frame.record_shot(6)
  end
end
```

テストをパスするようにエラー処理を実装する

```ruby
def record_shot(pins)
  unless (0..10).cover?(pins) && @score + pins <= 10
    raise ArgumentError.new("bad num of pins: #{pins}")
  end
  @score += pins
  @shot_count += 1
end
```

### Rubyらしく書く

eachメソッドは記述が冗長になりがちなので「inject」や「select」メソッドに修正してみる

```ruby
def score
  total = 0
  @frames.each do |frame|
    total += frame.score
  end
  total
end
```

↓

```ruby
def score
  @frames.inject(0) { |total, frame| total + frame.score }
end
```