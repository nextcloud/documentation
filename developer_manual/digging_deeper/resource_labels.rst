.. _resource_labels:

===============
Resource labels
===============

.. versionadded:: 36

.. warning::

   This API is experimental. It lives in the ``NCU`` namespace and its PHP
   signatures may still change.

Labels classify resources, for example a file as confidential or a table as
kept for ten years. They are managed by the governance app, which defines the
labels and decides who may see and change them. Through
``\NCU\Governance\ILabelManager`` any app can show the labels of its resources
and let users assign or remove them, without code specific to the governance
app.

Labels are assigned to the resources of the resource permission API, see
:ref:`resource_permissions`. A resource type has to be registered there before
its resources can be labelled.

.. mermaid::

    flowchart LR
        app["Your app"] -- "ILabelManager" --> server["Server"]
        server --> governance["Governance app<br>labels and rules"]
        governance -- "IAccessManager" --> types["Resource types<br>getAccess()"]

Concepts
--------

Label types
^^^^^^^^^^^

Every label has one of the types of ``\NCU\Governance\LabelType``:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Enum case
     - Meaning
   * - ``LabelType::Sensitivity``
     - What may be done with a resource, for example "Confidential". A
       resource has at most one sensitivity label.
   * - ``LabelType::Retention``
     - How long a resource is kept and what happens afterwards.
   * - ``LabelType::Hold``
     - A legal freeze: changes are denied while a hold label is assigned.

Labels and permissions
^^^^^^^^^^^^^^^^^^^^^^

A label does not change what is allowed on a resource by itself. Restrictions
that come with a label are applied by the governance app through the resource
permission API. If your app enforces the result of
``IPermissionManager::check()`` as described in :ref:`resource_permissions`,
these restrictions take effect without further code.

Who sees and changes labels
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The governance app decides which labels an actor sees and which they may
assign or remove. This is usually based on the access the actor has to the
resource, as returned by ``\NCU\Resource\Permission\IAccessManager``, but not
always: a legal hold, for example, can be placed by someone the resource is not
shared with.

Every call takes the ``\OCP\Actor\Actor`` the labels are read or changed for,
see :ref:`actor_api`. There is no exception for system actors. To label a
resource from a background job, act on behalf of the user who started it:

.. code-block:: php

    use OCP\Actor\Actor;
    use OCP\Actor\Principal;

    $actor = Actor::of(Principal::system('import', 'tables'))
        ->onBehalfOf(Principal::user($userId));

Only the labels assigned to a resource itself are returned, not those it
inherits, for example from the parent folders of a file.

Availability
^^^^^^^^^^^^

Without the governance app labels can neither be read nor changed. Every
method except ``isAvailable()`` then throws a
``\NCU\Governance\Exception\GovernanceUnavailableException``. Check
``isAvailable()`` first, for example to hide the labels in your user interface:

.. code-block:: php

    if (!$this->labelManager->isAvailable()) {
        return;
    }

The methods taking a resource or a resource type throw an
``InvalidArgumentException`` if the resource type is not registered.

Reading labels
--------------

Labels of a resource
^^^^^^^^^^^^^^^^^^^^

``getAssignedLabels`` returns the labels assigned to a resource that the actor
may see, as ``\NCU\Governance\ResourceLabel``:

.. code-block:: php

    use NCU\Governance\ILabelManager;
    use NCU\Resource\ResourceReference;

    $resource = new ResourceReference(TableResourceType::ID, (string)$table->getId());

    foreach ($this->labelManager->getAssignedLabels($actor, $resource) as $label) {
        // $label->type, $label->displayName, $label->color, ...
    }

For listings use ``getAssignedLabelsForResources``. The resources can be of
different types. The result is keyed by ``ResourceReference::key()`` and has an
entry for every resource, an empty list if it has no labels the actor may see:

.. code-block:: php

    $resources = [];
    foreach ($tables as $table) {
        $resources[] = new ResourceReference(TableResourceType::ID, (string)$table->getId());
    }

    $labels = $this->labelManager->getAssignedLabelsForResources($actor, $resources);
    foreach ($resources as $resource) {
        $tableLabels = $labels[$resource->key()];
    }

There is no endpoint in the server for labels. Include them in the API
responses of your app where you need them.

Labels to choose from
^^^^^^^^^^^^^^^^^^^^^

``getAssignableLabels`` returns the labels that apply to a resource, including
those already assigned. Pass a label type to only get labels of that type. No
labels are returned if the actor may not label the resource.

.. code-block:: php

    use NCU\Governance\LabelType;

    $labels = $this->labelManager->getAssignableLabels($actor, $resource, LabelType::Sensitivity);

A ``ResourceLabel`` describes a label as it applies to one resource and one
actor:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Property
     - Meaning
   * - ``id``
     - ID of the label, pass it to ``assignLabel`` and ``removeLabel``
   * - ``type``
     - The ``LabelType`` of the label
   * - ``displayName``
     - Name to show to the user
   * - ``description``
     - Optional description to show to the user
   * - ``color``
     - Optional color in hex format, for example ``#0082c9``
   * - ``priority``
     - Order of the label within its type
   * - ``assigned``
     - Whether the label is assigned to the resource
   * - ``canAssign``
     - Whether the actor may assign the label, see below
   * - ``canRemove``
     - Whether the actor may remove the label, see below

``canAssign`` and ``canRemove`` are cases of
``\NCU\Governance\LabelModification``:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Enum case
     - Meaning
   * - ``LabelModification::No``
     - Not allowed
   * - ``LabelModification::Yes``
     - Allowed
   * - ``LabelModification::WithReason``
     - Allowed, but the user has to give a reason, which is recorded

New cases may be added. Treat cases you do not know as ``No``:

.. code-block:: php

    use NCU\Governance\LabelModification;

    $canAssign = match ($label->canAssign) {
        LabelModification::Yes, LabelModification::WithReason => true,
        default => false,
    };
    $needsReason = $label->canAssign === LabelModification::WithReason;

Labels for a new resource
^^^^^^^^^^^^^^^^^^^^^^^^^

To offer labels while a resource is created, for example in the dialog that
creates a table, ask for the labels of the resource type:

.. code-block:: php

    $labels = $this->labelManager->getAssignableLabelsForResourceType(
        $actor,
        TableResourceType::ID,
        type: LabelType::Sensitivity,
    );

The labels are those the actor could assign to a resource of the type they
may read and change, none of them is assigned. If the resource type has kinds,
pass the kind to only get the labels that apply to it, see
:ref:`resource_labels_owning_apps`. Assign the label once the resource exists.
``assignLabel`` decides whether that is allowed and may still refuse.

Changing labels
---------------

Assigning and removing
^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: php

    $this->labelManager->assignLabel($actor, $resource, $labelId);
    $this->labelManager->removeLabel($actor, $resource, $labelId, $reason);

Pass the reason given by the user if the label requires one
(``LabelModification::WithReason``), otherwise it can be omitted.

Assigning a sensitivity label replaces the sensitivity label assigned before.
Labels of the other types are added to those already assigned.

Errors
^^^^^^

``assignLabel`` and ``removeLabel`` throw subclasses of
``\NCU\Governance\Exception\GovernanceException``. The HTTP status codes are
suggestions for the API of your app:

.. list-table::
   :header-rows: 1
   :widths: 35 50 15

   * - Exception
     - Meaning
     - Status
   * - ``ResourceNotFoundException``
     - The resource does not exist or the actor may not label it for lack of
       access
     - 404
   * - ``LabelNotFoundException``
     - The label does not exist or does not apply to the resource
     - 400
   * - ``LabelPermissionException``
     - The actor may not assign or remove the label, or a required reason is
       missing
     - 403
   * - ``GovernanceUnavailableException``
     - The governance app is not available
     - 503

Answer a ``ResourceNotFoundException`` like any other missing resource, so that
the response does not tell whether the resource exists.

Listening to label changes
--------------------------

The governance app dispatches ``\NCU\Governance\Events\LabelAssignedEvent`` after
a label was assigned to a resource and ``\NCU\Governance\Events\LabelRemovedEvent``
after a label was removed. Both carry the actor, the resource, the ID of the
label and its type:

.. code-block:: php

    <?php

    declare(strict_types=1);

    namespace OCA\Tables\Listener;

    use NCU\Governance\Events\LabelAssignedEvent;
    use OCA\Tables\Resource\TableResourceType;
    use OCP\EventDispatcher\Event;
    use OCP\EventDispatcher\IEventListener;

    /** @template-implements IEventListener<LabelAssignedEvent> */
    class LabelAssignedListener implements IEventListener {
        public function handle(Event $event): void {
            if (!$event instanceof LabelAssignedEvent
                || $event->resource->type !== TableResourceType::ID) {
                return;
            }

            // For example update the labels stored in your search index
        }
    }

Register the listener in the ``register`` method of your ``Application`` class:

.. code-block:: php

    $context->registerEventListener(LabelAssignedEvent::class, LabelAssignedListener::class);

Things to know:

* When a sensitivity label replaces another one, a ``LabelRemovedEvent`` is
  dispatched for the old label and a ``LabelAssignedEvent`` for the new one.
* No event is dispatched when a label is deleted in the governance app or when
  a resource is deleted.
* The reason given for the change is not part of the event.
* The actor can have a delegate, for example when a system component acted on
  behalf of a user, see :ref:`actor_api`.

.. _resource_labels_owning_apps:

For owning apps
---------------

Supported label types
^^^^^^^^^^^^^^^^^^^^^

Every registered resource type can be labelled. Without further code, its
resources accept sensitivity labels. To support other label types, or none at
all, implement ``\NCU\Governance\IGovernanceResourceType`` instead of
``\NCU\Resource\IResourceType``. It extends the resource type with two methods:

.. code-block:: php

    use NCU\Governance\IGovernanceResourceType;
    use NCU\Governance\LabelType;

    class TableResourceType implements IGovernanceResourceType {
        // The methods of IResourceType, see the resource permission API

        public function getResourceKinds(): array {
            return [];
        }

        public function getSupportedLabelTypes(?string $kind): array {
            return [LabelType::Sensitivity, LabelType::Hold];
        }
    }

The resource type is registered as before with
``IRegistrationContext::registerResourceType()``.

Kinds tell resources of one type apart where they accept different label types.
The files app, for example, registers one resource type for files and folders
with the kinds ``file`` and ``folder``, because folders cannot carry a
sensitivity label, see :ref:`resource_permissions_server_types`.

* ``getResourceKinds()`` returns the kinds of the resource type, an empty list
  if it has none.
* ``getSupportedLabelTypes()`` returns the label types a resource of the given
  kind accepts. For ``null`` return every label type a resource of the type may
  accept.
* Callers pass a kind to ``getAssignableLabelsForResourceType``. An
  ``InvalidArgumentException`` is thrown for a kind the resource type does not
  return.

Keeping labels in sync
^^^^^^^^^^^^^^^^^^^^^^

The governance app stores the labels of your resources. Things to know:

* The governance app decides who may see and change labels based on the access
  your resource type returns, so ``getAccess`` has to return every way an actor
  has access, see :ref:`resource_permissions`.
* Dispatch the ``\NCU\Resource\Events\ResourceDeletedEvent`` once a resource is
  deleted for good, so that the governance app removes its labels.
* Enforce the result of ``IPermissionManager::check()``, so that the
  restrictions of labels apply to your resources.
