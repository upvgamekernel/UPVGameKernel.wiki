**Prefix:** CDevP

***
> Class that loads the values of devices of game.
It defines the types of labels that can match the scanner during the scan that exist in the game.


***

```cpp
		void BeginParse(DWORD dwAppData, bool &bAbort); //Parsing begining
		void StartTag(CLiteHTMLTag *pTag, DWORD dwAppData, bool &bAbort); //Initial Tag
		void EndTag(CLiteHTMLTag *pTag, DWORD dwAppData, bool &bAbort); //Ending tag
		void Characters(const CString &rText, DWORD dwAppData, bool &bAbort); //Text containing information
		void Comment(const CString &rComment, DWORD dwAppData, bool &bAbort); //Comments
		void EndParse(DWORD dwAppData, bool bIsAborted); //Fin de  analisis
		void TagError(char *Text); //Errores de etiquetados
		void CDeviceReader::TagError(char *Tag, char *Group); //Se 
		void ErrorParser(char *msj) {LogFile << "Parser error: " << msj << std::endl;} // Mostrar error de analizador
```