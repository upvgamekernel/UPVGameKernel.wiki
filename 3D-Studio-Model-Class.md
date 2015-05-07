**3D Studio Model Class**
***

> **Model_3DS.h:** interface for the Model_3DS class. This is a simple class for loading and viewing 3D Studio model files (.3ds). It supports models with multiple objects. It also supports multiple textures per object. It does **not support the animation** for 3D Studio models b/c there are simply too many ways for an artist to animate a 3D Studio model.

> Limitation on how the models are textured:

1. Every faces must be assigned a material
1. If you want the face to be textured assign the texture to the Diffuse Color map
1. The texture must be supported by the GLTexture class which only supports bitmap and targa right now
1. The texture must be located in the same directory as the model

Support for non-textured faces is done by reading the color from the material's diffuse color.

**Usage:**

***

```cpp
Model_3DS m;
m.Load("model.3ds"); // Load the model
m.Draw();			// Renders the model to the screen
//
// // If you want to show the model's normals
m.shownormals = true;

// // If the model is not going to be lit then set the lit
// // variable to false. It defaults to true.
m.lit = false;
//
// // You can disable the rendering of the model
m.visible = false;
// 
// // You can move and rotate the model like this:
m.rot.x = 90.0f;
m.rot.y = 30.0f;
m.rot.z = 0.0f;
//
m.pos.x = 10.0f;
m.pos.y = 0.0f;
m.pos.z = 0.0f;
//
// // If you want to move or rotate individual objects
m.Objects[0].rot.x = 90.0f;
m.Objects[0].rot.y = 30.0f;
m.Objects[0].rot.z = 0.0f;
//
m.Objects[0].pos.x = 10.0f;
m.Objects[0].pos.y = 0.0f;
m.Objects[0].pos.z = 0.0f;
```

***

> Load a model. Supports all common 3d model formats .3ds, .dae, .blend, .ms3d, etc.
```cpp
void Load(char *name);
````

***


> Draw the model.
```cpp
void Draw();
````

***


> Calculates the normals of the vertices by averaging the normals of the faces that use that vertex
```cpp
void CalculateNormals();
````

***

> The 3ds file can be made up of several objects
```cpp
	struct Object {
		char name[80];				// The object name
		float *Vertexes;			// The array of vertices
		float *Normals;				// The array of the normals for the vertices
		float *TexCoords;			// The array of texture coordinates for the vertices
		unsigned short *Faces;		// The array of face indices
		int numFaces;				// The number of faces
		int numMatFaces;			// The number of differnet material faces
		int numVerts;				// The number of vertices
		int numTexCoords;			// The number of vertices
		bool textured;				// True: the object has textures
		MaterialFaces *MatFaces;	// The faces are divided by materials
		Vector pos;					// The position to move the object to
		Vector rot;					// The angles to rotate the object
	};
````

***