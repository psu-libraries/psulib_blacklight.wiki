We are not using this

1.  Uncomment the below line from your Gemfile:

    `$ gem 'capistrano-rails', group: :development`

1.  Run

    ```
    $ bundle
    $ cap install 
    ```
1.  You should get the following:

    ```
    mkdir -p config/deploy
    create config/deploy.rb
    create config/deploy/staging.rb
    create config/deploy/production.rb
    mkdir -p lib/capistrano/tasks
    create Capfile
    Capified
    ```
1.  Steps so far will be done once and along with further changes all should be pushed to Git.

*Note: Learn more about Capistrano https://github.com/capistrano/capistrano/blob/master/README.md* 

Good intro: https://www.youtube.com/watch?v=UQj_01dnEiw