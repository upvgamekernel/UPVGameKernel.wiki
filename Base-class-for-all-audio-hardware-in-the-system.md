**Prefix:** UGKSNDHW_

```cpp

///We work at UGK namespace
namespace UGK
{

	/**
	*	UGKAudioHardware
	*
	*	Manages all the information relative to audio hardware. 
	*	It is implemented as a singleton. This is not the game singleton.
	*/

	class UGKAudioHardware : public CHardware
	{
	private:

	public:
		///Atributes
		/// Type of hardware: main SoundCard, secondary SoundCard...
		unsigned short int	NumberSoundCard;
		/// The name of the hardware given by the OS.
		char				*name;

		///Definition of the type "music" and "sound" effect depending of the sound engine
		#ifdef UGKSND_FMOD375
		typedef unsigned char Uint8;
		typedef signed char Sint8;
		typedef unsigned short Uint16;
		typedef signed short Sint16;

		#define UGKSND_SoundType FSOUND_SAMPLE*
		#define UGKSND_MusicType FMUSIC_MODULE*
		#elif defined(UGKSND_FMODEx)

		#elif defined(UGKSND_OAL)

		#elif defined(UGKSND_SDL)

		#define UGKSND_MusicType Mix_Music*
		#define UGKSND_SoundType Mix_Chunk*

		#endif


		///Audio Hardware management methods
		
		///General
		void Init (void);
		UGKAudioHardware(){Init();};
		~UGKAudioHardware();
		void OpenAudio();
		void CheckAudioFormat();
		void CloseAudio();

		///Samples
		UGKSND_SoundType LoadSample(const char*);
		int GetNumSampleDecoders();
		const char *GetSampleDecoder(int);
		int SetVolumeSample(UGKSND_SoundType, int);
		void DeleteSample(UGKSND_SoundType);

		///Channels
		void AllocateChannels(int);
		int SetChannelVolume(int,int);
		void PlayChannel (int,UGKSND_SoundType,int);
		void PlayChannelTimed (int, UGKSND_SoundType, int, int);
		void FadeInChannel (int, UGKSND_SoundType, int, int);
		void FadeInChannelTimed (int, UGKSND_SoundType, int, int, int);
		void PauseChannel (int);
		void ResumeChannel (int);
		void HaltChannel (int);
		void ExpireChannel (int, int);
		void FadeOutChannel (int, int);
		void SetChannelFinishedFunction(void (*channel_finished)(int channel));
		bool IsChannelPlaying(int);
		bool IsChannelPaused(int);


		///Groups
		int ReserveChannels(int);
		bool GroupChannel(int,int);
		int GroupChannel(int,int,int);
		int GroupCount(int);
		int GroupFindAvailable(int);
		int FadeOutGroup(int,int);
		void HaltGroup(int);


		///Music
		int GetNumMusicDecoders();
		const char* GetMusicDecoder(int index);
		UGKSND_MusicType LoadMusic(const char*);
		void FreeMusic(UGKSND_MusicType);
		void PlayMusic(UGKSND_MusicType,int);
		void FadeInMusic(UGKSND_MusicType,int, int);
		void FadeInMusicPosition(UGKSND_MusicType,int, int, double);
		void HookMusic(void (*mix_func)(void *udata, Uint8 *stream, int len),void *arg);
		int VolumeMusic(int);
		void PauseMusic();
		void ResumeMusic();
		void RewindMusic();
		void SetMusicPosition(double);
		void SetMusicCommand(const char*);
		void HaltMusic();
		void FadeOutMusic(int);
		void SetMusicFinishedFunction(void (*music_finished)());
		bool IsMusicPlaying();
		bool IsMusicPaused();


		///Effects
		bool SetPanning(int channel, Uint8 left, Uint8 right);
		bool SetDistance(int channel, Uint8 distance);
		bool SetPosition(int channel, Sint16 angle, Uint8 distance);
		bool SetReverseStereo(int channel, int flip);

	};
}
```