**Prefix:** UGKWEBCAM_H	for class Web Cam
***
> Base class for the management of any generic web camera

```cpp

	class UGK_API UGKWebCam 
	{
		
		public:
			
			//Methods
			void Init (void);
			UGKWebCam ();		///<Constructor of the class
			~UGKWebCam () {}	///<Destructor of the class

			//Public methods
			//Face detection
			int initCamera(bool initialize);
			void detectAndDraw( Mat& img, CascadeClassifier& cascade,
						CascadeClassifier& nestedCascade,
						double scale, bool tryflip );

			int simpleDetectAndDraw();
			Point getPosition();
			void detectAndDraw( Mat& img, CascadeClassifier& cascade, CascadeClassifier& nestedCascade,
                   double scale);
			Point detectAndGetPosition( Mat& img, CascadeClassifier& cascade, CascadeClassifier& nestedCascade,
                   double scale);
			//Take a picture
			void showPicture();
			void takePicture();
			////Mat takePicture_img();
			void showVideo();
			bool getCapture();

		private:
			
			double scale;
			CvCapture* capture;
			Mat image;	
			Mat frame, frameCopy;
			IplImage* iplImg;
	};


}
```