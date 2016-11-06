

##DBとの連携
hirb はrails consoleの画面を見やすくしてくれるgem   
`rails console `
　でコンソールが見れる。 
   
コンソール画面で   
` クラス名.all `
と入力すると、テーブルの中身が見れる。
例） Note.all　と打つと、notesテーブルのすべてのデータが見れる。

コントローラで
```
def index
  @note = Note.all
end
```
とやるとDBからnotesテーブルのデータすべてを取得できる。