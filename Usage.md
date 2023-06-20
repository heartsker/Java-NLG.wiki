### I have docker image with tag:

You can use this docker image!

```
./run.sh docker-run <tag> "<prompt>"
```

OR

```
docker run --rm medved:<tag> "<prompt>"
```

### I don't have docker image with tag:

You can create the image of the medved with your own settings for yourself.

For example, you have a dataset of jokes, you can create your docker image 

```
./run.sh docker-build --dataset <path_to_jokes_dataset> --length <your_number> --depth <your_number> <your_tag>
```

And then use this image

```
./run.sh docker-run <your_tag> "<your_prompt>"
```