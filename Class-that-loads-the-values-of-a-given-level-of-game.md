**Prefix:** CLaP_
> Class Level Parser.
It defines the types of labels for the analysis, enum CLaP_TagType which lists the type of tags that the parser will match during the analysis.

> CLanguageReader class is defined with derivation or inheritance of the class ILiteHTMLReaderEvents. Where is loaded default values ??at the beginning of each level in the game

***

```cpp
class UGK_API  CLanguageReader : public CHTMLParser
	{

	private:
		void BeginParse(DWORD dwAppData, bool &bAbort); //Inicio del analisador
		void StartTag(CLiteHTMLTag *pTag, DWORD dwAppData, bool &bAbort); //Comienzo de las etiquetas
		void EndTag(CLiteHTMLTag *pTag, DWORD dwAppData, bool &bAbort); //terminacion de las etiquetas
		void Characters(const CString &rText, DWORD dwAppData, bool &bAbort); //Caracteres
		void Comment(const CString &rComment, DWORD dwAppData, bool &bAbort); //Comentarios de las etiquetas
		void EndParse(DWORD dwAppData, bool bIsAborted); //Fin del Analisador

		CLanguage *Language;

	public:

		//CLanguageReader	();
		CLanguageReader	(char* Version, char* Titulo);
		~CLanguageReader();

		void TagError(char *Text);
		inline void TagError(char *Tag, char *Group){if (LogFile)	TagNotAllowed(Tag, Group);}
		void Init(char *LogFile);
		inline void ErrorParser(char *msj) {LogFile << "Parser error: " << msj << std::endl;}
		inline void SetLanguage (CLanguage *CurrentLanguage) {Language = CurrentLanguage;};
	};
}

```