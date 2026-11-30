Scanbuddy Real-Time Motion Tracking
===================================

.. Note::

   **MindCORE Neuroimaging Facility** | Last Updated: 21 July 2026

Overview
---------
Scanbuddy is software for monitoring motion in real time during fMRI scan acquisition. Scanbuddy compares each volume to the previous volume and gives an estimate of motion in graphic format. The software also gives an estimate of signal to noise (SNR) for the scan overall. See `here <https://scanbuddy.readthedocs.io/en/main/>`_ for more detail on the development of Scanbuddy.

Citation
--------
If you use Scanbuddy in your research, please include a citation to the following paper in the Methods section of your manuscripts: 

Asay et al., (2025). Scanbuddy: fMRI motion plotting and SNR estimation at scan acquisition. Journal of Open Source Software, 10(113), 8119, `https://doi.org/10.21105/joss.08119 <https://doi.org/10.21105/joss.08119>`_

Procedure
---------
**Prior to scanning**: 

The Scanbuddy software is installed on a dedicated Linux computer next to the MRI console in the MRI control room. Prior to your fMRI scans, you must configure your scan protocols to "auto export" reconstructed volumes in real time to the data transfer computer. See `here <https://scanbuddy.readthedocs.io/en/main/user_docs.html#configuring-the-plugin>`_ for background on this process. Dr. Kirwan can help set this up for your scan if it has been done already. 

**Make sure the software is running**: 

* The Scanbuddy software is installed on a dedicated Linux computer in the MRI control room next to the MRI console computer. See Dr. Kirwan for the login credentials. The computer should be left running but the monitor may be powered off. 
* First, power on the monitor. If Scanbuddy is running, you should see a browser window like this. If you're seeing this, you should be ready to go:

.. image:: ../images/scanbuddy_running.png

* If Scanbuddy is not running, the browser will display a message like "Can't Connect to the Server". If that's the case, you'll need to start the software. 
* To start Scanbuddy (Updated 21 July 2026):
	
	* Open a terminal window on the Linux computer. Terminal will open to the ``mindcorelab`` home directory. Run the start up script by typing ``./start_scanbuddy.sh`` and hitting 'Enter'. 

	* You may need to refresh the Firefox browser window. 

* If Scanbuddy is running and the plugin is configured properly, you should see real-time plots and statistics for motoion during your fMRI scans. Unfortunately, this is not possible for other types of scans (such as structural or diffussion scans). 

.. Note::
	Scanbuddy is compatible with multi-band and multi-echo scans. It is also compatible with 3D-EPI scans but motion metrics are not displayed until all volumes are reconstructed at the end of the scan sequence. It is not compatible with MREG protocols. 

