:original_name: evs_04_3011.html

.. _evs_04_3011:

Batch Adding Tags for the Specified EVS Disk
============================================

Function
--------

This API is used to batch add tags for the specified EVS disk.

-  When adding tags, if a tag key is consistent with an existing one, the new tag will overwrite the existing tag.
-  A maximum of 10 tags can be created for a disk.

Constraints
-----------

None

URI
---

-  URI format

   POST /v3/{project_id}/os-vendor-volumes/{volume_id}/tags/action

-  Parameter description

   ========== ========= ===============
   Parameter  Mandatory Description
   ========== ========= ===============
   project_id Yes       The project ID.
   volume_id  Yes       The disk ID.
   ========== ========= ===============

Request
-------

-  Request parameters

   +-----------------+--------------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | Parameter       | Type               | Mandatory       | Description                                                                                                    |
   +=================+====================+=================+================================================================================================================+
   | tags            | List<resource_tag> | Yes             | The tag list. For details, see :ref:`Parameters in the tags field <evs_04_3011__evs_04_2027_li4495404118563>`. |
   +-----------------+--------------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | action          | String             | Yes             | The operation to perform. The value can be **create** or **delete**.                                           |
   |                 |                    |                 |                                                                                                                |
   |                 |                    |                 | **create**: specifies to add tags.                                                                             |
   +-----------------+--------------------+-----------------+----------------------------------------------------------------------------------------------------------------+

-  .. _evs_04_3011__evs_04_2027_li4495404118563:

   Parameters in the **tags** field

   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------+
   | Parameter       | Type            | Mandatory       | Description                                                                             |
   +=================+=================+=================+=========================================================================================+
   | key             | String          | Yes             | The tag key. Tag keys of a resource must be unique.                                     |
   |                 |                 |                 |                                                                                         |
   |                 |                 |                 | -  It can contain up to 128 characters.                                                 |
   |                 |                 |                 | -  It can contain only digits, letters, underscores (_), hyphens (-), and at signs (@). |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------+
   | value           | String          | Yes             | The tag value.                                                                          |
   |                 |                 |                 |                                                                                         |
   |                 |                 |                 | -  It can contain up to 255 characters.                                                 |
   |                 |                 |                 | -  It can contain only digits, letters, underscores (_), hyphens (-), and at signs (@). |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------+

-  Example request

   .. code-block::

      {
          "action": "create",
          "tags": [
              {
                  "key": "key1",
                  "value": "value1"
              },
              {
                  "key": "key2",
                  "value": "value3"
              }
          ]
      }

Response
--------

None

Status Codes
------------

-  Normal

   204

Error Codes
-----------

For details, see :ref:`Error Codes <evs_04_0038>`.
