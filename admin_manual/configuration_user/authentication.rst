.. _authentication:

=======================
App password management
=======================

App passwords allow users to authenticate multiple client applications against their Nextcloud account without giving the application the login password. App passwords are mandatory for accounts with :ref:`two-factor authentication<two-factor-auth>` enabled.

Remote wipe
-----------

Some clients support *remote wipe*, which makes the connected application delete its local data.

.. _authentication-app-password-clean-up:

Automated cleanup
-----------------

.. versionadded:: 30

Nextcloud will delete unused app passwords. Passwords set for *remote wipe* are deleted after 60 days of no usage. App passwords of client applications are deleted after 365 days of no usage.

Configuring retention periods
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The time spans can be overwritten with configuration::

  sudo -E -u www-data php occ config:system:set token_auth_wipe_token_retention --type=int --value 2592000 # 60*60*24*30 - 30 days
  sudo -E -u www-data php occ config:system:set token_auth_token_retention --type=int --value 63072000     # 60*60*24*365*2 - 2 years

Values are set in **seconds**.

.. _authentication-app-password-expiry:

Expiry and maximum lifetime
---------------------------

.. versionadded:: 36

When users create or regenerate an app password, they pick when it expires: **Never**, **30 days**, **90 days** or
**1 year**. App passwords created before Nextcloud 36 don't expire.

To cap the lifetime of new app passwords, set ``token_auth_max_lifetime`` in seconds. The cap also covers tokens that
clients get through Login Flow v2 or OAuth2. Users then only see options up to the cap, and the cap replaces **Never**.
The lifetime counts from creation, so using the app password doesn't extend it. Only app passwords created after you
set the value are affected::

  sudo -E -u www-data php occ config:system:set token_auth_max_lifetime --type=int --value 7776000 # 90 days

Users get a notification 7 days and 24 hours before an app password expires, and once it has expired.

After expiry, the app or device has to log in again. The app password stays listed as **Expired** for
``token_auth_expired_token_retention`` seconds (7 days by default), so users can still regenerate it and remote wipe
still works. A client that keeps sending it during that time is rejected without counting as a failed login. Once the
app password is deleted, it is treated like a wrong password and counts towards
:doc:`brute force protection <../configuration_server/bruteforce_configuration>`, which can throttle the IP address of
the device. Keep the retention at least as long as devices usually stay offline.

See :doc:`../configuration_server/config_sample_php_parameters` for details on all three values.

.. _authentication-app-password-access:

Limiting access
---------------

.. versionadded:: 36

Users can limit what an app password reaches, when they create it or later with **Edit access**. They pick a preset
(**All access**, **Files only**, **Read-only files**, **Calendar and contacts**) or **Custom**, where they choose file
permissions, calendars, contacts, services and single apps. Some apps split their access into parts. Ticking some parts
limits the app password to those, ticking all of them grants the whole app.

App passwords created before Nextcloud 36 keep the access they had. App passwords created with
``occ user:auth-tokens:add`` have all access.

A limited app password never opens pages of the web interface and never reaches admin-only routes. An administrator's
limited app password has no admin rights in any app, so scripts that provision users or change settings need an app
password with **All access**.

Limits give a client fewer apps. They don't isolate data:

- Granting an app opens all of its routes.
- **Search across all apps**, **People lookup across all apps**, **Notifications across all apps** and the Dashboard
  app show content from every app the user has. People lookup includes the contacts in the user's address books.
- Push notifications carry their full text, file names included, to every device registered for push, whatever its
  app password is limited to.
