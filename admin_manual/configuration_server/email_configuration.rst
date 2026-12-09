.. _email-config:

==============
Outbound email
==============

Nextcloud can send password reset emails, file sharing and activity notifications,
calendar scheduling emails, and more. Users can configure their notification
preferences in their personal settings.

Nextcloud does not include a mail server. To send email, configure it to use an
existing mail transport backend. Supported backends:

- a local or remote SMTP server
- a local ``sendmail``-compatible binary (such as ``msmtp`` or Postfix's ``sendmail`` wrapper)

Before configuring Nextcloud, verify that your SMTP server or Sendmail-compatible
program can deliver mail to your intended recipients.

Sign in as an administrator and open **Settings**. Under **Administration**,
select **Basic settings**, then find the **Email server** section.

.. figure:: ../images/smtp-config-wizard.png

The form saves settings to ``config/config.php``. If the configuration is
read-only, update it through your deployment configuration instead.

Further configuration details, scenarios, and troubleshooting guidance can be found below.

Choosing a transport
--------------------

You can deliver outbound mail either over the network via **SMTP** (to a remote mail
server or a local MTA daemon) or locally via the ``sendmail`` binary (using a CLI
wrapper provided by Postfix, Exim, or ``msmtp``).

.. list-table::
   :header-rows: 1
   :widths: 20 25 25 30

   * - Transport method
     - How it connects
     - Best for
     - Key trade-offs
   * - **SMTP**
     - TCP connection to a local or remote SMTP server.
     - Deployments with a reachable SMTP listener, whether on the same host
       or on a separate server or relay.
     - Requires network access and appropriate TLS configuration.
       Authentication may be required.
   * - **Sendmail**
     - Starts a discovered ``sendmail``-compatible executable.
     - Simple single-host setups or lightweight CLI forwarders (``msmtp``) without a listening SMTP port.
     - The executable must be available to Nextcloud. Its own configuration may require a remote server, TLS, and credentials.

.. note::
   **Local SMTP vs. Sendmail**

   Choose based on what is available to the Nextcloud process. A local SMTP
   listener requires network access; a Sendmail-compatible binary requires
   executable access and support for the selected I/O mode.

   In a container, ``127.0.0.1`` usually refers to the container itself, not
   the host. Configure an address reachable from the container, or install
   and configure a compatible binary inside it.

.. _email-smtp-config:

Using an SMTP server
--------------------

Select **SMTP** as the send mode. Ask your mail server administrator for:

* The server hostname or IP address and the SMTP port. Enter these in separate
  fields. Enclose a literal IPv6 address in brackets, for example ``[::1]``.
* The transport encryption required by the server: **SSL/TLS** for implicit TLS
  or **None / STARTTLS** for an automatic upgrade when the server advertises
  STARTTLS and PHP has OpenSSL support.
* The permitted From address. Enter the part before ``@`` and the domain in
  separate fields. See :ref:`email-sender-address` for the corresponding
  configuration-file settings.
* Whether authentication is required and, if so, the login and password.

When authentication is enabled, the mailer tries supported methods advertised
by the server in this order: CRAM-MD5, LOGIN, PLAIN, then XOAUTH2.
Enabling authentication makes credentials available but does not require the
server to advertise ``AUTH``; if it does not, the mailer will proceed without
authenticating.

.. warning:: With **None / STARTTLS**, Nextcloud does not require a TLS
   upgrade. If STARTTLS is not advertised or PHP lacks OpenSSL support, the
   connection can continue unencrypted, including authentication. Use
   **SSL/TLS** if you need Nextcloud to require encryption, and keep
   :ref:`certificate verification <TLSPeerVerification>` enabled.

.. note:: With **None / STARTTLS** and port 465, the mailer automatically
   selects implicit TLS. For an explicit implicit-TLS configuration, select
   **SSL/TLS**.

.. note:: NTLM is not supported. The mailer can use XOAUTH2 with an existing
   access token, but Nextcloud's system SMTP settings do not obtain or refresh
   OAuth tokens. For Exchange Online, see Microsoft's
   `SMTP AUTH policy <https://techcommunity.microsoft.com/blog/exchange/updated-exchange-online-smtp-auth-basic-authentication-deprecation-timeline/4489835>`_
   and check your tenant settings. If your endpoint requires OAuth or NTLM,
   consider a relay that accepts an authentication method Nextcloud supports.

If ``overwrite.cli.url`` contains a host, Nextcloud uses it for SMTP EHLO.

Click **Save settings**, then :ref:`send a test email <email-test>`.

.. versionchanged:: 36.0.0

   The **qmail** send mode has been removed from the interface. Existing
   ``mail_smtpmode => qmail`` configurations continue to use SMTP, as before.
   To use qmail, select **SMTP** and configure its listener, or select
   **Sendmail** and configure a compatible executable.

.. _sendmail-transport:

Using a ``sendmail``-compatible binary
--------------------------------------

Install and configure a ``sendmail``-compatible executable in the Nextcloud
environment. Nextcloud looks for ``sendmail`` and falls back to
``/usr/sbin/sendmail``.

Select **Sendmail** as the send mode. 

.. tip::
   If **Sendmail** is not shown, see :ref:`sendmail-troubleshooting`.

.. note:: Many locally installable MTAs (Postfix, Exim, qmail, msmtp) provide a
   ``sendmail``-compatible binary. Check which Sendmail I/O modes it supports.

The SMTP host, port, and credentials do not apply to the local executable.
Enter the part before ``@`` and the domain in the **From address** fields.
See :ref:`email-sender-address` for the corresponding configuration-file
settings.

Choosing a Sendmail I/O mode
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Select the Sendmail mode supported by your executable:

* **smtp (-bs)** is the default. It speaks SMTP over standard input and output
  and provides immediate status codes and feedback. It is distinct from the
  SMTP server transport and is recommended when the executable supports ``-bs``.
* **pipe (-t -i)** passes the complete, pre-formatted message directly via
  standard input. Use this mode for lightweight forwarder implementations, such
  as ``msmtp``, which do not support ``-bs``.

Configure any upstream server, TLS, and credentials in the executable's own
configuration. Make sure that configuration is available to the user running
Nextcloud.

.. tip:: Ensure your PHP ``php.ini`` configuration does not block ``proc_open()``, 
   which is required to execute the ``sendmail`` binary.

Click **Save settings**, then :ref:`send a test email <email-test>`.

Configuring mail in config.php
------------------------------

If you prefer, set your mail server parameters in ``config/config.php`` rather than
using the UI.

You can overwrite templates by writing a class that implements the template interface
(or extends it to not need to copy over everything). Easiest way is to then put this class into
an app and load it so you do not need to patch it on every update.

For messages that use a Nextcloud-generated sender address, the domain
defaults to the instance hostname. Set ``mail_domain`` to override the
domain and ``mail_from_address`` to override the part before the ``@``::

    "mail_from_address" => "no-reply",
    "mail_domain" => "example.com",

This sets the generated sender address to ``no-reply@example.com``. If
``mail_from_address`` is unset, the local part depends on the feature (for
example, ``lostpassword-noreply`` for password resets).

SMTP
~~~~

First, set ``mail_smtpmode`` to ``"smtp"``. Then set ``mail_smtphost`` to a
single hostname or IP address without a port. Set the port separately in
``mail_smtpport``; the default is 25. For example, to use opportunistic
STARTTLS on port 587::

    "mail_smtpmode"     => "smtp",
    "mail_smtphost"     => "smtp.example.com",
    "mail_smtpport"     => 587,
    "mail_smtpsecure"   => "",

For implicit TLS, set ``mail_smtpsecure`` to ``ssl`` and specify the port
explicitly, typically 465::

    "mail_smtpmode"     => "smtp",
    "mail_smtphost"     => "smtp.example.com",
    "mail_smtpport"     => 465,
    "mail_smtpsecure"   => "ssl",

If your server requires authentication, set::

    "mail_smtpauth"     => true,
    "mail_smtpname"     => "username",
    "mail_smtppassword" => "password",

Authentication defaults to off. The SMTP timeout defaults to 10 seconds.
If an otherwise working SMTP server is slow to respond, you can increase
the timeout, for example::

    "mail_smtptimeout"  => 30,

Sendmail
~~~~~~~~

Set ``mail_smtpmode`` to ``"sendmail"``::

    "mail_smtpmode"     => "sendmail",

Set ``mail_sendmailmode`` to ``smtp`` (the default) or ``pipe``, according to
the executable's capabilities. See :ref:`sendmail-transport` for setup and
mode selection.

Disabling the system mailer
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The string ``'null'`` as the value of ``mail_smtpmode`` disables delivery
through the system mailer without disabling user mail providers. System
messages and calendar messages that fall back to the system mailer are
discarded.

.. _email-test:

Send a test email
-----------------

Set your account email address in personal settings. In the **Email server**
section, click **Save settings** if you changed the form, then click
**Send test email**. Check your inbox for the test message; its subject is
**Email setting test** in English. Successful submission does not guarantee
inbox delivery. If the message does not arrive, check your mail server logs
and spam folder.

User mail accounts
------------------

.. versionadded:: 30

A user-level mail provider lets Nextcloud send emails through a user's mail
account rather than the system email account.

This is currently used for calendar scheduling emails. Sending invitations
through the sender's own account makes the sender's address recognizable to
recipients, including when users have different email domains.

Under **Administration settings → Basic settings → Mail Providers**, choose:

* **User's email account** (default): Use a matching mail provider account.
* **System email account**: Use the configured system email account.

To send through a user account, install Nextcloud Mail 4.1 or later. The
signed-in user must configure a Mail account that matches the calendar sender
address and supports sending mail.

If no suitable user account is available, Nextcloud uses the system email
account and sets the sender's address as ``Reply-To``. If sending through a
selected provider fails, Nextcloud does not retry through the system account.

This setting applies only to calendar scheduling emails, not other Nextcloud
notifications. Configure the system email account even when using user mail
providers: it is still needed for password resets, other system notifications,
and as a fallback.

Customizing emails
------------------

The built-in HTML email template uses the instance's theming settings.
For changes beyond the theming app's capabilities, see
:ref:`custom-email-template`.

To omit the HTML body from messages sent through the system mailer, set
``'mail_send_plaintext_only' => true`` in ``config/config.php``. This does not
apply to calendar messages sent through a mail provider.

.. note:: This option suppresses HTML; it does not generate a plain-text body
   for an app that supplies only HTML.

Troubleshooting
---------------

.. _sendmail-troubleshooting:

Sendmail executable not found or failing
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Nextcloud searches for ``sendmail`` using the process ``PATH`` and
``binary_search_paths``. The latter replaces the default additional search
directories when configured. If no executable is found, the UI does not offer
Sendmail, although the mailer falls back to ``/usr/sbin/sendmail`` when that
mode is configured directly.

Check the executable and its configuration from the Nextcloud runtime
environment and user account, including inside the container or chroot if
applicable. Verify execution permissions, the selected I/O mode, and the
forwarder's own logs. For an unlinked qmail wrapper, expose it at a standard
location or add its directory to ``binary_search_paths``. Discovery can also
fail if PHP's ``exec`` function is disabled.

Enabling debug mode
~~~~~~~~~~~~~~~~~~~

To log the SMTP conversation when a transport error occurs, temporarily set::

    "mail_smtpdebug" => true,
    "loglevel" => 0,

Send another test email and inspect the Nextcloud log. 

.. warning:: DEBUG level logging applies to the whole instance. Treat the SMTP
   transcript as sensitive, and restore the previous settings when done.

Checking SMTP connectivity and TLS
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Run these checks from the Nextcloud host or container using the configured
SMTP hostname and port. A successful ping does not establish that the SMTP
port is reachable. To check TCP connectivity, run::

    nc -vz smtp.example.com 587

To check STARTTLS and verify the certificate and hostname, run::

    openssl s_client -starttls smtp -connect smtp.example.com:587 -crlf -quiet \
        -servername smtp.example.com -verify_hostname smtp.example.com -verify_return_error

For implicit TLS, omit ``-starttls smtp`` and use the server's implicit TLS
port, typically 465::

    openssl s_client -connect smtp.example.com:465 -crlf -quiet \
        -servername smtp.example.com -verify_hostname smtp.example.com -verify_return_error

After the handshake, enter ``EHLO nextcloud.example.com`` to see the
advertised capabilities, including ``AUTH`` if offered, then enter ``QUIT``.
Do not enter your SMTP credentials in this diagnostic session.

If the issuing CA or self-signed server certificate is not in the system
trust store, add ``-CAfile /path/to/smtp-ca.pem`` to the command.

.. _TLSPeerVerification:

Trusting a private or self-signed SMTP certificate
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If the SMTP server uses a private CA or a self-signed certificate, arrange
for PHP to trust the appropriate certificate. Add the private CA or the
specific self-signed server certificate to the trust store used by PHP, or
configure a PEM trust file in ``config/config.php``. If
``mail_smtpstreamoptions`` already exists, merge the ``cafile`` entry into
its existing ``ssl`` array rather than replacing it::

    "mail_smtpstreamoptions" => [
        "ssl" => [
            "cafile" => "/path/to/smtp-ca.pem",
        ],
    ],

Obtain the certificate through a trusted channel. Use a file readable by
Nextcloud and a server hostname that matches the certificate. Do not include
the server's private key. This applies to implicit TLS and STARTTLS.

Keep the **Disable certificate verification (insecure)** toggle off in
the UI (the default). Also remove any existing ``verify_peer => false`` and
``verify_peer_name => false`` settings from ``mail_smtpstreamoptions``, and
remove ``allow_self_signed => true`` or set it to ``false``.
This applies to both implicit TLS and STARTTLS.

.. note::

   The web interface cannot currently configure a trusted certificate or
   CA. To keep verification enabled, configure as described above.

Disabling certificate verification
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. warning::

   Disabling certificate verification is insecure. This permits connections
   without verifying the certificate or hostname; it does not securely trust
   a particular self-signed certificate or private CA. Use it only temporarily
   for troubleshooting on a trusted network, then turn it off and configure
   trust as described above.

To disable peer verification toggle the  **Disable certificate verification
(insecure)** option on in the UI or add the following to your
``config/config.php``. If ``mail_smtpstreamoptions`` already exists, merge
these entries into its existing ``ssl`` array rather than replacing it::

    "mail_smtpstreamoptions" => array(
        'ssl' => array(
            'allow_self_signed' => true,
            'verify_peer' => false,
            'verify_peer_name' => false
        )
    ),

SMTP recipient rejection
~~~~~~~~~~~~~~~~~~~~~~~~

If the SMTP server rejects a recipient during the SMTP transaction, Nextcloud
does not send that message to the other recipients. Correct or remove the
rejected address and retry.

Advanced customization
----------------------

.. _custom-email-template:

Customizing the email template
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. versionchanged:: 36.0.0

   The built-in HTML template was redesigned as a single card, with dark mode
   and right-to-left support. A custom class overriding HTML fragments from the
   previous design may no longer fit the surrounding markup. Review and test it
   against the new ``EMailTemplate`` before upgrading. Calendar emails also no
   longer pass the ``meeting_*_html`` values to the template; they pass
   ``meeting_*_previous`` for changed values instead.

You can override the default template by providing a subclass that implements the
email template interface. Put an autoloadable subclass of
`OC\\Mail\\EMailTemplate <https://github.com/nextcloud/server/blob/master/lib/private/Mail/EMailTemplate.php>`_
in an enabled app. Implementing ``OCP\Mail\IEMailTemplate`` alone is not
enough: Nextcloud falls back to the built-in template if the configured class
cannot be loaded or does not extend ``EMailTemplate``.

For example, in an enabled app with ID ``myapp`` and no custom namespace
declared in ``appinfo/info.xml``, put the following class in
``lib/MyClass.php``. It replaces the header row with a simplified version
that changes the padding while retaining the instance logo and theme color.
If your app declares a custom namespace, use it in both the PHP class and
the ``mail_template_class`` setting.

.. code-block:: php

   <?php

   namespace OCA\Myapp;

   use OC\Mail\EMailTemplate;

   class MyClass extends EMailTemplate
   {
       protected string $header = <<<'HTML'
       <tr>
           <td class="nc-pad" style="background:%1$s;padding:16px 36px">
               <img class="logo" src="%2$s" alt="%3$s"%4$s style="display:block;max-height:48px;max-width:200px;width:auto">
           </td>
       </tr>
       HTML;
   }

Set ``mail_template_class`` to the fully qualified class name in
``config/config.php``::

   'mail_template_class' => 'OCA\\Myapp\\MyClass',

Send a test email and verify that the custom header appears. If Nextcloud
cannot load the configured class or it does not extend ``EMailTemplate``, it
silently uses the built-in template.

.. note::

   Enterprise customers of Nextcloud GmbH may find a detailed step by step guide in
   the `support portal <https://portal.nextcloud.com/article/customized-email-templates-29.html>`_.
