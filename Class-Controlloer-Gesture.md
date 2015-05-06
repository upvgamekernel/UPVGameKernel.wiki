> Class to Init and Exit the Leap Gesture libraries.

```cpp
class UGK_API  UseLeap{

	  public:
		int leapInit();
		int leapExit();

	private:
		Leap::Controller controller;
		CGestureTreatment detectorMovimientos;
	};
```