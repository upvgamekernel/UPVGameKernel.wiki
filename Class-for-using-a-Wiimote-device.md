**Prefix:** CK_

> Keyboard class is defined for the management of keys

***

```cpp
`//Methods
	void Init ();

	CKeyboard();					///<Constructor of the class
	~CKeyboard();					///<Destructor of the class

	void SetDelay		(HRT_Time *);
	void SetDelay		(float *);
	void SetActionKeys	(unsigned char *, unsigned char);

	//inline CK_TOKEN Tokenize(char PressedKey){return ActionKeys[toupper(PressedKey)];};
	inline CK_TOKEN Tokenize	(char PressedKey)	{return ActionKeys[PressedKey];};

	bool KeyWait				(const CK_TOKEN);	///<Returns true when time has elapsed more than int ms for a given keyboard action
	
	void SetKeyDelay			(float *, char); //Set especific delay to one key
	void SetKeyDelay			(HRT_Time *D, char Token);
	
	void SetActiveToken			(const CK_TOKEN);	///<Set a new token into the active list of token pressed
	void ResetActiveToken		(const CK_TOKEN);	///<Release a token from the active list of token pressed

	inline void SetActiveKey	(char PressedKey) {SetActiveToken(Tokenize(PressedKey));}	///<Set a new key into the active list of token pressed
	inline void ResetActiveKey	(char PressedKey) {ResetActiveToken(Tokenize(PressedKey));}	///<Release a key from the active list of token pressed

	inline CK_TOKEN GetKeyAction	(char PressedKey) {return ActionKeys[PressedKey];}	///<Set a new key into the active list of token pressed

```