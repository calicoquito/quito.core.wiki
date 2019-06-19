# A few quick experiments with docker and quito.core

The following commands will spin up a zeo cluster with two clients (instance1 and instance2 running on ports 8081 and 8082

Get the data directory:
```
wget https://github.com/calicoquito/quito.core/releases/download/v00001/quito_linux.tar.gz
tar xvfz quito_linux.tar.gz
setfacl  -R -m u:500:rwX quito/quito.data
setfacl  -dR -m u:500:rwX quito/quito.data
```
Launch zeo with data:
```
docker run --name=zeo -v $(pwd)/quito/quito.data/blobstorage:/data/blobstorage -v $(pwd)/quito/quito.data/filestorage/Data.fs:/data/filestorage/Data.fs -d plone zeo 
docker run -d --name=instance1 --link=zeo -e ZEO_ADDRESS=zeo:8080 -p 8081:8080 progsmart/quito.core:latest
docker run -d --name=instance2 --link=zeo -e ZEO_ADDRESS=zeo:8080 -p 8082:8080 progsmart/quito.core:latest
```
Visit your quito.core service running on port 8081 or 8082 (these can be load balanced)

To remove these instances you can address by name.
```
docker stop instance1 instance2 zeo
docker rm instance1
docker rm instance2
docker rm zeo
```