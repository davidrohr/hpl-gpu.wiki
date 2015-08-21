DGEMM is quite sensitive to memory bandwidth. While the DGEMM kernel should be optimized and make sure, that GPU memory is used well, PCI express bandwidth ans system memory bandwidth can be a problem.

CALDGEMM comes with a small tool, that allows to test the memory bandwidth, in the `memtest` directory.
You can build the tool via `build.sh`. It has plenty of options (see command line output), but a good starting point is to run:
<pre>./mem -g -2 -c -1 -x -z -l -lh 3072 -lw 3072 -lx 20 -ly 20 -a -u</pre>
The output should look like:
<pre>
Using interleaved memory
Running linear and strided tests
Linpack Mode enabled: 5 tiles of size 3072 x 3072 doubles
Running dma-mem-bench, settings: Data Size 7549747200, Data Size GPU 75497472, Map GPU -2, CPU Core -1, Use Only Mapped GPUs 0, Iterations 16, Strided Test: Matrix 3072 x 24576 - Stride: 122880
1 OpenCL Platforms found
Platform 0 Device 0: Advanced Micro Devices, Inc. Hawaii (64 bits)
Platform 0 Device 1: Advanced Micro Devices, Inc. Hawaii (64 bits)
Platform 0 Device 2: Advanced Micro Devices, Inc. Hawaii (64 bits)
Platform 0 Device 3: Advanced Micro Devices, Inc. Hawaii (64 bits)
Platform 0 Device 4: Advanced Micro Devices, Inc. Hawaii (64 bits)
Platform 0 Device 5: Advanced Micro Devices, Inc. Hawaii (64 bits)
Platform 0 Device 6: Advanced Micro Devices, Inc. Hawaii (64 bits)
Platform 0 Device 7: Advanced Micro Devices, Inc. Hawaii (64 bits)
Platform 0 Device 8: GenuineIntel Intel(R) Xeon(R) CPU E5-2660 v3 @ 2.60GHz (64 bits)
Trying to allocate buffer of 7549747200 bytes
Mapping buffer using CPU
Locking memory
Setting CPU affinity to CPU 0
Mapping buffer using GPU 0
Setting CPU affinity to CPU 0
Mapping buffer using GPU 1
Setting CPU affinity to CPU 0
Mapping buffer using GPU 2
Setting CPU affinity to CPU 0
Mapping buffer using GPU 3
Setting CPU affinity to CPU 39
Mapping buffer using GPU 4
Setting CPU affinity to CPU 39
Mapping buffer using GPU 5
Setting CPU affinity to CPU 39
Mapping buffer using GPU 6
Setting CPU affinity to CPU 39
Mapping buffer using GPU 7
Allocating and mapping done, zeroing memory
Succeeded - Starting transfer tests (to GPU, to Host, Bidirectional, MaxFlop Limit for DGEMM with k = 2048)
Platform 0 Device   0:   Buffer/ Linear   -  to GPU:  9.968 GB/s (0.121 s)  -  to Host: 14.232 GB/s (0.085 s)  -  bidir: 15.965 GB/s (0.151 s)  -  MaxFlop  4087.061
Platform 0 Device   1:   Buffer/ Linear   -  to GPU:  9.932 GB/s (0.122 s)  -  to Host: 14.230 GB/s (0.085 s)  -  bidir: 15.984 GB/s (0.151 s)  -  MaxFlop  4091.928
Platform 0 Device   2:   Buffer/ Linear   -  to GPU:  9.930 GB/s (0.122 s)  -  to Host: 14.227 GB/s (0.085 s)  -  bidir: 15.972 GB/s (0.151 s)  -  MaxFlop  4088.887
Platform 0 Device   3:   Buffer/ Linear   -  to GPU:  9.935 GB/s (0.122 s)  -  to Host: 14.231 GB/s (0.085 s)  -  bidir: 15.973 GB/s (0.151 s)  -  MaxFlop  4089.053
Platform 0 Device   4:   Buffer/ Linear   -  to GPU:  9.913 GB/s (0.122 s)  -  to Host: 14.227 GB/s (0.085 s)  -  bidir: 16.045 GB/s (0.151 s)  -  MaxFlop  4107.407
Platform 0 Device   5:   Buffer/ Linear   -  to GPU:  9.865 GB/s (0.122 s)  -  to Host: 14.219 GB/s (0.085 s)  -  bidir: 16.044 GB/s (0.151 s)  -  MaxFlop  4107.365
Platform 0 Device   6:   Buffer/ Linear   -  to GPU:  9.859 GB/s (0.123 s)  -  to Host: 14.234 GB/s (0.085 s)  -  bidir: 16.039 GB/s (0.151 s)  -  MaxFlop  4106.011
Platform 0 Device   7:   Buffer/ Linear   -  to GPU:  9.864 GB/s (0.122 s)  -  to Host: 14.219 GB/s (0.085 s)  -  bidir: 16.015 GB/s (0.151 s)  -  MaxFlop  4099.823
Platform 0 Device all:   Buffer/ Linear   -  to GPU: 48.657 GB/s (0.199 s)  -  to Host: 56.825 GB/s (0.170 s)  -  bidir: 57.410 GB/s (0.337 s)  -  MaxFlop 14697.003
Platform 0 Device   0: ZeroCopy/ Linear   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 13.812 GB/s (0.175 s)  -  MaxFlop  3535.767
Platform 0 Device   1: ZeroCopy/ Linear   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 13.767 GB/s (0.175 s)  -  MaxFlop  3524.445
Platform 0 Device   2: ZeroCopy/ Linear   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 13.731 GB/s (0.176 s)  -  MaxFlop  3515.163
Platform 0 Device   3: ZeroCopy/ Linear   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 13.721 GB/s (0.176 s)  -  MaxFlop  3512.537
Platform 0 Device   4: ZeroCopy/ Linear   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 14.195 GB/s (0.170 s)  -  MaxFlop  3634.021
Platform 0 Device   5: ZeroCopy/ Linear   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 14.194 GB/s (0.170 s)  -  MaxFlop  3633.682
Platform 0 Device   6: ZeroCopy/ Linear   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 14.103 GB/s (0.171 s)  -  MaxFlop  3610.246
Platform 0 Device   7: ZeroCopy/ Linear   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 14.257 GB/s (0.169 s)  -  MaxFlop  3649.849
Platform 0 Device all: ZeroCopy/ Linear   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 60.432 GB/s (0.320 s)  -  MaxFlop 15470.595
Platform 0 Device   0:   Buffer/Strided   -  to GPU:  9.713 GB/s (0.124 s)  -  to Host: 14.229 GB/s (0.085 s)  -  bidir: 15.844 GB/s (0.152 s)  -  MaxFlop  4056.142
Platform 0 Device   1:   Buffer/Strided   -  to GPU:  9.681 GB/s (0.125 s)  -  to Host: 14.231 GB/s (0.085 s)  -  bidir: 15.863 GB/s (0.152 s)  -  MaxFlop  4060.989
Platform 0 Device   2:   Buffer/Strided   -  to GPU:  9.677 GB/s (0.125 s)  -  to Host: 14.227 GB/s (0.085 s)  -  bidir: 15.853 GB/s (0.152 s)  -  MaxFlop  4058.424
Platform 0 Device   3:   Buffer/Strided   -  to GPU:  9.672 GB/s (0.125 s)  -  to Host: 14.231 GB/s (0.085 s)  -  bidir: 15.850 GB/s (0.152 s)  -  MaxFlop  4057.647
Platform 0 Device   4:   Buffer/Strided   -  to GPU:  9.631 GB/s (0.125 s)  -  to Host: 14.231 GB/s (0.085 s)  -  bidir: 15.892 GB/s (0.152 s)  -  MaxFlop  4068.430
Platform 0 Device   5:   Buffer/Strided   -  to GPU:  9.621 GB/s (0.126 s)  -  to Host: 14.216 GB/s (0.085 s)  -  bidir: 15.895 GB/s (0.152 s)  -  MaxFlop  4069.047
Platform 0 Device   6:   Buffer/Strided   -  to GPU:  9.614 GB/s (0.126 s)  -  to Host: 14.232 GB/s (0.085 s)  -  bidir: 15.884 GB/s (0.152 s)  -  MaxFlop  4066.430
Platform 0 Device   7:   Buffer/Strided   -  to GPU:  9.608 GB/s (0.126 s)  -  to Host: 14.230 GB/s (0.085 s)  -  bidir: 15.863 GB/s (0.152 s)  -  MaxFlop  4060.846
Platform 0 Device all:   Buffer/Strided   -  to GPU: 48.661 GB/s (0.199 s)  -  to Host: 56.818 GB/s (0.170 s)  -  bidir: 57.438 GB/s (0.336 s)  -  MaxFlop 14704.226
Platform 0 Device   0: ZeroCopy/Strided   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 14.044 GB/s (0.172 s)  -  MaxFlop  3595.300
Platform 0 Device   1: ZeroCopy/Strided   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 13.933 GB/s (0.173 s)  -  MaxFlop  3566.822
Platform 0 Device   2: ZeroCopy/Strided   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 13.922 GB/s (0.174 s)  -  MaxFlop  3564.133
Platform 0 Device   3: ZeroCopy/Strided   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 13.972 GB/s (0.173 s)  -  MaxFlop  3576.840
Platform 0 Device   4: ZeroCopy/Strided   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 14.115 GB/s (0.171 s)  -  MaxFlop  3613.319
Platform 0 Device   5: ZeroCopy/Strided   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 14.116 GB/s (0.171 s)  -  MaxFlop  3613.648
Platform 0 Device   6: ZeroCopy/Strided   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 14.101 GB/s (0.171 s)  -  MaxFlop  3609.750
Platform 0 Device   7: ZeroCopy/Strided   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 14.113 GB/s (0.171 s)  -  MaxFlop  3612.924
Platform 0 Device all: ZeroCopy/Strided   -  to GPU:  0.000 GB/s (0.000 s)  -  to Host:  0.000 GB/s (0.000 s)  -  bidir: 60.466 GB/s (0.320 s)  -  MaxFlop 15479.182
</pre>

The transfer mode that is used by HPL is Buffer/Strided (or in case you use the `-o c` option, it is ZeroCopy/Strided). Have a look the bidirectional measurements for a single GPU and the aggregate measurement for all GPUs in a system. In our example, we have 8 GPUs, and the aggregate Buffer/Strided bandwidth is around 57 GB/s. Memtest also prints a column `MaxFlop`, which is the maximum achievable DGEMM performance by reason of available system memory and PCI express bandwidth for a blocking factor NB = 2048. The MaxFlops go linear in NB, i.e. if you want to employ NB = 4096, you can multiply the result by 2.