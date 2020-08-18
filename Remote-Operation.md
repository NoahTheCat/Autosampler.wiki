The Sampler exposes several variables to the cloud using the Particle.variable() API.  In principle any of these could be accessed using a REST API call however in practice it's probably easier to just use the Particle console: [console.particle.io](console.particle.io)

# Particle Console

If you open the particle console of the Autosampler you should see this: 
![image](https://user-images.githubusercontent.com/57622993/90522159-4989c900-e163-11ea-8e15-9f7f9a16a200.png)

On the right hand side there is a list of the `Functions` that you can perform, and below them the `Variables` that you can read.  If you can't see them.
1. Make sure that you're on the console for the right piece of equipment by checking the device name
2. Refresh the `Functions` or `Variables` list by clicking on the little looped-arrow symbol to the right of the title.

## Variables
Click on the `GET` button to update the variables.

### Current_mode
This tells you the current mode of the device.  It will either say "Waiting..." or "Sampling"