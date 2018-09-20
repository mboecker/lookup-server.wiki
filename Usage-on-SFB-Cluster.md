build container

```
./rebuild-omlbotlookup.sh 
docker tag omlbotlookup:$USER s876cnsm:5000/omlbotlookup:$USER
docker push s876cnsm:5000/omlbotlookup:$USER
```

run in foreground

```
docker run -it -p 8746:8746 --label user=$USER -c 1 --memory=8g --name=$USER-omlbotlookup omlbotlookup:$USER
```

run in background

```
docker run -d -p 8746:8746 --label user=$USER -c 1 --memory=8g --name=$USER-omlbotlookup omlbotlookup:$USER
```

import data

```
./import-full-data.sh
```

find ip

```
docker inspect --format='{{range $p, $conf := .NetworkSettings.Ports}}{{$ipport := (index $conf 0)}}{{$ipport.HostIp}}:{{$ipport.HostPort}} {{end}}' $(docker ps --filter label=user=$USER --filter name=$USER-omlbotlookup -q)
```
