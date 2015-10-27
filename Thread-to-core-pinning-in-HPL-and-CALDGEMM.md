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
 * `-:` NUMA Pinning

HPL-GPU Options (For runtime configuration file):
* `HPL_MPI_AFFINITY`: Pinning of MPI Runtime threads
* `HPL_NUM_LASWP_CORES`: Number of LASWP cores to use

We will now go through these settings one after another and explain how to set the values best:

### 1. Main GPU Thread
`-K <int>` sets the core for the main GPU thread. It should point to a CPU core on a CPU sockets whose processor connects the GPU via PCI-Express. In multi-GPU configuration, choose a socket that connects as many GPU cores as possible.

### 2. Buffer allocation Threads
`-UAx <int>` sets the CPU core that is used during allocation of buffers for GPU x. `-UAx` alone does not place a CPU thread on that core. Often, the core for allocation does not make a difference, but sometimes it can. It is best to take a core on the socket that connects the GPU x.

### 3. Threads for pre-, postprocessing, and DMA (Relevant for CAL)
Depending on your configuration, you will need one or multiple threads for the GPU:
 * CUDA Runtime, OpenCL runtime with `-Oc 1` (which is the suggested mode for OpenCL), or the CAL runtime without `-z` (which is not suggested) require only a single GPU-related thread. In that case, `-K` is all you have to set for the GPU part of caldgemm.
 * CAL runtime with `-z` (which is suggested) or OpenCL runtime with `-Oc 0` (which is usually worse than `-Oc 1` require multiple threads.

In the fist case, you can skip this paragraph.
In the second case where you need define multiple threads, proceed as following:
 * Depending on the setting, you will need threads for 3 tasks: Preprocessing (DivideBuffer), Postprocessing (MergeBuffer), and DMA.
 * By default, CALDGEMM will only use a single core for Preprocessing for all GPUs. This is the main GPU core set by `-K` parameter.
 * You can tell CALDGEMM to use multiple cores for Preprocessing with the `-Z` option. In that case, define the core to use for GPU x via `-Gx` parameter. Leave a GPU out to pin that GPU to the same core as `-K`. You can make multiple GPUs point to the same core and also set `-Gx` to the same core as `-K` for one or multiple GPUs. In that case, all the tasks assigned to this core will be merged in one thread. It is usefull to use `-Z` if you have multiple CPU sockets, and multiple GPUs connected to PCIe root complexes in different CPU sockets. In that case, choose one core per CPU socket, and pin Preprocessing for all GPUs connected to that socket to that core. For the socket where you place the main GPU thread (`-K`), use the same core.
 * CALDGEMM uses n CPU cores for postprocessing per GPU. You can set n with the `-=` option, default is 2. For AMD CPUs you probably need 2, Intel CPUs work with 1. By default, CALDGEMM with take the preprocessing CPU core (`-Gx` if set, or `-K` if `-Gx` is not set for GPU x), and then cound cores upwards and take the first n cores for that GPU. CALDGEMM will not merge cores for different MergeBuffer threads. You can set the cores manually with the `-Ux` option. If n > 1, caldgemm will take n cores starting from `-Ux`.
 * With Parallel-DMA mode (enabled by `-*`), CALDGEMM will run one DMA thread pre GPU. This DMA thread is pinned to the core set by `-UBx` parameter. It is allowed that for one GPU `-UBx` equals `-K` and in that case the main GPU thread will perform DMA tasks for this GPU. Parallel-DMA and Preprocessing threads are merged if `-UBx` = `-Gx`.
 * With the more elaborate Grouped-Parallel-DMA mode (enabled by `-[`) you can build groups of GPUs and use one DMA thread per group. The buffer allocation core for GPU x (set by `-UAx`) is used for this. All GPUs with the same `-UAx` setting use the same core for DMA. One of the groups may share a core with `-K` and the tasks are merged in one thread. The threads can again be merged with preprocessing threads if `-UAx` = `-Gx`.

### 4. Repinning the main-GPU-thread (relevant for CAL)
In some cases, it might make sense to change the pinning of the main GPU thread over time. This is usually only relevant for the CAL API. For other APIs you can safely skip this paragraph. For instance, the Intel Sandy-Bridge CPU has an issue with the CAL API when the main GPU thread is running on another NUMA socket. There are two options:
 * `-.` repins the main-GPU-thread (which is usually set by `-K`) every time it actively waits for a GPU.
 * `-~` repins this main GPU thread for every GPU related task.
In both cases, the main-GPU-thread is pinned to the core `-UAx` for GPU x, and then back to core `-K`.

### 5. Device runtime threads

Besides the actual GPU threads, the GPU device runtime (CAL, OpenCL, CUDA) might create additional threads. CALDGEMM has three modes:
 * `-tr -2`: The device runtime threads are pinned to the same core as the GPU thread. (Equivalent to `-tr` = `-K`
 * `-tr -1`: No special pinning for device threads. They can use all cores as they like.
 * `-tr n` with n >= 0: Pin all device threads to a particular core n

### 6. MPI Broadcast thread

When used in HPL-GPUs lookahead mode, CALDGEMM maintains a thread to perform the Linpack broadcast. Affinity of this thread can be set via `-Kb` parameter. By default (`-Kb -1`), a free core is used. It is best to choose a core on the CPU socket that connects the Network adapter. Only in Linpack, you can also set `-Kb -2`, which will pin CALDGEMM's broadcast thread to the same core as the MPI Runtime threads (see next paragraph). Consider, that `-Kb -2` does not work in combination with the `-KO` option!!!

### 7. MPI Runtime threads

In the same way as the GPU runtime, also the MPI runtime will likely spawn some threads. Affinity for these threads is set via the `HPL_MPI_AFFINITY` HPL generic runtime option. `HPL_MPI_AFFINITY` can be set to a single or to multiple cores. As for the broadcast thread, it is best to choose core(s) on the CPU socket that connects the network adapter.

### 8. BLAS Threads

CALDGEMM will utilize all free CPU cores that are not used for above tasks for BLAS (Basic Linear Algeba Subprograms) such as Matrix Multiplication (DGEMM). You can exclude cores particularly with the `-@` option. Some BLAS libraries will automatically reduce the number of cores. Setting the `OMP_NUM_THREADS=n` environment variable will make CALDGEMM take all free CPU cores below n for BLAS. I.e. CALDGEMM will not run n BLAS threads, but make sure that it uses in total the cores 0 to n - 1. Alternatively, you can set `-KN n` which has the same effect. 

### 9. Main CPU core

There are two operating modes for CALDGEMM. Usually the main thread (the thread that calls CALDGEMM) is driving the GPU (main-GPU-thread) and it spawns an additional thread for the CPU tasks. Alternatively, the main thread can run the CPU tasks, and a thread for the GPU is spawned. This second option is triggered by the `-KG` option. In that case, `-KG` set the main thread / CPU thread affinity, while `-K` still sets the GPU thread affinity.

### 10. HyperThreading cores and NumaPinning

In case of HyperThreading, there are three possibilities:
 * HyperThreading is deactivated, so we don't have to bother with it.
 * HyperThreading pairs two consecutive virtual cores to a physical core, i.e. 0 and 1, 2 and 3, and so on. In that case, for BLAS tasks, it is best to use only one physical core per virtual core, like 0, 2, 4, and so on. Older Linux versions numbered cores like this.
 * Newer Linux version number the cores such that first there are 1 virtual core per physical core, and then the second virtual ones. In that case, BLAS should use cores 0 to N for a system with N physical and 2N virtual cores.

AMD's Bulldozer architecture is similar to HyperThreading and usually has that odd/even numbering.

CALDGEMM can change the order of the pinning of BLAS threads, such that if the BLAS library uses less cores than available, these will be spread equally among NUMA nodes and if possible take only one virtual core per physical core. The relevant option is `-:`. In the odd-even case, try `-: 1`, for new Linux versions try `-: 2`. Be advised that the modified ordering can also have a negative effect, so always also check `-: 0`.

In the following, we always assume the new Linux numbering.

### 11. LASWP Cores

Analogously to BLAS, HPL will use all free cores for LASWP. You can set the maximum number of LASWP threads by `HPL_NUM_LASWP_CORES`. It is good practice to relate this to `-KN` or `OMP_NUM_THREADS` environment variable respectively. However, the setting is different. `HPL_NUM_LASWP_CORES` directly defines the number of cores, while `-KN n` will use all free cores below n for BLAS.

### 12. Offset

You can use the `-KO n` option to offset all pinnings by n. The idea behind this is mainly to use multiple MPI processes per node, one per CPU socket. Then, for the second socket we offset all pinning, such that we can use otherwise the same settings. I.e. we set everything to cores on the first socket, and for the second socket just add an offset.

### Examples and Suggestions

In the following, we assume the following example configuration:
 * 2 sockets
 * 10-core CPUs with HyperThreading and ordering as in the third case.
 * 4 GPUs, two (0, 1) connected to socket 0, 2 (2, 3) connected to socket 1
 * 1 Network adapter connected to socket 0

This means CPU cores 0-9 will be all 10 physical on socket 0, cores 10 - 19 all physical cores on socket 1, cores 20 - 29 the second virtual cores per physical core on socket 0, and cores 30 - 39 the second virtual cores on socket 1.
Hence, for BLAS operations we only want to use cores 0 - 20.
We also don't want to use a HyperThreading twin of a BLAS core, i.e. if we use core 10 for BLAS, we should place nothing on core 30 (10's twin), as that will slow down core 10 and thus all BLAS cores due to the often static scheduling. However, we can place something on the HyperThreading twin of a GPU thread, i.e. we could use `-K 10 -Kb 30`.

##### Example 1: CAL runtime, 2 MergeBuffer threads (`-= 2`), and Parallel-DMA mode:
We need 3 threads per GPU (1 DMA + preprocessing, 2 postprocessing), and we should place them on the correct CPU socket. A good setting would be: `-K 0 -= 2 -G0 0 -G1 1 -G2 10 -G3 11 -U0 2 -U1 4 -U2 12 -U3 14 -UB0 0 -UB1 1 -UB2 10 -UB3 11-* n` (using cores 0 to 5 and 10 to 15).

##### Example 2: CAL runtime, 1 MergeBuffer thread, Grouped-DMA mode.
We only want one proprocessing and DMA thread per socket:
`-K 0 -= 1 -G0 0 -G1 0 -G2 10 -G3 10 -UA0 0 -UA1 0 -UA2 10 -UA3 10 -U0 1 -U1 2 -U2 11 -U3 12` (using cores 0 to 2 and 10 to 12).

##### Example 3: 1 Single GPU thread with CUDA or OpenCL and `-Oc 1`
Lets place the GPU device runtime thread on the same core as the main thread, and let us place broadcast and MPI threads on it HyperThreading twin.
This leaves 19 physical cores for BLAS and LASWP. We set
`-K 0 -tr -2 -Kb -2 -KN 20` and `HPL_MPI_AFFINITY={20}` and `HPL_NUM_LASWP_CORES=19`.

##### Example 4: 1 Single GPU thread, introduce `-KG`, and use seperate MPI and broadcast cores
`-K 10 -KG 0 -tr -2 -Kb 1 -KN 20` and HPL_MPI_AFFINITY={21}` and `HPL_NUM_LASWP_CORES=18` will use:
core 10 for GPU-main-thread and GPU device runtime, core 1 for broadcast and core 1's twin core 21 for MPI, it will use cores 0, 2 to 9, and 11 to 19 for BLAS and LASWP, making 0 the main CPU core (that participates in BLAS and LASWP).

##### Example 5: 2 MPI Processes, Core offset for second process
Assume we take only 2 GPUs per process, namely the GPUs connected to the socket of the process (GPUs 0 and 1 for the first and GPUs 2 and 3 for the second).
`-KG 0 -K 1 -Kb 21 -tr -2 -KN 10` and `HPL_MPI_AFFINITY={21}` and `HPL_NUM_LASWP_CORES=9`.
The second process uses the same settings and in addition `-KO 10`.
We use core 1 for the GPU, and its twin core 21 for MPI and broadcast. Cores 0 and 2-9 for BLAS and LASWP, core 0 being the main core. You will usually want to use the `!%a,b` syntax in the runtime configuration to make settings apply only to certain MPI ranks.
This example is illustrated in the [2 mpi ranks per node sample config](<https://github.com/davidrohr/hpl-gpu/blob/master/setup/example_config_8gpu_numa_2_mpi_ranks_per_node/HPL-GPU.conf>)