# ImageMagick 

## File size limits

[ImageMagick](https://www.imagemagick.org/script/index.php) is a suite of programs to process image files.

Limits to image size are set by file `policy.xml` (in Ubuntu 17.10, `/etc/ImageMagick-6/policy.xml`). To deal with large images, you'll have to increase those limits, from something like this

    <policymap>
      <!-- <policy domain="resource" name="temporary-path" value="/tmp"/> -->
      <policy domain="resource" name="memory" value="256MiB"/>
      <policy domain="resource" name="map" value="512MiB"/>
      <policy domain="resource" name="width" value="16KP"/>
      <policy domain="resource" name="height" value="16KP"/>
      <policy domain="resource" name="area" value="128MB"/>
      <policy domain="resource" name="disk" value="1GiB"/>

to

    <policymap>
      <!-- <policy domain="resource" name="temporary-path" value="/tmp"/> -->
      <policy domain="resource" name="memory" value="5GiB"/>
      <policy domain="resource" name="map" value="5GiB"/>
      <policy domain="resource" name="width" value="45GP"/>
      <policy domain="resource" name="height" value="45GP"/>
      <policy domain="resource" name="area" value="5GB"/>
      <policy domain="resource" name="disk" value="20GiB"/>

## Getting image metadata

    identify -verbose file.tif

## Auto-levels

    convert file.tif -channels rgb -auto-level tiff64:file_out.tif

