[SimpleElastix](https://simpleelastix.github.io/) is a python project by [Kasper Marstal](https://github.com/kaspermarstal), Erasmus Medical Center, Rotterdam.

[[https://github.com/rcasero/doc/blob/master/figures/simpleelastix.png|alt=SimpleElastix logo]]

It basically extends [SimpleITK](http://www.simpleitk.org/) with an interface to the [Elastix](http://elastix.isi.uu.nl/) image registration toolbox.

[[https://github.com/rcasero/doc/blob/master/figures/elastix-logo.gif|alt=Elastix logo]]

Here are some notes on the features, bugs, pros and cons of SimpleElastix (although it provides an interface also for C++, Java, R, Ruby, Lua, Tcl and C#, we are interested in Python in our case).

These notes refer to SimpleElastix [v1.0.1, commit abf921e](https://github.com/SuperElastix/SimpleElastix/tree/abf921e3eb49f62d565a5171a5d52c5885821010). Later versions may have fixed some of the issues.

## Long build time for linux.

SimpleElastix provides [a python wheel with Windows libraries](https://sourceforge.net/projects/simpleelastix/). However, for linux the whole project needs to be built, and this takes ~1 h in a modern computer with 4 cores.

We have found convenient writing a small bash script [build_SimpleElastix.sh](https://github.com/rcasero/pysto/blob/master/build_SimpleElastix.sh) that downloads the most recent code, installs dependencies in Ubuntu, creates a local conda environment and allows separate builds for different python builds, e.g.

```
./build_SimpleElastix.sh 2.7
./build_SimpleElastix.sh 3.6
```

Our build enables OpenMP for speed at run time of elastix, and disables building tests, docs and examples, to speed up the build. It also disables shared libraries to avoid trouble with library linking in local environments.

It is then possible to install those SimpleElastix builds in different local environments running e.g.

```
source activate my_conda_local_environment
cd ~/Downloads/SimpleElastix/build_3.6/SimpleITK-build/Wrapping/Python/Packaging
python setup.py install
```

## Separate full builds for each python version

I have been unsuccessful at figuring out a way to build the bulk of SimpleElastix once, which is slow, and then quickly generate python bindings for separate python versions.

I opened [SimpleElastix issue #142](https://github.com/SuperElastix/SimpleElastix/issues/142) in case somebody knows how to do it.

## Saving transformation results

Once you have computed a registration, you can extract the transform solution with

```
affineTransform = affineElastixImageFilter.GetTransformParameterMap()[0]

type(affineTransform)
SimpleITK.SimpleITK.ParameterMap
```

This type is a `SwigPyObject`, an interface to a C++ object, that cannot be serialised by `pickle`, so it cannot be directly saved like this

```
import pickle
    
with open('/tmp/foo.pickle', 'wb') as f:
    pickle.dump(affineTransform, f, pickle.HIGHEST_PROTOCOL)

TypeError: can't pickle SwigPyObject objects
```

Instead, you save it as a text parameter file like this

```
sitk.WriteParameterFile(affineTransform, '/tmp/foo.txt')
```

You can then reload it like

```
affineTransform = sitk.ReadParameterFile('/tmp/foo.txt')
```


## There's a bug that prevents composition of transformations

If you want to compose two transformation in Transformix, the first transformation is simply ignored.

```
transformixFilter = sitk.TransformixImageFilter()
transformixFilter.SetTransformParameterMap(rigidTransform)
transformixFilter.AddTransformParameterMap(affineTransform)
transformixFilter.SetMovingImage(imhisto_gray)
transformixFilter.Execute()
```

This is reported as bugs in issues [#140](https://github.com/SuperElastix/SimpleElastix/issues/140) and [#102](https://github.com/SuperElastix/SimpleElastix/issues/102).

## SimpleElastix and SimpleITK transformations are incompatible

* SimpleElastix transformations: type `SimpleITK.SimpleITK.ParameterMap`
* SimpleITK transformations: type e.g. `SimpleITK.SimpleITK.AffineTransform`

These two classes describe transformations in a different way, and should not be mixed.
