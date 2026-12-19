=========
OAuth 2.0
=========

Administrators can register OAuth 2.0 clients so users can authorize external
applications to access their Nextcloud accounts. Nextcloud supports confidential
clients using the authorization code flow, optionally with PKCE. See
`RFC 6749 <https://www.rfc-editor.org/rfc/rfc6749>`_ for the OAuth 2.0
specification.

Register a client
-----------------

In the administrator **Security** settings, add an OAuth 2.0 client.

.. figure:: images/oauth2-settings.png

Enter a name and the redirect URL provided by the external application. Copy the
client ID and client secret into the application's OAuth 2.0 configuration. Store
the secret securely: it cannot be retrieved after leaving the settings page.

The application should use the following endpoints:

* Authorization: ``https://cloud.example.org/apps/oauth2/authorize``
* Token: ``https://cloud.example.org/apps/oauth2/api/v1/token``

Replace ``https://cloud.example.org`` with your Nextcloud base URL, including any
installation subdirectory. If pretty URLs are not configured, include
``index.php`` in both endpoint URLs, for example:

* ``https://cloud.example.org/index.php/apps/oauth2/authorize``
* ``https://cloud.example.org/index.php/apps/oauth2/api/v1/token``

PKCE
----

.. versionadded:: 36

Clients can protect the authorization code with PKCE (Proof Key for Code
Exchange, `RFC 7636 <https://www.rfc-editor.org/rfc/rfc7636>`_). PKCE is
optional, and Nextcloud supports only the ``S256`` method:

* The authorization request sends ``code_challenge`` together with
  ``code_challenge_method=S256``. Nextcloud rejects requests that use the
  ``plain`` method or that send ``code_challenge`` without a method.
* The token request for that code must send the matching ``code_verifier``.
  A missing verifier returns ``invalid_request``, and a wrong one returns
  ``invalid_grant``.
* If a client requests a code without a challenge but sends a
  ``code_verifier`` in the token request, Nextcloud rejects the token request
  with ``invalid_grant``.

Clients that do not send a challenge work as before. PKCE does not replace the
client secret: the token request still requires the client ID and secret, so
public clients remain unsupported.

Access tokens
-------------

The application sends the access token as a bearer token in the HTTP
``Authorization`` header::

  Authorization: Bearer <TOKEN>

.. note::
   Ensure your web server passes this header to PHP. The configuration required
   for Apache depends on how PHP is deployed; see the
   :ref:`Apache installation guidance <apache_configuration_label>`.

Access tokens expire after one hour. Clients can use a refresh token to obtain
a new access token; each successful refresh replaces both tokens, invalidating
the previous ones.

Security considerations
-----------------------

Nextcloud does not support OAuth scope negotiation. A newly authorized client
initially receives broad access to the user's account, including read and write
access to files. Only register trusted applications, and store client secrets
and tokens securely.

.. versionadded:: 36
   Users can restrict a token's access in their security settings using **Edit access** .

.. note::
   OAuth 2.0 is an authorization protocol, not an authentication protocol.
   Because clients receive broad account permissions by default, using a
   Nextcloud instance solely as a user sign-in (SSO) provider is not
   recommended.

Skip the initial login prompt
-----------------------------

The default OAuth 2.0 flow shows an initial login prompt and a separate
authorization step. For a trusted application, you can skip the initial prompt
by setting ``skipAuthPickerApplications`` with ``occ``::

  sudo -E -u www-data php occ config:app:set oauth2 skipAuthPickerApplications --type array --value '["myapplication"]'

Replace ``myapplication`` with the registered client name and ``www-data`` with
your HTTP user if different. This command replaces the existing list, so include
all client names that should skip the prompt. The authorization step is still
shown.
