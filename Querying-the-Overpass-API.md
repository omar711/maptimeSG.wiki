We can collect building polygons using the [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API).  What follows are some notes/exploration on its usage. 

I started out by using an [interactive interpreter](http://overpass-turbo.eu/) so that I could figure out the APIs.  You'll need to focus the map on a suitable area that isn't too large.  I approximated one of the task areas by zooming to an arbitrary part of the Ayeyarwady Delta region.

This is the query I'm using:

```
[out:json][timeout:25];
(
  way[building=yes](16.8020079588,94.7424954283,16.8045079588,94.7449954283);
  node(w);
);

out body;
>;
```

Running the query highlights all buildings within the bounding box specified `(50.69,7.05,50.70,7.10)` and returns data that looks like this:

```
{
  "version": 0.6,
  "generator": "Overpass API 0.7.55.4 3079d8ea",
  "osm3s": {
    "timestamp_osm_base": "2018-11-13T08:55:02Z",
    "copyright": "The data included in this document is from www.openstreetmap.org. The data is made available under ODbL."
  },
  "elements": [

{
  "type": "node",
  "id": 5232934228,
  "lat": 16.1383822,
  "lon": 94.9397551
},

...

{
  "type": "way",
  "id": 541077304,
  "nodes": [
    5232961884,
    5232961885,
    5232961886,
    5232961887,
    5232961884
  ],
  "tags": {
    "building": "yes"
  }
},

...
]
}

```

Each *way* is a building, because I filtered that way in the query above.  The way contains a list of *node*s.  These nodes are also contained in the results and will allow us to transform the list of nodes into a polygon. 

If we can do this automatically, across all validated areas for a particular task (or set of them), we should have a decent set of true data specifying the location of buildings.  The next step would be to pull the relevant imagery from Bing so we can start training machine learning models.

#### Command line version of the above

If we write the contents of the above query into a file on disk, `data/sample/overpass-sample-query.post`, we can query Overpass as follows:

```
curl -XPOST https://overpass.kumi.systems/api/interpreter -d @data/sample/overpass-sample-query.post
```

