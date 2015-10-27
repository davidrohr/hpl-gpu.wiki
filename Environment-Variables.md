* `export AMDAPPSDKROOT=[Root of AMD APP SDK]`
* `export OPENMPIPATH=[Install Path of OpenMPI]`
* `export MKL_PATH=[Install Path of Intel MKL]`
* `export ICC_PATH=[Install Path of Intel Compiler (for libs)]`

In addition, you might need the following settings, depending on your system configuration:
* `export GPU_FORCE_64BIT_PTR=1` (Use 64Bit Ptrs on AMD GPU)

  With newer driver versions the default is 64 bit on a 64 bit host. In that case, this setting is obsolete.

* `export GPU_NUM_COMPUTE_RINGS=1` (Setting for AMD GPUs) **OBSOLETE!**

  This settings prohibits the execution of multiple concurrent kernels on AMD GPUs. Due to cache thrashing,  concurrent kernel execution should be disabled. This setting reduced AMD GPUs to a single compute ring. As a side effect, `GPU_NUM_COMPUTE_RINGS=1` disables full-duplex DMA transfers. CALDGEMM has an option two options to prohibit concurrent kernel execution by itself: `-OQ`and `-Oe`. While `-Oe` usually leads to poor performance, `-OQ` usually shows equally good or even better results. Hence, currently `-OQ` is the default in the new generic HPL-GPU configuration, and `GPU_NUM_COMPUTE_RINGS=1` is usually no longer needed.

* `export DISPLAY=:0` (For headless system with X-Server needed)

In order to allow allocation of large amount of pinned memory you need to set the following limits in Linux:
* `ulimit -v unlimited`
* `ulimit -m unlimited`
* `ulimit -l unlimited`

* In case you want to use NVIDIA CUDA and not OpenCL or CAL, you have to export `CUDA_PATH` instead of `AMDAPPSDKROOT`.
