There are various places where CPU threads are pinning to CPU cores, and various settings that affect this pinning. The relevant settings are: (Some older settings are obsolete now as they are superseded by others. These are listed here for reference.)

Caldgemm Options:
 * `-t`: Pin GPU thread(obsolete, replaced by `-K` and `-G`)
 * `-tr`: Pin GPU device runtime thread
 * `-K`: Pin main thread
 * `-Kb`: Pin broadcast thread
 * `-KN`: Maximm Number of CPU cores
 * `-KO`: Offset for all pinnings
 * `-KG`: Invert master/slave relation of GPU and CPU thread. Define core for main BLAS thread.
 * `-Gx`: Core for GPU x
 * `-=`: Number of MergeBuffer threads
 * `-Ux`: Core for merge threads of GPU x
 * `-UAx`: Core for memory allocation and Grouped-DMA threads of GPU x
 * `-UBx`: Core for Parallel-DMA threads of GPU x
 * `-@` Exclude CPU cores
 * `-.` Repin during active wait (CAL runtime only)
 * `-~` Repin main thread always
 * `-z` Enable multithreading
 * `-Z` Multithreaded divide buffer
 * `-*` Parallel-DMA Mode
 * `-[` Grouped-DMA Mode

HPL-GPU Options (For runtime configuration file):
* `HPL_MPI_AFFINITY`: Pinning of MPI Runtime threads
* `HPL_NUM_LASWP_CORES`: Number of LASWP cores to use

We will now go through these settings one after another and explain how to set the values best:

`-K <int>` sets the core for the main GPU thread. It should point to a CPU core on a CPU sockets whose processor connects the GPU via PCI-Express. In multi-GPU configuration, choose a socket that connects as many GPU cores as possible.

Depending on your configuration, you will need one or multiple threads for the GPU:
 * CUDA Runtime, OpenCL runtime with `-Oc 1` (which is the suggested mode for OpenCL), or the CAL runtime without `-z` (which is not suggested) require only a single GPU-related thread. In that case, `-K` is all you have to set for the GPU part of caldgemm.
 * CAL runtime with `-z` (which is suggested) or OpenCL runtime with `-Oc 0` (which is usually worse than `-Oc 1` require multiple threads.

In the second case where you need define multiple threads, proceed as following:
 * Depending on the setting, you will need threads for 3 tasks: Preprocessing (DivideBuffer), Postprocessing (MergeBuffer), and DMA.
 * By default, CALDGEMM will only use a single core for Preprocessing for all GPUs. This is the main GPU core set by `-K` parameter.
 * You can tell CALDGEMM to use multiple cores for Preprocessing with the `-Z` option. In that case, define the core to use for GPU x via `-Gx` parameter. Leave a GPU out to pin that GPU to the same core as `-K`. You can make multiple GPUs point to the same core and also set `-Gx` to the same core as `-K` for one or multiple GPUs. In that case, all the tasks assigned to this core will be merged in one thread. It is usefull to use `-Z` if you have multiple CPU sockets, and multiple GPUs connected to PCIe root complexes in different CPU sockets. In that case, choose one core per CPU socket, and pin Preprocessing for all GPUs connected to that socket to that core. For the socket where you place the main GPU thread (`-K`), use the same core.
 * 
