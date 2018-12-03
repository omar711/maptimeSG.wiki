Here we navigate APIs to find all tasks that have been validated.  That means one human has tagged buildings and another has verified them.  This is perfect input to feed to a machine learning algorithm. 

We start with project details can be retrieved, by project ID, as follows:

```
https://tasks.hotosm.org/api/v1/project/<projectid>
```

For example:

```
https://tasks.hotosm.org/api/v1/project/5364```
```

The response has a lot but interesting to us would be the fields:

* `areaOfInterest`: this contains hundreds of lat/lon pairs. This seems to be a polygon defining the overall shape of the project region.
* `entitiesToMap`: worth checking this includes `buildings`
* `mappingTypes`: array, contains `BUILDINGS`
* **`tasks`**: the big one. 
  * `geometry`: This contains each feature square including box coordinates (5 points, first and last identical)
  * `properties`: contains a `taskStatus`, e.g. `MAPPED`, `VALIDATED`, ... 

I've saved a full [sample JSON file](data/sample/5364-validated-region.json) for the project `5364`.

### Note: Irregular Task Areas

Most areas are square and I'm assuming this is the case in our data collection scripts.  This is not always true.  Here's an example:

<img src="../../raw/master/image/irregular-region.png" alt="irregular region" width="600"/>

Some edge areas have irregular shapes.  Irregular shapes are non-rectangular ones, which we detect as having more or less than 4 corners, or as having any edges that are not vertical or horizontal lines.

We could take the maximal bounding box in such cases, but that risks us later pulling in buildings from unvalidated areas and considering them validated.  

The correct thing to do is to carry the full task polygon forward and then remove map tiles plus building geometry that falls outside of the polygon.  It'll add complexity so for now I will ignore any tasks with irregular shapes.

