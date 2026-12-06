=============
Nested groups
=============

A group can be a subgroup of another group. The members of the subgroup are then *effective* members of the parent
group. Nesting is transitive: if group ``B`` is a subgroup of ``A`` and ``C`` is a subgroup of ``B``, the members of
``C`` are effective members of ``A`` and ``B``.

The API is part of ``\OCP\IGroupManager`` and is available since Nextcloud 36.

Direct and effective membership
-------------------------------

Nesting does not change direct membership. The existing membership APIs, such as ``IGroupManager::getUserGroupIds()``
and ``IGroup::inGroup()``, return direct membership only. To include nested groups, use
``IGroupManager::getUserEffectiveGroupIds()``:

.. code-block:: php

    <?php

    use OCP\IGroupManager;
    use OCP\IUser;

    class AccessService {
        public function __construct(
            private IGroupManager $groupManager,
        ) {
        }

        public function canAccess(IUser $user, string $requiredGid): bool {
            return in_array($requiredGid, $this->groupManager->getUserEffectiveGroupIds($user), true);
        }
    }

Use effective membership when the question is "is this user a member of group G?". Use direct membership when you
show or change the groups that a user was added to.

Reading the hierarchy
---------------------

``IGroupManager`` has these methods to read the hierarchy:

``getDirectChildGroupIds(string $gid)``
    The direct subgroups of the group. Use this to show or change one level of the hierarchy.
``getDirectParentGroupIds(string $gid)``
    The direct parent groups of the group.
``getGroupEffectiveDescendantIds(IGroup $group)``
    The group and all its subgroups, at all levels.
``getGroupEffectiveAncestorIds(IGroup $group)``
    The group and all its parent groups, at all levels.

Changing the hierarchy
----------------------

Use ``IGroupManager::addSubGroup(IGroup $parent, IGroup $child)`` to add a subgroup, and
``IGroupManager::removeSubGroup(IGroup $parent, IGroup $child)`` to remove it. Both methods return ``false`` if there
was nothing to change.

``addSubGroup()`` throws:

* ``\OCP\Group\Exception\CycleDetectedException`` if the new edge makes a cycle. A group can also not be a subgroup of
  itself.
* ``\OCP\Lock\LockedException`` if a different request adds an edge at the same time. You can try again.

Both methods throw ``\OCP\Group\Exception\NestedGroupsNotSupportedException`` if no group backend supports nesting.

The groups on each side of an edge can come from any group backend, for example LDAP. The edges are kept in the
Nextcloud database.

When you delete a group through Nextcloud, the server also removes all edges of this group. The server does not connect
the parents and the children of the deleted group: if ``A -> B -> C`` and you delete ``B``, then ``C`` is not a subgroup
of ``A``.

If an external backend removes a group without a deletion through Nextcloud, the edges of the group stay. A new group
with the same group ID gets these edges.

Events
------

``addSubGroup()`` dispatches ``\OCP\Group\Events\SubGroupAddedEvent``. ``removeSubGroup()`` dispatches
``\OCP\Group\Events\SubGroupRemovedEvent``. Both events give the parent group with ``getParent()`` and the subgroup with
``getChild()``.

A change to the hierarchy does not dispatch ``UserAddedEvent`` or ``UserRemovedEvent`` for the users whose effective
membership changes. If your app keeps data for each group member, listen to the subgroup events too.

Group backends
--------------

A group backend supports nesting if it implements ``\OCP\Group\INestedGroupBackend``. The database backend of the server
implements this interface.

``addGroupToGroup()`` must reject an edge that makes a cycle. ``removeGroupEdges()`` must remove all edges in which the
group is the parent or the child. The group manager calls it when a group of any backend is deleted.

Performance
-----------

The server finds effective membership with a breadth-first search over the edges. It reads one level of the hierarchy
in each database query and keeps the results for the duration of the request. A deep hierarchy needs more queries than a
flat hierarchy.
