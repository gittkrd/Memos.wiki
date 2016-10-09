##ホームページ
ブートストラップホームーページ[http://getbootstrap.com]    

##container, row, col
https://www.xmisao.com/2013/10/20/bootstrap-container-row-col-tips.html   

containerは中身のセンタリングと幅を固定する。    
container -> row -> col -> row -> col -> row -> col ...   
とする。

##グリッドシステム

id="header" id="footer"でヘッダ、フッタを設定   
class="row"を設定すると、中のdivでcol-smとかを使えるようになる。    
col-sm-xのx数字は合計が12になるようにして、割合で入力していく。    
下の例の場合、３，６，３となっているので、横方向に1:2:1の幅になっている。   
smだけじゃなく、xs、sm、md、lgがあり、対象となるピクセル幅はここのってる。
http://getbootstrap.com/css/

col-sm-6の横にcol-xs-6とあるが、アプリの画面幅を小さくしたときの割合になる。

```
  <body>

    <div id="header" class="container" style="background:red;">header</div>

    <div class="container">
      <div class="row">
        <div class="col-sm-3 hidden-xs" style="background:gray;">Side1</div>
        <div class="col-sm-6 col-xs-6" style="background:green;">Main</div>
        <div class="col-sm-3 col-xs-6" style="background:orange;">Side2</div>
      </div>
    </div>

    <div id="footer" class="container" style="background:blue;">footer</div>

    <script src="http://code.jquery.com/jquery.js"></script>
    <script src="js/bootstrap.min.js"></script>
  </body>
```

##tableのスタイリング
tableタブにclass設定をすることでイケてるテーブル表示にすることができる。    ]

` <table class="table table-striped table-bordered table-hover table-condensed"> `    
table : イケてるテーブル表示になる    
table-striped : 奇数行と偶数行で色をかえてくれる    
table-bordered : 枠線を入れてくれる   
table-hover : マウスオーバーで色をかえてくれる    
table-condensed : テーブルを圧縮して小さく表示してくれる      

` <td class="warning"> `    
対象のテーブルデータだけ色を変えてくれる。       

```
  <div class="container" style="padding:20px 0">
    <table class="table table-striped table-bordered table-hover table-condensed">
      <thead>
        <tr><th>ID</th><th>Score</th></tr>
      </thead>
      <tbody>
        <tr><td>@taghchi</td><td>200</td></tr>
        <tr><td class="warning">@miho</td><td>300</td></tr>
      </tbody>
    </table>
  </div>
```
