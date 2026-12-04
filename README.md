## Installing and optimizing new nvidia drivers on windows 11 gaming PC:
#### check 🟩 Extra for advanced info (i cover a lot)
* v596.49 is lastest driver before nvcpl was removed and is a GRD only (i'll be using this for awhile)
#
* [download driver studio/GRD](https://www.nvidia.com/en-us/geforce/drivers/) > run [NVCleanstall.exe](https://www.techpowerup.com/download/techpowerup-nvcleanstall/) > use driver files on disk
* check Legacy Control Panel > Microsoft Visual C 2017 Runtimes > PhysX
* check disable installer telemetry & advertising > perform clean install > disable Ansel
* check show expert tweaks > disable HDCP
* next > build package
#
* update nvidiaProfileInspector: [nvidiaProfileInspector](https://github.com/Orbmu2k/nvidiaProfileInspector/releases)
#
* Disable GPU stuff (afterburner ect/auto-startups)
* Disable internet (press <kbd>⊞ Win+R</kbd> type "ncpa.cpl")
#
* press <kbd>⊞ Win+R</kbd> type "msconfig" > boot > safe boot
* reboot*
* press <kbd>⊞ Win+R</kbd> type "msconfig" > boot > safe boot > uncheck > exit without restarting*
* run [Display Driver Uninstaller.exe](https://www.wagnardsoft.com/display-driver-uninstaller-ddu) > options > check remove physX > uncheck prevent downloads of drivers/save log files/create a restore point/auto check for DDU updates/show offers/amd/intel specific options
* select device type > GPU > Clean and restart (reboots*)
#
* install driver click custom (advanced) and next
#
* open Display settings (right click) set up main display/orientations
#
* open NVIDIA Control Panel (right click)
* in Adjust image settings with preview > check Use my preference emphasizing Performance > Apply
* check Use the advanced 3D image settings > Apply
#
* 3D Settings > Manage 3D settings > Anisotropic filtering > Appplication-controlled (or off/4x/8x/16x) (if you set 16x you need to reset Allow LOD bias)
* 3D Settings > Manage 3D settings > Low Latency Mode > Ultra (check 🟩 for more info)
* 3D Settings > Manage 3D settings > Power management mode > Prefer maximum performance
* 3D Settings > Manage 3D settings > Preferred refresh rate > Highest available (this can revert when changing settings)
* 3D Settings > Manage 3D settings > Shader Cache Size > Unlimited (def is too low for lots of games will cause compile shader lag, stutters and slow compiling, i think new def is 16gb though)
* 3D Settings > Manage 3D settings > Anisotropic sample optimization > On (or leave default)
* 3D Settings > Manage 3D settings > Negative LOD bias > Allow (Clamp for 0 LOD bias, 0/+ helps GPU bound, -0 used in dlss ect for image quality)
* 3D Settings > Manage 3D settings > Texture filtering Quality > High performance (or leave default)
* 3D Settings > Manage 3D settings > Trilinear optimization > On (or leave default)
* Apply
* 3D Settings > Configure Surround, PhysX > set PhysX to GPU
* Display > Change resolution > set res and hz (all monitors) > Apply
* Display > Change resolution > check use NVIDIA color settings set BPC (8bpc or 10bpc) and output dynamic range to full (0-255 rgb) (all monitors) > Apply
* Display > Adjust desktop color settings > Digital vibrance 100% (all monitors) > Apply
* Display > Adjust desktop size and position > No scaling
* Display > Adjust desktop size and position > Perform scaling on display (gpu scaling is fine)
* Display > Set up multiple displays > set your *Primary display
* Video > Adjust video color settings > check With the NVIDIA settings > Advanced > Dynamic range > Full (0-255) (all monitors) > Apply
#
* open Display settings (right click):
* Color profile > Automatically manage color for apps > off (very important) (use your monitor for color or this will destroy colors, ACM will turn itself back on when changing output color depth in NvCpl so dont do that after, check 🟩 for more info)
* Graphics > Auto HDR > Off* (unless testing on game that doesn't support native HDR)
* Graphics > Optimizations for windowed games > On
* Graphics > Advanced graphics settings > Hardware-accelerated GPU scheduling (HAGS) (Required* for framegen) > On
* Graphics > Custom settings for applications (remove apps or make sure the games are set to high performance)
#
* press <kbd>⊞ Win+R</kbd> type "colorcpl" add/remove color profiles (click add... and add profiles, check Add as HDR Profile for hdr ones)
* open Display settings > turn HDR on* and set SDR content brightness then turn off if not using (check 🟩 for more info)
#
* reboot
* Enable GPU stuff (afterburner ect/auto-startups)
* Enable internet (press <kbd>⊞ Win+R</kbd> type ncpa.cpl)
* reboot (again)
* make sure ACM is off and digital vibrance is set correctly if you change settings
---
---
---
## 🟩 Extra (ADVANCED)
---
---
---
## 🟩 Advanced github i made and use:
* [Registry Tweaks Refresh](https://github.com/smo0ths/Registry-Tweaks-Refresh.bat)
* [My Network Adaptor Settings](https://github.com/smo0ths/My-Network-Adaptor-Settings)
* [FIREWALL lock down but functional ruleset](https://github.com/smo0ths/FIREWALL-lock-down-but-functional-ruleset) (run again after driver install)
---
---
---
## 🟩 LATENCY/VRR ect:
* your monitor will have an option to turn it on or off
* Display > Set up G-SYNC > check Enable settings for the selected display model if you are using gsync (if using)
* toggling gsync/freesync(on monitor/NvCpl) can reset digital vibrance/ACM turn vibrance up* and ACM off* again
* Only way to tell if VRR is working is in monitor on screen display (OSD)
* Monitor's Over Drive setting can't be higher than normal usually or it will cause inverse ghosting with VRR on
* G‑Sync for windowed and full screen mode (can cause rare desktop stutter issues so dont use)
#
* lowest latency is this order from written:
* reflex > ULLM ≥ LLM on(1 pre-rendered frame) ≥ gsync ≥ fps cap if your fps is fluctuating under you gsync range > LFC
* or
* 1 → reflex (with high stable fps well over max hz)
* 2 → reflex with fps cap (stable frame times/highest fps stable lows you can get from your pc)
* 3a → ultra low latency mode(ULLM) (with high stable fps well over max hz)
* 3b → low latency mode on(Maximum Pre-Rendered Frames 1) (with high stable fps well over max hz)
* 4a → ultra low latency mode(ULLM) with fps cap (stable frame times/highest fps stable lows you can get from your pc)
* 4b → low latency mode on(Maximum Pre-Rendered Frames 1) with fps cap (stable frame times/highest fps stable lows you can get from your pc)
* 4c → gsync/freesync with or without fps cap (gsync range) (recommended for most)
* 5 → gsync/freesync with fps cap for LFC(Low Framerate Compensation) (60 to 120 ect)
#
* gsync helps if a games fps is unstable and fluctuate (because what even is optimization anymore 60fps is slow motion, 111fps or 9ms should be the standard lowest 0% lows at least)
* latency is: Input → Game logic → GPU → Display → Your eyes
* blur busters recommend force on vsync in NvCpl so when sync goes below or above monitor supported gsync hz it will still only show synced frames (test this may help LFC/VRR fluctuation i dont recommend)
* best monitors (IMO): Pulsar ≥ Nebula ELMB ≥ DyAc > ULMB2
* VA panel latency sucks in darker transition response don't game on one
#
* find stable frame times:
* find your lowest fluctuation fps(or 1% lows) during high intensity multiplayer or heavy rpg game ect and set fps cap there or just rely on gsync
* dont go lower than 130 fps cap with framegens or you will start to notice it (some might be fine with that)
#
* Fullscreen Exclusive(FSE) bypasses dwm for lowest latency/best performance, but alt tabbing is slow/flickery, force it by checking disable fullscreen optimizations in .exe or just setting game to fullscreen if supported
* your goal should be to have no more than 9ms latency in your frame times
* games without reflex will need LLM ultra to work properly with sync modes (rarely ultra can cause stutter/lag on some API)
* if you are not using syncs/LLM ultra/reflex then use -2 fps frame cap of max hz and LLM on(Maximum Pre-Rendered Frames 1) or LLM off and Maximum Pre-Rendered Frames 1 or more set in nvidiaProfileInspector
---
---
---
## 🟩 nvidia Profile Inspector/DLSS:
* nvidiaProfileInspector (as admin) (click magnifying glass for more options)
* search for game or edit global or add game and edit
#
* what i currently use in _GLOBAL_DRIVER_PROFILE (Base Profile)
* Manually update DLSS (all .dll files in games)
* mixing Preset K(DLSS) with Preset C(DLSS-FG) can cause crashes i found on DLSS v310.9.16.0 (carefull mixing things)
* DLSS - Forced Preset Letter > n/a
* DLSS-FG - Forced Preset Letter > Preset C or B
* DLSS-RR - Forced Preset Letter > Preset F (if v310.7.129+ or using)
* rBAR - Enable > Enabled (rebar can cause games to stutter/lag randomly/crash and run slow so test per-game)
* Apply changes
#
* DLSS/RR/FG preset info:
* DLSS 4.5 (transformer gen1.5/gen2): K(default)>M(made for performance mode)>L(made for ultra performance mode)
* DLSS 4.5 (note): M>L is supported in all modes but remember what they were made for realistically upscaling to 4k
* DLSS 4.0 (transformer gen1): K(default)
* DLSS 3.5 (transformer gen0): E(default)>J>D
* DLSS 3.5 (CNN): C(default)>B>A
* Ray Reconstruction (gen1/gen2): F(4.5 transformer/v310.7.129+)>E(default/transformer)>D(transformer) C>B>A(CNN)
* Frame Generation (transformer gen1.5/gen2): C(for performance)>B(UI quality)>A(default)
#
* update your DLSS files manualy from [streamline-sdk-v#.#.#\bin\x64](https://github.com/NVIDIA-RTX/Streamline/releases) (devs dont do it and idk what nvidia is doing)
* [NVIDIA/DLSS/releases](https://github.com/NVIDIA/DLSS/releases)
* you can use dev DLSS dll files from github (CTRL+ALT+] changes preset) (CTRL+ALT+Y on/off autoexposure) real time testing
#
* to see what preset you are using type this on/off command in cmd.exe (press <kbd>⊞ Win+R</kbd> type "cmd")
* on*
* reg add "HKLM\SOFTWARE\NVIDIA Corporation\Global\NGXCore" /v "ShowDlssIndicator" /t REG_DWORD /d 1024 /f
* off*
* reg add "HKLM\SOFTWARE\NVIDIA Corporation\Global\NGXCore" /v "ShowDlssIndicator" /t REG_DWORD /d 0 /f
#
* other settings:
* Texture Filtering - LOD Bias set what you want (Negative LOD bias needs to be set to Allow) (for testing)
* CUDA - Force P2 State off or on (test per-game)
* Smooth Motion - test if you cant use FG or OptiScaler, smooth motion adds lots of latency so never use it
---
---
---
## 🟩 Proper HDR calibration info:
* install Windows HDR Calibration app, turn monitor in HDR mode, enable HDR in windows
* Minimum luminance: ~0 nits OLED, ~0.001/0.02 nits MiniLED set to 0 (HDR10 cant encode literal zero)
* Maximum luminance (MaxCLL): find yours on RTINGS(Sustained 10% Window) or somewhere on the internet
* Maximum full frame luminance (MaxFALL): find yours on RTINGS(Sustained 100% Window) or somewhere on the internet
* color saturation: set to 0%(most accurate) 50% or 100% or a little if you just want more saturation (make a few profiles)
#
* MaxCLL = brightest pixel (single brightest pixel in the entire content in nits) 
* MaxFALL = brightest average frame (brightest average frame in the entire content in nits)
* MaxCLL/MaxFALL dont change the panels physical brightness, they guide tone mapping
* Incorrectly low values = conservative metadata → flatter bright scenes, earlier highlight clipping (not good)
#
* Paper white (reference UI/mid‑tone brightness): ~400 nits default; ~200–250 nits in bright rooms, ~100–150 nits in dark rooms usually recommended
* Paper white = a creative/mastering choice for HDR mid‑tones
#
* On Windows, the "SDR content brightness slider" controls how "SDR white maps into HDR mode" its relative to your displays peak brightness, not a fixed nit value*
* SDR white mapping = a Windows system setting that decides how legacy SDR content is displayed inside HDR mode
* This setting doesnt change MaxCLL/MaxFALL (content metadata), but it affects how comfortable SDR looks alongside HDR highlights
* Reference HDR1000 → ~75/80% for ~400/600 nits → 100% for ~700/800 nits (SDR white mapping) (approx.)
* Reference HDR1700/2000 → ~50/75% for ~400/600 nits → ~75/80% for ~600/800 nits → 100% for ~1000/1200 nits (SDR white mapping) (approx.)
#
* movies/shows: MaxCLL/MaxFALL = static metadata values from mastering data (conservative, fixed for entire title)
* games: HDR tone mapping is variable/dynamic, not bound to static MaxCLL/MaxFALL the values can shift in real time
* games can override max nits
* higher UI values can fix tonemapping in complex UI elements like maps in games (450+ nits values)
* HDR is about contrast and color space
#
* HDR doesn't add latency on proper HDR monitors (if it does its tiny)
* use Video > Adjust video image settings > RTX video enhancement > super resolution/high dynamic range to enhance content
* put ICC Profiles in here press <kbd>⊞ Win+R</kbd> type %SystemDrive%Windows/System32/spool/drivers/color
* find manufactures icc profile they are for SDR or just use windows default
* I may use [srgb_to_gamma2p2_sdr.icm](https://github.com/dylanraga/win11hdr-srgb-to-gamma2.2-icm) (quick gamma lower for all windows and games threw magic that microsoft has never changed since 1996)
* cables, make sure you have proper cables
* ABL (Automatic Brightness Limiter) is a thing
---
---
---
## 🟩 audio:
* set to 32 bit (avoids truncation/dither/conversion step) 24khz is fine, and 48kHz or match kHz of the content you are listening to
* bits is dynamic range to noise floor and sample rate is time points of a wave signal (Bits = vertical resolution, Sample rate = horizontal resolution)
* buffer size is latency and CPU stability for monitoring (lower it) mixing (raise it)
* Exclusive Mode: always use exclusive mode on DAC/AMP/SOUNDCARD (unless you have problems with capture cards or something)
* Exclusive Mode: Uncheck on microphone multitasking (OBS/Discord/games/etc) unless you are studio recording and need less latency ect.
* Exclusive Mode: again check for audiophile music listening or studio recording (bit‑perfect/lowest latency)
* Exclusive Mode: think of it as switching modes: streaming mode (shared) vs listening mode (exclusive)
* keep all audio windows/games at 100% until the last stage (DAC/AMP/soundcard software) for audiophile/bit perfect sound
* audio path: Audio decoding → Resampling (Windows) → DAC (Hardware) → Your ears
* virtual surround sound can make games/movies/shows sound good but it almost always makes voices and music sound worse
* stereo is what you want to use unless your system and the content supports real surround sound
#
* EQ audio(10band):
* a 10band EQ is like painting with a roller when you need a fine brush (20bands make the most sense) so dont use this really
* (31Hz/62Hz/125Hz/250Hz/500Hz/1kHz/2kHz/4kHz/8kHz/16kHz) (0/-1/-1/+1/-1/+1/0/+1/-1/-1) clean listening higher or lower volumes
* (31Hz/62Hz/125Hz/250Hz/500Hz/1kHz/2kHz/4kHz/8kHz/16kHz) (0/0/+1/0/-1/+1/0/0/+1/+1) more color lower/medium volumes
* for more bass/treble raise 62Hz/4kHz might need to raise higher freqs when you do for brightness (again 10bands kinda sucks)
#
* EQ voice: set your format to 1 channel*(or mono cable) and 24bit/48kHz(or hi-res)
* everyone has a different sound freq and women might need a bit different eq
* use Equalizer APO or something (Equalizer APO needs Signal Enhancements(enable audio enhancements) to function)
* best universal from flat response eq: (i use VSTPlugins\ReaPlugs\reaeq-standalone.dll)
* 1(change to Band)  125.0/ 2.5/0.70 (Hz/dB/oct)
* 2(band)            500.0/-2.5/0.70 (Hz/dB/oct)
* 3(band)           3000.0/ 1.0/0.70 (Hz/dB/oct)
* 4(change to Band) 7000.0/ 3.5/0.70 (Hz/dB/oct)
#
* [RNNoise](https://github.com/werman/noise-suppression-for-voice) for noise cancellation settings: vad threshold 0.95 / grace period 50 / retroactive 0 (this can remove whispering/whisling and adds a little latency)
* press <kbd>⊞ Win+R</kbd> type "mmsys.cpl" disable* Signal Enhancements (bass boost/virtual surround/room correction/loudness equalization/speaker fill/noise suppression/echo cancellation/automatic gain control/ect)
* disable all other audio devices  press <kbd>⊞ Win+R</kbd> type "mmsys.cpl"
---
---
---
## 🟩 HWiNFO64:
* make HWiNFO stuff folder
* grab hwi_VERSION.zip portable
* drop HWiNFO64.exe in a folder
* select sensors-only then click settings
* general/UI: uncheck all but remember preferences
* safety: uncheck all and check disable drive scan
* click ok and start
* click cog/general: uncheck all but row shading on left
* change font: Segoe UI/BLACK/28
* i use these in this order (disable everything then add these in Layout tab)
* shrink window by removing rightmost table (arrows pointing on bottom of program)
* GPU Temperature
* CPU Package (temp)
* GPU D3D Usage (3D): utilization(GPU 3D rendering pipeline) more important for gaming performance information
* Max CPU/Thread Usage
* GPU Memory Allocated
* Physical Memory Used
* GPU Core Load: (general workloads/activity/busy) not just 3D rendering but other rendering/streaming/accelerated tasks/compute/decoding/encoding/simulations/AI/machine learning etc
#
* not using:
* Framerate (Presented) (need PresentMon Support, anticheats don't like it)
---
---
---
## 🟩 Afterburner/RTSS:
* afterburner just needs enable hardware control and monitoring (general tab) for fan enable user defined software automatic fan control (fan tab)
* set fan curve (high curves the gpu wont underclock when idle with newer cards)
* for modern GPU's turning down power limit to 80/90% can lower heat/power output and not lose much fps
* afterburner needs enable low-level IO driver (general tab) to monitor cpu temps
* hardware polling period 2000ms (monitoring tab)
* for fps to show in rts click show OSD/show own statistics for Afterburner check Framerate/show OSD (monitoring tab)
* start with windows (general tab)
* apply overclocking at system startup (if overclocking)
* rtss needs enable 64-bit applications support service (general tab)
* disable plugins (plugins tab)
* framerate averaging interval 2000ms
#
* afterburner general uncheck synchronize settings for similar graphics processors
* afterburner profiles > profile contents > check both boxes
#
* general > uncheck/check rtss Inject NVIDIA Reflex latency markers
* can measure end-to-end latency more accurately
* you can break down where latency is introduced (CPU, GPU, or display)
* markers only appear if the game itself supports Reflex and exposes those hooks
#
* rtss > setup > enable framerate limiter > choose (if using)
* rtss > set fraterate limit
---
---
---
## 🟩 mouse/keyboard:
* dpi should be 1000/1300/1600 for lowest latency (1000 recommended)
* hz should be 1000 or 2000hz (higher will raise cpu % usage and 8000hz should be fine for a keyboard all you need for these is USB 2.0)
* sensitivity, i use 1:1 7in 1080° turn for freelook/reflex sights and 9in 90° for anything 4x+ scopes (for 3rd person RPG games 4in 1080° for freelook feels good)
* keep your sensitivity the same so you dont suck, find that perfect 1:1 sens for competitive
#
* best rapid trigger settings all keys (0.6mm actuation is pretty much a mouse click)
* actuation point(0.6mm) continuous rapid trigger(0.2mm sensitivity) 1000hz/8000hz (competitive games faster)
* actuation point(0.6mm) traditional rapid trigger(0.6mm sensitivity) 1000hz/8000hz (momentum/physics heavier movement games faster)
* actuation point(0.8mm) continuous rapid trigger(0.2mm sensitivity) 1000hz/8000hz (competitive games fast)
* actuation point(0.8mm) traditional rapid trigger(0.8mm sensitivity) 1000hz/8000hz (momentum/physics heavier movement games fast)
---
---
---
## 🟩 MPO Multi-Plane Overlay:
* on can help cpu bound ect, off can fix display problems ect, can you even disable it? idk
* test press <kbd>⊞ Win+R</kbd> type "dxdiag" save all information... and search for "MPO MaxPlanes"
* MPO on*
* reg delete "HKLM\SOFTWARE\Microsoft\Windows\Dwm" /v "OverlayTestMode" /f
* MPO off*
* reg add "HKLM\SOFTWARE\Microsoft\Windows\Dwm" /v "OverlayTestMode" /t REG_DWORD /d 5 /f
---
---
---
## 🟩 UUP dump:
* something to look into if you are making windows iso
* [UUP dump](https://uupdump.net/)
---
---
---
## 🟩 Microsoft Program Install Uninstall Tool:
* if things wont uninstall use this
* [Download troubleshooter](https://support.microsoft.com/en-us/topic/fix-problems-that-block-programs-from-being-installed-or-removed-cca7d1b6-65a9-3d98-426b-e9f927e1eb4d)
---
---
---
## 🟩 Windows Game Mode:
* Settings > Gaming > Game Mode > On/Off
* reg add "HKCU\SOFTWARE\Microsoft\GameBar" /v "AllowAutoGameMode" /t REG_DWORD /d 1 /f
* reg add "HKCU\SOFTWARE\Microsoft\GameBar" /v "AutoGameModeEnabled" /t REG_DWORD /d 1 /f
---
---
---
## 🟩 my Cleanup Windows 11 PowerShell Script:
* [Cleanup Windows 11 PowerShell Script](https://github.com/smo0ths/Cleanup-Windows-11-PowerShell-Script)
---
---
---
## 🟩 after updating windows cleanup:
* Use /ResetBase only if you're sure you won’t need to uninstall updates and want to reclaim maximum space
* press <kbd>⊞ Win+R</kbd> type "cmd" then type "Dism.exe /online /Cleanup-Image /StartComponentCleanup /ResetBase"
* or
* Use /StartComponentCleanup for regular maintenance
* press <kbd>⊞ Win+R</kbd> type "cmd" then type "Dism.exe /online /Cleanup-Image /StartComponentCleanup"
---
---
---
## 🟩 you think your windows is currupt:
* press <kbd>⊞ Win+R</kbd> type "cmd" then type "sfc /scannow"
* then
* press <kbd>⊞ Win+R</kbd> type "cmd" then type "DISM /Online /Cleanup-Image /RestoreHealth"
---
---
---
## 🟩 FPS cap:
* for VRR (variable refresh rate) or LFC (Low Framerate Compensation) and/or keeping thermals/utilization down
#
* framerate limiter types (lowest latency from written):
* game engine(native reflex): latency=lowest, slight fps drop possible, always preferred when reflex sdk is integrated, lowest latency with proper pipeline control
* async: latency=near‑lowest, frame pacing can look uneven, universal fallback when reflex isn’t available
* nvidia reflex (rtss): latency=near‑lowest(similar to ullm), frame pacing can look uneven, external substitute for reflex in games that don’t support it, forces near‑zero buffer
* front edge sync: latency=moderate, balanced pacing, non‑reflex games where you want steadier frame pacing without huge latency penalties
* nvidia driver limiter: latency=higher(adds buffer), stable pacing, only use if the game has no limiter at all, otherwise avoid due to added latency
* back edge sync: latency=highest, best pacing, single‑player or cinematic experiences where smoothness matters more than responsiveness
#
* Reflex(0)/1 fps buffer caps are lowest latency (some limiters can add frame buffers adding latency)
* best practice -2fps under refresh rate (on static refresh rate)
* freesync/gsync might need -10 or -5 fps lower than max hz to function correctly based on the fps limiter and panel tech used
* AI frame gens can be capped (reflex limiter or others) to lower utilizations, smooth motion seems to like no cap (maybe fixed in newer driver)
---
---
---
## 🟩 Integer scaling (NvCpl/Adjust desktop size and position):
* massive performance gains can be had
* Integer scaling (must be GPU scaling/can't use with DSC)
---
---
---
## 🟩 ReBAR:
* Enable rebar in your bios (check 🟩 bios for more info)
#
* rBAR in nvidiaProfileInspector:
* rBAR - Enable > Enabled (rebar can cause games to stutter/lag randomly/crash and run slow so test per-game)
---
---
---
## 🟩 check nvidia driver security fixes:
* [Security Bulletins](https://www.nvidia.com/en-us/security/)
---
---
---
## 🟩 Custom resolutions:
* Change resolution > Customize... (might have to lower a DP1.4 to DP1.2 and/or turn off DSC(Display Stream Compression) to get the button to work)
* Add resolutions 3328x1872 (3.25K) is mint for people who cant yet push 4k
---
---
---
## 🟩 Automatically manage color/automatic color management (ACM) (ACM is SDR only)
* System > Display > Color management > Automatically manage color for apps > off
* Only used in SDR, ACM reads the EDID and tries to clamp to sRGB if your monitor has a wide gamut
* If your monitor does not have wide gamut or is clamped to sRGB this will only make colors even less accurate (desaturate colors)
* ACM will turn itself back on when changing output color depth in NvCpl (destroying colors as it does)
* Also right click > properties > compatibility > use legacy display ICC colour management > on a programs .exe (bypasses ACM and is SDR only)
---
---
---
## 🟩 monitors:
* ideal distance your eyes should be for 4k 27inch monitor (min 16.8inch/max 20.4inch) and pointing at 33.3% below the top of your monitor flat
* only ever use your monitor to change sharpness disable it everywhere else (unless its dlss then default is prob intentional for PQ without monitor sharpness or any PQ accurate filter in game engines who knows)
* make sure max brightness is on, anything that dims your screen is set off, OLED users research what your settings do, then adjust brightness
* DSC(Display Stream Compression) does add latency but its said to be small but who tested it? is everyone using the same DSC? who knows...
* OLED = perfect blacks, but brightness + burn‑in concerns
* Mini LED = brightness champ, but local dimming zones matter
* Micro LED = best? (the words will be a marketing scam for awhile and who knows if the tech will be called the same when its good)
---
---
---
## 🟩 OBS:
* settings > stream > ignore stream serv setting recommendations
* output > rescale output disabled > constant bitrate > 6000/7500kbps > keyframe 2s > P5 > HQ > uncheck both > 2 b-frames
* output > audio > 256kbps or 320kbps
* audio > 48kHz
* video > output 1664x936 > area(~4k base)/lanczos(~2k base) > 60fps
* advanced > sRGB > limited > enable browser source hardware acceleration (check if GPU is better uncheck if CPU is better or test it)
#
* 🔴 Re-add your browser(browser sources) after updates and often to fix old rendering bugs/memory leaks/Trigger optimized versions of embedded web content/reset any lingering settings or permissions that raise 3D gpu usage and lower performance
* paste browser(browser sources) as reference in other scenes
* set game capture RGB10A2 Color Space set to Rec. 2100 (PQ) when you are playing in HDR so your stream can see the game tone‑mapped to SDR (remember* to turn it back to sRGB* when playing in SDR)
* set your display captures for desktop checkbox to Force SDR for if you are ever in HDR for viewers
* turn off Docks > Audio Mixer because it cost you 2fps in every game
* -5dB on obs desktop audio can help keep your sound balanced
* two pass (quarter res) can help quality a little if you want to test
#
* clear/delete obs cookies and cache:
* %AppData%\obs-studio\plugin_config\obs-browser\obs_profile_cookies
* %AppData%\obs-studio\plugin_config\obs-browser\Cache
#
* clear obs shader-cache:
* %ProgramData%\obs-studio\shader-cache
#
* add obs as a profile for nvidia (to check if it has weird settings)
* run obs as admin (for gamecapture to work)
* stream > destination > server > choose closest to you
* uncheck all but one audio track obs (in Advanced Audio Properties > Tracks) this is for editing audio tracks out
* CoreAudio AAC encoder not worth it unless streaming audio 128/160/192 flat out (unless FFmpeg AAC encoder is the best now idk)
---
---
---
## 🟩 Interrupt Affinity Policy Tool and Msi Utility v3:
* these are tools to see Interrupt Affinity and interrupt priority and they edit the registry so there's a manual way
* all i know is drives set interrupt priority to high and advanced policies to IrqPolicySpreadMessagesAcrossAllProcessors and internet adapters/pci/usb host controllers are defaulted
* only tweak i can see helping latency is interrupt priorites to high for a sound card on one host controller or maybe anything, as long as you dont have too much on high interrupt prioirity
* if there is data on any actual differences let me know
---
---
---
## 🟩 page files ect:
* check automatically manage paging file size for all drives (Helps prevent bottlenecks)
* Multiple page files are processed parallelly to split IO operations, which noticeably increases the performance.
* click on all drives and uncheck in general compress/allow files to have contents indexed
* use [MonitorIO](https://github.com/smo0ths/MonitorIO) i made if you want to see IO in realtime
---
---
---
## 🟩 Certificates stuff:
* go to Personal > Certificates and remove anything suspect (be careful)
* browsers can auto trust these (uncheck allow firefox to auto trust thrid-party root certs if you want in privacy & security)
* press <kbd>⊞ Win+R</kbd> type "certmgr.msc"
---
---
---
## 🟩 random windows stuff:
* delete random credentials (virtualapp/didlogical is for windows sign in stuff dont remove it)
* press <kbd>⊞ Win+R</kbd> type "control.exe keymgr.dll"
* add/remove accounts
* press <kbd>⊞ Win+R</kbd> type "ms-settings:emailandaccounts"
#
* check info on windows updates: [bleepingcomputer](https://www.bleepingcomputer.com/news/microsoft)
---
---
---
## 🟩 power stuff (Power Options):
* press <kbd>⊞ Win+R</kbd> type "cmd" then type "powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61" unlocks ultimate Performance
* find GUID "powercfg /list"
* set power scheme "powercfg /setactive *Power Scheme GUID*"
#
* list of commands in order:
* Hard disk never
* slide show paused
* wireless adapter settings maximum performance
* sleep never
* allow wake timers disable
* usb settings disable 
* pci express power management off
* processor power minimum state 100%
* processor power maximum state 100%
* display turn off never
#
* commands:
* powercfg -setdcvalueindex SCHEME_CURRENT SUB_DISK DISKIDLE 0
* powercfg -setdcvalueindex SCHEME_CURRENT 0d7dbae2-4294-402a-ba8e-26777e8488cd 309dce9b-bef4-4119-9921-a851fb12f0f4 1
* powercfg -setdcvalueindex SCHEME_CURRENT 19cbb8fa-5279-450e-9fac-8a3d5fedd0c1 12bbebe6-58d6-4636-95bb-3217ef867c1a 0
* powercfg -setdcvalueindex SCHEME_CURRENT SUB_SLEEP STANDBYIDLE 0
* powercfg -setdcvalueindex SCHEME_CURRENT SUB_SLEEP HIBERNATEIDLE 0
* powercfg -setdcvalueindex SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0
* powercfg -setdcvalueindex SCHEME_CURRENT SUB_PCIEXPRESS ASPM 0
* powercfg -setdcvalueindex SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMIN 100
* powercfg -setdcvalueindex SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMAX 100
* powercfg -setdcvalueindex SCHEME_CURRENT SUB_VIDEO VIDEOIDLE 0
#
* or press <kbd>⊞ Win+R</kbd> type "powercfg.cpl" > check ultimate performance and do settings in there
* debug or start over press <kbd>⊞ Win+R</kbd> type "powercfg -restoredefaultschemes"
* check all "powercfg /query"
* for Power Mode Plugged-in (AC): use -setdcvalueindex
* for Power Mode Battery (DC): use -setacvalueindex and make your own for battery savings obviously
---
---
---
## 🟩 device manager:
* press <kbd>⊞ Win+R</kbd> type "devmgmt.msc"
* disable/fix stuff
* check device events for bugs
#
* what i do
* universal serial bus controllers click on in power management uncheck allow to turn off to save power
* same with network adapters/human interface devices
#
* disable intel management engine interface
* disable high definition audio controller (if not using)
* disable microsoft hyper-v virtualization driver
* disable intel xeon gaussian mixture model
* disable remote desktop device redirector bus
* disable software components/generic software component
* disable microsoft gs wavetable synth
* disable microsoft radio device enumeration bus
* disable microsoft kernel debug network adapter
* disable microsoft rras root enumerator
---
---
---
## 🟩 task scheduler:
* disable things you dont want
* press <kbd>⊞ Win+R</kbd> type "taskschd.msc"
---
---
---
## 🟩 windows performance options:
* press <kbd>⊞ Win+R</kbd> type "SystemPropertiesPerformance"
* click custom check only show window contents while dragging and smooth edges of screen fonts (or do whatever)
---
---
---
## 🟩 Reliability Monitor check:
* press <kbd>⊞ Win+R</kbd> type "cmd" then type "perfmon /rel"
* Control Panel\System and Security\Security and Maintenance\Reliability Monitor
---
---
---
## 🟩 Windows Features (optionalfeatures):
* press <kbd>⊞ Win+R</kbd> type "optionalfeatures" (in appwiz.cpl)
* only things needed for gaming pc is
* .NET Framework 3.5 (includes .NET 2.0 and 3.0) (no sub checkboxes needed)
* .NET Framework 4.8 Advanced Services (no sub checkboxes needed)
* Also press <kbd>⊞ Win+R</kbd> type "ms-settings:optionalfeatures" (in SystemSettings.exe)
* click view features and remove stuff you dont use
---
---
---
## 🟩 game deals:
* buy from offical main launchers
* use [gg.deals/deals](https://gg.deals/deals/?platform=1&sort=date&store=4,5,6,22,38,57,1169&tag=-117,-79,-25&type=1,2)
---
---
---
## 🟩 High Precision event timer/Time Stamp Counter:
* HPET should be off, press <kbd>⊞ Win+R</kbd> type "cmd" then type "bcdedit /enum" useplatformclock should not be there win11 uses invariant TSC type "bcdedit /deletevalue useplatformclock" to delete
---
---
---
## 🟩 Message Signaled Interrupts:
* Enable Message Signaled Interrupts with programs like NVCleanstall
* default 40 series cards drivers enable MSIs on default
#
* Enable manually with registry editor
* Open Device Manager > right click on GPU > Properties > Events (tab) > Device id
* &&&_&&&&&&&&_&&&&&&&&&&&_&&&&&&&&&&&&_&&\&&&&&&&&&&&&&&&&& (looks like this)
* replace with your GPU device ID
* reg add "HKLM\SYSTEM\CurrentControlSet\Enum\PCI\&&&_&&&&&&&&_&&&&&&&&&&&_&&&&&&&&&&&&_&&\&&&&&&&&&&&&&&&&&\Device Parameters\Interrupt Management\MessageSignaledInterruptProperties" /v "MSISupported" /t REG_DWORD /d 1 /f
* reboot
---
---
---
## 🟩 bios:
* update your bios
* set your fans (you can max them out if if they are not loud, 3 pins fans are DC)
* overclock: Prime95 (p95v3019b20.win64 or >) Small FFTs(default) Self-test 48K passed! (takes few minutes/clocks should not fluctuate/check Core Thermal Throttling) is the unrealistic* stable standard imo
* make sure drives/pci devices are not sharing lanes (causes instability) check your bios manual(RTFM)
* you can unplug and hold down power button for 15 to 30 seconds to discharge residual electricity
#
* Enable Above 4G memory/Crypto Currency mining/MMIO BIOS assignment (if you have more than 4gb of vram)
* Above Above 4G memory/Crypto Currency mining/MMIO BIOS assignment lets the system map all of your GPUs VRAM/PCIe resources above the 4GB address limit, preventing conflicts and ensuring full stability/compatibility
#
* turn rebar off if/when microsoft or nvidia break it
* ReBAR needs CSM off/UEFI on/Above 4G memory/Crypto Currency mining/MMIO BIOS assignment
---
---
---
## 🟩 delete stuff not using or is security vulnerability:
* don't delete things that microsoft regularly updates that may have Common Vulnerabilities and Exposures (CVE)
* press <kbd>⊞ Win+R</kbd> type "cmd" then type "%windir%\system32\drivers"
* get list: 
* press <kbd>⊞ Win+R</kbd> type "cmd" then type "dir C:\Windows\System32\drivers\*.sys /b"
---
---
---
## 🟩 Event Viewer (check if you are having weird problems):
* press <kbd>⊞ Win+R</kbd> type "eventvwr /c:System"
---
---
---
## 🟩 find dlss versions for every game on your C:\ drive
```python
$FormatEnumerationLimit = -1
Get-ChildItem -Path "C:\" -Filter "nvngx*.dll" -Recurse -ErrorAction SilentlyContinue |
ForEach-Object {
    $ver = (Get-Item $_.FullName).VersionInfo.FileVersion -replace ',', '.'
    [PSCustomObject]@{
        FullName      = $_.FullName
        VersionNumber = $ver
    }
} | Format-Table -AutoSize
```
---
---
---
## 🟩 what upscaling to use for DLSS/TAAU/TSR/CAS/FSR/XESS/PSSR/NIS/IS
* 2560x1440 use 58%,67%,70%,77% for performance
* 3328x1872 use 50%,58%,67%,70%,77% for performance
* 3840x2160 use 33%,50%,58%,67%,70%,77% for performance
---
---
---
## 🟩 NVIDIA App/FrameView App:
* NVIDIA App (Alt+Z)
* uses ~256mb of vram when open on home screen, 100mb vram in graphics, little more ram few more exes
* requires "nvcontainer.exe" and/or "NVIDIA app.exe" internet telemetry to work, then you can block it (restart app for it to work)
* run Autoruns and uncheck \NVIDIA app SelfUpdate_{}
* run Autoruns and uncheck nvvad_WaveExtensible (nvvad64v.sys,NVIDIA Virtual Audio Device)
#
* FrameView App for overlay (uses modified PresentMon)
* NVIDIA Overlay.exe(s) run at higher priority
* FvSvc (nvfvsdksvc_x64.exe,FrameViewSDK) allows statistics overlay
#
* you can also just install FrameView App by itself its lightweight
---
---
---
## 🟩 other random ect stuff things
* same drive for windows/cache/games/ect i've found to be better
* RamDisk is still a thing that could be utilized
* m.2's have drivers
* update Chipset Device Software drivers [intel Chipset INF Utility](https://www.intel.com/content/www/us/en/download/19347/chipset-inf-utility.html)
* never use cables that didn't come with your PSU, if you do check pin layout thoroughly, this can kill things don't ask me why i know rip SSD
