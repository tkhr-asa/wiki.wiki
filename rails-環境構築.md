* https://github.com/rails/rails
* コーディング規約  
https://github.com/fortissimo1997/ruby-style-guide/blob/japanese/README.ja.md

* 起動
unicorn -c config/unicorn.conf -D

* rbenv rails がありません対応
source /etc/profile.d/rbenv.sh
rbenv rehash

* バージョン確認
ruby --version
rails -v
gem list

* コマンド確認
rbenv which rails and which rails

* クラス・関数確認
ri 調べる対象

* 動作環境確認
コンソール上でRails.env

* ymlファイル確認（コンソール上）
y I18n.load_path
bin/spring stop

* unicorn
sudo bundle exec unicorn_rails -c config/unicorn.rb -E development -D
sudo bundle eunicorn_rails -c config/unicorn.rb -E production -D
ps -ef | grep unicorn
kill -QUIT [PID]
sudo bundle exec rake unicorn:stop
sudo bundle exec rake unicorn:start

* WEBrickを強制終了
ps -C ruby w
kill -KILL 11825

* nginx
/etc/nginx/nginx.conf
ps aux | grep -e nginx
sudo service nginx restart

* ルート確認
http://localhost:3000/rails/info/routes
/info/routes
bundle exec rake routes
rails routes

* バージョン管理
gem install bundler

* マイグレーション
`
test  
test
`
rake db:create
rake db:migrate:status
rake db:rollback
rake db:rollback STEP=1
rake db:migrate VERSION=0
rake db:drop
rake db:test:clone

rails g model Organizer organizer_id:integer:unique:index organizer_name:string mail_address:string:unique rake db:migrate
rails g controller hello index
rails g migration AddPictureToBooks picture:string
rails g scaffold User user_id:integer:unique:index user_name:string mail_address:string:unique  password_digest:string remember_digest:string  icon:text
rails g migration change_limit_message_of_doctorsmessages
rails d model Organizer
rails d scaffold User
`
