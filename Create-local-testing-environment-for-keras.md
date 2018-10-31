# Introduction

Keras uses Travis to automatically run test units on pull requests. You can create a keras docker, but it requires [`nvidia-docker`](https://github.com/NVIDIA/nvidia-docker), that in Ubuntu can only be installed in Long Term Support (LTS) versions. (I have made a note at the end of this page for other issues with the keras docker in Ubuntu)

Thus, for that reason or another reason, you may want to create a simple local testing environment for keras. Here are my notes to create the testing environment.

Travis testing is configured via the file `.travis.yml` in the [keras github repository](https://github.com/keras-team/keras).

Basically, we are going to read the instructions in that file and replicate the configuration in a local [conda environment](https://conda.io/docs/user-guide/tasks/manage-environments.html).

We are going to use the commit version of `.travis.yml` that corresponds to a pull request we wrote for Keras 2.2.0, ["Enable element-wise weighing of outputs in model.fit(..., sample_weight=weights)"](https://github.com/keras-team/keras/pull/10775). You will need to adapt the instructions below to the version of `.travis.yml` that corresponds to your own pull request.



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