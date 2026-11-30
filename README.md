# GPU-accelerated genomics for multiple myeloma

From November 2025 to May 2026, I collaborated with [Ali Quidwai](https://laganalab.org/people/) and other computational scientists at the Icahn School of Medicine at Mount Sinai on the Multiple Myeloma Analysis Platform (MMAP), a sequencing workflow for the multiple myeloma team at the [Mount Sinai Tisch Cancer Center](https://icahn.mssm.edu/research/tisch). The team’s Nextflow workflow brings together RNA sequencing and whole-exome sequencing. My academic collaboration focused on three parts of that workflow.

| Component | My contribution |
| --- | --- |
| GPU processing | I helped integrate NVIDIA Parabricks and tune its deployment on H100 GPUs for sequencing analysis. |
| Cancer variant annotation | I helped integrate CIViC evidence into the annotation workflow so researchers could look up what had been reported about a variant. |
| Report generation | I helped write custom functions that took the final TSV and CSV outputs and assembled them into a research report. |

The public architecture shows where these components fit among 57 processes. Its runtime comparison covers the entire workflow.

[Explore the workflow](https://pan-theory-37309626.figma.site/) · [NVIDIA Parabricks](https://docs.nvidia.com/clara/parabricks/about-parabricks) · [CIViC evidence model](https://docs.civicdb.org/en/latest/)
