Welcome to the smart-thermograph wiki!
This project has two main parts:
- Simulation of bioheat equation in several situations of physical treatment (UHF diathermy, Laser, Ultrasound).
- Implementation of an inverse system which improves the parameter values by fitting them through experimental data from thermographic images.
The final goal of this project is the design of a mobile or laptop application to obtain a temperature profile or a visualization of radiation effects from a thermographic image sequence over the treatment region.

Now I'm dealing with the 1D problem, that is, bioheat equation with phase lag through the tissues depth. Firstly, I've made a multilayer model and I've simulated this model with parameter values that  I've found in literature. The next step is to fit these values with the experimental data.