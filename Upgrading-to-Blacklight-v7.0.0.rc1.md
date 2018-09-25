1.  Add `gem 'blacklight', '~> 7.0.0.rc1'` to the Gemfile
1.  `$ gem install blacklight --pre`
1.  `$ bundle update blacklight`
1.  `$ bundle install`
1.  `$ rails generate blacklight:install --devise --marc --solr_version=7.3.0`
  1. say "N" to all the solr stuff, yes to all blacklight stuff
  1. `rm /Users/cdm32/Projects/psulib_blacklight/db/migrate/20180713122145_add_devise_to_users.rb`
1.  `$ rake db:reset db:migrate`
1.  `$ bundle exec solr_wrapper`
1.  `$ rail s`

## Issues we hit during upgrade:

### https://github.com/projectblacklight/blacklight/issues/1868

### undefined method `add_show_tools_partial` for CatalogController:Class

![Screen_Shot_2018-07-13_at_8.35.36_AM](https://github.com/psu-libraries/psulib_blacklight.wiki/uploads/Screen_Shot_2018-07-13_at_8.35.36_AM.png)

Fixed by adding `include Blacklight::DefaultComponentConfiguration` to catalog_controller.rb
per release notes: https://github.com/projectblacklight/blacklight/releases/tag/v7.0.0.rc1

### If you don't remove the below migration you get this:

```
➜  psulib_blacklight git:(blv7.0) ✗ rails db:migrate
== 20180713122145 AddDeviseToUsers: migrating =================================
-- change_table(:users)
rails aborted!
StandardError: An error has occurred, this and all later migrations canceled:

SQLite3::SQLException: duplicate column name: email: ALTER TABLE "users" ADD "email" varchar DEFAULT '' NOT NULL
/Users/cdm32/Projects/psulib_blacklight/db/migrate/20180713122145_add_devise_to_users.rb:7:in `block in up'
/Users/cdm32/Projects/psulib_blacklight/db/migrate/20180713122145_add_devise_to_users.rb:5:in `up'
/Users/cdm32/Projects/psulib_blacklight/bin/rails:9:in `require'
/Users/cdm32/Projects/psulib_blacklight/bin/rails:9:in `<top (required)>'
/Users/cdm32/Projects/psulib_blacklight/bin/spring:15:in `<top (required)>'
bin/rails:3:in `load'
bin/rails:3:in `<main>'

Caused by:
ActiveRecord::StatementInvalid: SQLite3::SQLException: duplicate column name: email: ALTER TABLE "users" ADD "email" varchar DEFAULT '' NOT NULL
/Users/cdm32/Projects/psulib_blacklight/db/migrate/20180713122145_add_devise_to_users.rb:7:in `block in up'
/Users/cdm32/Projects/psulib_blacklight/db/migrate/20180713122145_add_devise_to_users.rb:5:in `up'
/Users/cdm32/Projects/psulib_blacklight/bin/rails:9:in `require'
/Users/cdm32/Projects/psulib_blacklight/bin/rails:9:in `<top (required)>'
/Users/cdm32/Projects/psulib_blacklight/bin/spring:15:in `<top (required)>'
bin/rails:3:in `load'
bin/rails:3:in `<main>'

Caused by:
SQLite3::SQLException: duplicate column name: email
/Users/cdm32/Projects/psulib_blacklight/db/migrate/20180713122145_add_devise_to_users.rb:7:in `block in up'
/Users/cdm32/Projects/psulib_blacklight/db/migrate/20180713122145_add_devise_to_users.rb:5:in `up'
/Users/cdm32/Projects/psulib_blacklight/bin/rails:9:in `require'
/Users/cdm32/Projects/psulib_blacklight/bin/rails:9:in `<top (required)>'
/Users/cdm32/Projects/psulib_blacklight/bin/spring:15:in `<top (required)>'
bin/rails:3:in `load'
bin/rails:3:in `<main>'
Tasks: TOP => db:migrate
(See full trace by running task with --trace)
```
![Screen_Shot_2018-07-13_at_8.30.05_AM](/uploads/9ae149c8d728fb7c2b5b24dac836965c/Screen_Shot_2018-07-13_at_8.30.05_AM.png)

### Undefined variable: "$padding-xs-horizontal".

```Showing /Users/bzk60/.rbenv/versions/2.5.1/lib/ruby/gems/2.5.0/gems/blacklight-7.0.0.rc1/app/views/layouts/blacklight/base.html.erb where line #21 raised:

Undefined variable: "$padding-xs-horizontal".```

```ActionView::Template::Error (Undefined variable: "$padding-xs-horizontal".):
    18:
    19:     <title><%= render_page_title %></title>
    20:     <%= opensearch_description_tag application_name, opensearch_catalog_url(format: 'xml') %>
    21:     <%= favicon_link_tag %>
    22:     <%= stylesheet_link_tag "application", media: "all" %>
    23:     <%= javascript_include_tag "application" %>
    24:     <%= csrf_meta_tags %>

app/assets/stylesheets/blacklight.scss:4```

~~For now fixed the below issue by overriding blacklight_marcs.scss and commenting out `padding:0 $padding-xs-horizontal;` and `padding: $nav-link-padding;`~~

Added this temporary fix to this issue for bootstrap 4 compatibility: https://github.com/projectblacklight/demo.projectblacklight.org/pull/10/files.