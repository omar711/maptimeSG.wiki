Grabbing map tiles is usually simple enough.  For example, here is a tile from the Ayeyarwady delta region: 

![tile from the Ayeyarwady delta region](https://ecn.t2.tiles.virtualearth.net/tiles/a1322021130001120320.jpeg?g=587&mkt=en-gb&n=z)

The URL for the tile above is `https://ecn.t2.tiles.virtualearth.net/tiles/a1322021130001120320.jpeg?g=587&mkt=en-gb&n=z`, but note that this might change over time.  

To do this correctly we'll need to use the Bing API.  This [Metadata API](https://msdn.microsoft.com/en-us/library/ff701716.aspx) might be what we need.  It needs testing, and ideally we'd be able to query by bounding box, rather than a centre point.   See also these useful [overview notes on Bing Maps](https://msdn.microsoft.com/en-us/library/bb259689.aspx) themselves.

An API key is needed from [Bing Maps Portal](https://www.bingmapsportal.com).

Here's an example API call that'll return a single tile's metadata, including the image URL:

```
https://dev.virtualearth.net/REST/V1/Imagery/Metadata/Aerial/16.851862450285,95.7293701000399?zl=15&o=json&key=<BING KEY>
```

changing the zoom level gives a series of images:

![Image Tile](http://ecn.t3.tiles.virtualearth.net//tiles//a132201222203023.jpeg?g=6748) ![Image Tile](http://ecn.t2.tiles.virtualearth.net//tiles//a1322012222030232.jpeg?g=6748) ![Image Tile](http://ecn.t1.tiles.virtualearth.net//tiles//a13220122220302321.jpeg?g=6748) ![Image Tile](http://ecn.t1.tiles.virtualearth.net//tiles//a132201222203023211.jpeg?g=6748) ![Image Tile](http://ecn.t1.tiles.virtualearth.net//tiles//a1322012222030232111.jpeg?g=6748)

The challenge here will be identifying the correct set of centre points to create the full grid of map tiles to cover a validated region at our desired zoom level.  I'm sure it's been done elsewhere so some reading is in order.

### Computing the tile for a given coordinate

This is based on [instructions from Bing](https://msdn.microsoft.com/en-us/library/bb259689.aspx?f=255&MSPPError=-2147217396).

Example: we have a building with a corner located at:  `16.8285533, 94.7808001`.  Let's choose a suitable zoom level to work with, `17`.  Converting our coordinates to pixel coordinates:

```
pixelX = ((94.7808001 + 180) / 360) * 256 * 2^17 = 25611426.8662807

sinLatitude = sin(16.8285533 * pi / 180) = 0.28950884
pixelY = (0.5 - ln((1 + 0.28950884) / (1 - 0.28950884)) / (4 * pi)) * 256 * 2^17 = 15185629.9145037
```

These are large because they are pixel coordinates on the world map.  Next we convert from pixel coordinates to tile coordinates:

```
tileX = floor(25611426.8662807 / 256) = 100044
tileY = floor(15185629.9145037  / 256) = 59318
```

Converting to base 2, we get:

```
tileX_2 = 11000011011001100
tileY_2 = 01110011110110110
```

Interleaving, starting with Y:

```
0111101000001111101101101001111000
```

and finally, convert to base 4:

```
quadkey = 13220033231221320 
```

Swapping this key into one of the image urls from earlier:

```http://ecn.t1.tiles.virtualearth.net//tiles//a13220033231221320.jpeg?g=6748```

![Located tile](http://ecn.t1.tiles.virtualearth.net//tiles//a13220033231221320.jpeg?g=6748)

We'll need to do similar work to convert all building coordinates into pixel coordinates for this image, such that we can "draw" buildings on our retrieved map tiles. 

