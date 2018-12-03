
Enumerating project IDs related to a particular region will allow us to kickstart data collection.  From project IDs we can descend to tasks and then to buildings and map tiles.  

This API retrieves all project IDs matching a particular keyword:
```
curl -H "Accept-Language: en" -XGET "https://tasks.hotosm.org/api/v1/project/search?mapperLevel=ALL&textSearch=Ayeyarwady"
```

