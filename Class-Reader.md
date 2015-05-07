**Prefix:** CR_

***

> General HTML Reader class that manages general functions of any given parser


> File to parser in the initialization
```cpp
		CFile			HTMLFile;		//File to parser in the initialization
		char*			HTMLFileName;
```


***

```cpp
		inline void	SetFileName	(char * FileName)
		{
			if (HTMLFileName) delete HTMLFileName; 
			HTMLFileName = new char[strlen(FileName)+1]; //Take into account \0 null terminated string special char
			strcpy(HTMLFileName, FileName);
		}

		/**
		*	\fn void ParseFile (char * FileName)
		*	Opens a file and parses it depending on the parser loaded before invoking this method
		*	\param[in]  FileName The name of the file to parse
		*/
		inline void ParseFile	(char * FileName){SetFileName(FileName);ParseFile();}
		void		ParseFile	();
```