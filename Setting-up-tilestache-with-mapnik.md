Welcome to the tilestache wiki!

This is short write up setting up ``tilestache`` with ``mapnik``. 

docker images
=============  


There are a few docker images out there. The first one that pop up on a google search is [the one by gisce](https://hub.docker.com/r/gisce/docker-tilestache/). It a bare image and the readme explicitly states 
> Extend from this container and add your tilestache.conf. 

Some information on how to start the tilestache-server for example would have been helpful, however. 

I ended up slightly modifying the image by moving the tilestache files ``tilestache-render.py``, ``tilestache-seed.py``, ``tilestache-server.py`` to the ``/srv/tilestache`` directory. I also added a default config in the same directory. The image can be found [on the docker hub](https://hub.docker.com/r/larsinhovegas/tilestache/)


docker-compose
==============

I set up a simple docker-compose file to run the tilestache server. It is part of this repo, as well as the mapnik styles and the tilestache config file. 

The compose file points to the docker image I mentioned earlier. It maps the port 8080 (tilestache default port)  to 4455. It also creates a volume called ``tiles`` which is also the working_dir. Like this we can easily reference to our local files from the running docker.
To start the server we call the script ``/srv/tilestache/tilestache-server.py``. The  ``-i`` option change the ip address to ``0.0.0.0``, otherwise we wouldn't be able to connect the server from the browser on localhost.

```
  tiles-server:
    image: larsinhovegas/tilestache:latest
    ports:
      - 4455:8080
    volumes:
      - .:/tiles
    command: /srv/tilestache/tilestache-server.py -i '0.0.0.0' -c /tiles/config/tilestache_test.cfg
    working_dir: /tiles
```  

Mapnik styles
============
TODO

tilestache config
=================
TODO

Miscellaneous
=============
To request tiles this URL has to be used ``http://localhost:4455/{layer name}/{zoom}/{column}/{row}.{extension}``. So to see the whole extend you have to request ``http://localhost:4455/{layer name}/0/0/0.{extension}``. 

A tool that I found extremely useful is [mercantile](https://github.com/mapbox/mercantile). It has a function that based on the longitude, latitude and zoomlevel returns the tile's ``x,y,z``. 

To install run::

    $ pip install mercantile   

In a shell session

```
In [1]: import mercantile
In [2]: mercantile.tile?
Signature: mercantile.tile(lng, lat, zoom, truncate=False)
Docstring: Returns the (x, y, z) tile
File:      /usr/local/lib/python2.7/dist-packages/mercantile/__init__.py
Type:      function

In [3]: mercantile.tile(4.5504727, 52.0215892,19)
Out[3]: Tile(x=268771, y=173129, z=19)
```

This translate to the request ``http://localhost:4455/{layer name}/19/268771/173129.{extension}``  

The tilestache config specifies a cache directory:

```
"cache":
{
    "name": "Disk",
    "path": "/tmp/stache",
    "umask": "0000"
},
```

All generated png files will be stored here. So whenever you change the rendering style the cache needs to be wiped. Maybe mapnik has some utility option to do this automatically? Otherwise run

    docker-compose exec tiles-server rm -rf /tmp/stache

 

When using the python binding directly watch out when passing arguments to the Modestmap ``Coordinate`` object. The Tilestache [readme](https://github.com/TileStache/TileStache) gives the following example on you to get an instance

    # like http://tile.openstreetmap.org/1/0/0.png
    coord = ModestMaps.Core.Coordinate(0, 0, 1)

The object initialization looks like this

```
class Coordinate:
    MAX_ZOOM = 25

    def __init__(self, row, column, zoom):
        self.row = row
        self.column = column
        self.zoom = zoom 
```

That said it is easily assumed that a request is made up of ``/{row}/{column}/{zoom}`` which is it not! The [tilestache API](http://tilestache.org/doc/#requesting-tiles) states 

> TileStache URLs are based on a Google Maps-like scheme:

> /{layer name}/{zoom}/{column}/{row}.{extension}

I ended up with code like this that was projecting my tiles incorrectly

```
x = int(get_params['x'])
y = int(get_params['y'])
zoom = int(get_params['z'])
extension = 'png'
coord = ModestMaps.Core.Coordinate(x, y, zoom)
```

Which should have been ``coord = ModestMaps.Core.Coordinate(y, x, zoom)`` (you have to flip the parameters) 

Whereas 
```
path_info = "%s/%s/%s/%s.%s" % (layer_name, zoom, x, y, extension)
coord, extension = TileStache.splitPathInfo(path_info)[1:]
```

does yield a valid ``coord`` object. 
   

  
 
