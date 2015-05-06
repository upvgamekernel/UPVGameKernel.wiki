**Prefix:** CHW_

> It is implemented as a singleton. This is not the game singleton

```cpp

namespace UGK
{
	class CHardware
	{
	private:

	public:

		cHRTimerManager HRTimerManager;		///<HR counters for delaying the sensitiveness of the device

		//Atributes
		/// Type of hardware: sound, graphics, I/O,...
		unsigned short int	SubTypeHW;
		CHW_HARDWARE_TYPE	TypeHW;
		/// The hardware is active. Implicitly it needs to be alive in order to be active
		bool				Active;

		//Methods
		void Init (void);
		CHardware(){};			///<Constructor of the class
		CHardware(unsigned int type);	///<Constructor of the class
		~CHardware(){};			///<Destructor of the class
		void setType(unsigned int type);
		void setSubType(unsigned short int subtype);

	};
}
```