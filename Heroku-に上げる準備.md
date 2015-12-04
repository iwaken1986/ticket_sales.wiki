### bin フォルダ内の各ファイルのマジックコメントからrubyバージョンを削除

```
(-) #!/usr/bin/env ruby2.2
(+) #!/usr/bin/env ruby
```

bin/bundle  
bin/rails  
bin/rake  
bin/setup


### Gemfile 修正

```
(-) gem 'sqlite3'

(+) group :development, :test do
(+)   gem 'sqlite3'
(+) end
(+) group :production do
(+)  gem 'pg'
(+)  gem 'rails_12factor'
(+) end
```



