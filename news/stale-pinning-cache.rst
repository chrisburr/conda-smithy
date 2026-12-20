**Added:**

* <news item>

**Changed:**

* <news item>

**Deprecated:**

* <news item>

**Removed:**

* <news item>

**Fixed:**

* Cache each ``conda-forge-pinning`` version in its own directory under
  ``conda-smithy/conda-forge-pinning/``, extracted to a temporary directory and
  renamed into place. Migrations closed upstream are no longer kept around and
  re-added by local rerenders, and concurrent rerenders never see a partially
  updated pinning. (#1833)

**Security:**

* <news item>
