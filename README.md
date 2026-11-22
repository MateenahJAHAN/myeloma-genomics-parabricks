# GPU-accelerated genomics for multiple myeloma

I worked with a computational scientist on the Multiple Myeloma Analysis Platform (MMAP), a sequencing workflow used by the Multiple Myeloma division at the Icahn School of Medicine at Mount Sinai. The team’s Nextflow workflow brings together RNA sequencing and whole-exome sequencing. My academic collaboration focused on three parts of that workflow.

| Component | My contribution |
| --- | --- |
| GPU processing | I helped integrate NVIDIA Parabricks and tune its deployment on H100 GPUs for sequencing analysis. |
| Cancer variant annotation | I helped integrate CIViC evidence into the annotation workflow so researchers could look up what had been reported about a variant. |
| Report generation | I helped write custom functions that took the final TSV and CSV outputs and assembled them into a research report. |

The public architecture shows where these components fit among 57 processes. Its runtime comparison covers the entire workflow.

[Explore the workflow](https://pan-theory-37309626.figma.site/) · [NVIDIA Parabricks](https://docs.nvidia.com/clara/parabricks/about-parabricks) · [CIViC evidence model](https://docs.civicdb.org/en/latest/)
