**Prefix:** KNT_

> Manages all the information relative to the kinect device.
Using OpenNi/NiTE 1.5

```cpp
`class CKinect : public CHardware 
		{

		private:

			/**   
			 * Starts an example of kinect to use
			*/
			//#define SAMPLE_XML_FILE "C:/Program Files/PrimeSense/NITE/Data/Sample-Tracking.xml"
			//#define SAMPLE_XML_FILE_LOCAL "Sample-Tracking.xml"
			#define SAMPLE_XML_FILE "C:/Program Files/PrimeSense/NITE/Data/SamplesConfig.xml"
			#define SAMPLE_XML_FILE_LOCAL "SamplesConfig.xml"

			/**   
			* We define a function of connectivity Kinect review
			*/
			#define CHECK_RC(rc, what)											
				if (rc != XN_STATUS_OK)											
			{																
				printf("%s failed: %s\n", what, xnGetStatusString(rc));		
				return rc;													
			}

			/**   
			* We define a function for review of errors that are generated with the Kinect
			*/
			#define CHECK_ERRORS(rc, errors, what)		
				if (rc == XN_STATUS_NO_NODE_PRESENT)	
				{										
					XnChar strError[1024];				
					errors.ToString(strError, 1024);	
					printf("%s\n", strError);			
					return (rc);						
				}

			//-----------------------------------------------------------------------------
			// Callbacks
			//-----------------------------------------------------------------------------
			void XN_CALLBACK_TYPE MainSlider_OnSelect(XnInt32 nItem, XnVDirection dir, void* cxt); ///<detect selection
			void XN_CALLBACK_TYPE MainSlider_OnValueChange(XnFloat fValue, void* cxt); ///<detect hand position inside the slider
			void XN_CALLBACK_TYPE MainSlider_OnActivate(void* cxt); ///<Activo  
			void XN_CALLBACK_TYPE MainSlider_OnDeactivate(void* cxt); ///<Desactivado
			void XN_CALLBACK_TYPE MainSlider_OnPrimaryCreate(const XnVHandPointContext* hand, const XnPoint3D& ptFocus, void* cxt);
			void XN_CALLBACK_TYPE MainSlider_OnPrimaryDestroy(XnUInt32 nID, void* cxt);

		public:

			//Methods
			void Init ();

			UGKKinect();					///<Constructor of the class
			~UGKKinect();					///<Destructor of the class

			XnBool fileExists(const char *fn);
			int initKinect();				///<start kinect
			bool waitKinect();				///<kinect is waiting to person perform wave gesture
			K_SHIP_MOVE updateKinect();		///<kinect returns new hand position
			void CleanupExit();				///<Exit kinect

		}; //CKinect

	} //namespace UGK
```