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

***

```cpp
		/**
		*	\fn void AssignTags DHTML_TagsArrayType Tags, DHTML_TagsArray OwnTags, unsigned int Size)
		*	Copy internal Tags for parsing into the external tags of the corresponding parser
		*	\param[out] Tags	The array destination
		*	\param[in]  OwnTags	The array with the tags related to the current parser
		*	\param[in]  Size	Amount of tags counting CP_ParserTags and current parser ones
		*/
		inline void AssignTags (DHTML_TagsArrayType Tags, CP_TokenType HTMLSize, CP_LexemeType OwnTags[], CP_TokenType OwnSize)
		{
			int TagsIndex, OwnTagsIndex;
	
			for(TagsIndex = 0; TagsIndex<HTMLSize;TagsIndex++) LexemeDictionary[Tags[TagsIndex]] = TagsIndex;
			for(OwnTagsIndex = 0; OwnTagsIndex<OwnSize-HTMLSize;OwnTagsIndex++, TagsIndex++) LexemeDictionary[OwnTags[OwnTagsIndex]] = TagsIndex;
		}

		/**
		*	\fn void CHTMLParser::WriteFile(HANDLE hFile)
		*	\param[in] hFile Handle to the file to open and parse
		*/
		virtual void WriteFile(HANDLE hFile){};
```

***

```cpp
/**   
		@fn TagError
		@param char Tag: this is the label that does not belong to the message
		@param char Group this is the name of the group classification label for the message
		It displays the message that the label does not belong
		*/
		inline void TagError(char *Tag, char *Group){if (LogFile) TagNotAllowed(Tag, Group);};

		char *			GetMsg		(CP_LogMsg Msg) {return CP_ParserMsgs[Msg];}
		void			SetVersion	(char *V);	///< Updates protected attribute "Version" of the videogame that appears inside the internationalization file
		void			SetTitle	(char *V);	///< Updates protected attribute "Title". The name of the videogame that appears inside the internationalization file
		inline CP_TAG	Top			()					{if (StateStack.empty()) return NIL_D; else return StateStack.top();}
		
		inline CP_TAG	SubTop		()					{return subTop;}
		/**
		@fn Push
		@param unsigned int Tag: label to push in the stack
		Updates the SubTop with the actual Top and then it makes a push of the tag in the stack.
		*/
		inline void		Push		(unsigned int Tag)	{subTop = Top(); StateStack.push(Tag);}
		/**
		@fn Pop
		Removes the Top of the stack, then if the Top != null it makes another pop and a push of the Top to update 
		correctly the subTop
		*/
		inline void	Pop	()	{unsigned int Tag; 
														 StateStack.pop();
														 Tag = Top();
														 if (NIL_D == Tag)
															 subTop = NIL_D ;
														 else 
														 {
															StateStack.pop();
															Push(Tag);
														 }
														}
```


