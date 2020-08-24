# rails api 構築
1. プロジェクト作成
```
$ rails new rails_api --api --skip-bundle
$ bundle install
```
2. create db
```
$ rails generate scaffold User name:string
$ rails db:create
$ rails db:migrate
```
3. routing設定
- route.rb
```ruby
Rails.application.routes.draw do
  # For details on the DSL available within this file, see https://guides.rubyonrails.org/routing.html
  scope :api, defaults: { format: :json } do
    resources :users
  end
end
```
4. access! `localhost:3000/api/users`

## post
```zsh
% curl -X POST -H "Content-Type: application/json" -d '{"name": "hoge"}' http://localhost:3000/api/users
```

## get
```zsh
% curl http://localhost:3000/api/users
```

# heroku deploy
1. ` heroku create heat-monitor`
2. sqliteをdevelopoment, testに移動し，productionにpgを追加．
herokuはpostgresqlを使うので， production環境ではpostgresqlに変更する．
```ruby
group :production do
  gem 'pg'
end

roup :development, :test do
  # Call 'byebug' anywhere in the code to stop execution and get a debugger console
  gem 'byebug', platforms: [:mri, :mingw, :x64_mingw]
  gem 'sqlite3', '~> 1.4'
end
```
3. bundle install
`% bundle install --without production`
4. database.ymlを変更
```ruby
production:
  <<: *default
#  database: db/production.sqlite3
  adapter: postgresql
  encoding: unicode
  pool: 5
```
5. `git add -A & git commit -m "first commit"`
6. herokuにpush
`git push heroku master`
7. heroku環境でmigrate
`heroku run rails db:migrate`

## post
```ruby
% curl -X POST -H "Content-Type: application/json" -d '{"name": "hoge"}' http://heat-monitor.herokuapp.com/api/users
{"id":1,"name":"hoge","created_at":"2020-08-24T10:44:59.232Z","updated_at":"2020-08-24T10:44:59.232Z"}%
```

## get
```ruby
% curl
 http://heat-monitor.herokuapp.com/api/users
```