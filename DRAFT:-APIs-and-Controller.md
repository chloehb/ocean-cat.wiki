## Generation Algorithm ##
In the Front end of the application, the user will go through the process of scanning their room to collect data on the room and furniture dimensions and set positioning in 3D space. Then, the user will be prompted to select between a few pre-defined preference options; the app will sort the important room-specific information, including furniture dimensions, the pre-generated 3D room model, and the user selected preferences, into a json file.  

Once the User Front end sends the data json to the layout algorithm, it executes a decision tree of actions in response to the given criteria and to determine the optimal layout. Then, the algorithm associates the empty room with a grid system, and assigns all furniture corresponding locations in the grid system based on the generated layout. When done, the data is sorted into a results json containing all the necessary parameters of the recommended room plan back to the User Frontend before entering the modeling stage.

## Third-Party ##
### ARKit-Room Plan ###
We need to use the Room Plan to help us
1. Generate direct 3D models of users' rooms so that we can display a previewed room to users using RoomCaptureView
The class provides
* A live camera view that allows users to observe their room with augmented reality features.
* A real-time camera display that lets users see their room enhanced with augmented reality elements.
* Guidelines that clarify how to place the device, especially if the system needs a particular device motion or viewpoint for successful capture.

2. Obtain detailed output as USD or USDz files which are adjustable using other 3D modeling tools

### ARKit-Object Capture ###
Object capture will allow users to create 3D models of the furniture they already own. This furniture will be used in their AR models for the most realistic experience.

- It takes a set of photos from multiple angles of an object and turns them into a 3D model. 
- You submit the collection of images to RealityKit using a Photogrammetry Session
- Object capture then generates a USDZ file as the output. 
- The session uses an async sequence to deliver status updates that you should register to. 
- PhotogrammetrySession.Configuration can be modified in order to have custom configurations such as image contrast for a better 3D model. 

### Google Cloud Services ###
This endpoint is responsible for storing user datas including their room plan and 3D objects (as json files).
- It allows users to upload and retrieve their room plans

### SceneKit
We consider each piece of furniture as a [SCNNode](https://developer.apple.com/documentation/scenekit/scnnode), a structural element of a scene graph, representing a position and transform in a 3D coordinate space, to which you can attach geometry, lights, cameras, or other displayable content. 

We use [SCNScene](https://developer.apple.com/documentation/scenekit/scnscene) to combine all pieces of furniture, wall and floor together. SCNScene is a container for the node hierarchy and global properties that together form a displayable 3D scene.

In order to provide a flexible perspective to our users, we introduce [SCNCamera](https://developer.apple.com/documentation/scenekit/scncamera), a set of camera attributes that can be attached to a node to provide a point of view for displaying the scene.

[SceneView](https://developer.apple.com/documentation/scenekit/sceneview) is a SwiftUI view for displaying 3D SceneKit content. We can implement moving, rotating, adding and deleting furniture based on the instance methods of SceneView.
