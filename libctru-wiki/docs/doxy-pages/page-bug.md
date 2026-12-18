# Bug List {#buglist}

* **Member [GSPGPU_GetPerfLog](../doxy-classes/api.md#gspgpu_getperflog)  ([GSPGPU_PerfLog](../doxy-classes/api.md#gspgpu_perflog) *outPerfLog)**: {#bug_1_bug000002}The official sysmodule doesn't handle the PDC0/1 entries correctly after init. On the first frame [GSPGPU_SetPerfLogMode](../doxy-classes/api.md#gspgpu_setperflogmode) is enabled, "last duration" will have a nonsensical value; and "total duration" stays nonsensical. This isn't much of a problem, except for the first frame, because "total duration" is not supposed to be used as-is (you are supposed to take the difference of this field between two time points of your choosing, instead). 

Since it is running at approx. 3.25 GiB/s per bank, some small PSC operations might complete before the official GSP has time to record the start time. 

The official sysmodule doesn't properly handle data synchronization for the perflog, in practice this should be fine, however.  
* **Member [GSPGPU_SetPerfLogMode](../doxy-classes/api.md#gspgpu_setperflogmode)  (bool enabled)**: {#bug_1_bug000001}The official sysmodule forgets to clear the "start tick" states to 0, though this should not be much of an issue (as per the note above).  
* **Member [QTMSP_NotifyTopLcdPowerOff](../doxy-classes/api.md#qtmsp_notifytoplcdpoweroff)  (void)**: {#bug_1_bug000003}... except that it never does, because QTM only checks the flag this function set when handling the "shell open" (0x213) notification, which incidentally would also cause GSP to turn LCD and backlights all back on. This doesn't matter anyway: manually calling the GSPLCD function that turns both backlights and LCD off will always cause the GSPLCD thread to hang as a result on N3DS and N3DSXL (non-manually is fine, both GSP and QTM listen to the same notifications in that regard).

