Note: we have only developed on Macs thus far.                                                                                                                
                                                                                                                                                              
* Get `homebrew` installed and configured using [these instructions from scholarsphere until step 12](https://github.com/psu-libraries/scholarsphere-3/wiki/Ho
w-to-Install-on-a-fresh-Mac)                                                                                                                                  
* `ruby` via `rbenv` ([Upgrading Ruby Version Using rbenv](https://github.com/psu-libraries/psulib_blacklight/wiki/Upgrading-Ruby-Version-Using-rbenv))       
* Get docker desktop installed. See https://www.docker.com/products/docker-desktop                                                                            
                                                                                                                                                              
## Development Setup                                                                                                                                          
1.  [Make sure you have ssh keys established on your machine](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#genera
ting-a-new-ssh-key)                                                                                                                                           
1.  Make sure you have docker desktop running                                                                                                                 
1.  Clone the application and install:                                                                                                                        
    ```                                                                                                                                                       
    git clone git@github.com:psu-libraries/psulib_blacklight.git                                                                                              
    cd psulib_blacklight                                                                                                                                      
    bundle install --without production test                                                                                                                  
    ```                                                                                                                                                       
                                                                                                                                                              
1.  Create the database and run the migrations                                                                                                                
    ```                                                                                                                                                       
    bundle exec rake db:create db:migrate                                                                                                                     
    ```                                                                                                                                                       
                                                                                                                                                              
1.  Start the application (showing `foreman` method, but just look at `Procfile.dev` to see what that is running if you'd rather some other method like `tmux`
)                                                                                                                                                             
    ```                                                                                                                                                       
    bundle exec foreman start -f Procfile.dev                                                                                                                 
    ```                                                                                                                                                       
                                                                                                                                                              
1. Redis is used to manage search sessions. By default, it's set to local host on the default port. If you need to                                            
   change this, you can update `settings.yml`. Otherwise, ensure that redis is running locally. You can install redis                                         
   via homebrew:                                                                                                                                              
    ```                                                                                                                                                       
    brew install redis                                                                                                                                        
    brew services start redis                                                                                                                                 
    ```                                                                                                                                                       
                                                                                                                                                              
    Note: on a Mac you may be asked by the OS if you want to allow incoming connections to Ruby. Because this is a local dev instance, you can choose to deny 
incoming connections. This configuration can be found in the Security & Privacy section of the Systems Preferences.  

## Docker-compose                                                                                                                                    [10/1911]
                                                                                                                                                              
Start up the application with all it's dependencies                                                                                                           
```                                                                                                                                                           
docker-compose up --build -d                                                                                                                                  
```                                                                                                                                                           
                                                                                                                                                              
Initialize database, solr                                                                                                                                     
```                                                                                                                                                           
docker-compose exec web bundle exec rails db:migrate                                                                                                          
docker-compose exec web bundle exec rake solr:initialize_collection                                                                                           
docker-compose exec web bundle exec rake solr:update_config
docker-compose exec web bundle exec rake solr:create_alias
```

Run Tests
```
docker-compose exec -e RAILS_ENV=test web  bundle exec rake ci
```

Go Home for the day
```
docker-compose down
```

Clean up all the volumes (start over from scratch)
```
docker-compose down -v 
```

Logs (follow)
```
docker-compose logs -f web
```

## Indexing

Use [Traject](https://github.com/psu-libraries/psulib_traject#build-an-index)


To clean out data that is being preserved explicitly run:
```
bundle exec rails solr:clean
```

## Building and Using Javascript

Follow the instructions for [How To Use Webpacker](https://github.com/psu-libraries/psulib_blacklight/wiki/How-To-Use-Webpacker) to compile javascript assets.


