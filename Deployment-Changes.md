# Update Procedure
1) cd ~/super-duper-bassoons
2) git pull
3) pip install -r requirements.txt
4) sudo systemctl restart sdb.service

# Gunicorn Configuration
1) sudo nano /etc/systemd/system/sdb.service
2) [Unit]
Description=Gunicorn instance to serve homesite web project
After=network.target

[Service]
User=pi
Group=www-data
WorkingDirectory=/home/pi/flask-idea-homesite
Environment="PATH=/home/pi/flask-idea-homesite/homesite/bin"
ExecStart=/home/pi/flask-idea-homesite/homesite/bin/gunicorn --workers 3 --bind unix:homesite.sock -m 007 main:app

[Install]
WantedBy=multi-user.target
3) sudo systemctl start sdb.service
4) sudo systemctl enable sdb.service
5) sudo systemctl status sdb.service

# Nginx Configuration
1) sudo nano /etc/nginx/sites-available/sdb
2) server {
    listen 80;
    listen [::]:80;
    server_name idea.nighthawkcodingsociety.com;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/pi/flask-idea-homesite/homesite.sock;
    }
}
3) sudo ln -s /etc/nginx/sites-available/sdb /etc/nginx/sites-enabled
4) sudo nginx -t
5) sudo systemctl restart nginx
6) sudo systemctl status nginx
7 To quit, type q in terminal
