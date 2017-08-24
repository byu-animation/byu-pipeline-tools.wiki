# Status
Status is a subclass of [Environment](Environment).

The status class is keeping track of the progress of a body. The bodies status would inform a user if the body is ready to be worked on or if it requires other things to be complete first. When a body is complete it's status can be marked as such.

## Statuses
* WAIT
* READY
* STARTED
* DONE

## Instance Methods
* get_level(name)
* get_name(level)
