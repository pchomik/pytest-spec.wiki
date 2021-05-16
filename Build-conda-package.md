# Build conda package

## Requirements

* pytest-spec source code
* docker

## Build process

1. Pull docker image

```
sudo docker pull continuumio/miniconda3:4.7.10
```

2. Run container

```
sudo docker run -it --rm -v "$(pwd)":/mnt continuumio/miniconda3:4.7.10
```

3. Install conda-build

```
conda install -y conda-build
```

4. Build package

```
cd /mnt/conda
conda-build .
```