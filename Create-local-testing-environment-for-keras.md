# Introduction

Keras uses Travis to automatically run test units on pull requests. You can create a keras docker, but it requires `nvidia-docker`, that in Ubuntu can only be installed in Long Term Support (LTS) versions. 

Thus, for that reason or another reason (I have made a note at the end for other issues with the keras docker in Ubuntu), you may want to create a simple local testing environment for keras. Here are my notes to create the testing environment.

# Some issues with the keras docker in Ubuntu

 * Edit `keras/docker/Makefile`, adding `--network host` to the build, because otherwise my computer cannot reach ubuntu servers
```Makefile
docker build -t keras --build-arg python_version=$(PYTHON_VERSION) ...
```
 * Edit `keras/docker/Dockerfile`, replacing 
```
git clone git://github.com/
```
with
```
git clone http://github.com/
```
and replacing 
```
pip install git+git://github.com/keras-team/keras.git
```
with
```
pip install git+http://github.com/keras-team/keras.git
```
because otherwise the `git` and `pip` commands time out without completing.