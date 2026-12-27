==========
Bugtracker
==========

.. toctree::
   :maxdepth: 2
   :hidden:

   codereviews
   triaging

Thank you for helping Nextcloud by reporting bugs. Before submitting an issue, please read
`Issue submission guidelines`_ first.

* If the issue is with the Nextcloud server, report it to the `Server repository`_
* If the issue is with the Nextcloud desktop client, report it to the `Desktop repository`_
* If the issue is with the Nextcloud Android client, report it to the `Android repository`_
* If the issue is with the Nextcloud iOS client, report it to the `iOS repository`_
* If the issue is with a Nextcloud app, report it to where that app is developed. See `App Store`_ page for related links.
* If the app is listed in our `main GitHub organization`_ report it to the correct sub
  repository

.. _issue-and-pr-labels:

Issue and pull request labels
-----------------------------

Project members (developers, QA, triagers, and maintainers) use labels to show what needs
to be done. If you're only reporting an issue, leave labeling to project members.

State labels
^^^^^^^^^^^^

* ``0. to triage``: The issue or feature request needs triage and approval for development.
* ``1. to develop``: Ready for development.
* ``2. developing``: Development is in progress.
* ``3. to review``: Ready for review.
* ``4. to release``: The pull request has been reviewed and is waiting for the branch to unfreeze or for CI to finish.

Triage labels
^^^^^^^^^^^^^

* ``needs info``: The reporter needs to provide more information. When paired with ``0. to triage``,
  it indicates that the bug report is still unconfirmed or the feature request has not yet been approved.
* ``needs review``: The Nextcloud team needs to investigate further.

See :doc:`triaging` for the issue triage workflow.

Type and classification labels
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* ``bug``: A bug report.
* ``enhancement``: A feature request or improvement.
* ``technical debt``: Work that addresses `technical debt <https://en.wikipedia.org/wiki/Technical_debt>`_.
* ``overview``: A summary of a broader effort, usually linking to other issues.
* ``high``, ``medium``, and ``low``: The importance of a bug.
* ``regression``: Something that worked in a previous release but no longer does.
* ``feature: *`` (for example, ``feature: dav``): A feature or subsystem.
* ``design``: A design-related issue or pull request, or one that needs help from the design team.
* ``good first issue``: A task suitable for new contributors.
* ``backport-request``: The pull request needs to be applied to older versions. Automation usually adds this label.

.. _Issue submission guidelines: https://github.com/nextcloud/server/blob/master/.github/CONTRIBUTING.md#submitting-issues
.. _Server repository: https://github.com/nextcloud/server/issues
.. _Desktop repository: https://github.com/nextcloud/desktop/issues
.. _Android repository: https://github.com/nextcloud/android/issues
.. _iOS repository: https://github.com/nextcloud/ios/issues
.. _App Store: https://apps.nextcloud.com/
.. _main GitHub organization: https://github.com/nextcloud
