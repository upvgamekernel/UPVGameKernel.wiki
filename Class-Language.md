**Prephix** : LANG_

> * Language class is defined
* Where you define the language file loaded from the language directory
* The same containing text for the labels in the game depending on which option is chosen
* In addition to the errors generated when loading

***

```cpp
		//Methods
		CLanguage(){Ready = false; File[0] = Name[0] = ISO639[0] = '\0';}

		inline void SetFile	(char *f)		{strcpy(File, f);}		//Sets the folder f where the language files are
		inline void SetName	(char *n)		{strcpy(Name, n);}		//Sets the name n of the language
		inline void SetCode	(char *c)		{strcpy(ISO639, c);}	//Sets the code c of the language
		inline void SetSize (unsigned int S){TextResource.resize(S);};

		inline char *GetFile	() {return File;}
		inline char *GetName	() {return Name;}
		inline char *GetCode	() {return ISO639;}

		inline std::string	GetText	(const unsigned int TR) {return TextResource[TR];};
		void				SetText	(const unsigned int TR, const char *text);

		bool				Load	(char	*LogFile, char * versionP, char* tituloP);
		inline bool			IsReady () {return Ready;};

		inline void FillText(int id, std::string text){TextResource[id]=text;};
		inline std::vector<std::string> getTextResource(){return TextResource;};
```