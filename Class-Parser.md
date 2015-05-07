**Prefix:** CP_

***
> General Parser class that manages general functions of any given parser

***

```cpp
		void Init						(char *LogFileName);
		void VersionMismatch			(const CString &V);
	
		void		TagNotAllowed		(CP_LexemeType Tag, char* Group);
		inline void TagNotAllowed		(const CP_LexemeType Tag, char* Group){TagNotAllowed ((char*) Tag, Group);};
		void		FileTypeMismatch	(char* FileType, char* ExpectedType);
		inline void FileTypeMismatch	(const char* FileType, char* ExpectedType){FileTypeMismatch((char*) FileType, ExpectedType);};

```

***

```cpp
		/**
		*	\fn void AssignTags DHTML_TagsArrayType Tags, DHTML_TagsArray OwnTags, unsigned int Size)
		*	Copy internal Tags for parsing into the external tags of the corresponding parser
		*	\param[out] Tags	The array destination
		*	\param[in]  OwnTags	The array with the tags related to the current parser
		*	\param[in]  Size	Amount of tags counting CP_ParserTags and current parser ones
		*/
		void AssignTags (CP_LexemeType OwnTags[], CP_TokenType OwnSize);
```
