## Prerequisites

Before you start, you will need:

One Ubuntu 16.04 server, and a non-root user with sudo privileges. Follow the [Initial Server Setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04) with Ubuntu 16.04 tutorial to set this up.

Docker installed, following Steps 1 and 2 of [How To Install and Use Docker on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04).

Docker Compose installed, following Step 1 of [How To Install Docker Compose on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-16-04).


# Step 1: Clone project and install dependency.

Clone this project to your host.

By SSH:

```
cd ~
git clone git@gitlab.com:choin/cin_choin.git
```

By HTTP:

```
cd ~
git clone https://gitlab.com/choin/cin_choin.git
```

Move into the `cin_choin` directory:

```
cd ~/cin_choin
```

Use Docker's composer image to mount the directories that you will need for your Laravel project and avoid the overhead of installing Composer globally:

```
docker run --rm -v $(pwd):/app composer install
```
# Step 2: Running the Containers and Modifying Environment Settings

As a final step, though, we will make a copy of the .env.example file that Laravel includes by default and name the copy .env, which is the file Laravel expects to define its environment:

```
cp .env.example .env
```
Update content with [.env](https://gitlab.com/choin/cin_choin/wikis/.env) file.


With all of your services defined in your docker-compose file, you just need to issue a single command to start all of the containers, create the volumes, and set up and connect the networks:

```
docker-compose up -d
```
Once the process is complete, use the following command to list all of the running containers:

```
docker ps
```
You will see the following output with details about your app, webserver, and db containers:

```
af9263a4718d        f0e5012a5123        "/entrypoint.sh"         7 days ago          Up 14 minutes       0.0.0.0:3080->80/tcp                choin_web_1
a23300567869        mysql:5.7           "docker-entrypoint.s…"   7 days ago          Up 14 minutes       33060/tcp, 0.0.0.0:3006->3306/tcp   choin_db_1
```
Next, set the application key for the Laravel application with the php artisan key:generate command. This command will generate a key and copy it to your .env file, ensuring that your user sessions and encrypted data remain secure:

```
docker-compose exec choin_web_1 php artisan key:generate
```

You now have the environment settings required to run your application. To cache these settings into a file, which will boost your application's load speed, run:

```
docker-compose exec app php artisan config:cache
```

# Step 3: Migrating Data and Seeding

First, test the connection to MySQL by running the Laravel artisan migrate command, which creates a migrations table in the database from inside the container:

```
docker-compose exec choin_web_1 php artisan notifications:table

docker-compose exec choin_web_1 php artisan migrate
```

To generate configuration data, we using seeder:

```
docker-compose exec choin_web_1 php artisan db:seed --class=DummyDataSeeder
```

Last step, we must be change owner of `storage` folder to server user.

```
ocker-compose exec choin_web_1 chown -R www-data:www-data storage
```

With your Laravel application in place, you are ready for further development and experimentation.

# Upload file setup

- Change current directory into your application folder and create upload directory in your `storage` folder with path `app/public/uploads`

```
mkdir app/public/uploads
```

- Create new folder named `file` and `user` into above created folder `uploads`.

- Get your absolute path of `uploads` folder with command:

```
 cd storage/app/public/uploads && pwd
```

- Link created file to public folder with command:

```
ln -s your_absolute_path/file/ application_path/public/file

ln -s your_absolute_path/user/ application_path/public/user

ln -s your_absolute_path/comment/ application_path/public/comment

ln -s your_absolute_path/messageFile/ application_path/public/messageFile

ln -s /Users/nguyennghia/Workspaces/Projects/Sudobo/choin/resources/assets/frontend/images/ public/images

ln -s /Users/nguyennghia/Workspaces/Projects/Sudobo/choin/resources/fonts/sfpro public/css/fonts/sfpro

```

# Chat setup

Yêu cầu:
•	Cài đặt redis server

Setup server:
•	Step 1: Cài đặt laravel-echo-server
	`npm install -g laravel-echo-server`

•	Step 2: Cài đặt predis
`composer require predis/predis`

•	Step 3: Khởi tạo laravel-echo-server
`laravel-echo-server init`
![Screen_Recording_2019-06-28_at_4.56.32_PM](uploads/e90902912de67c227880b9816b532ae8/Screen_Recording_2019-06-28_at_4.56.32_PM.mov)

•	Step 4: Chạy laravel-echo-server
`laravel-echo-server start`

•	Step 5: Cài package laravel-echo
`npm install --save socket.io-client`
`npm install --save laravel-echo`


Cấu hình:
Uncomment App\Providers\BroadcastServiceProvider::class trong file config/app.php

Thêm vào file .env 
```
BROADCAST_DRIVER=redis
QUEUE_DRIVER=redis
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120
```