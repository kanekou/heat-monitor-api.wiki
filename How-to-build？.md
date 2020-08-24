# rails api 構築
1. プロジェクト作成
```zsh
$ rails new rails_api --api --skip-bundle
$ bundle install
```
2. create db
```zsh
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
4. access `localhost:3000/api/users` !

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
2. `sqlite3`を`development`, `test`に移動し，`production`に`pg`を追加．
herokuは`postgresql`を使うので， production環境では`postgresql`に変更する．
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
5. コミット
`git add -A & git commit -m "first commit"`
6. herokuにpush
`git push heroku master`
7. heroku環境でmigrate
`heroku run rails db:migrate`

## 参考サイト
- https://qiita.com/fujiwarawataru/items/5490b550441c0e79f5de
- https://qiita.com/kazukimatsumoto/items/a0daa7281a3948701c39
- https://qiita.com/chihiro/items/5c3ff400f6cb99deb945
- https://qiita.com/k-penguin-sato/items/adba7a1a1ecc3582a9c9
- https://teratail.com/questions/17323
