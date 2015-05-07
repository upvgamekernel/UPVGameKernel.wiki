**Prefix:** UGKSND_
***
> Class Sound for the UPV Game Kernel
***

```cpp
/**
*	Predefined sound volumes
*	In SDL the max vol level is half the max vol level in FMOD so the volumes need to be redefined
*/
#ifdef UGKSND_FMOD375
	#define UGKSND_DEFAULT_VOLUME		 -1		///< Default volume of the sound.
	#define UGKSND_MUTE					  0		///< Volume muted
	#define UGKSND_VOLUME_INCREMENT		  5		///< Increment of volume for ramp fading in or out
	#define UGKSND_ULTRA_LOW_VOLUME	     16		///< A VERY low value of volume
	#define UGKSND_LOW_VOLUME			 32		///< The low value of volume
	#define UGKSND_LOW_MED_VOLUME		 90		///< Low to medium value of volume
	#define UGKSND_MEDIUM_VOLUME		128     ///< The medium value of volume
	#define UGKSND_VOLUME_60			153     ///< 60% of the maximun volume
	#define UGKSND_VOLUME_80			204     ///< 80% of the maximun volume
	#define UGKSND_MAX_VOLUME			255		///< The maximun value a sound can reach at the top of its power
#elif defined(UGKSND_FMODEx)
#elif defined(UGKSND_OAL)
	// The volume values will later be converted to a 0.0 - 1.0 scale
	#define UGKCSND_DEFAULT_VOLUME		 255	///< Default volume of the sound.
	#define UGKCSND_MUTE				  0		///< Volume muted
	#define UGKCSND_VOLUME_INCREMENT	  5		///< Increment of volume for ramp fading in or out
	#define UGKCSND_ULTRA_LOW_VOLUME	 16		///< A VERY low value of volume
	#define UGKCSND_LOW_VOLUME			 32		///< The low value of volume
	#define UGKCSND_LOW_MED_VOLUME		 90		///< Low to medium value of volume
	#define UGKCSND_MEDIUM_VOLUME		128     ///< The medium value of volume
	#define UGKCSND_VOLUME_60			153     ///< 60% of the maximun volume
	#define UGKCSND_VOLUME_80			204     ///< 80% of the maximun volume
	#define UGKCSND_MAX_VOLUME			255		///< The maximun value a sound can reach at the top of its power
	#define UGKCSND_MAX_VOLUMEf			255.0f	///< The maximun value a sound can reach at the top of its power
#elif defined(UGKSND_SDL)
	#define UGKSND_DEFAULT_VOLUME		 -1		///< Default volume of the sound.
	#define UGKSND_MUTE					  0		///< Volume muted
	#define UGKSND_VOLUME_INCREMENT		  3		///< Increment of volume for ramp fading in or out
	#define UGKSND_ULTRA_LOW_VOLUME	      8		///< A VERY low value of volume
	#define UGKSND_LOW_VOLUME			 16		///< The low value of volume
	#define UGKSND_LOW_MED_VOLUME		 45		///< Low to medium value of volume
	#define UGKSND_MEDIUM_VOLUME		 64     ///< The medium value of volume
	#define UGKSND_VOLUME_60			 77     ///< 60% of the maximun volume
	#define UGKSND_VOLUME_80			102     ///< 80% of the maximun volume
	#define UGKSND_MAX_VOLUME			127		///< The maximun value a sound can reach at the top of its power
#endif
```

***

> Manages a single sound: loads it, unloads, plays, change intensity,...


***


>  Methods

```cpp
        /**
		*	\fn void CSound::Init()
		*	Basic constructor
		*/
		inline void Init() {Path = NULL; Name = NULL; Position = 0; Volume = UGKSND_MAX_VOLUME; SoundCard = NULL;}
		bool		Init(char *name,int vol,char *path);///< Initializes a new sound
```	
***
```cpp
		void SetName (char *name);
		void SetPath (char *path);
		inline char *GetName () {return Name;}
		inline char *GetPath () {return Path;}
		inline void	SetAudioHardware(UGKAudioHardware* sc){SoundCard = sc;}
		UGKAudioHardware *GetAudioHardware(){return SoundCard;}
		
		void Load(const unsigned short Resource, const unsigned short Volume);	// The resource that specifies the sound to be loaded
		void Play(int vol);							///< Plays this sound with a determined volume (v can be NULL) 
		void Play();

		UGKSND_SoundType getStream(); ///< Get the stream of the sound
		void SetVolume(int vol); ///< Set new volume
		/**
		*	\fn UGKSND_SoundType CSound::getStream()
		*	gets the stream of the sound
		*/
		inline UGKSND_SoundType GetSound(){return Sound;}


		/**
		*	\fn void CSound::setPosition(int position)
		*	Sets a new Position to the sound
		*	\param[in] position New position to the sound
		*/
		inline void setPosition(int position) { if(0 > position) Position = 0; else Position=position;}

		void Pause();
		void close(); ///<Close the stream of the sound
```



