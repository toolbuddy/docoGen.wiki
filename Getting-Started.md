# Environment 
* Support `Windows`, `Linux`.

# Prerequisite
1. Download [`MikTex`](https://miktex.org/download) and install on your working environment.
    * On Linux:
    ```bash
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys D6BC243565B2087BC3F897C9277A7293F59E4889
    echo "deb http://miktex.org/download/ubuntu xenial universe" | sudo tee /etc/apt/sources.list.d/miktex.list
    sudo apt update
    sudo apt install miktex
    ```
   * ***Or Linux User can run the script: `bash install_dep.sh` in the root of repository to install all the dependency.***



2. Download [`node.js`](https://nodejs.org/en/) on your working environment.
3. And then using example in `README.md` and `example/` to test the result !

# Using docogen editor
* (wait until beta version release!)


# Run DocoGen in your code
* You can see the `example/` directory in the repository. (the demo to use docoGen in your computer)
* An example on Linux platform.
* First run will take a few minutes to install the LaTeX packages.

> Notice: 
> 
> 1. Linux can't support Chinese package! 
> 2. Image path is now support absolutive/relative! (See more in [issue #3](https://github.com/toolbuddy/docoGen/issues/3))