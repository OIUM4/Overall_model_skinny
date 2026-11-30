`testboom.cu`: the code to evaluate the probability \(r\) of the middle part of the boomerang distinguisher for Skinny. To compile, use the command `nvcc -O2 testboom.cu -o testboom`.

`prob_cluster.cpp`: the code to evaluate the probability \(\hat{p}, \hat{q}\) with clustering effect of r0 and r1 rounds of the boomerang distinguisher for Skinny. To compile, use the command `g++ prob_cluster.cpp -o prob`.

`64_128_prob.exe`: Provided 64-bit Windows executable for the SKINNY-64-128 middle-part experiment.

`128_256_prob.exe`: Provided 64-bit Windows executable for the SKINNY-128-256 middle-part experiment.

`128_384_prob.exe`: Provided 64-bit Windows executable for the SKINNY-128-384 middle-part experiment.

Platform:
CUDA Runtime API
