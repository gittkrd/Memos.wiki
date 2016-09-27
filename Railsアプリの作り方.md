
#1. railsフレームワークの作成
　rails new　コマンドでRORアプリのひな型を作成する。

　・コマンド　　

|* rails new フォルダ名 --database=postgresql |* |


　作成したらgit init、create、add、commit、push　する。

2.　therubyracer（Gemfile）の設定
　Rails内部で動作するjavascriptの実行環境を設定する。
　Gemfileの下記箇所のコメントを外す
　・変更前
　　# gem 'therubyracer', platforms: :ruby
　・変更後
　　 gem 'therubyracer', platforms: :ruby

3.bundle installの実行
　Gemfileを更新したら必ずbundle installを実行する。
　その後git commitする。

4.DBの設定
　開発環境用DBを作成する。
　　開発作業用DB　：　フォルダ名_development
　　テスト用DB　：　フォルダ名_test
　本番環境用DB（フォルダ名_production）はHerokuでのみ用いられるので作成しない。
　
　・コマンド
　　create db rails_app_development
　　create db rails_app_test

5.Rails serverの起動
　Railsサーバを起動してWEBアプリの動作を確認する。
　・コマンド（WEBサーバ起動）
　　bin/rails server -b 0.0.0.0

　Host OSのWEBブラウザでhttp://localhost:3000にアクセスして確認できる。
　うまくいかない場合は、vagrantfileのport forwardの設定を確認する。
　　vagrantfileのポートフォワード設定（railsは3000番、シナトラは4567番）
　　config.vm.network "forwarded_port", guest: 3000, host: 3000

6.Controller/Viewの作成
　コントローラーは、httpのリクエストを処理し、viewに引き渡す。




3.ルーティングの設定
　config/routes.rbファイルでルーティングの設定を行う。
　get _ＵＲＬ_ ('/top')　=> _コントローラ名#アクション名_（'home#top')
　
config/route.rb
###################################　
Rails.application.routes.draw do 
  get '/top' => 'home#top'
end
###################################　

　トップーページの設定を以下にした場合、URLに'/top'が入力されたら、app/controller/ *home* _controller.rbの
　 *top* メソッドを実行する、という意味になる。


ブラウザ　⇒　ルーティング　⇒　コントローラ（アクション）　⇒　ビュー　⇒　ブラウザ
という流れになる。（らしい）


