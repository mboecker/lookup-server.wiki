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

