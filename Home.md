Welcome to the LagrangeMFD wiki!

I'm building a Lagrange Point application for Orbiter Space Flight Simulator. All the mathematics and orbital physics has come from Keith Gelling, and I have rendered it into the MFD. 

A couple of points on the MFD design: I realized quite early on that the intensity of the calculations would require it to run in a separate thread, so as not to slow down the simulator. I do this with a background calculation thread and a set of "shuffle buffers" to present one set of data whilst working on the second set. The synchronization happens through threadCtrlMain(), threadCtrlSwap(), and threadCtrlWorker() in the LagrangeUniverse code. The threading uses 6 atomics and 2 mutexes. The mutexes allow for clean synchronization of the buffer swaps, etc. The atomics reference the active and working buffers, the finished processing a buffer, and kill signals, the validity of the buffer data, and the master and worker states. 
