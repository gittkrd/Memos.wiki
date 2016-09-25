Railsアプリの作り方

1. rails new ・・・

2.

3.ルーティングの設定
　config/routes.rbファイルでルーティングの設定を行う。
　トップーページの設定は
　get　_URL_(/top)　=> _コントローラ名#アクション名_（home#top)
　
config/route.rb
###################################　
Rails.application.routes.draw do 
  get '/top' => 'home#top'
end
###################################



