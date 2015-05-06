**Prefix:** KNTM_
***

```cpp
//Class for using one or more kinect devices (only one for this first version. 
//Also is used HR counters for delaying the sensitiveness of the device.

		/**
		*	CKinectManager
		*
		*	Manages all the information relative to the kinect device.
		*	Using OpenNi/NiTE 2.2
		*/
		class CKinectManager: public CHardware,  public RTDESK_CEntity 
		{
		private:

			UGK::CKinect g_kinect;

		public:
			//Methods

			CKinectManager(void);	///<Constructor of the class
			~CKinectManager(void);	///<Destructor of the class

			void Init (void);
			bool wait(void);
			K_SHIP_MOVE update(void); ///< transform hand events to keyboard events
			void cleanupExit();			///<Exit kinect

			void CKinectManager::SetDelay		(HRT_Time D);
			void CKinectManager::SetDelay		(float F);

			//RTDesk virtual Function redefinition for later versions
			void ReceiveMessage(RTDESK_CMsg *pMsg);

		};
```
