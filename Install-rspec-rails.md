1.  Add rspec-rails to the Gemfile:

    ```
    group :development, :test do
      gem 'rspec-rails', '~> 3.6'
    end
    ```

1.  `$ bundle install`
1.  `$ rails generate rspec:install`

     This adds the following files which are used for configuration:

     ```
     .rspec
     spec/spec_helper.rb
     spec/rails_helper.rb
     ```

1.  Use the rspec command to run specs:

    `$ bundle exec rspec`