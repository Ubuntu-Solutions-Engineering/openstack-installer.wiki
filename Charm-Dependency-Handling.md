# Charm Dependency System Rewrite Notes (Installer Development Notes)

## What's the Problem?

Currently there are several charm classes (in `cloudinstall/charms/` ) that have dependencies and conflicts. Ie, ceph-radosgw should only be deployed if ceph is deployed, and you probably don't want ceph and swift together.

This is currently enforced in two separate functions in `PlacementController`: `service_is_required()`, and `filter_storage_backends()`.

`service_is_required()` is used in the placement ui to determine which list to show the charm in, and whether or not it is OK to deploy. If `service_is_required(charm)` is `True` and `charm` is not placed yet, the deploy button is not shown. This function is *not* used to generate initial placements.

`filter_storage_backends()` is used by the two functions (`gen_defaults()` and `gen_single()`) that generate initial default placements. It looks at the config for what storage backend is selected and removes charms that conflict with the selection. This function is *not* used by the GUI. 

Both of those functions have complicated logic and are difficult to modify, and `service_is_required()` duplicates some of the functionality of `filter_storage_backends()`, leading to confusion when adding charms.

Ideally we could have a solution where we declare dependencies and conflicts, and a generic function that computes 'requiredness' that can be used in both the GUI and the defaults-generation functions. This also needs to deal with the new 'contrib' charms, because we'd like to mark them as such in the UI, while still handling their deps/conflicts.

## Proposed new scheme

NOTE: this is a work in progress

### Charm class changes

Each charm class will include two attributes that declare their dependencies and their conflicts:
```
class CharmBase:
    depends, conflicts = [], []
    contrib = False
    core = False # core is services that are always deployed, e.g. Keystone. 
    # core is false by default, and storage and contrib charms should not change it.

class CharmCephRadosGW(CharmBase):
    conflicts = ['swift']

class CharmCephOSD(CharmBase):
    depends = ['ceph']

class MyContribCharm(CharmBase):
    contrib = True
```

### Placement controller / UI changes

We will add an enum class `CharmState` (name?) that has these values:
* `Required` : should be added to defaults, must be placed in UI for deploy.
* `Optional` : not added to defaults, not required for deploy, can be added.
* `Conflicted`: not added to defaults, not required for deploy, cannot be added until conflicting charm is removed. (Or we could let user add this with implied removal of conflicting charm)

#### about `get_charm_state()` -- renamed from `service_is_required()`

`filter_storage_backends()` will be removed, and `service_is_required()` will be the way to find what charms should be used/displayed. It'll be renamed to `get_charm_state()` and return a `CharmState`.

The idea is to keep `get_charm_state` generic, so that someone adding a charm need only edit the charm and not look at `get_charm_state`.

Here's a sketch of what `get_charm_state` might look like:

```

def get_charm_state(self, the_charm):
    """Returns tuple (state, conflicting, depending).

    state is current state of charm given placed charms and deps info.

    conflicting and depending are lists of conflicting charm classes.

    If state could be either conflict or required, conflict is returned.

    """
    state = CharmState.OPTIONAL
    conflicting = []
    depending = []
    
    def conflicting(other_charm):
        return (the_charm in other_charm.conflicts or
                other_charm in the_charm.conflicts)

    def depends(a_charm, b_charm):
        "returns true if a_charm depends on b_charm"
        return b_charm in a_charm.depends

    for placed_charm in self.placed_charm_classes():
        if conflicting(placed_charm):
            state = CharmState.CONFLICT
            conflicting.append(placed_charm)
            
        if depends(placed_charm, the_charm):
            if state != CharmState.CONFLICT:
                state = CharmState.REQUIRED
            depending.append(placed_charm)
        
        if depends(the_charm, placed_charm):
            # do nothing in this case
            pass

    # handle keystone, nova-compute et al:
    if the_charm.is_core:
        state = CharmState.REQUIRED

    n_required = the_charm.required_num_units()
    # sanity check:
    if n_required > 1 and not the_charm.allow_multi_units:
        log.error("Inconsistent charm definition for {}:"
                  " - requires {} units but does not allow "
                  "multi units.".format(cc.charm_name, n_required))

    n_units = self.machine_count_for_charm(the_charm)

    if state == CharmState.REQUIRED and n_units >= n_required:
        state = CharmState.OPTIONAL

    return (state, conflicting, depending)
        
```

#### placement generation functions
`gen_defaults()` and `gen_single()` will loop through the whole list of charms and use `get_charm_state()` to determine whether or not to use a charm for the defaults - only `Required` charms are used.

The Placement UI will continue to use the renamed function and will just add a new list (or just a marker) to show that some charms are `Conflicted`.

## Determining what charm are candidates for defining conflicts/depends

Adam: We don't want to have to worry about duplicate conflicts/depends showing up in multiple charms. Need a way to organize that process.. maybe with a set of "core" charms that provide the groundwork for deploying other charms, for example, "heat".. 

Mike:
So, the issue is that if A and B conflict, it isn't clear which one of those should declare the conflict? I think it's clearer if either or both of them can, and we can try to write `get_charm_state()` so that it handles it if both do.


### relation specification changes

Currently when the `core.Controller` class deploys a charm, it just enqueues all the relations specified in the charm's `related` array. This needs to be a little smarter, since some relations may be with charms that are not selected to be deployed. 

There are a couple of points along the way where we could filter out relations depending on what's selected. Some more thought is necessary to figure out what the best approach is. We should avoid a situation where we just try all the possible relations and ignore errors. That is too likely to end up ignoring legitimate errors.