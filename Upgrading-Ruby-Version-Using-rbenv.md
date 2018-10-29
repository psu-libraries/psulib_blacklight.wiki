1. Install `rbenv` (see https://github.com/rbenv/rbenv)

1.  Check available 2.5.x versions:

    `$ egrep "^\s+2\.5\.\d+$" <(rbenv install -l) | tail -1`

    If the version is not listed, then you might need to update the ruby-build:

    ```
    $ brew upgrade ruby-build
    ```  
    
    or

    ```
    $ cd ~/.rbenv
    $ git pull
    $ cd plugins/ruby-build
    $ git pull
    ```

1.  Install Ruby:
 
    `$ rbenv install 2.5.3`

1.  Check all versions:

    `$ rbenv versions` 

1.  Set it as global and/or local:
 
    `$ rbenv global 2.5.3`

    `$ rbenv local 2.5.3`

1.  Need to install bundler for each version of Ruby:

    `$ gem install bundle` 

1.  Need to run bundle install for your existing app:

    ```
    $ cd /path/to/psulib_blacklight
    $ bundle install
    ```