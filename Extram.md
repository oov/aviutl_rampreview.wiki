# Extram

拡張編集RAMプレビュー v0.2beta 以降には `Extram.dll` という Lua スクリプト用拡張モジュールが付属しています。

これを使うと拡張編集のスクリプトから画像や文字列を `ZRamPreview.exe` 側のプロセスに保持しておくことができるため、AviUtl 側のメモリ使用量を抑えたまま画像データが保持できます。

有効に活用できるシーンは「大量にメモリが必要になる場合」です。
別プロセスに保存する都合上効率自体は若干悪いため、メモリ使用量が問題にならないケースでは素直に AviUtl 側に保持するのが望ましいです。

## 注意事項

Extram で保持したデータは `ZRamPreview.exe` 上で一緒に管理されているため、RAMプレビュー用のキャッシュ作成時に表示されるキャッシュ容量表示には Extram から保存したデータ分もカウントされます。

なお、RAMプレビュー用のキャッシュ消去を行っても Extram から保存したデータは消去されません。
Extram で保存したデータは AviUtl のメインメニューから「編集」→「Extram」→「キャッシュ消去」を選択することで消去できますが、この方法で消去しても `Extram.meta` のデータは消去されないため注意してください。

また、内容をファイルに書き出すような仕組みはないため、永続的なデータ保存には使用できません。

## 使い方

以下のサンプルを実際に動作させている[サンプルプロジェクトファイル](https://github.com/oov/aviutl_rampreview/raw/master/example/extram.aup)がダウンロードできます。
### 例: 画像データを保存

```lua
-- オブジェクトの画像データ、幅、高さを取得
local data, w, h = obj.getpixeldata()

local Extram = require('Extram')
-- 名前とデータとサイズを渡して保存
Extram.put('test', data, w * 4 * h)
-- 後で必要になる幅と高さも保存
Extram.meta['test'] = {w=w, h=h}
```

Extram では userdata の中身を一切関知しないため、画像以外でも任意の userdata を書き込むことができます。

`Extram.meta` は付随する情報を入れるための汎用テーブルですが、特に Extram 側からは利用されないため、別の方法で付随情報を保持しても構いません。

`Extram.put` では `(AviUtlの最大画像サイズの幅)*(AviUtlの最大画像サイズの高さ)*6` のバイト数までのデータが保存できます。  
例えば 1920x1080 に設定している場合は `1920*1080*6 = 12,441,600 バイト` で、これを超過する場合は Lua スクリプト内でエラーが発生します。

その他、なんらかの理由で保存に失敗した場合にもエラーが発生します。

### 例: 画像データを読み込み

```lua
local Extram = require('Extram')
-- 保存してある幅と高さで tempbuffer を作って読み込む
local meta = Extram.meta['test']
obj.setoption("drawtarget", "tempbuffer", meta.w, meta.h)
obj.load("tempbuffer")
-- 保存してある画像データを取得する
local data, w, h = obj.getpixeldata()
Extram.get('test', data, w * 4 * h)
obj.putpixeldata(data)
```

Extram では保存されているデータの内容について関知していない都合上、「サイズの違うバッファーに対して適切にピクセルデータを配置する」といった配慮もありません。
そのため事前に同じサイズのバッファを作成して読み込む必要があります。

また、`Extram.get` を呼び出す前に、保存されているデータサイズを事前に取得するような方法もありません。
保存先は別プロセスにあり頻繁に問い合わせるのはコストが高く、Lua 側で保持するのが望ましいためです。

指定された名前のデータが存在しない場合や、保存されているデータサイズに対して用意されたバッファサイズが小さすぎる場合にはエラーが発生します。

AviUtl のメインメニューから「編集」→「Extram」→「キャッシュ消去」を選んで手動で消去した場合や、`ZRamPreview.exe` がクラッシュするなどした場合は保持していたデータが消失するため、そのような場合にはデータの読み込みに失敗することがあります。

### 例: 文字列の保存／読み込み

```lua
local Extram = require('Extram')
-- "test" に "hello" を保存
Extram.put('test', 'hello')

-- "test" からデータを文字列として読み込み
local str = Extram.get('test')
debug_print(str) -- "hello"
```

Lua では文字列としてバイナリデータなども保持することがあるので、そういう場合には役に立つかもしれません。

## リファレンスマニュアル

### Extram.meta

予め用意された空のテーブルです。

### Extram.put(key, data[, len])

引数|型|説明
---|---|---
key|string|保存するデータにつける名前を指定します
data|string or userdata|保存するデータを指定します
len|number|data が userdata の時に、バイト数を数値で指定します
戻り値|void|戻り値はありません

`ZRamPreview.exe` にデータを保存します。  
何らかの理由で失敗した場合はエラーが発生します。

### Extram.del(key)

引数|型|説明
---|---|---
key|string|削除したいデータの名前を指定します
|戻り値|void|戻り値はありません

`ZRamPreview.exe` に保存されているデータを削除します。  
データが見つからない場合も成功として扱います。

### Extram.get(key[, data, len])

引数|型|説明
---|---|---
key|string|取得したいデータの名前を指定します
data|userdata|データを userdata に書き込みたい場合に指定します
len|number|data を渡す場合に data に書き込めるバイト数を指定します
戻り値|string or number|data と len が省略された場合はデータの内容を返します<br>data と len が指定された場合は読み込んだバイト数を返します

`ZRamPreview.exe` に保存されているデータを取得します。  
データが見つからない、用意されたバッファが小さすぎるなど、取得に失敗した場合にはエラーが発生します。