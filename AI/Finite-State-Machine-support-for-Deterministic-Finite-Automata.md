**Prefix:** FSM_

```cpp
class FSM
{
	private:

	public:

		State *cStateList;		///A pointer to the DFA
		State *cCurrentState;	///The state currently used. Every FSM points to the given active state at this very moment

		/*
			Constructor / Destructor
		*/
		FSM ();
		~FSM ();

		void Init();

		void Reset(void); ///Releases all the states, transitions and so on before setting to null all its data structures

		/*
			addStates
				@param: cState
					- Pointer to a list of states that the FSM will use
		*/
		void addStates (State *cState, unsigned int numStates);

		/*
			events
				@param: Event
					- Event that has occured
				@param: args
					- Set of arguments to pass into the next state (if any)
				@param: Object
					- The instatation of a class that has to change its state or perform anything
				- Returns true if successful
				- Incomming events are for starting the FSM
				- Outgoing events are also "incoming" when transitioning between states
		*/
		bool	inEvent	(char *Event, LPSTR *args, void *Object);
		bool	outEvent(char *Event, LPSTR *args, void *Object);

		void	SetState(unsigned int State);	///Sets the current state to the state indicated
		int		GetState(void);					///Returns the number of the current state

		/*
			Accessor Methods
		*/
		const char *getCurrentStateName ();
};