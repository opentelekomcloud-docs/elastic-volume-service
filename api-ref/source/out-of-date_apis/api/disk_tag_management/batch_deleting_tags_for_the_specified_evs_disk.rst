:original_name: evs_04_3013.html

.. _evs_04_3013:

Batch Deleting Tags for the Specified EVS Disk
==============================================

Function
--------

This API is used to batch delete tags of a specified EVS disk.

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
   | tags            | List<resource_tag> | Yes             | The tag list. For details, see :ref:`Parameters in the tags field <evs_04_3013__evs_04_2029_li2051510427374>`. |
   +-----------------+--------------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | action          | String             | Yes             | The operation to perform. The value can be **create** or **delete**.                                           |
   |                 |                    |                 |                                                                                                                |
   |                 |                    |                 | **delete**: deletes tags.                                                                                      |
   +-----------------+--------------------+-----------------+----------------------------------------------------------------------------------------------------------------+

-  .. _evs_04_3013__evs_04_2029_li2051510427374:

   Parameters in the **tags** field

   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------+
   | Parameter       | Type            | Mandatory       | Description                                                                             |
   +=================+=================+=================+=========================================================================================+
   | key             | String          | Yes             | The tag key. Tag keys of a resource must be unique.                                     |
   |                 |                 |                 |                                                                                         |
   |                 |                 |                 | -  It can contain up to 128 characters.                                                 |
   |                 |                 |                 | -  It can contain only digits, letters, underscores (_), hyphens (-), and at signs (@). |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------+
   | value           | String          | No              | The tag value.                                                                          |
   |                 |                 |                 |                                                                                         |
   |                 |                 |                 | -  It can contain up to 255 characters.                                                 |
   |                 |                 |                 | -  It can contain only digits, letters, underscores (_), hyphens (-), and at signs (@). |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------+

-  Example request

   .. code-block::

      {
          "action": "delete",
          "tags": [
              {
                  "key": "key1"
              },
              {
                  "key": "key2"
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
