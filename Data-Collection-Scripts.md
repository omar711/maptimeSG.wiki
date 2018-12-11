This page contains usage notes and examples for the scripts used to collect map tiles and verified building polygons.  Note that most of these scripts contain little error handling as they are largely one-off runs.

## Install

You'll need `python 3+` with `pip` and `virtualenv`.  The following should get you started:

The following should get you started on Mac:

```
virtualenv env
source env/bin/activate

pip install jupyter ipython numpy scipy scikit-learn geojson requests opencv-contrib-python matplotlib tqdm

# tensorflow
pip install https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-1.12.0-py3-none-any.whl
pip install tensorflow-hub
```


## Enumerate Projects

Use this to fetch a list of projects and store away project details for later use.

```
python scripts/enumerate_projects.py  -t Ayeyarwady
Found 40 matches.  Saving output to data/projects/Ayeyarwady.json
```

## Get Region Information

Will fetch region information for every project given as input.  Use the JSON file saved by the `enumerate_projects` tool as input to this.  

Example usage:

```
python scripts/get_project_regions.py -p data/projects/Ayeyarwady.json
Looking up information for region 5364, saving to data/regions/5364.json
.
.
.
Looking up information for region 2469, saving to data/regions/2469.json
```


## Get Validated Task Bounds

Filters a region's tasks to include only `VALIDATED` ones.  Outputs a csv containing `taskId` and a bounding box, expressed as min/max latitude and longitude.

```
python scripts/get_validated_task_bounds.py -p data/regions/2469.json
Written 696 validated tasks out of 886 total, to data/validated_tasks/2469-tasks.csv
```

Example output looks like this:

```
taskId, min_lat, min_lon, max_lat, max_lon
746,16.8245079588,94.7774954283,16.8295079588,94.7824954283
735,16.8345079588,94.7074954283,16.8395079588,94.7124954283
```

This data should guide the subsequent lookup of map tiles.

You can run through a whole directory of project inputs with something like this:

```
for project in `ls -1 data/regions/`; do echo "Project: $project" && python scripts/get_validated_task_bounds.py -p "data/regions/$project"; done

wc -l data/validated_tasks/*
...
14332
```

That means we have 14332 tasks that we can pull data from.  Each should contain many map tiles and many buildings.

## Get Building Geometries per Task

This will find all buildings that lie within the bounding box of any task.  It'll generate a lot. 

Example usage:

```
python scripts/collect_building_geometries.py -t data/validated_tasks/2469-tasks.csv
Looking up buildings for task 746, project 2469
Looking up buildings for task 735, project 2469
.
.
.
Looking up buildings for task 391, project 2469
Written 29247 buildings to data/validated_buildings/2469-746-buildings.csv
```

In this project we have 696 validated tasks so it'll query Overpass 696 times, in each case pulling a list of all 29,247 buildings stored in that task area.  

Once again, you can trawl a whole set of projects using:

```
for project in `ls -1 data/validated_tasks/`; do echo "Project: $project" && python scripts/collect_building_geometries.py -t "data/validated_tasks/$project"; done
```

This is an overnight run, processing all validated tasks from the 40 Ayeyarwady projects we looked up to begin with.  It resulted in output of `545,179` validated building polygons.  The next step is to find the corresponding map tiles.

## Get Map Tiles for Task

This will pull map tiles that cover a given task, at a specified level of zoom.  Usage looks like:

```
python scripts/fetch_bing_tiles.py -t data/validated_tasks/2469-tasks.csv -z 18
Created output folder at data/map_tiles/2469/746/18
Written 20 images to data/map_tiles/2469/746/18
```

The output folder follows the pattern: `{project_id} / {task_id} / {zoom_level}`.  

Similar to above, we can run this for a whole project using:

```
for project in `ls -1 data/validated_tasks/`; do echo "Project: $project" && python scripts/fetch_bing_tiles.py -t "data/validated_tasks/$project" -z 18; done
```

Run this once for each level of zoom we require, which I believe means 17, 18, 19.  I might skip 19 as it will generate a lot of data and take around 7 days.

## Generate Training and Truth

This script starts with validated buildings.  It then finds corresponding map tiles, draws a separate black and white image containing building outlines, and saves both images alongside one another. 

Usage looks like:

```
python scripts/generate_training_and_truth.py -b data/validated_buildings/2469-746-buildings.csv -z 18 -m data/map_tiles/
Found 2951 map tiles containing complete quadkeys. Writing output under data/training
100%|███████████████████████████████████████████████████████████| 2951/2951 [00:12<00:00, 238.67it/s]
```

And you'll have an output folder structure following the `{project_id} / {task_id} / {zoom_level}` pattern.  Each map tile is associated with its corresponding `truth` file by filename convention.  If you have a tile named `a132200332321103332.jpeg`, its truth will be stored in `a132200332321103332_truth.jpeg`.  

Also, as before, you can run this across a whole set of projects using:

```
for project in `ls -1 data/validated_buildings/`; do echo "Project: $project" && python scripts/generate_training_and_truth.py -b "data/validated_buildings/$project" -z 18 -m data/map_tiles/; done
```
