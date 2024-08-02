# eede Wiki

¡Welcome to the eede wiki!

Here you can learn more about eede.

## Generate events

You could follow these tutorials to generate events with [Delphes](https://hep-fcc.github.io/fcc-tutorials/main/fast-sim-and-analysis/k4simdelphes/doc/starterkit/FccFastSimDelphes/Readme.html) or [CLD](https://hep-fcc.github.io/fcc-tutorials/main/full-detector-simulations/FCCeeGeneralOverview/FCCeeGeneralOverview.html#running-cld-simulation).
Then, after generating the `.root` file, you can convert it into a `json` file by running.

```sh
  edm4hep2json -n 10 file_edm4hep.root
```

you may also pass a type of collection so the output `json` file is smaller and contains only the particles to be visualized.

```sh
 edm4hep2json -n 10 -l "MCParticles" file_edm4hep.root
```

## Versions

Currently, eede has a release version and a development version.

### [v0.1.0](https://github.com/key4hep/eede/releases/tag/v0.1.0)

This version is the first stable version of eede. It has the following features:

-   **Filters**: Apply filters to the Monte Carlo particle visualization based on particle properties like mass, charge, or momentum. Also, you may filter by simulator status.
-   **Event selector**: Select the event to visualize.
-   **PDG toggle**: Show or hide the PDG code of the particles.

Example:

![image](https://github.com/user-attachments/assets/48dafcec-4e3c-4984-bd6a-f485c70ca3a1)

### [v0.2.0](https://github.com/key4hep/eede/releases/tag/v0.2.0)

-   **Show collection name**: Now you can see the collection where the object comes from when you hover over it.
-   **View information**: You can see the information of the current view by clicking on the `i` icon on the bottom right corner.

### Main development

To get to this version, you have to go to https://key4hep.github.io/eede/main/index.html. We are using this version to release the latest features from eede. Not all features are stable, but you can try them out.

-   **New views**: Now, you can visualize many other types of datatypes from `edm4hep`. For example, you can visualize `ReconstructedParticles`, `Clusters`, `Tracks`, `Vertex`, or `ParticleID`.
-   **Choose between different views**: You can choose between different views in the same event. For example, you can visualize the `MCParticles` and the `ReconstructedParticles` from the same event.

-   **New architecture**: We started using [pixi.js](https://pixijs.com/) instead of canvas api to render objects. This has allowed us to improve performance when visualizing many particles by a huge margin.

![image](https://github.com/user-attachments/assets/618d4e6f-9289-4d73-9871-cc064d7604f4)

## Found a bug? Got a feature request?

You can report bugs or request new features by creating an issue in the [eede repository](https://github.com/key4hep/eede). You can find the links at the information modal, by clicking on the `i` icon on the bottom right corner.

![image](https://github.com/user-attachments/assets/575eac48-27b9-4800-8543-60bf26a61c13)
You may also contact us by email directly.
