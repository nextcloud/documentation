===================
App password scopes
===================

.. versionadded:: 36

Users can limit an app password to some parts of their account, for example only Files
or only Calendar. Each part is a *scope*, a string like ``files:files:read``. Users pick
them in **Personal settings > Security > Apps and devices** by choosing **Custom** access.

A limited app password can't use your app's API or DAV collections until the user grants
your whole app, or you add scopes to your controller methods. App passwords with full
access and browser sessions work as before.

Closed by default
-----------------

A limited app password can't reach:

* Controller methods without a scope attribute. They are refused with ``403`` (over OCS
  v1, in the OCS status of the response).
* Pages. A ``TemplateResponse`` is refused, even if the method has a scope.
* Methods that need admin or sub-admin rights, even when the user has them. That is every
  method without ``#[NoAdminRequired]`` or ``#[PublicPage]``.
* Methods with ``#[PasswordConfirmationRequired]``.
* Your app's DAV collections, see `Opening DAV collections`_.

Granting a whole app
--------------------

Your app works with a limited app password without any changes, as long as the user
limits it to your whole app. The app password then stores your app ID, like ``deck``,
and can use your controller methods and DAV collections, with or without
``#[TokenScope]``. That includes scopes you add in a later version. Pages stay closed, and so
do methods that need admin rights, sub-admin rights or password confirmation.

Users can grant any app that is enabled for them, except apps that are reached through
scopes, like Files, Calendar, Contacts, Tasks and Notifications.

They can't grant AppAPI or Assistant either. Both hand work to ExApps, which call back as the
user without the limits of the app password.

Opening controller methods
--------------------------

To open single methods instead, add ``#[TokenScope]`` to a controller class or method.
A limited app password can then call the method if it holds that scope:

.. code-block:: php

    <?php

    declare(strict_types=1);

    namespace OCA\MyApp\Controller;

    use NCU\AppFramework\Http\Attribute\TokenScope;
    use OCP\AppFramework\Http\Attribute\NoAdminRequired;
    use OCP\AppFramework\Http\DataResponse;
    use OCP\AppFramework\OCSController;

    #[TokenScope(scope: 'myapp:notes:write')]
    class NotesController extends OCSController {
        #[NoAdminRequired]
        #[TokenScope(scope: 'myapp:notes:read')]
        public function list(): DataResponse {
            // Needs myapp:notes:read
        }

        #[NoAdminRequired]
        public function create(string $text): DataResponse {
            // Needs myapp:notes:write from the class
        }
    }

The attribute on a method replaces the one on its class. It doesn't add to it.

It's safest to put the write scope on the class and the read scope on the read
methods. A method added later then needs the write scope until you decide otherwise.

To let users pick these scopes in Settings, see `Letting users pick scopes`_.

.. note::

    ``TokenScope`` is in the ``NCU`` namespace, so it can still change until it moves to
    ``OCP``. See :doc:`api`.

Naming scopes
-------------

Name scopes ``<appid>:<resource>:<action>``, for example ``deck:boards:read``. The
action is usually ``read`` or ``write``. Keep a scope to 64 characters, app ID included,
or Settings can't save it.

Apps that don't ship with Nextcloud can only use scopes that start with their own app
ID. A method that asks for another app's scope stays closed to app passwords that hold
that scope. It only opens when the user grants your whole app.

Letting users pick scopes
-------------------------

Settings only shows the scopes your app lists. Implement
``OCP\Authentication\Token\ITokenScopeProvider`` and return each scope with a translated name:

.. code-block:: php

    <?php

    declare(strict_types=1);

    namespace OCA\MyApp\Authentication;

    use OCP\Authentication\Token\ITokenScopeProvider;
    use OCP\IL10N;

    class TokenScopeProvider implements ITokenScopeProvider {
        public function __construct(
            private IL10N $l10n,
        ) {
        }

        public function getScopes(): array {
            return [
                ['id' => 'notes:read', 'name' => $this->l10n->t('Read notes')],
                ['id' => 'notes:write', 'name' => $this->l10n->t('Edit notes')],
            ];
        }
    }

Leave out your app ID. Nextcloud adds it, so ``notes:read`` becomes ``myapp:notes:read``, the
scope your ``#[TokenScope]`` attributes name. You can't list another app's scopes this way.

Register the provider in the ``register()`` method of your ``Application`` class:

.. code-block:: php

    public function register(IRegistrationContext $context): void {
        $context->registerTokenScopeProvider(TokenScopeProvider::class);
    }

Your scopes then show up under your app when a user picks **Custom** access:

* Ticking some of them stores just those scopes.
* Ticking all of them stores your whole app instead, see `Granting a whole app`_. That also
  opens methods without ``#[TokenScope]``, so give every method a limited app password should
  reach a scope.
* If you list a single scope, Settings shows only your app, since ticking that scope would
  store the whole app anyway.

If ``getScopes()`` throws, the error is logged and your app shows up without scopes. Entries
without a string ``id`` and ``name`` are skipped. Removing a scope from the list doesn't take
it away from app passwords that already hold it.

Opening DAV collections
-----------------------

DAV collections that an app registers in its ``info.xml`` belong to that app:

.. code-block:: xml

    <sabre>
        <collections>
            <collection>OCA\MyApp\Sabre\RootCollection</collection>
        </collections>
    </sabre>

For the example app, a limited app password needs ``myapp:dav:read`` to read them
(``GET``, ``HEAD``, ``OPTIONS``, ``PROPFIND``, ``REPORT``, ``SEARCH``) and
``myapp:dav:write`` for everything else, or the whole app. To let users pick them, list
``dav:read`` and ``dav:write`` in your provider.

Built-in scopes
---------------

These are the scopes users can pick in Settings. Apps that don't ship with Nextcloud
can't ask for them, but it helps to know what an app password may hold.

========================================== ==============================================
Scope                                      Gives access to
========================================== ==============================================
``files:files:read``                       Reading through the Files and Sharing APIs, previews
``files:files:write``                      Changing files. Without it, all files are read-only
``files:dav:read``, ``files:dav:write``    Files over WebDAV
``files_sharing:shares:write``             Creating and changing shares
``files_trashbin:dav:read``, ``…:write``   Deleted files over WebDAV
``files_versions:dav:read``, ``…:write``   File versions over WebDAV
``dav:calendar:read``, ``…:write``         Calendars over CalDAV and the calendar APIs
``dav:contacts:read``, ``…:write``         Address books over CardDAV, contacts import
``core:search:read``                       Unified search
``core:people:read``                       Autocomplete, contacts menu, hovercards and profile fields
``notifications:notifications:read``       Notifications and push
========================================== ==============================================

Files has two layers. ``files:files:*`` decides what may happen to the files, wherever the
request comes from. ``files:dav:*`` opens WebDAV for them. Settings always sets them in pairs.

Trying it out
-------------

Create an app password with **Custom** access in Settings, tick your app or some of its
scopes, and call your API with it. Untick them again to check that your app refuses the app
password.
