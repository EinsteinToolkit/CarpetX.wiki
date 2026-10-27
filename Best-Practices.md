# Best Practices

## Subcycling

### Synchronization

RH: maybe what we really want to allow / forbid are "stencil operations" (not SYNC though they will require a SYNC).

Sync is forbidden unless it's explicitly allowed here.

Time bin where sync is allowed

* `CCTK_INITIAL`
* `CCTK_POSTINITIAL`
* `CCTK_PRESTEP`
* `CCTK_EVOL`
* `CCTK_POSTREGRID`
* `CCTK_POSTRESTRICT`
* `CCTK_POST_RECOVER_VARIABLES` (cannot recompute variables but grid may have changed)

Time bin where sync is forbidden

* `CCTK_WRAGH`
* `CCTK_PARAMCHECK`
* `CCTK_POSTPOSTINITIAL`
* `CCTK_POSTSTEP`
* `CCTK_ANALYSIS`

Time bin where sync should not be used

* `CCTK_BASEGRID`


