=================================
Starting the client automatically
=================================

The desktop client can start automatically when you log in to your computer, so that your files keep syncing without
you having to open it yourself.

Launch on system startup
------------------------

Use the **Launch on System Startup** switch under **Settings** > **General** to turn automatic startup on or off. The
client turns it on when you finish adding your first account. When the client starts this way, it runs in the
background and does not open the main dialog.

The switch registers the client with your operating system:

* **Windows**: an entry in the ``Run`` key of the current user's registry
  (``HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run``).
* **macOS**: a login item. If macOS asks for approval, open **System Settings** > **General** > **Login Items** and
  allow the client there.
* **Linux**: a ``.desktop`` file in your autostart folder (usually ``~/.config/autostart/``).

On Windows and macOS, the client does not start automatically when the switch is off.

.. note::
   On Windows, an administrator can also register the client for all users under
   ``HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run``. In that case the switch is shown as on and
   cannot be changed.

Other ways the client can start on Linux
----------------------------------------

Depending on how the client was packaged, it can install two more startup methods. The **Launch on System Startup**
switch has no effect on them, so the client can start even when the switch is off.

D-Bus activation
^^^^^^^^^^^^^^^^

Clients built with cloud providers integration install a D-Bus service file, for example
``/usr/share/dbus-1/services/com.nextcloudgmbh.Nextcloud.service``. When another application asks for the list of
cloud providers, D-Bus starts the client in the background. This can happen when you open a file manager or a file
selection dialog.

To prevent this, remove the cloud providers integration package if your distribution ships it separately, or ask your
distribution maintainers for guidance. Changes made directly to files under ``/usr/share`` are overwritten by package
updates.

systemd user service
^^^^^^^^^^^^^^^^^^^^

On systems that use systemd, the client installs a user service named ``com.nextcloud.desktopclient.nextcloud.service``.
The service is not enabled by the client itself, but you or your distribution can enable it. Once enabled, systemd
starts the client with your session and restarts it if it crashes.

Check whether the service is enabled:

.. code-block:: bash

   systemctl --user is-enabled com.nextcloud.desktopclient.nextcloud.service

Disable it:

.. code-block:: bash

   systemctl --user disable --now com.nextcloud.desktopclient.nextcloud.service

.. tip::
   Only one instance of the client runs at a time. If several startup methods are active, the extra starts do not
   open a second copy, but it is simpler to keep only one of them.

.. note::
   Branded clients use their own names for the D-Bus service file and the systemd service.
