# Insight Toolkit (ITK) C++ programs

The National Library of Medicine [Insight Segmentation and Registration Toolkit (ITK)](https://itk.org/) is a comprehensive collection of C++ classes.

It has a 550 page [ITK Software Guide](http://www.itk.org/ItkSoftwareGuide.pdf) that provides detailed information about its code, with [tutorials](http://www.itk.org/HTML/Tutorials.htm) and a Getting Started [(HTML)](http://www.itk.org/CourseWare/Training/GettingStartedI-WebPage/index.htm) [(PDF)](http://www.itk.org/CourseWare/Training/GettingStarted-I.pdf) slide presentation.

Typical usage is that you install ITK, and then write a C++ file, and build it with CMake to produce a binary (executable). Depending on the program you write, the C++ file can look a bit like this [ImageRegistrationMethod.cxx example](https://itk.org/Wiki/ITK/Examples/Registration/ImageRegistrationMethod#ImageRegistrationMethod.cxx)

```
#include "itkCastImageFilter.h"
#include "itkEllipseSpatialObject.h"
#include "itkImage.h"
#include "itkImageRegistrationMethod.h"
...
typedef itk::Image< PixelType, Dimension >  ImageType;
...
int main(int, char *[] )
{
  //  The transform that will map the fixed image into the moving image.
  typedef itk::TranslationTransform< double, Dimension > TransformType;
 
  //  An optimizer is required to explore the parameter space of the transform
  //  in search of optimal values of the metric.
  typedef itk::RegularStepGradientDescentOptimizer       OptimizerType;
...
  // Create components
  MetricType::Pointer         metric        = MetricType::New();
  TransformType::Pointer      transform     = TransformType::New();
  OptimizerType::Pointer      optimizer     = OptimizerType::New();
  InterpolatorType::Pointer   interpolator  = InterpolatorType::New();
  RegistrationType::Pointer   registration  = RegistrationType::New();
 
  // Each component is now connected to the instance of the registration method.
  registration->SetMetric(        metric        );
  registration->SetOptimizer(     optimizer     );
  registration->SetTransform(     transform     );
  registration->SetInterpolator(  interpolator  );
...
}
```

Then to describe the build you write a file like this [CMakeLists.txt example](https://itk.org/Wiki/ITK/Examples/Registration/ImageRegistrationMethod#CMakeLists.txt)

```
cmake_minimum_required(VERSION 2.8)
 
project(ImageRegistrationMethod)
 
find_package(ITK REQUIRED)
...
add_executable(ImageRegistrationMethod ImageRegistrationMethod.cxx)
...
```

To build the program you run something like

```
mkdir build
cd build
cmake ..
make
```

And then, depending on you've defined input arguments in your program, running it can look a bit like this:

    ./ImageRegistrationMethod fixed.tif moving.tif

## Pros

* Large number of image processing methods, including segmentation and registration.
* Pre-compiled packages available in many distributions, 

## Cons

* Very long code files, with complex template usage.
* More difficult to debug.
* Building ITK from source takes a long time (~1 h in a modern computer with 4 cores).

# Insight Toolkit python bindings

There are [ITK python bindings](https://itk.org/ITKSoftwareGuide/html/Book1/ITKSoftwareGuide-Book1ch3.html#x32-420003.7).

This allows writing ITK programs in python, almost as a direct translation of the C++ syntax.

```
...
    PixelType = itk.UC 
    Dimension = 2
    ImageType = itk.Image[PixelType, Dimension]
  
    reader = itk.ImageFileReader[ImageType].New() 
    reader.SetFileName(inputImage)
  
    StructuringElementType = itk.FlatStructuringElement[Dimension] 
    structuringElement = StructuringElementType.Ball(radiusValue)
...
```