=======
Logging
=======

There is a logging API that can be used to log messages from ExApps in Nextcloud.

.. note::

    You can retrieve the Nextcloud `loglevel` for internal ExApp usage
    from private `app_api` (after authentication) capabilities.

Send log message (OCS)
^^^^^^^^^^^^^^^^^^^^^^

OCS endpoint: ``POST /apps/app_api/api/v1/log``

Request data
************

.. code-block:: json

    {
        "level": "log_lvl(integer)",
        "message": "message",
    }


The possible values of ``log_lvl`` are described here: `Nextcloud Log level <https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/logging_configuration.html#log-level>`_

Response data
*************

If no error occurs, an empty response with status code 200 is returned.
If the ExApp is not found or disabled, or the `loglevel` is invalid, an OCS Bad Request is returned.


Write to the admin audit log (OCS)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. versionadded:: 36

ExApps can record admin and security relevant actions, such as changes of settings, access or credentials and failed
authentication, in the `admin audit log <https://docs.nextcloud.com/server/latest/admin_manual/configuration_monitoring/audit_log_actions.html>`_.
Nothing is written while the **admin_audit** app is disabled.

OCS endpoint: ``POST /apps/app_api/api/v1/audit_log``

Request data
************

.. code-block:: json

    {
        "operation": "my_app.item.created",
        "message": "User {user} created item {item}",
        "parameters": {
            "user": "alice",
            "item": "report.pdf"
        }
    }

- ``operation``: stable identifier of the action in the form ``<appId>.entity.action``, starting with the ID of the
  ExApp, with an entity and an action of lowercase letters, digits and ``_`` that start with a letter, at most 128
  characters. It is written to the ``data.operation`` field of the entry.
- ``message``: not empty, at most 4096 characters, also after its placeholders are filled. A ``{name}`` of ASCII
  letters, digits, ``_``, ``.`` and ``-`` is replaced by the value of the parameter ``name``, or by the ID of the ExApp
  for ``{appId}``, and is an error without such a parameter. Other braces are written as parentheses.
- ``parameters``: optional, at most 32 strings of at most 4096 characters, numbers, booleans or ``null``, with names of
  at most 128 characters. Values other than strings are written to the message as JSON. All parameters are written
  to ``data.params``, decimal numbers as strings, together with the ID of the ExApp as ``appId``, which is reserved.

The message of the entry starts with the ID of the ExApp, the example is written as
``ExApp my_app: User alice created item report.pdf``. The user of the entry is the user the request is made for, ``--``
without one. Never pass secrets in the message or the parameters.

Response data
*************

If no error occurs, an empty response with status code 200 is returned.
If the operation does not start with the ID of the ExApp, or the operation, message or parameters break the rules above,
an OCS Bad Request with the reason is returned. If a field is missing or has the wrong type, the Bad Request has no
reason. If the ExApp is disabled, the response has status code 401.

nc_py_api provides ``NextcloudApp.audit_log()`` and ``AsyncNextcloudApp.audit_log()`` for this endpoint, and its
``AppAPIAuthMiddleware`` records requests to the ExApp that fail the AppAPI authentication as
``<appId>.app_api_auth.failed``.
