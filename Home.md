## ROOTMAP.Installer

This is the umbrella repository which is used to pull together and build all the ROOTMAP components into one shared installer for Windows-based systems.

It has git submodules at [ROOTMAP.CLI](https://github.com/ROOTMAPSimulationModel/ROOTMAP.CLI), [ROOTMAP.Configurator](https://github.com/ROOTMAPSimulationModel/ROOTMAP.Configurator) and [ROOTMAP.Native](https://github.com/ROOTMAPSimulationModel/ROOTMAP.Native). ROOTMAP.CLI and ROOTMAP.Native also reference [ROOTMAP.Core](https://github.com/ROOTMAPSimulationModel/ROOTMAP.Core) as a submodule.

Each of these can be cloned and built separately, which is the recommended method for working with a ROOTMAP component. If changes need to be made to ROOTMAP.Core, [ROOTMAP.Core.Test](https://github.com/ROOTMAPSimulationModel/ROOTMAP.Core.Test) should be used to facilitate compilation/link testing and unit testing.

ROOTMAP.Installer itself can be built [in a CI pipeline](/CI-build.md) or [locally](/Local-build.md).
