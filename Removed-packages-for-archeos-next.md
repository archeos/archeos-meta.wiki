This page contains all packaged removed in order to make archeos-meta compatible with archeos-next.

This means that archeos-meta metapackages has been tried to be installed on a vanilla Debian Jessie and discarded all ones that cannot be installed (for example because of outdated dependencies).

Eventually these packages will be fixed and re-loaded into our repositories (apt.archeos.eu) or finally discarded.

## archeos-3d:

**Cloudcompare**: neeeds to be replaced with new version with correct dependencies (WIP @ORNis)

**Invesalius**: fixed just changing one dependency (see commit:a7aa72c)

**makehuman** is not present on Debian Jessie. Has been ported to **archeos-next** from theodoric repositories

## archeos-dendrochronology

**tellervo**: depends on `libjogl-java` but in Jessie `libjogl2-java` is present. Consider the option to update the upstream code and dependency.

## archeos-gps

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-gis

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-hardware

~~**cura**: depends on `python-wxgtk2.8` but in Jessie `python-wxgtk3.0` is present. Consider the option to update the upstream code and dependency.~~ converted to [issue #35](https://github.com/archeos/archeos-meta/issues/35)

## archeos-cad

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-db

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-graphics

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-internet

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-office

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-photogrammetry

**bundlersfm**: requires `libjpeg8` but is not present on Jessie.

**cmvspmvs**: requires `libjpeg8` but is not present on Jessie.

**ppt**: depends on `bundlersfm` and `cmvspmvs`.

**ppt-gui**: depends on `ppt`

**libvlfeat** is now present on the official Jessie repositories (version **0.9.17+dfsg0-6+b1**, but it's a dfsg package so it **does not** contain the sift algorithm needed buy ppt).

**libvlfeat-utils**: not present on the Jessie repository

**micmac**: is not present on Debian Jessie. Has been ported to **archeos-next** from theodoric repositories (Will be updated by @ORNis)

~~**rectification**: is not present on Debian Jessie. Has been ported to **archeos-next** from theodoric repositories~~ Removed as not useful anymore

**OpenMVG**: To be packaged (a DSFG package if possible => @ORNis)

**OpenMVS**: To be packaged (a DSFG package if possible => @ORNis)

## archeos-publishing

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-science

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-statistics

~~**rstudio**: could be imported from theodoric (`0.98.1103`) but maybe is better to fetch the new version from the [official website](https://www.rstudio.com/products/rstudio/download/)  (`0.99.498`)~~ converted to [issue #34](https://github.com/archeos/archeos-meta/issues/34)

## archeos-utilities

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-webgis

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.

## archeos-other

No problematic packages here. Check if any of these packages needs to be updated or if new packages needs to be inserted into this section.
