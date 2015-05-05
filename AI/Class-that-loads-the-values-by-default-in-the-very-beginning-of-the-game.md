**Prefix**: FSM_
Class Initialization Parser


***
class FSMReader
```cpp

namespace UGK
{
	class UGK_API  FSMReader : public UGK::CHTMLParser
	{
	private:

		struct _function{
				mFuncPtr func;
				std::string name;
		};
		std::vector<_function> function_list;
		int searchPublicFunction(const char *name);

		//FSM states
		//TODO: Remove these following four attributes and change them by "FSM *AI;" and refactorize
		int n_states;
		int init_state;
		State *cStateList;	//FSM constructed by the FSM parser that is given to the AI Manager
		int it_state;

		/// Temporary variables are defined for the analyzer
		std::string temp_string;
		int temp_type;
		int temp_origin;
		int temp_destination;
		std::string temp_name_transition;
		std::string temp_name_function;

		std::ofstream	LogFile;
	
		void BeginParse(DWORD dwAppData, bool &bAbort); /// Begin parse
		void StartTag(CLiteHTMLTag *pTag, DWORD dwAppData, bool &bAbort); /// start tag
		void EndTag(CLiteHTMLTag *pTag, DWORD dwAppData, bool &bAbort); /// end the tag
		void Characters(const CString &rText, DWORD dwAppData, bool &bAbort); /// characters
		void Comment(const CString &rComment, DWORD dwAppData, bool &bAbort); /// comments
		void EndParse(DWORD dwAppData, bool bIsAborted); /// end parse
		void TagError(const char *Text); /// Etiquetas erroneas
		void ErrorParser(char *msj) {LogFile << "Parser error: " << msj << std::endl;} //mostrar error de analizado

		///Translates from a string to the token that the string represents
		unsigned int String2Tag (const char *Name);

	public:

		void addPublicFunction	(const char *name, mFuncPtr funcPtr);

		void Init				(char *FileName);

		inline int		getFSMNumStates ()	{return n_states;};
		inline int		getFSMInitState ()	{return init_state;};
		inline State *	getFSMStatesVector(){return cStateList;};
		void			FSMReset();

		///Constructor
		FSMReader();
		///Destructor
		~FSMReader();

	};
}