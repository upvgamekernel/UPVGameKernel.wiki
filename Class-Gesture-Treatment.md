**Gesture Treatment**

> Treatment of gestures.

***
```cpp
namespace UGK
{
	class UGK_API CGestureTreatment : public CGestureRecognizer {

	public:
		CGestureTreatment(void);
		~CGestureTreatment(void);

		void GestureTreatment(GR_GESTURE_TYPE GT);
	};
}
```