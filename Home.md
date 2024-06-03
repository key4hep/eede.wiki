# dmX Wiki
¡Welcome to the dmX wiki!

Here you can learn more about dmX.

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

## Features
- Filters: Apply filters to the Monte Carlo particle visualization based on particle properties like mass, charge, or momentum. Also, you may filter by simulator status. 
### Visualization
![image](https://github.com/key4hep/dmx/assets/61257604/21b8a29b-7e1d-4ee8-a4ff-f0aaa40f4233)
- Red links mean the particle is a parent of a particle (the top particle is a parent).
- Green links mean a particle is a child from another (the bottom particle is a child).




