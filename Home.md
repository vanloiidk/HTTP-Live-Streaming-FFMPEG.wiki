Welcome to the HTTP-Live-Streaming-FFMPEG wiki!
##log-in to VPS
```
ssh root@(VPS-IP-here)

adduser server

usermod -aG sudo server

#sfdfs
```
## Create necessary folder
```
/home/loi-|
          |-Tutorials-|
                      |-stream-|
                               |-storage-|
                                         |-live
          |-HTML
```
```
mkdir -p /home/$(whoami)/{Tutorials/stream/storage/live,HTML}
```
## Install Nginx
```
sudo apt install linuxbrew-wrapper
brew tap denji/nginx
brew install nginx-full --with-rtmp-module --with-debug
```
## Add Nginx Bin to bashrc
```
export PATH="/home/loi/.linuxbrew/bin:$PATH"
source ~/.bashrc
```
## Config nginx on /home/loi/.linuxbrew/etc/nginx/nginx.conf flie:
```
worker_processes  auto;



events {
    worker_connections  1024;
}

# RTMP Config

rtmp {
    server {
        listen 1935; # Listen on standard RTMP port
        chunk_size 4000;
        application live{
            live on;
            deny play all;
            push rtmp://localhost/play;
            #on_publish http://localhost:3001/api/on-live-auth;
            #on_publish_done http://localhost:3001/api/on-live-done;
        }
        application play {
            live on;
            # Turn on HLS
            hls on;
            hls_nested on;
            hls_fragment_naming system;
            #hls_path /home/loi/Sites/mnt/hls/;
            hls_path /home/loi/Tutorials/stream/storage/live/;
            hls_fragment 3;
            hls_playlist_length 60;

            # disable consuming the stream from nginx as rtmp
            deny play all;
            #only allow from local
            allow publish 127.0.0.1;
            deny publish all;
        }
    }
}
# End RTMP Config

http {

    default_type  application/octet-stream;
    sendfile off;
    tcp_nopush on;
    server{
        listen 3001 default_server;
        listen [::]:3001 default_server;
        root /home/loi/HTML/;
        index index.html;
        server_name livestream.com;
        location / {
            try_files $uri $uri/ 404;
        }
    }

    server {
        listen 3002;

        location /live {

            # Disable cache
        add_header Cache-Control no-cache;

        # CORS setup
        add_header 'Access-Control-Allow-Origin' '*' always;
        add_header 'Access-Control-Expose-Headers' 'Content-Length';

        # allow CORS preflight requests
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Max-Age' 1728000;
            add_header 'Content-Type' 'text/plain charset=UTF-8';
            add_header 'Content-Length' 0;
            return 204;
        }

        types {
            application/vnd.apple.mpegurl m3u8;
            video/mp2t ts;
        }


            root /home/loi/Tutorials/stream/storage/;

        }
    }

    include servers/*;
}

#user  nobody;
##worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


##events {
##    worker_connections  1024;
##}


##http {
##    include       mime.types;
##    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

##    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
##    keepalive_timeout  65;

    #gzip  on;

##    server {
##        listen       8080;
##        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

##        location / {
##            root   html;
##            index  index.html index.htm;
##        }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
##        error_page   500 502 503 504  /50x.html;
##        location = /50x.html {
##            root   html;
##        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        #location ~ \.php$ {
        #    root           html;
        #    fastcgi_pass   127.0.0.1:9000;
        #    fastcgi_index  index.php;
        #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
        #    include        fastcgi_params;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
##    }


    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}
##    include servers/*;
##}

```

## Web site
create file index.html in HTML folder and add flowing command
```
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8"/>
    <title>Video Streaming Demonstration</title>
</head>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css"
    integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">

<body>
    <div class="container">
        <div>
            <h1>Video Streaming Demonstration</h1>
            <video id="video" controls="True" autoplay="False"></video>
        </div>

        <hr>
    </div>
</body>
<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
<script>
    var video = document.getElementById('video');
    var host = "67.205.152.45"
    var port = "3002"
    var path = "/live/loi/index.m3u8"
    if (Hls.isSupported()) {
        var hls = new Hls();
        hls.loadSource(`http://${host}:${port}${path}`);
        hls.attachMedia(video);
        hls.on(Hls.Events.MANIFEST_PARSED, function () {
            video.play();
        });
    } else {
        console.log("HLS is not supported")
    }
</script>

</html>

```

## Start nginx
```
nginx
```
## Live Streaming
you can use any kind of live streaming which supports rtmp protocol and stream to your ip 
for example: rtmp://67.205.152.45/live/{your channel}
In my case, I used ffmpeg on ubuntu 18.04:
You can install ffmpeg on ubuntu by cmd:
```
sudo apt install ffmpeg
```
For desktop live streaming, use cmd:
```
ffmpeg -f alsa -i pulse -f x11grab -s 1366x768 -r 30 -i :0.0+0,0 -vf "movie=/dev/video0:f=video4linux2, scale=240:-1, fps, setpts=PTS-STARTPTS [movie]; [in][movie] overlay=main_w-overlay_w-2:main_h-overlay_h-2 [out]" -vcodec libx264 -crf 20 -preset veryfast -minrate 150k -maxrate 500k -s 960x540 -c:a aac -ar 44100 -ab 96000 -threads 0 -f flv - | tee name.flv | ffmpeg -i - -codec copy -f flv -metadata streamName=livestream rtmp://67.205.152.45/live/loi

```
You may to change the parameter 1366x768 to your desktop resolution and (rtmp://67.205.152.45/live/loi) to your channel which I mentioned before.

You can also use ubuntu pulseaudio to change the input audio from default (microphone) to monitor of buildin audio

## Test server
Access {your server IP}:{port} by web browser for watching live stream.
for this tutorial is http://67.205.152.45:3001