# Simulation Wiki

## Road Map

### State Of The Art
- 30,000 particles simulated on the Engine
- Calculations performed on the GPU or CPU
- Bugs on large and/or dense input on the GPU
- Randomised input, modelling a rotating disk
- Engine output rendered by the Renderer

### 1.0 Release Goals
- 1,000,000 particles: Engine and Renderer performant and scalable
- Bug free
- Arbitary input to the Engine
- Full abstractions of particle properties, and collision detectors and resolvers
- Renderer: pause, rewind, fast forward, and move the view 
- Test actions on Linux, Windows, and Mac
- Common code library between applications
- High test coverage

### High In The Sky Goals
- 1,000,000,000,000 particles: Engine and Renderer VERY performant and scalable
- Multiple GPUs, multithreading, and multiple computers
- Raw celestial data as input
- Electromagnetic forces
- Ability to use the Engine in reverse to predict the past
- Angular position and velocity
- Varying definitions of collision detections and collision resoloutions
- Varying definitions of particles
- Large objects described as groups of particles (Non smooth objects)
- Alerts of collisions or of particular states of the system
- Liquid simulations
- Atmospheric simulations
- Renderer: textures and colouring options