When communicating with the Unity MR Plugin team to troubleshoot issues, the following tips are handy!

> **PRIVACY NOTICE: THE TRACE FILES CREATED THROUGH THE STEPS BELOW MAY COLLECT PERSONAL INFORMATION (SUCH AS WINDOWS USER NAME). DO NOT EVER UPLOAD THE TRACE FILE PUBLICLY ONLINE. ONLY SEND THE TRACE FILE PRIVATELY TO YOUR CONTACT AT MICROSOFT. YOUR DATA WILL NOT BE USED FOR ANY PURPOSE OTHER THAN PROVIDING SUPPORT. YOUR DATA WILL NOT BE SHARED OUTSIDE MICROSOFT.**

> # Capture a diagnostics trace from the command line

> _NOTE: These instructions are applicable to collect traces on PC or Windows Mixed Reality immersive headsets, AppRemoting and PlayMode in Unity editor._

> Before starting, please close any OpenXR application or Unity Editor instance. This is to ensure that the trace to capture will start from a fresh state.

> 1. Download the [tracing profile](https://github.com/microsoft/OpenXR-Unity-MixedReality-Samples/raw/main/MRPlugin.wprp) (`MRPlugin.wprp`)
> 1. Open an **elevated** command line prompt or PowerShell prompt
> 1. Use the following command: `wpr -start path\to\MRPlugin.wprp -filemode`
> 1. Open your Unity application and reproduce the issue
> 1. Return to the command line prompt, and use the following command: `wpr -stop MRPlugin.etl`
> 1. A new file, ` MRPlugin.etl`, is created in the current working folder

> Please compress the ETL trace (eg: ZIP archive) before sending it to the Unity MR Plugin team. ETL files achieve a very high ratio of compression.

> # Capture a diagnostics trace from the Device Portal

> _NOTE: These instructions are applicable to HoloLens 2 and Windows Mixed Reality immersive headsets._

> Before starting, please close any OpenXR application. This is to ensure that the trace to capture will start from a fresh state.

> 1. [Enable the Device Portal](https://docs.microsoft.com/en-us/windows/uwp/debug-test-perf/device-portal-desktop#set-up-windows-device-portal-on-a-desktop-device)
> 1. Download the [tracing profile](https://github.com/microsoft/OpenXR-Unity-MixedReality-Samples/raw/main/MRPlugin.wprp) (`MRPlugin.wprp`)
> 1. Open the Device Portal
> 1. From the menu on the left, navigate to _Performance tracing_ (on HoloLens 2, this might be under a _Performance_ submenu)
> 1. Under _Select a profile_, choose _Custom profiles_, then _Choose File_
> 1. Navigate to the location of the `MRPlugin.wprp` file downloaded in step 2)
> 1. Click _Start Trace_, and wait for the label "Performance trace is in progress" to appear
> 1. Open your OpenXR application and reproduce the issue
> 1. Return to the Device Portal, and click _Stop Trace_
> 1. After a few seconds, go to the _Traces_ section further down the page, and download the corresponding ETL trace

> Please compress the ETL trace (eg: ZIP archive) before sending it to the Windows Mixed Reality team. ETL files achieve a very high ratio of compression.

