# Run the Soccer Kick example

The OpenSim application supplies the active model, the resource directory and the controls for this interactive example. Running `jython SoccerDemoWithReset.py` in a terminal leaves `getResourcesDir` and the other OpenSim functions undefined.

1. Locate `Models/SoccerKick` in your OpenSim resources directory. If you use this checkout, copy the contents of [the model folder](../../Models/SoccerKick), including `Geometry`, into that directory.
2. Place `SoccerDemoWithReset.py`, `runFD.xml` and `controls_kick.xml` from this tutorial beside `SoccerKickingModel.osim`. The **Kick...** button loads `runFD.xml`, which references `controls_kick.xml`.
3. In OpenSim, close any other models and open `SoccerKickingModel.osim`.
4. Use the **Scripts** menu to run `SoccerDemoWithReset.py`. Check that the muscle sliders and the **Reset Muscles** button appear.
5. Click **Kick...** and wait for the simulation to finish. Click **Get Max Speed** to display the maximum recorded velocity of the ball along the x-axis (`ball_tx`).

See the [OpenSim Soccer Kick example](https://opensimconfluence.atlassian.net/wiki/spaces/OpenSim/pages/53084205/Soccer%2BKick%2BExample) for the installation instructions and a demonstration.
