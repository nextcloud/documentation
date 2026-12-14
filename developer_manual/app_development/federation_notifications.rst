==========================================
Receiving OCM notifications for a resource
==========================================

.. versionadded:: 36.0

Two servers can use the same ID for different shares. To identify which
share an Open Cloud Mesh (OCM) notification refers to, implement
``OCP\Federation\IVerifiedResourceCloudFederationProvider`` in your app.
This interface extends ``ICloudFederationProvider``. Register your provider
for each supported resource type with
``ICloudFederationProviderManager::addCloudFederationProvider()``.

Store the issuer when you receive a share
-----------------------------------------

When Nextcloud verifies the signature on a share request, it calls
``verifiedShareReceived($share, $issuer)``. Store these three values
with the local share.

* ``$issuer``, the verified origin of the request
* ``$share->getProviderId()``, the share ID assigned by the issuer
* ``$share->getResourceType()``, the type of resource being shared

Return the ID your provider assigns to the share. Unsigned share
requests still go to ``shareReceived()``.

Match a notification to the share
---------------------------------

For signed ``SHARE_UNSHARED`` and ``SHARE_CHANGE_PERMISSION`` notifications
with ``senderDomain``, Nextcloud calls
``verifiedResourceNotificationReceived()``. It passes the notification
type, resource type, unmodified notification data and verified issuer.
The fifth argument, ``$shareType``, is required and can be ``null``.

For files and folders, read the issuer's share ID from
``$notification['file']['providerId']``. Match the ID, verified issuer and
resource type against the values you stored. When ``$shareType`` is
not ``null``, check the recipient type as well. Your provider must check
that the issuer may act on this share before applying the change.

If the method returns normally, Nextcloud sends HTTP 201 with an empty
body. If your provider supports withdrawals only, throw
``ActionNotSupportedException`` for a permission change. Nextcloud returns
HTTP 501 in that case.

Nextcloud returns HTTP 400 for ``ShareNotFound`` or ``BadRequestException``
and HTTP 403 for ``AuthenticationFailedException``.

Example of a file permission change
-----------------------------------

Suppose your provider supports ``SHARE_CHANGE_PERMISSION`` only for files
shared directly with a user. Match the signed notification as described
above. Even when ``$shareType`` is ``null``, check the stored recipient type
of every matching share.

If any match is a folder or a group share, throw
``ActionNotSupportedException``. Do the same if
``$notification['file']['permissions']`` is an empty list (``[]``) or
contains ``view``. Nextcloud returns HTTP 501 in these cases.

For a matching file shared with a user, the issuer can omit
``permissions`` or send a supported list such as ``["read", "update"]``.
The handler returns without saving the list or making a WebDAV request.
When checking access, the provider reads the effective permissions from
the issuer's WebDAV endpoint.

Compatibility with existing providers
-------------------------------------

For these two notification types, the verified resource interface takes
precedence over ``ISenderDomainAwareCloudFederationProvider``. Implement
the latter as well if your app handles other notifications with
``senderDomain``. Notifications without ``senderDomain`` still go to
``notificationReceived()``.
