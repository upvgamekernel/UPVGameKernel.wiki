Prefix: CMM_

> All the characters of the same type, use the same geometry. So there is no reason to replicate the same mesh for everyone. Every character has a pointer to a given mesh type. There is a need to have a common repository for every possible character mesh

***

```cpp
	void AddModel(char *filename, unsigned int indexList);
	void AddModel(char *filename);
	void SetFilesPath(char *path);
	void ReserveMeshPosition(unsigned int indexList);
	void AssignFile2Mesh(char *path, char *filename, unsigned int indexList);
```