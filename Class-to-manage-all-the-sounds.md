**Prefix:** UGKCSM_

***
> Class Music Manager for the UPV Game Kernel - General class to manage all the sounds

***

**Methods**
***
```cpp
void Init();
		void		SetAudioHardware(UGKAudioHardware* sc){SoundCard = sc;}
		UGKAudioHardware *GetAudioHardware(){return SoundCard;}
		void		SetTrackPath	(char *name);
		void		SetMusicPath	(char *name);
		inline char *GetTrackPath	() {return TrackPath;}
		inline char *GetMusicPath	() {return MusicPath;}
		void		LoadMusic		(const char* file); ///<Loads a music file in memory

		void		StopMusic(void);
		void		NextMusicTrack(void);

		Playlist *ParsePlaylist			(char *name);

		void LoadSounds					(int Size, std::string SoundsFiles[]); ///<Loads all the different sounds that can be performed at any time during the playing of the game
		char *ErrorMsg					(const int);

		void StreamFadingIn();
```
***
> If choose UGKSND_FMOD375

***

```cpp
			void MusicFadingOut			(void);
			void MusicFadingIn			(void);
			void fmodExtract			(void);

			inline void Play			(const unsigned char s, int vol){Sound[s].Play(vol);} ///<Plays the sound s
			inline char *GetErrorMsg	()								{return CSM_ErrorString[FSOUND_GetError()];}
			inline void Close			()								{SoundCard->CloseAudio();}
```

***
> If choose UGKCSND_OAL

***

```cpp
			void MusicFadingIn			(void);		
			void MusicFadingOut			(void);

			inline void Play			(const unsigned char s, int vol){Sound[s].Play(vol);}; ///<Plays the sound s
			inline void PauseMusic		(void){ if(PlayingMusic)		{ music->Pause(); PlayingMusic=false;}}
			inline void ResumeMusic		(void){ if(!PlayingMusic)		{ music->Play(); PlayingMusic=true;}}
			inline char *GetErrorMsg	();
```


***
> If choose UGKSND_SDL

***

```cpp
			inline void MusicFadingIn	(void){ if(!PlayingMusic)		{ SoundCard->FadeInMusic(music, 0, 2000); PlayingMusic = true; }}	///<Fades in the current music
			inline void MusicFadingOut	(void)							{ SoundCard->FadeOutMusic(2000); StopMusic(); }	///<Fades out the current music

			inline void Play			(const unsigned char s, int vol){Sound[s].Play(vol);}; ///<Plays the sound s
			inline void PauseMusic		(void){ if(PlayingMusic)		{ SoundCard->PauseMusic(); PlayingMusic = false; }}	///<Pauses the current music
			inline void ResumeMusic		(void)							{if(!PlayingMusic){ SoundCard->ResumeMusic(); PlayingMusic = true; }} ///<Resumes the current music
			inline void CloseMixer		(void)							{ SoundCard->CloseAudio(); PlayingMusic = false;} ///Close the mixer, halting all playing audio
			inline int	FilesSupported	(void)							{return Mix_Init(CSM_ASK_SOUND_FILES);}
			inline char *GetErrorMsg	()								{return Mix_GetError();}
			inline void Close			()								{SoundCard->CloseAudio();}
```

***

> For general properties this functions can be used 

***
```cpp
/**
		*	\fn void SetVolume	(const unsigned char s, int vol)
		*	Set a new Volume
		*	\param[in] s Tag of the sound to modify
		*	\param[in] s vol Volume of the sound
		*/
		inline void SetVolume	(const unsigned char s, int vol){Sound[s].SetVolume(vol);}
	
		/**
		*	\fn void SetVolume	(int vol)
		*	Set a new Volume in all the Sounds
		*	\param[in] s vol Volume of the sound
		*/

		void SetVolumeAll	(int vol) {for(unsigned int i=0;i<(int)Sound.size();i++) Sound[i].SetVolume(vol);}

		/**
		*	\fn void SetPosition	(const unsigned char s,int pos)
		*	Sets a new Position
		*	\param[in] s Tag of the sound to modify
		*	\param[in] s pos Position of the sound
		*/
		inline void SetPosition	(const unsigned char s,int pos){Sound[s].setPosition(pos);}

		/**
		*	\fn void setTrackPath(char *path)
		*	Set the Path of the Sound to the path that indicates the parameter
		*	\param[in] Track, Type of the track [UGKCSM_SOUND_TRACKS].
		*	\param[in] path, String of characters with the path to the track.
		*/
		inline void		SetTrackPath	(unsigned int Track, char* path) {Sound[Track].SetPath(path);}

		/**
		*	\fn void setTrackName(char *name)
		*	Set the Path of the Sound to the path that indicates the parameter
		*	\param[in] Track, Type of the track [UGKCSM_SOUND_TRACKS].
		*	\param[in] name, String of characters with the name to the track.
		*/
		inline void		SetTrackName	(unsigned int Track, char* name) {Sound[Track].SetName(name);}

		/**
		*	\fn const char* CSoundsManager::getTrackPath(unsigned int Track)
		*	Get the Path where the sounds are
		*	\param[in] Track, Type of the track [UGKCSM_SOUND_TRACKS].
		*/
		inline char* GetTrackPath	(unsigned int Track) {return Sound[Track].GetPath();}

		/**
		*	\fn const char* CSoundsManager::getTrackName(unsigned int Track)
		*	Get the Path where the sounds are
		*	\param[in] Track, Id of the track
		*/
		inline char* GetTrackName	(unsigned int Track) {return Sound[Track].GetName();}


		void		MusicStart		(void);
		int			SupportFiles	(int FilesMask);
```