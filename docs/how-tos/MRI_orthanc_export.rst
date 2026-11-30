MRI: Orthanc DICOM Server - Exporting
=====================================

.. Note::

   **MindCORE Neuroimaging Facility** | Last Updated: 30 November 2026

Overview
---------------

This document describes how to find your scans in the Orthanc DICOM server and export them to a location of your choosing (e.g., to a USB drive).

Procedure
----------

* On the data transfer computer (Mac mini), open the Safari browser and navigate to:

.. code-block:: text

   http://localhost:8042

  You should see the Orthanc Explorer 2 interface showing the DICOM database.

.. Note::
    If the Orthanc Explorer does not load, see the :doc:`MRI_start_orthanc` instructions. 

* Search for your subject using the search features at the top of the screen.
* Click on your subject to expand to the detailed view

.. image:: ../images/orthanc_export.png

* Click the "download" icon and choose a location to save the zip file. Depending on your scan it may take a couple minutes to export and zip all dicom files. 

.. Note::
    It's fine to temporarily save your zip file on the desktop and then copy to a secure network location or external media. Be sure to move the temporary zip file to the trash once you've backed it up. 
