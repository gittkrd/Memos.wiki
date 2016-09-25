Railsアプリの作り方
1. rails new ・・・

2.

3.ルーティングの設定
　coufig/routes.rbファイルでルーティングの設定を行う。
　トップーページの設定は
　
>Rails.application.routes.draw do 
>  get '' => 'home#top'
>end




