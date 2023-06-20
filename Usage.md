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

### A concrete example

For example, you are a literary scholar and you want to generate beautiful phrases using the style of Tolstoy's War and Peace. 

Let's build a Docker image that allows us to do this with your specific settings:

```
./run.sh docker-build --dataset datasets/war_peace.txt --maxlength 50 --depth 6 warpeace
```

We have built an image with our Docker settings with the tag warandpeace, now we can use it in large numbers with different prompts, for example like this:

```
./run.sh docker-run warpeace "it was"
```

Translated with www.DeepL.com/Translator (free version)