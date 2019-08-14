#### Database

https://alexurquhart.com/post/set-up-postgis-with-docker/

sudo docker run --name=postgis -d -e POSTGRES_USER=gis -e POSTGRES_PASS=password -e POSTGRES_DBNAME=gis -e ALLOW_IP_RANGE=0.0.0.0/0 -p 5432:5432 -v pg_data:/var/lib/postgresql kartoza/postgis:9.6-2.4

###### Remove EVERYTHING dockerwise
sudo docker system prune -a