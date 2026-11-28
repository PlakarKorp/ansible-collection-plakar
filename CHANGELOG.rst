===============================
Plakarkorp.Plakar Release Notes
===============================

.. contents:: Topics

v0.10.0
=======

Release Summary
---------------

Catches up with the Plakar Control Plane v0.19 and later, which no longer
returns the secrets it holds, and with what the Terraform provider manages:
schedules, secret providers, integrations, environments and data classes
can now be declared from playbooks.

Minor Changes
-------------

- store, connector - a store or connector whose inventory resource was deleted takes a new ``resource`` in place (https://github.com/PlakarKorp/ansible-collection-plakar/pull/13).
- store, connector, inventory - a field takes its value from a secret provider named with ``provider``, next to ``provider_id`` (https://github.com/PlakarKorp/ansible-collection-plakar/pull/10).
- store, connector, inventory, secret_provider - ``update_secrets`` says when a value the Control Plane does not return is sent, ``on_create`` by default (https://github.com/PlakarKorp/ansible-collection-plakar/pull/7).
- store, connector, secret_provider - with several versions of an integration installed, the current one is used (https://github.com/PlakarKorp/ansible-collection-plakar/pull/11).

Breaking Changes / Porting Guide
--------------------------------

- store, connector - naming another ``resource`` or ``integration`` for an existing store or connector fails the task; it was silently ignored. A URN and a name for the same resource are still the same resource (https://github.com/PlakarKorp/ansible-collection-plakar/pull/13).
- store, connector, inventory - on a Control Plane v0.19 or later, a secret is sent when the object is created and left alone afterwards; run the task once with ``update_secrets: always`` to rotate one. Before, such a value was sent on every run, which reported a change each time (https://github.com/PlakarKorp/ansible-collection-plakar/pull/7).

Bugfixes
--------

- inventory - an update no longer empties the credentials it does not name, on a Control Plane v0.19 or later (https://github.com/PlakarKorp/ansible-collection-plakar/pull/7).
- store - a store whose storage fails to initialize fails the task, and the store just created is removed so that the next run starts over; the task reported it created and initialized (https://github.com/PlakarKorp/ansible-collection-plakar/pull/8).
- store, connector - ``data_classes`` off a source connector and ``temperature`` off a store are refused before any call, in check mode too; they came back as a bare 400 (https://github.com/PlakarKorp/ansible-collection-plakar/pull/13).
- store, connector, inventory - a task that names a secret no longer reports a change on every run, on a Control Plane v0.19 or later (https://github.com/PlakarKorp/ansible-collection-plakar/pull/7).

New Modules
-----------

- plakarkorp.plakar.data_class - Manage the data classes of a Plakar organization.
- plakarkorp.plakar.environment - Manage the environments of a Plakar organization.
- plakarkorp.plakar.integration - Install Plakar integrations from the catalog.
- plakarkorp.plakar.schedule - Manage scheduled Plakar tasks.
- plakarkorp.plakar.secret_provider - Manage Plakar secret providers.

v0.9.3
======

Release Summary
---------------

The store module no longer creates a store that nothing encrypts.

Bugfixes
--------

- store - refuse to create and initialize a store with no ``passphrase``, in check mode too; ``initialize: false`` lifts the requirement (https://github.com/PlakarKorp/ansible-collection-plakar/pull/5).

v0.9.1
======

Release Summary
---------------

First release of the collection: trigger backups, restores, store syncs,
integrity checks and retention prunes, query job state, and declare stores,
connectors, inventories, organizations, members and grants against the
Plakar management API.

New Modules
-----------

- plakarkorp.plakar.backup - Trigger a Plakar backup.
- plakarkorp.plakar.check - Verify the integrity of Plakar snapshots.
- plakarkorp.plakar.connector - Manage Plakar source and destination connectors.
- plakarkorp.plakar.grant - Manage role grants in a Plakar organization.
- plakarkorp.plakar.inventory - Manage Plakar inventories.
- plakarkorp.plakar.inventory_info - Read Plakar inventories and their resources.
- plakarkorp.plakar.inventory_resource - Manage resources in a self-managed Plakar inventory.
- plakarkorp.plakar.inventory_sync - Synchronize a Plakar inventory against its provider.
- plakarkorp.plakar.job_info - Query Plakar job state.
- plakarkorp.plakar.member - Manage the members of a Plakar organization.
- plakarkorp.plakar.organization - Manage Plakar organizations.
- plakarkorp.plakar.organization_info - Read a Plakar organization, its members and its grants.
- plakarkorp.plakar.prune - Prune snapshots from a Plakar store by retention rule.
- plakarkorp.plakar.restore - Trigger a Plakar restore.
- plakarkorp.plakar.store - Manage Plakar stores.
- plakarkorp.plakar.sync - Sync snapshots between Plakar stores.
