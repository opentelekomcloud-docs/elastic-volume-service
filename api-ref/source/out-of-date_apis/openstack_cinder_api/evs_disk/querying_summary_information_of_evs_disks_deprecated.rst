:original_name: evs_04_3046.html

.. _evs_04_3046:

Querying Summary Information of EVS Disks (Deprecated)
======================================================

Function
--------

This API is used to query the summary information of EVS disks, including the disk quantity, total capacity, and metadata information.

.. important::

   This API has been deprecated. Use another API. For details, see :ref:`Querying Details About All EVS Disks <evs_04_2069>`.

.. note::

   The request version must be 3.12 or later.

URI
---

-  URI format

   GET /v3/{project_id}/volumes/summary

-  Parameter description

   ========== ========= ===============
   Parameter  Mandatory Description
   ========== ========= ===============
   project_id Yes       The project ID.
   ========== ========= ===============

Request
-------

-  Example request

   .. code-block:: text

      GET https://{endpoint}/v3/{project_id}/volumes/summary

Response
--------

-  Response parameters

   +----------------+--------+-------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter      | Type   | Description                                                                                                                               |
   +================+========+===========================================================================================================================================+
   | volume-summary | Object | The summary information of queried disks. For details, see :ref:`Parameters in the volume-summary field <evs_04_3046__li10504143155718>`. |
   +----------------+--------+-------------------------------------------------------------------------------------------------------------------------------------------+

-  .. _evs_04_3046__li10504143155718:

   Parameters in the **volume-summary** field

   +-------------+---------+-------------------------------------------------------------------------------------------------------+
   | Parameter   | Type    | Description                                                                                           |
   +=============+=========+=======================================================================================================+
   | total_size  | Integer | The total size of disks, in GB.                                                                       |
   +-------------+---------+-------------------------------------------------------------------------------------------------------+
   | total_count | Integer | The total quantity of disks.                                                                          |
   +-------------+---------+-------------------------------------------------------------------------------------------------------+
   | metadata    | Object  | The disk metadata information. This parameter is supported when the request version is 3.36 or later. |
   +-------------+---------+-------------------------------------------------------------------------------------------------------+

-  Example response

   .. code-block::

      {
          "volume-summary": {
              "total_size": 83,
              "total_count": 8,
              "metadata": {}
          }
      }

   Or

   .. code-block::

      {
          "error": {
              "message": "XXXX",
              "code": "XXX"
          }
      }

   In the preceding example, **error** indicates a general error, for example, **badRequest** or **itemNotFound**. An example is provided as follows:

   .. code-block::

      {
          "badRequest": {
              "message": "XXXX",
              "code": "XXX"
          }
      }

Status Codes
------------

-  Normal

   200

Error Codes
-----------

For details, see :ref:`Error Codes <evs_04_0038>`.
