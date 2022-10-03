## Setup pyenv (for installing different versions of Python)
- Follow the instructions here to install pyenv for MacOS from [here](https://github.com/pyenv/pyenv)
- [How pyenv works](https://github.com/pyenv/pyenv#how-it-works) : Gives an understanding of why to use pyenv.

## Setup poetry development environment for the project

- Follow this instructions to install poetry from [here](https://python-poetry.org/docs/)
- Check the version of poetry installed by using `poetry --version`. Verify that it is 1.2

## Virtual Environment setup
- Install the latest version of python using pyenv : 
`pyenv install 3.10.2`

- Set the local version of this repository (energy harvest trust code) using pyenv (to use python 3.10.2):
`pyenv local 3.10.2`
- Check the version is correct:
```
 $ pyenv versions
  system
* 3.10.2 (set by /home/sghosh/dev/dssg/code/energy_harvest_trust/.python-version)
```
Note the start next to `3.10.2` denotes the right path.
- Then to setup the poetry virtual environment for the project do:
```
poetry shell
```
If everything goes well you should see:
![image](https://user-images.githubusercontent.com/3961761/193554512-554ac2d3-34b3-40d8-8fd8-b37cfd065939.png)

- Check the gdal version installed :
  - `gdal-config --version` : If it is not `3.4.1` do the following:
    - On MacOS: `brew install gdal@3.4.1`
- To install the virtual environment now just do : `poetry install`

- To learn more about managing environments with poetry and pyenv : [Managing Environments](https://python-poetry.org/docs/managing-environments/)

## Working with Git
- How to work with Git: [Github Flow](https://docs.github.com/en/get-started/quickstart/github-flow)