Welcome to the ticket_sales wiki!

# チケット予約

## 機能

* デザイン重視
* 面白い機能を１つ以上追加

## gem

`gem 'annotate'`

`gem 'simplecov'`

`gem 'i18n_generators'`

`gem 'thin'`

`gem 'material_design_lite-rails'`
## css

## データベース設計

`rails g scaffold Event date:datetime name category ticket_count:integer`

`rails g scaffold Reservation event:references name tel`

## モデル名、フィールド名

## 国際化
　今回は対応しない。日本語対応のみ