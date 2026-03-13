# General

QMediTools is the new Quazar DICOM-Toolbox. The library supports DICOM-File reading and writing through the old COM-Servers now consolidated in QMTDicom.
But the library also contains the QDICNET (exe) to support DICOM-SCU and DICOM-SCP functionality.

[Documentation (VPN Access required)](https://www.q.local/qmeditools/html/index.html)

### Dependencies

*Lib/Packages:* qstd10, qmMedia10, qdicomutil, qlictools

The "Quazar.Cpp.[Platform].user"-Props-File is needed to build the library output name $(QDefaultLibName).

### Dependencies (Backend)

*Quazar-Dll's:* QMTCore, QMTMedia, QMTDicom, QMTWMF (optional), QJpegNAPI.

*(optional) Third party DLL's:* openjp2.dll (Open JPEG), turbojpeg.dll (Turbo JPEG)

### Platform 

Windows

# Projects	

The library-Project is structured in a static link library, a dynamic link library and two executables. One for C++ and von for C#. 
Also there are a few C++ examples showing how to use the library.

### Examples

Some c++ examples how to use the QMediTools API (QMeditoolsCore)

### QMediTools.exe

Some c# example how to use the QMediTools API (QMeditoolsCore)

### QMediToolsLib

The QMediTools as static link library with c++ interface. This library is used by the QMediToolsCore project.

### QMediToolsCore

The QMediTools API as dynamic link. This the main project which is intended to be used by other projects.

### QMTTest

The test project is a console application using the QMediToolsCore API to test the functionality of the library. 

Byte the way this application implements a "Enhanced CT" to "Standard CT" conversion.

