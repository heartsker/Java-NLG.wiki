```
./run.sh build

./run.sh test

./run.sh local-build

./run.sh local-run --dataset <path> --maxlength <number> --depth <number> "<prompt>"

./run.sh docker-build --dataset <path> --maxlength <number> --depth <number> <tag>

./run.sh docker-run <tag> "<prompt>"
```