# Procedural Jellyfish

https://github.com/user-attachments/assets/d6262900-b5a1-4490-b377-0a389197b6e5

For this project I wanted to create something that looked like a cross of the sea nettles at the Monterey Bay Aquarium and the pink _Finding Nemo_ jellyfish!

I began by constructing the bell using a Line node that I bent and revolved to form a hemispherical shape. To add realism, I applied a Mountain node for organic variation and an Extrude to give it thickness. The arms were created from a rectangular grid—ruffled with noise based on point position and twisted for motion. I added a Cloth Constraint to make the arms stretch and flow with the bell’s animation, using a Point Deform node to synchronize the movement.

To generate veins, I used the Shortest Path node, defining start and end points on the bell and calculating connecting paths. The main challenge was keeping the veins animated smoothly without recalculating every frame. I solved this by using two Timeshift nodes—one to freeze the path generation, and another to deform the veins with the animated bell.

The organs were modeled from bent and duplicated lines to form four central structures. For the tentacles, I scattered points along the bell’s base by clipping the bell geometry, then attached lines to the points and combined this with Hair Constraints and a Vellum Solver for dynamic movement. Finally, I used a Sweep node to give the tentacles thickness and shape.

The result is a pretty pink jellyfish whose flowing tentacles, translucent bell, and subtle internal details create a lifelike underwater motion.
