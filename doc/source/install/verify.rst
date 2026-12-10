Verify operation
~~~~~~~~~~~~~~~~

Verify Masakari installation.

#. Source the ``admin`` credentials to gain access to admin-only CLI commands:

   .. code-block:: console

      $ . admin-openrc

#. List the endpoints registered for Masakari in the Identity service.
   Check that the public, internal, and admin URLs match the endpoints
   created during installation:

   .. code-block:: console

      $ openstack endpoint list --service masakari --region RegionOne \
          -c Interface -c URL
      +-----------+------------------------------------------------+
      | Interface | URL                                            |
      +-----------+------------------------------------------------+
      | public    | http://controller/instance-ha/v1/$(tenant_id)s |
      | internal  | http://controller/instance-ha/v1/$(tenant_id)s |
      | admin     | http://controller/instance-ha/v1/$(tenant_id)s |
      +-----------+------------------------------------------------+

#. Run ``segment list`` command to verify masakari-api is running properly.
   This will return empty segment list as you haven't yet configured
   ``Failover segments``.

   .. code-block:: console

      $ openstack segment list

   .. note::
        Since ``Failover segments`` are not configured, there is no way to
        verify masakari-engine is running properly as the notification cannot
        be sent from masakari-api to masakari-engine.
