# ⚠️
The Babylon.js Exporters are no longer in active development. While the tools will continue to work for existing versions of Maya & Max (2022), we cannot guarantee that they will continue to work for future versions. If you are interested in helping us maintain these tools for future versions of Maya & Max, we'd GLADLY welcome the help, please contact us on the [Babylon.js Forum](https://forum.babylonjs.com/)

For alternative export options, please see this doc: https://doc.babylonjs.com/preparingArtForBabylon/dccToGltf

## Security cleanup and rewritten history

The security cleanup described in [#1159](https://github.com/BabylonJS/Exporters/issues/1159) and [#1160](https://github.com/BabylonJS/Exporters/pull/1160) neutralized malicious MAXScript embedded in 20 sample `.max` files. The script could install itself into 3ds Max startup scripts and spread to subsequently saved scenes. Its executable expression was replaced with a harmless constant while preserving the scenes' structure and behavior.

The repository's `master` history was also rewritten during the cleanup, changing commit hashes. Existing forks and clones may therefore show large ahead/behind counts even without any personal changes. See [#1161](https://github.com/BabylonJS/Exporters/issues/1161) for the discussion.

If you previously opened affected samples, run Autodesk's Scene Security Tools. Updating the repository alone does not clean an affected 3ds Max installation.

# Babylon.js Exporters

[![Build Status](https://dev.azure.com/babylonjs/ContinousIntegration/_apis/build/status/Exporters%20CI?branchName=master)](https://dev.azure.com/babylonjs/ContinousIntegration/_build/latest?definitionId=3&branchName=master) [![Deployment Status](https://vsrm.dev.azure.com/babylonjs/_apis/public/Release/badge/243fb099-542d-4655-b246-4dfd67131bd4/1/1)](https://dev.azure.com/babylonjs/ContinousIntegration/_release?view=all&definitionId=1)

**Get the latest installer for our exporters here: https://github.com/BabylonJS/Exporters/releases**

Documentation on the 3ds Max exporter is available here: https://doc.babylonjs.com/features/featuresDeepDive/Exporters/3DSMax<br />
Documentation for exporting from 3ds Max to glTF is available here: https://doc.babylonjs.com/features/featuresDeepDive/Exporters/3DSMax_to_glTF

Documentation on the Maya exporter is available here: https://doc.babylonjs.com/features/featuresDeepDive/Exporters/Maya<br />
Documentation for exporting from Maya to glTF is available here: https://doc.babylonjs.com/features/featuresDeepDive/Exporters/Maya_to_glTF

**Any questions?** Here is our official [forum](https://forum.babylonjs.com/).
