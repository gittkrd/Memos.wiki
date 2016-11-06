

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

