////////////////////////////////////////////////////////////////////////////////////////////////////////////////

Examples:

Measure kernel and PCIe performance:
<pre>./dgemm_bench -o g -v</pre>

Run GPU-only DGEMM
<pre>./dgemm_bench -z -p -A -B -m 40960 -n 40960</pre>
<pre>./dgemm_bench -z -p -A -o g -I -m 40960 -n 40960</pre>

Run CPU/GPU DGEMM
<pre>./dgemm_bench -c -g -z -s -l -p -A -B -y -1 -j -1 -m 40960 -n 40960</pre>
<pre>./dgemm_bench -c -g -z -s -l -p -A -o g -I -y -1 -j -1 -m 40960 -n 40960</pre>

Run Multi-GPU/CPU DGEMM
<pre>./dgemm_bench -c -g -z -s -l -p -A -B -m 89088 -n 89088 -X -Z -w 1536 -h 3072 -G0 0 -G1 0 -G2 12 -j 0.91</pre>

Example of quad-GPU without CPU 6xxx series (2 * 12 core AMD Magny-Cours system, GPUs 0,1, connected to numa node 0 (cores 0-11))
<pre>./dgemm_bench -g -A -Z -X -p -w 2048 -h 2304 -o g -I 1 -4 123000 -G0 0 -G1 12 -G2 1 -G3 13 -U0 2 -U1 14 -U2 4 -U3 16 -UA0 0 -UA1 12 -UA2 0 -UA3 12 -K 0 -z -= 2 -/ 0,2,1,3 -J 1</pre>

Example of quad-GPU+CPU 7xxx series DGEMM (2 * 8 core numa Ivy-Bridge system, GPUs 0,1 connected to numa node 0 (cores 0-7))
<pre>./dgemm_bench -g -A -Z -X -p -w 1920 -h 3072 -o g -I 1 -4 123000 -G0 0 -G1 8 -G2 0 -G3 8 -U0 1 -U1 9 -U2 2 -U3 10 -UA0 0 -UA1 8 -UA2 0 -UA3 8 -K 0 -z -= 1 -. -/ 0,2,1,3 -c -j 0.955 -J 1</pre>

Example as above, with Parallel DMA mode
<pre>./dgemm_bench -g -A -Z -X -p -w 1920 -h 3072 -o g -I 1 -4 123000 -G0 0 -G1 8 -G2 0 -G3 8 -U0 1 -U1 9 -U2 2 -U3 10 -UA0 0 -UA1 8 -UA2 0 -UA3 8 -UB1 8 -UB2 4 -UB3 12 -K 0 -z -= 1 -. -/ 0,2,1,3 -* 1000000 -c -j 0.955 -J 1</pre>

Example as above, with grouped DMA mode
<pre>./dgemm_bench -g -A -Z -X -p -w 1920 -h 3072 -o g -I 1 -4 123000 -G0 0 -G1 8 -G2 0 -G3 8 -U0 1 -U1 9 -U2 2 -U3 10 -UA0 0 -UA1 8 -UA2 0 -UA3 8 -UB1 8 -UB2 4 -UB3 12 -K 0 -z -= 1 -. -/ 0,2,1,3 -* 1000000 -[ 1000000 -c -j 0.955 -J 1</pre>

GPU only torture test for device 0
<pre>./dgemm_bench -y 0 -- 100</pre>

GPU/CPU torture test
<pre>./dgemm_bench -- 100 -c -g -s -z -p</pre>

Single GPU with OpenCL
<pre>./dgemm_bench -O 1 -w 1920 -h 2976 -_ -Ol amddgemm_hawai.so -A -z -p -g -o g -6 20</pre>

Single GPU with OpenCL and advanced options
<pre>./dgemm_bench -O 1 -w 1920 -h 2976 -_ -Ol amddgemm_hawai.so -A -z -p -g -J 1 -: -o g -6 20 -Oq -bb 15 -Op 20 -Ox -Ot</pre>

Multi-GPU with OpenCL (2 * 10 core numa system)
<pre>./dgemm_bench -O 1 -w 1920 -h 2976 -_ -Ol amddgemm_hawai.so -A -z -p -X -Xb 2 -g -J 1 -: -UA0 0 -UA1 10 -UA2 0 -UA3 10 -K 0 -/ 0,2,1,3 -o g -6 58 -Oq -bb 15 -Op 60 -Ox -Ot -Y 4</pre>

Multi-GPU + CPU with OpenCL
<pre>./dgemm_bench -O 1 -w 1920 -h 2976 -_ -Ol amddgemm_hawai.so -A -z -p -X -Xb 2 -g -J 1 -: -UA0 0 -UA1 10 -UA2 0 -UA3 10 -K 0 -/ 0,2,1,3 -o g -6 58 -Oq -bb 15 -Op 60 -Ox -Ot -Y 4 -c -j 0.972</pre>

Since the full list of parameters can be a bit overwhelming, it follows a list of common parameters required for good performance:

* General Parameters: `-? -e -o -h -w -l -m -n -v -R -y -Y -bb -d -z -c -g -f -j -p -1 -2 -4 -6 -K -X -Xb -O -J -: -/ -@ -]`
* Parameters for CAL / GPU_C = 0: `-I -^ -Z -s -M -N -rr -B -Gx -Ux -UAx -UBx -. -= -* -[`
* Parameters for OpenCL / CUDA / GPU_C = 1: `-tr -UAx -Oc -Oq -Ol -Op -Ox -Ot -F -_`
* Parameters for HPL: `-Ca -Oa`

//////////////////////////////////////////////////////////////////////////////////////////////////////////////// 