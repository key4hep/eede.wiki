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
-   **View information**: You can see the information of the current view by clicking on the `i` icon in the bottom right corner.

### [v1.0](https://github.com/key4hep/eede/releases/tag/v1.0)

-   **Use pixi**: eede was pretty slow. So after some discussion, instead of using Canvas API, eede now uses pixi.js, a renderer based on WebGL that allows for better event handling and rendering patterns, to prevent overload and high RAM consumption.

-   **Filters**: eede finally has filters for all views. You can filter by object properties like charge or mass; or by collection name.

-   **Better UX**: You can now load a new edm4hep `json` file not only from the landing page but also while visualizing.

![Selection_001](https://github.com/user-attachments/assets/8b6cc320-f3e9-4178-817c-6b06f1f80983)


### Main development

To get to this version, you have to go to https://key4hep.github.io/eede/main/index.html. We are using this version to release the latest features from eede. Not all features are stable, but you can try them out.

## Found a bug? Got a feature request?

You can report bugs or request new features by creating an issue in the [eede repository](https://github.com/key4hep/eede). You can find the links at the information modal, by clicking on the `i` icon on the bottom right corner.

![image](https://github.com/user-attachments/assets/575eac48-27b9-4800-8543-60bf26a61c13)
You may also contact us by email directly.
