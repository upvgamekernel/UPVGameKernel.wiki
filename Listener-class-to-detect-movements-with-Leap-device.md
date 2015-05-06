**Prefix:** GR_

> Listener class to detect movements with Leap device. If the macro of the Leap is not defined it is declared.

***
```cpp
using namespace Leap;

namespace UGK
{
class UGK_API CGestureRecognizer : public Listener {
  
private:
	Frame m_lastFrame;

	virtual void onInit(const Controller&);
    virtual void onExit(const Controller&);
    virtual void onConnect(const Controller&);
    virtual void onDisconnect(const Controller&);
    virtual void onFrame(const Controller&);
    virtual void onFocusGained(const Controller&);
    virtual void onFocusLost(const Controller&);

public:

	virtual void GestureTreatment (GR_GESTURE_TYPE GT) = 0;
};
}
```