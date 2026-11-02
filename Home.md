<h2 id="getting-started">Getting started</h2>

*   [Guide to getting started](Getting-Started)
*   [Partial list of supported compilers](CompilerCompatibility)
*   [Thorns using CarpetX](CarpetXThorns)
*   [Mailing list](https://lists.einsteintoolkit.org/postorius/lists/carpetx-developers.lists.einsteintoolkit.org/)
*   [Chat channel](https://app.gitter.im/#/room/#EinsteinToolkit_CarpetX:gitter.im)
*   Join the [weekly zoom call](WeeklyZoomInfo) Monday 10am ET [via Zoom](https://ubc.zoom.us/j/66033196685?pwd=zxXTpcrBY1L7nT2kNFITm71ZuoZEiO.1)

<h2 id="workshops-and-hackathons">Workshops and hackathons</h2>

*   [2024 NERSC Open Hackathon](NERSC-Open-Hackathon-2024)
*   [2023 Frontier Hackathon](Frontier-Hackathon-2023)
*   [2023 ET RIT workshop](2023RIT-workshop)
*   [2022 ET UIdaho workshop](2022UIdaho-workshop)
*   [2021 NERSC GPU Hackathon](NERSC-GPU-Hackathon-2021)

<h2 id="presentations">Presentations</h2>

*   [2026 nuX_M1 code](nu-M1-status-report)
*   [2026 Summation by parts operators in curvilinear coordinates](Summation-by-Parts--Operators-for-curvilinear-coordinate-systems)
*   [2026 Subcycling in time](subcycling)
*   [2026 CapyrX](CapyrX)
*   [2026 MHD prolongation schemes](mhd-prolongation-schemes)
*   [2026 Vibe coding demo](vibe-coding-demo)
*   [2026 Higher order schemes in AsterX](HO-in-AsterX)
*   [2025 Subcycling in time](subcycling)
*   [2025 IMEX scheme for CarpetX](IMEX-for-CarpetX)
*   [2025 nuX_M1 code](nu-M1-status-report)
*   [2025 MC status report](MC-status-report)
*   [2025 AMR data files](AMR-data-files)
*   [2025 Fortran scheduled functions](Fortran-Scheduled-Functions)
*   [2025 Particle subsystem in CarpetX](Particle‐System‐CarpetX)
*   [2025 The Guided Moments formalism](Guided-Moments-Intro)
*   [2023 NewRadX introduction](NewRadX-Intro)
*   [2022 ET US meeting at UIDaho](https://einsteintoolkit.github.io/et2022uidaho/lectures/29-Talk5/index.html)
*   [2021 ET US meeting at UIllinois](https://einsteintoolkit.github.io/et2021uiuc/lectures/27-ErikSchnetter/index.html)
*   [2021 ET User call](https://www.einsteintoolkit.org/seminars/2021_03_18/index.html)

<h2 id="carpetx-ideas">CarpetX ideas</h2>

*   ideas: call scheduled functions with full MFab: done
*   ideas: use OpenMP tasking or similar to have a more task based  
    scheduling
*   [work item ideas](work-items)
*   [virtual function on GPUs](virtual-functions-on-GPUs)

<h2 id="carpetx-implementation-tasks">CarpetX implementation tasks</h2>

*   vertex centered grid functions by default: done
*   test multi-node GPU support: done
*   checkpoint / restart: done
*   test a qc0 run or similar to compare results and speed to Carpet w/o subcycling in time: done
*   subcycling in time, likely using Runge-Kutta prolongation
    *   allow flexibiliy of subcycling vs no subcycling on a per level case, currently partially implemented
    *   lead by Liwei Ji @[lwJi](https://github.com/lwJi), code at: https://github.com/lwJi/Infino.jl/tree/main, proof of principle done
    *   ET wiki with information: [https://docs.einsteintoolkit.org/et-docs/Prolongation](https://docs.einsteintoolkit.org/et-docs/Prolongation)
    *   [CarpetX prolongation and subcycling notes](Subcycling)
    *   [Subcycling Tutorial](https://github.com/lwJi/Tutorial-Subcycling)
*   Con2Prim: as a first step we will use [Reprimand](https://github.com/wokast/RePrimAnd) to reduce the complexity of code we implement. Instructions for this are found [here](Con2Prim)

<h2 id="carpetx-desired-feature-list">CarpetX desired feature list</h2>

Science runs would be say a MHD driven supernova with tracer particles and a neutrino evolution scheme. This would require these abilities:

*   cell centered (volume averaged) grid with AMR for fluid: done 
*   vertex centered (sampled) grid with AMR for metric: done
*   staggered grid for magnetic field
*   subcycling in time
    *   Runge-Kutta prolongation into mesh refinement boundaries to avoid "buffer" zones (which AMReX may not support): proof of principle done
    *   notes on the [Einstein Toolkit wiki](https://docs.einsteintoolkit.org/et-docs/Prolongation)
*   some sort refluxing for fluid due to subcycling in time
*   some sort of [monopole avoiding prolongation scheme](mhd-prolongation-schemes) for B
*   some sort of scheme that conserves magnetic flux at mesh refinement boundaries
*   support for 2D (prevent refinement in the Z-direction)
*   interpolators to get values of fields at particle locations: done
*   reduction operators for min, max, sum etc.: done
*   checkpoint and recovery: done
*   3d output for visualization: done
*   GPU support
    *   for RHS calculation: done
    *   for AMR operators: done
    *   for everything else