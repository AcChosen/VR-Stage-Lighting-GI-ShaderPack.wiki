![](https://imgur.com/rkQ1Wta.png)

# The VRSL GI Function Script

The VRSL GI Function Script is an optional management script that facilitates the functionality of the `Function` Light Type in GI Setup Scripts, as well as provides an appropriate outlet to facilitate selectively updating the positions and rotation of VRSL GI points in real-time. Think of this script as a means to bind `Function` type GI Setup Scripts with mesh/materials that can be animated. 

The way the script is set, there is a resizable list of GI points that can be added manually, and for each point that's added in, you can opt-in to have their color controlled by a mesh's material, have its position/rotation constantly updated, or both.

Each GI Point Function can be updated individually by sending a custom event with the appropriate function name, located on the GI Function entry in the FUnction Script.

