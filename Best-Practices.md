# Best Practices

* Disagreement between author and reviewers -> Discussed in Meetings
* Summary of the changes
    - anouncement of changes
    - ask for feedback

## Subcycling

### Synchronization

RH: maybe what we really want to allow / forbid are "stencil operations" (not SYNC though they will require a SYNC).

LJ: Under subcycling `CCTK_POSTSTEP` and `CCTK_ANALYSIS` run only on the levels at the current time, and the coarser levels have already stepped ahead. With level 0 at `dt` and level 1 at `dt/2`, the fine ghosts would need coarse data at `dt/2`, but level 0 only has its state at `dt` and its `POSTSTEP` result at `0`. In `CCTK_EVOL` the RK dense output fills this gap for the state, and a derived quantity with two time levels gets its ghosts from a linear time blend of the coarse level; nothing does for a quantity computed in `POSTSTEP`. So a stencil in these bins is only possible when every level is at the current time; otherwise it stays interior with invalid ghosts.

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

> Comment:
> - `EVOL` runs per step group, coarse levels first, and the integrator owns the coarse-fine ghosts of the evolved state.
> - `POSTSTEP` and `ANALYSIS` are the end-of-step bins: they run once per iteration on the levels at the current time, after restriction.
> - `POSTRESTRICT` and `POSTREGRID` are just for "cleanup" and will be called by the driver whenever it does something that requires that "cleanup".

