# Apply the Catalyst driver patch to your program

## Patching the driver

The source contains a binary patch which can be applied using the [xdelta](<http://xdelta.org/>) tool. It was created using version 1.1.4, which is also the version used for these instructions. Currently there are patches for Catalyst version 10.9 and Catalyst version 10.10 residing in **ati_patch/10.9** and **ati_patch/10.10**.

To apply the patch first locate the file **libaticaldd.so** which is part of the ATI driver. It should usually reside in **/usr/lib64**. Then create the patch using the following command:
<pre>xdelta patch libaticaldd.so.xdelta /usr/lib64/libaticaldd.so libaticaldd.so</pre> 

## Using the patched library

The patched library needs to be picked up by the dynamic linker when running your application. There is basically three ways to do this, each with its own advantages and problems.

## Replace the original libaticaldd.so

You can simple overwrite the original libaticaldd.so with the patched one. The major advantage is, that you cannot forget to use the patched library. The problem with that approach is, that you might prefer to use the original library for all applications that don't require the patch.

## LD_LIBRARY_PATH

You can point **LD_LIBRARY_PATH** to the patched libaticaldd.so. The major advantage is that you can easily switch between running with and without patch. The major disadvantage is, that you can also easily forget to use the patch

## Utilize Rpath

You can add an rpath to your binary pointing to the patched library. This has the major advantage that it does not require any modifications to your environment, as the other two approaches require. The disadvantage is, that you will have to relink your binary to add or remove the patch. To use rpath add the following to your gcc invocation when linking:
<pre>-Wl,-rpath=/path/to/patched/lib </pre>