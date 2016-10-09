##ホームページ
ブートストラップホームーページ[http://getbootstrap.com]    


##グリッドシステム

id="header" id="footer"でヘッダ、フッタを設定   
class="row"を設定すると、中のdivでcol-smとかを使えるようになる。    
col-sm-xのx数字は合計が12になるようにして、割合で入力していく。    
下の例の場合、３，６，３となっているので、横方向に1:2:1の幅になっている。   
smだけじゃなく、xs、sm、md、lgがあり、ピクセルはここのってる。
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
