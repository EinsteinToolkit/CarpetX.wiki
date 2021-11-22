For the hackathon we will be using (in order):


* Perlmutter Phase 1
* Ascent
* deep bayou

Steve Brandt and Roland Haas worked a bit to see how to compile on these systems and came up with two methods. One "spack" uses pre-compiled libraries provided by a spack installation that Steve created and he other "ExternalLibraries" uses the tarballs in the ExternalLibraries to compiled code.

These instructions assume that you are familiar with Cactus and Simfactory. You may want to consult [Getting Started](Getting%20Started) if you are not.

These instructions are currently work-in-progress, please report any issues that you find via the shared GRHydroX team chat (or a ticket here). Please do not use direct messages to Steve or Roland (they may get lost) for these.

# Perlmutter Phase 1
## Spack

TODO: describe this properly

This uses a plain Cactus build. First check out the version of the code you would like, eg:

Log in to Perlmutter phase 1:

```
ssh $USER@perlmutter-p1.nersc.gov
```

where `$USER` is your username on NERSC. Then

```
./GetComponents https://bitbucket.org/eschnett/cactusamrex/raw/master/azure-pipelines/carpetx-cuda.th
```

and set up the modules required:

```
module load gcc/9.3.0
source foo/sbrant/spack.sh # this may still fail right now
```

Then compile Cactus:

```
cd Cactus
make sim-config options=/global/u2/s/sbrandt/spack-cuda.cfg THORNLIST=thornlists/carpetx-cuda.th
make -j8 sim
```

## ExternalLibraries

This mostly follows [Getting Started](Getting%20Started) using the same type of thorns.

Log in to Perlmutter phase 1:

```
ssh $USER@perlmutter-p1.nersc.gov
```

where `$USER` is your username on NERSC. Then

```
./GetComponents --root Cactus --parallel https://bitbucket.org/eschnett/cactusamrex/raw/d659fbcb2593ab4816040c3b0b16203bc3c22ffe/manifest/carpetx.th
```

Switch simfactory the `rhaas/perlmutter` branch, switch `cactusamrex` to `rhaas/cuda`:

```
cd repos/simfactory2
git checkout rhaas/perlmutter
cd ../repos/cactusamrex
git checkout rhaas/cuda
cd ../../
```

Set up user name etc for perlmutter:

```
./simfactory/bin/sim setup-silent
```

Compile:

```
./simfactory/bin/sim build --thornlist thornlists/carpetx.th
```

Run a test:

```
./simfactory/bin/sim submit --allocation m3374 --cores 128 --walltime 0:5:0 --parfile repos/cactusamrex/WaveToyGPU/par/planewave-gpu.par planewave-gpu-01
```