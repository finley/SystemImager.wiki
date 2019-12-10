# Developing SystemImager

## Design Goals

The design goal for SystemImager was to create a tool that was both easy
and fast to use, allowing system administrators to perform incremental
upgrades that minimized system disruptions and provided software
independent of any packaging system.  The specific requirements follow:

* Images should be pulled from a working system.
* Unattended installs are a must.
* The unattended install system has to be able to repartition the destination drive(s).
* System administrators who don't completely understand the tool should be able to use it.
* The install should be easy and quick so that it can be useful
          immediately without a lot of site-specific customization.