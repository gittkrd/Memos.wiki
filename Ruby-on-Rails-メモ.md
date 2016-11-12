##HTMLのフォームの入力値の取得
* formの値はparamsというハッシュから取得できる。    
　params[:title]とか。

##DBとの連携
* hirb はrails consoleの画面を見やすくしてくれるgem   
* `rails console `
　でコンソールが見れる。 
   
* DBデータの取得   
コンソール画面で    
` クラス名.all ` 
と入力すると、テーブルの中身が見れる。     
例） Note.all　と打つと、notesテーブルのすべてのデータが見れる。   

* DBデータ取得プログラム    
コントローラで   
```
def index
  @note = Note.all
end
```
とやるとDBからnotesテーブルのデータすべてを取得できる。

* ルーティングの種類    
RailsではURLとVerbの組み合わせで、どのコントローラがどのアクションを実行するのかが決まる。    
Verbは4種類。    

|操作|VERB||
|:--:|:--:|:--|
|Create（作成）|POST|フォームによってリクエストを送信した場合はデフォルトでPOST|
|Read（取得）|GET|直接URLを入力した場合のリクエストと、リンクによるリクエストのデフォルトはGET|
|Update（更新）|PATCH||
|Delete（作成）|DELETE||

* 詳細ページへのルーティング   
ルーティングのURL部分は「/note/:id」というように、idの前に:をつけて指定する。（:はシンボルではない）    
また名前付きルートは「as:'名前'」というハッシュを用いて自分で名前を付けることもできる。   
routes.rbの中身   
` get '/notes/:id' => 'notes#show', as:'note' `     
 
* テーブルからのデータ取得（findメソッド）    
idを使ってテーブルからデータを取得するにはfindメソッドを使う。     
findの引数に取り出したいデータのidを渡し、「モデル名.find(id番号)」で、テーブルからデータを取り出せる。      
例）idが1のNoteインスタンス（データ）を取得する場合    
  ` @note = Note.find(1)   `      
例）DBからidが1のレコードを取得する     
notes_controller.rb
  ``` 
  def show
    @note = Note.find(params[:id]) 
  end
  ```
* 詳細ページへのリンク    
詳細ページのリンクはid部分を書き換えて下記のように書き換えることができる。    
（2行目のnote.idのところ）    
```
<% @notes.each do |note| %>
<%= link_to note.title, "/notes/#{note.id}" %>
<% end %>
```
```
<% @notes.each do |note| %>
<%= link_to note.title, note_path(note.id) %>
<% end %>
```

* Webサービスの根幹をなす７つのアクション    

|CRUD|アクション|用途|
|:--:|:--:|:--:|
|Create(作成）|new|新規作成画面|
||create|作成・保存|
|Read（取得）|index|一覧表示画面|
||show|詳細表示画面|
|Update(更新）|edit|更新画面|
||update|更新・保存|
|Delete（削除）|destroy|削除|

* Railsアプリケーションの仕組み     

1. ブラウザからURLにアクセス
2. ルーティングテーブルでアクションを選択（routes.rbのルーティング。bin/rake routesコマンドで確認）    
3. コントローラがモデルやビューに処理を指示（コントローラファイル）。
4. モデルがDBからデータを取得、更新、削除、等の処理
5. ビューがブラウザに結果の表示

独り言     
　PHPでは       
  controllerがブラウザからアクセスしてきたときに、modelの処理やviwesの画面を呼び出していた。（require,includeやら。）       
　テキストフォームに入力した値の取得してmodelに渡す、とか。       
　あと、ボタンを押したときのif文とか          
　modelは関数を集めたファイルで1ファイルのみ      
  viewsはcontrollerからincludeで呼び出されるhtmlで書かれたファイル。       


* クエリ形式でのデータ取得     
http://www.rubylife.jp/rails/controller/index6.html    
クエリ形式でパラメータを渡すことができて、以下のようなURL。     
` ttp://localhost:3000/travels/show?upper=35&lower=10 `
URLの最後に「?」続けて「パラメータ名＝値」を記述する。     
複数ある場合は「&」でつなげる。     
```
class TravelsController < ApplicationController
  def show
    render :text => "upper = #{params[:upper]}, lower = #{params[:lower]}"
  end
end
```
web画面には     
「upper = 40, lower = 21」と表示される。   

* renderについて     
http://railsdoc.com/references/render
　使い方     
` render オプション `
render :text なら文字列を表示する。    
オプションはいっぱい。     

##メソッド
* content_tagメソッド
http://blog.livedoor.jp/sasata299/archives/51309025.html    




