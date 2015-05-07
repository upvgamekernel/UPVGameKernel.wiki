
> This library load mesh models

***

```cpp
	Model_3DS modelo;
	unsigned int IndexInList;
	char *FilePath;
	char *FileName;
	bool Loaded;

	CMesh3d();
	~CMesh3d();

	int LoadMesh(char *filename);
	int LoadMesh();
```