**Prefix:** CD_

```cpp
class CCollisionDetection
{

public:
#ifdef CHAR_USE_AABB
	deque<CBBPoint*> Axis[UGKALG_DIMENSION];	///<List of characters ordered by position on every axis dimension
	deque<CBBPoint*> CharactersCollided[CD_MAX_CHARACTERS_COLLIDED];	///<List of pairs of characters collided one another

	bool CheckCollided(deque<CBBPoint*> CollidedCharacters);

	void inline UpdateMax		(CCharacter *C, UGK::SpaceCoords Dim)	{UpdateBBPoint (C->AABB[CHAR_BBMAX][Dim].Position, Dim);}
	void inline UpdateMin		(CCharacter *C, UGK::SpaceCoords Dim)	{UpdateBBPoint (C->AABB[CHAR_BBMIN][Dim].Position, Dim);}
	void		UpdateBBPoint	(unsigned int i, UGK::SpaceCoords Dim);
#endif
	
											///<The first one of [0] with the first one of [1], the second one of [0] with the second one of [1] and so on

	void Insert (CCharacter *C);			///<Inserts a new object into the structure
	void Remove (CCharacter *C);			///<Deletes an object from the structure
	void Renumber (UGK::SpaceCoords Dim, unsigned int p);

	void Update (CCharacter *C);			///<Updates an object AABB inside the structure.

	void Init (void);

	CCollisionDetection () {Init();};

	void DetectCollisions(void);	///<Performs a general collision detection for all the virtual world

	bool Collided (CCharacter *C1, CCharacter *C2);	///<Returns if both objects have collided one another. If no collision detected between them, false is returned
	bool Collided (CCharacter *C, UGK::SpaceCoords Dim);	///<Returns if any object has collided with object C on dimension Dim. If no one has collided, false is returned
	bool Collided (CCharacter *C);	///<Returns if any object has collided with object C. If no one has collided, false is returned

	void Reset();	///<Frees all deques and extracts all characters from the collision detector
};