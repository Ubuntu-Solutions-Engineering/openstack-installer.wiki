# Charm Dependency System Rewrite Notes (Installer Development Notes)

## What's the Problem?

Currently there are several charm classes (in `cloudinstall/charms/` ) that have dependencies and conflicts. Ie, ceph-radosgw should only be deployed if ceph is deployed, and you probably don't want ceph and swift together.

This is currently enforced in two separate functions in `PlacementController`: `service_is_required()`, and `filter_storage_backends()`.

`service_is_required()` is used in the placement ui to determine which list to show the charm in, and whether or not it is OK to deploy. If `service_is_required(charm)` is `True` and `charm` is not placed yet, the deploy button is not shown. This function is *not* used to generate initial placements.

`filter_storage_backends()` is used by the two functions (`gen_defaults()` and `gen_single()`) that generate initial default placements. It looks at the config for what storage backend is selected and removes charms that conflict with the selection. This function is *not* used by the GUI. 

Both of those functions have complicated logic and are difficult to modify, and `service_is_required()` duplicates some of the functionality of `filter_storage_backends()`, leading to confusion when adding charms.

Ideally we could have a solution where we declare dependencies and conflicts, and a generic function that computes 'requiredness' that can be used in both the GUI and the defaults-generation functions. This also needs to deal with the new 'contrib' charms, because we'd like to mark them as such in the UI, while still handling their deps/conflicts.