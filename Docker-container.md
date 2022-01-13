### Pull and run docker container
Our container is hosted on [dockerhub](https://hub.docker.com/r/sergiocaputoo/visdrone):

`docker pull sergiocaputoo/visdrone`

It is preferable to run the container with a GPU, but if you don't have one, you can run it with a CPU without problems.
#### Run on CPU
```docker run -it --name visdrone_cpu -p 8000:8000 sergiocaputoo/visdrone```
#### Run on GPU
```docker run -it --name visdrone_cuda -p 8000:8000 --gpus all sergiocaputoo/visdrone```

### Build and run docker container
#### Run on CPU
```/docker_scripts/api```
#### Run on GPU
```/docker_scripts/api_gpu```

## Run locally without docker
### Requirements
- python 3.9
- [ffmpeg](https://www.ffmpeg.org/)

If you just want to run the api:
```bash
pip install -r requirements.txt
```