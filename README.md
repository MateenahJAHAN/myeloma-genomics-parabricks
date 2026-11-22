# GPU acceleration for multiple myeloma genomics

I worked with a computational scientist on the Multiple Myeloma Analysis Platform (MMAP), a genomics workflow used by the Multiple Myeloma division at the Icahn School of Medicine at Mount Sinai. My contribution to this academic collaboration was using NVIDIA Parabricks and writing custom functions to improve the existing workflow. This is where I learned to work with GPU-accelerated sequencing pipelines.

The team used Nextflow DSL2 to connect RNA sequencing, whole-exome sequencing, and multi-omics integration. In the exome workflow, reads are aligned to a reference before downstream variant analysis. GPU acceleration at this stage is one part of the path from sequencing reads to a report a researcher can review.

[Interactive workflow architecture](https://pan-theory-37309626.figma.site/) · [NVIDIA Parabricks documentation](https://docs.nvidia.com/clara/parabricks/latest/index.html)

This repository documents my contribution. The architecture describes performance for the complete platform. I do not have a separate timing measurement for my changes.
