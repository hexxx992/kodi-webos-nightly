# Kodi webOS Nightly Changelog

## Kodi 23.0-ALPHA1 — 20261229-6952b9a0

**Homebrew Version:** `23.26.363`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-29 11:27:43 PST`

**Commits:** 133

### All Commits

- [`f309084c`](https://github.com/xbmc/xbmc/commit/f309084c0a4771c5eed5dc6dfa1fc894c092a7ce) [VAAPI] FFmpegPostproc: don't use the SSE4.1 copy on CPUs without SSE4.1
- [`a558d40f`](https://github.com/xbmc/xbmc/commit/a558d40fa57c73bf3b53fa58bd667a29a90b9ec9) [guilib] Guard the art of list items against concurrent access
- [`4c67e30f`](https://github.com/xbmc/xbmc/commit/4c67e30f26d15b4079bad450c8e30c43639e7c9a) [FileItem] Guard the info tags against concurrent access
- [`1133afa7`](https://github.com/xbmc/xbmc/commit/1133afa79cd4bd88423944b83468a42211a9b47f) [tvos] Register the supplemental VP9 decoder for VideoToolbox
- [`83b51d9c`](https://github.com/xbmc/xbmc/commit/83b51d9c7a9d2f2eee9f532d6c624481e45bf0b1) [tvos] Keep high-bit-depth VP9 on the software decoder
- [`1b82fb56`](https://github.com/xbmc/xbmc/commit/1b82fb56e14eec580381750e6f5ea5575795b1bb) [tvos] Document VideoToolbox decoder setup
- [`b5b2e88f`](https://github.com/xbmc/xbmc/commit/b5b2e88f0e3edd24aaed65c9ad2e4c1c6c9a4eec) [tvos] Check VP9 pixel format component count
- [`156ed3e8`](https://github.com/xbmc/xbmc/commit/156ed3e8f9b745cb1864754823a345583fb25775) windowing/gbm: finish the video plane teardown before single plane mode
- [`a7d8609c`](https://github.com/xbmc/xbmc/commit/a7d8609cb8e23ecc285602ea48e93ed1a12ac021) [cec] stop libCEC configuration callbacks overwriting user settings
- [`79349752`](https://github.com/xbmc/xbmc/commit/793497528b66263bf689713def38393178174acb) [VideoPlayer] VAAPI: leave decoding to NVDEC for nvidia-vaapi-driver
- [`7e4a181d`](https://github.com/xbmc/xbmc/commit/7e4a181d7b96c7cf5b47fbbbbc4ea15268f0ab99) [video] Keep the year when archiving a video info tag
- [`09666379`](https://github.com/xbmc/xbmc/commit/096663796055f07274bae38ee4f034cf331d9308) VideoBufferDMA: handle a factory with no buffer object
- [`a710d696`](https://github.com/xbmc/xbmc/commit/a710d69617e3e3159f2d6c9d2cc767a32d465a9a) [Util] Exit the child when a command cannot be executed
- [`dc771126`](https://github.com/xbmc/xbmc/commit/dc7711263f119c28f45834b31be75fad2ce33bae) [GUILIB] CGUITexture: remove unnecessary copy of pointer
- [`f6de1e43`](https://github.com/xbmc/xbmc/commit/f6de1e43b41231b0011ca929f52cd748723ba472) [GUILIB] CPicture: fix wrong padding of image scaling buffers
- [`3e74625e`](https://github.com/xbmc/xbmc/commit/3e74625eb11af5ca104eb4a44ba11813ff5458dd) [Games] Let a game client say its savestate size can change
- [`29a57ff5`](https://github.com/xbmc/xbmc/commit/29a57ff53255c4f4f4101fec55597b7f53d6a63b) [GBM] Hold the video layer bridge from renderer construction
- [`b26564cb`](https://github.com/xbmc/xbmc/commit/b26564cb106d33f845077bbae3a71ae5a7cf6bb2) LibInputHandler: serialize suspend and resume with dispatch
- [`7ddbc549`](https://github.com/xbmc/xbmc/commit/7ddbc5494cedda96148d4e9c0a18e4264c2dfdac) LibInputKeyboard: serialize keymap changes with key processing
- [`9fb6bb20`](https://github.com/xbmc/xbmc/commit/9fb6bb20a1b16c6f554190f7c0480907d3f10520) [Windows] Bump msys to 2026-12-16
- [`151e4fd0`](https://github.com/xbmc/xbmc/commit/151e4fd0909288f2efad5afff59bd46db62e7cf6) [Windows] Download the msys base system in .zst format
- [`056e59e2`](https://github.com/xbmc/xbmc/commit/056e59e2e046f3ea0ccc038e44e4ce1143a8aa3e) [Windows] Check the integrity of the base msys file
- [`ca0686cd`](https://github.com/xbmc/xbmc/commit/ca0686cd986c75c8630a56c48739e398d05d2350) [Windows] Log script hash missing/mismatch
- [`8017bf70`](https://github.com/xbmc/xbmc/commit/8017bf709530e9e893fda05af660917187d87943) [guiinfo] Avoid copying a whole skin variable on every read
- [`36832bda`](https://github.com/xbmc/xbmc/commit/36832bda985de4caee17317d1cada5f586182005) [docs] Fix broken add-on guide link in README
- [`46f17894`](https://github.com/xbmc/xbmc/commit/46f17894a233b83211ecf5b615e2f2350428eeff) [TCPServer] Keep JSON string state across reads
- [`309b4801`](https://github.com/xbmc/xbmc/commit/309b4801fc3c137983f5e447c93349411b2e267b) [AudioEngine] ActiveAE: Convert GUI sounds again after every format change
- [`602e19f4`](https://github.com/xbmc/xbmc/commit/602e19f4272417f1c3553f7b173b2d970627dcbb) [video] Don't list a set as versions when they are flattened
- [`c355cffb`](https://github.com/xbmc/xbmc/commit/c355cffb073d3e2ba3447955fd8ebce86111d5e6) [video] Don't offer to refresh a movie's version from the file view
- [`d028f26f`](https://github.com/xbmc/xbmc/commit/d028f26f924736a5d4111d6575a592d299e232cc) [video] Don't offer to delete a file after removing a tag
- [`a713197c`](https://github.com/xbmc/xbmc/commit/a713197c3f862404fdaa46e1930b87b2dd252599) [VideoPlayer] Only take a picture early if the renderer can blend it
- [`69b5919c`](https://github.com/xbmc/xbmc/commit/69b5919ca25b16ca74a68f9bd5c353231781e635) [JSON-RPC] Document legacy video imdbnumber semantics
- [`589c8343`](https://github.com/xbmc/xbmc/commit/589c834368ec676735faf3339e28c0bee1e8211f) [video] Don't offer to delete a library item's file in an archive
- [`972e0e5d`](https://github.com/xbmc/xbmc/commit/972e0e5db8f8f0cc4f5d2f14892bd1da98a19e9c) [windows] Don't offer to delete or rename what is in an archive
- [`5000d303`](https://github.com/xbmc/xbmc/commit/5000d303dc338243ae2ece03fc23ceecef8625bf) [guilib] Lock m_section in CGUITextureManager::GetBundledTexturesFromPath
- [`4c676fd4`](https://github.com/xbmc/xbmc/commit/4c676fd4feeb0aac123c025e001ae8b94dfa8e07) [guilib] Free empty CTextureMap allocations in CGUITextureManager::Load
- [`d3d9d287`](https://github.com/xbmc/xbmc/commit/d3d9d2870ef904c1a600167887b8661e5ff38781) [guilib] Cache failed XBT bundle opens in CTextureBundleXBT
- [`2c57fd1b`](https://github.com/xbmc/xbmc/commit/2c57fd1b3e209e49e6cd80ff1cd6482adc8bc4af) [guilib] Avoid redundant normalization and map scans in texture lookup
- [`020b8676`](https://github.com/xbmc/xbmc/commit/020b86764932765b6a5524063a6361b1cda2d6ba) [filesystem][CCircularCache] Pass the full cache size to CreateFileMapping
- [`403810b9`](https://github.com/xbmc/xbmc/commit/403810b9f441ecb0e0ba212f750f81ef9ef78611) [video] Keep what was watched of a stack of discs when it's refreshed
- [`c27b4e10`](https://github.com/xbmc/xbmc/commit/c27b4e101f274a2112aa2d7fdfe869bb67b62405) [VideoPlayer] Report the matching impaired flag in OnPropertyChanged
- [`0cd4b50c`](https://github.com/xbmc/xbmc/commit/0cd4b50cd062b931a1fe85d0b3745fe3268b06e1) [VideoPlayer] Trim per-packet and per-frame work in VideoPlayer loops
- [`06531add`](https://github.com/xbmc/xbmc/commit/06531add691c377353ba7bd8d2482d22d233f285) [Android] List removable drives off the GUI thread
- [`ead510fb`](https://github.com/xbmc/xbmc/commit/ead510fb92eddc755dfc36052f496621a1afbb5e) [filesystem][test] Cover disk cache fallback and space event forwarding
- [`44c74f3d`](https://github.com/xbmc/xbmc/commit/44c74f3d55e0590548dfc7c16f1d58b76a8ead29) [Android] Clamp VC-1 start code copy in MediaCodec AddData
- [`d6d5a29d`](https://github.com/xbmc/xbmc/commit/d6d5a29db75ca98e087d12df095b0fdca6482703) [video] Preserve default flag and reset tracks in MakeVideoSettingsDefault
- [`7da2b44d`](https://github.com/xbmc/xbmc/commit/7da2b44d5d85a0df68dadc0112a4a3951026a8cc) EGLFence: don't reuse the KMS fence after destroying it
- [`3f4c38b8`](https://github.com/xbmc/xbmc/commit/3f4c38b8d973233dab243b107c672a31a5063fed) windowing/gbm: only make the GPU wait for a flip when it has to
- [`692f51e3`](https://github.com/xbmc/xbmc/commit/692f51e32b283259040234e3280f3d119416a034) VAAPI: flush pictures held back by the postproc when the decoder is drained
- [`f867c2a1`](https://github.com/xbmc/xbmc/commit/f867c2a15f279ca3043bc383e15c93c371ba528a) [Video][Bluray] Don't save the disc menu picked to play as the item's file
- [`c34b04a3`](https://github.com/xbmc/xbmc/commit/c34b04a31e1a01e1b6c2c7b69d64f814964500ce) [Video][Bluray] Read the details of a playlist played from the disc menu
- [`795d9972`](https://github.com/xbmc/xbmc/commit/795d9972fe6585b54b9f595baa019a2a43091572) [Video][Bluray] Offer the disc menu for "Choose playlist" and Play
- [`fc985e10`](https://github.com/xbmc/xbmc/commit/fc985e1051da80050bfa0a73c6ed60db9ce95d62) [JSON-RPC] Clarify legacy ID for non-library videos
- [`1fbf85de`](https://github.com/xbmc/xbmc/commit/1fbf85de0373a33d2d37417e4a90ea3e7c628896) [guilib] Reset m_maxFontHeight in CGUIFontTTF::ClearCharacterCache
- [`028d4ce4`](https://github.com/xbmc/xbmc/commit/028d4ce435eb26812f90db1bdb68a5ca9386ec79) [guilib] Reduce per-frame allocations in font shaping and textures
- [`89ac16a9`](https://github.com/xbmc/xbmc/commit/89ac16a9223b2a7f75dd35372d9e3f712947b506) [Android] Share SurfaceTexture and GL texture ownership in MediaCodec
- [`8f7f1d65`](https://github.com/xbmc/xbmc/commit/8f7f1d65a87257554ba5aa8b98e0581e9a0ce505) Merge pull request #31641 from cheeeee/filecache-mapping-tests
- [`2de959da`](https://github.com/xbmc/xbmc/commit/2de959da68bc1808719132c68cbb313c3ccdc23e) Merge pull request #31670 from cheeeee/perf-videoplayer-hotpath
- [`fd14772e`](https://github.com/xbmc/xbmc/commit/fd14772e40d959a97aa5f259b077808cde93d232) Merge pull request #31664 from cheeeee/perf-android-mediacodec-egl-vc1
- [`eedcc783`](https://github.com/xbmc/xbmc/commit/eedcc78364ab3786f890fce97fd7f35d39212be8) Merge pull request #31662 from cheeeee/fix-default-video-settings-flag
- [`3a465a52`](https://github.com/xbmc/xbmc/commit/3a465a524ac615cabd2349fe86e57c4d211fc97b) Merge pull request #31661 from cheeeee/fix-videoplayer-isimpaired-announce
- [`72175c20`](https://github.com/xbmc/xbmc/commit/72175c20155383aafdd24580eb5a0058c9a03fe7) Merge pull request #31622 from realcopacetic/skin-variable-copy
- [`1a17d472`](https://github.com/xbmc/xbmc/commit/1a17d472b4ff57758a3de66ed921982874f29c5b) [Docs] Fix typos in comments in cmake Find Modules
- [`e09b9b1f`](https://github.com/xbmc/xbmc/commit/e09b9b1f5799e09fec7252b668ce6c71fa38fc6f) [music] Add Go to album context menu action
- [`dc1885ed`](https://github.com/xbmc/xbmc/commit/dc1885edd02217045d19a3c4424e8487175fe598) Merge pull request #31639 from RivageByte/docs/clarify-legacy-imdbnumber-30325
- [`51c38357`](https://github.com/xbmc/xbmc/commit/51c38357c941f209ce70f309c7fc69f3ca6b9d2c) Merge pull request #31034 from dangowrt/util-command-exit
- [`510769d8`](https://github.com/xbmc/xbmc/commit/510769d85693cf69411a2db79f13c9da6e1949a0) Merge pull request #31322 from alephnot/pr/json-framing-string-state
- [`cebab64d`](https://github.com/xbmc/xbmc/commit/cebab64d85050908c3c2a1295d2af07d4752c938) Merge pull request #31406 from code-supply/gbm-renderer-adopt-video-bridge
- [`0e813e97`](https://github.com/xbmc/xbmc/commit/0e813e97f45d882cb07c8c66f6cd582593849d6c) Merge pull request #31441 from Snuffpig/fix/gles-early-frame
- [`b31cafa2`](https://github.com/xbmc/xbmc/commit/b31cafa2c9fb0b1d7a598263e04cfda611f3bf6d) Merge pull request #30895 from davidheitman/fix/cec-settings-overwritten-by-libcec
- [`4bc31b49`](https://github.com/xbmc/xbmc/commit/4bc31b496ae207a2e27160a0da2de75a2d15c30c) Merge pull request #30972 from neo1973/fix-gbm-d2p-teardown
- [`3035fba8`](https://github.com/xbmc/xbmc/commit/3035fba85c1582822f394da81bb89334b4c005d9) Merge pull request #29962 from dangowrt/fix/videobufferdma-null-bufferobject
- [`ee83fc0b`](https://github.com/xbmc/xbmc/commit/ee83fc0ba0a2ff5de31926a11bba781164383646) Merge pull request #31447 from Portisch/fix/libinput-suspend
- [`56c2610e`](https://github.com/xbmc/xbmc/commit/56c2610e51df778415e857c2b9fb0ba152c4e0c3) Merge pull request #31450 from Portisch/fix/libinput-keymap
- [`ec7f5571`](https://github.com/xbmc/xbmc/commit/ec7f557188ade4efb632c75e306aa01fe314de21) [NFS] Read again where a read in flight timed out.
- [`1bdecc88`](https://github.com/xbmc/xbmc/commit/1bdecc884af97c9e432e77ca6acd14b091f5a4b5) Merge pull request #31469 from CrystalP/bump-msys2-20261216
- [`def07d5d`](https://github.com/xbmc/xbmc/commit/def07d5d6b50ea0fbc77509fa7ba2b7cec0985c8) Merge pull request #30285 from sasha-spb-ru/guard-listitem-art-tags
- [`c5baa679`](https://github.com/xbmc/xbmc/commit/c5baa679fac174d822e5897cbd5fbdbfe2b71196) [NFS] Don't read ahead with a chunk size of 0.
- [`91b4d321`](https://github.com/xbmc/xbmc/commit/91b4d321afd6f727a5c2f9c2d664ca708f1f44a2) [NFS] Limit the wait for reads in flight.
- [`d72f60c8`](https://github.com/xbmc/xbmc/commit/d72f60c8b4bb689f56094c4668905f1509e6bf4d) [VideoPlayer][EDL] Don't miss cuts between two updates of the state
- [`6fd55cd2`](https://github.com/xbmc/xbmc/commit/6fd55cd27c772455d8082fba78090fedb381035e) [NFS] Open files again after a server restart over NFSv4.0
- [`b6938e47`](https://github.com/xbmc/xbmc/commit/b6938e4765a43ec1c87b620a564ab9b92689bf6f) [NFS] Replace a lost connection that is in constant use.
- [`bd195785`](https://github.com/xbmc/xbmc/commit/bd19578568ce53ca07557fef736b4dca2a95314a) [NFS] Correct two comments and include <utility>.
- [`6ffa518d`](https://github.com/xbmc/xbmc/commit/6ffa518d53e55481f17d1785704147d42283788c) Merge pull request #31715 from manana1234/docs/fix-addon-guide-link
- [`38dc7c30`](https://github.com/xbmc/xbmc/commit/38dc7c30fd567690b3005a662635d93383f487ca) Merge pull request #29738 from alexlancaster/go-to-album
- [`df980666`](https://github.com/xbmc/xbmc/commit/df980666d9ed669cec4fbe6692fa55c7f40e86e0) [GUI] Add Go to artist context menu action
- [`0c455a9c`](https://github.com/xbmc/xbmc/commit/0c455a9c65ae5f132f161603081ab1f5056cb81f) Merge pull request #31461 from kel-mo/nvdec-vaapi-step-aside
- [`34b741ff`](https://github.com/xbmc/xbmc/commit/34b741ff557c49e6be78004a8d7fffdfd10e40a3) [video] Give back the file of a movie that is added as a version
- [`79d981c6`](https://github.com/xbmc/xbmc/commit/79d981c62481e8a7719b27aabbba2c5c67742a93) Merge pull request #31592 from 78andyp/refresh-movie-version
- [`c446e909`](https://github.com/xbmc/xbmc/commit/c446e9097dcc7d367776ec7661f10a0c81c3fe1e) Merge pull request #31621 from 78andyp/delete-offer-only-possible
- [`ea31dccc`](https://github.com/xbmc/xbmc/commit/ea31dccc812ad78c2cf64c8b9276d667def92c12) [WASM] Fix seeks in streams without a duration on Samsung TVs
- [`0690fdf0`](https://github.com/xbmc/xbmc/commit/0690fdf069fe75d3300e58d259e81cbf2cee103a) [WASM] Fix freezes after a seek on Samsung TVs
- [`651d44a6`](https://github.com/xbmc/xbmc/commit/651d44a633a83e1a22000ba187bf9135fc99e01f) Merge pull request #31709 from 78andyp/nfs-expired-reads-in-flight
- [`95f4465f`](https://github.com/xbmc/xbmc/commit/95f4465ff32771c933479a6a10f921fe454c69f7) Merge pull request #31712 from 78andyp/nfs-stale-client
- [`dcbbfcd4`](https://github.com/xbmc/xbmc/commit/dcbbfcd4c7b9e97ef2fc9acf88b45d484885a0cc) [video] Don't offer to delete a file that other library items play from
- [`e371ddb4`](https://github.com/xbmc/xbmc/commit/e371ddb4ce2639b4284aca4aa54061dc43ba6817) [NFS] Always send a read after a skip.
- [`7d6ad6e6`](https://github.com/xbmc/xbmc/commit/7d6ad6e61ca614626f20786975fc480444d70775) [NFS] Don't keep a lost connection for reads that fail.
- [`4b233fdf`](https://github.com/xbmc/xbmc/commit/4b233fdfbf7d857f7bf784fd486c258bd6cadd3a) Merge pull request #29453 from alexlancaster/go-to-artist
- [`c87434df`](https://github.com/xbmc/xbmc/commit/c87434dffcc37b045767316fbc4737a971fba277) [Filesystem] Don't look for a disc on mapped network drives
- [`c2c1eb7c`](https://github.com/xbmc/xbmc/commit/c2c1eb7c630d36b2b9fa759446b7fe2a737e8048) [Windows] SMB: ask for a login when the guest login fails
- [`47b67c27`](https://github.com/xbmc/xbmc/commit/47b67c27a7bfcc874932df4899faa6f4b855fd5e) Merge pull request #31155 from kel-mo/savestate-size-per-save
- [`d867144d`](https://github.com/xbmc/xbmc/commit/d867144d729861b9811c35a1b28ae0a197cedb45) Update translation files
- [`9763b24c`](https://github.com/xbmc/xbmc/commit/9763b24cd9c3ca85dcaff72cd0174b14da0a8d53) [guilib] Use dedicated message for delayed plugin refresh
- [`9c66619b`](https://github.com/xbmc/xbmc/commit/9c66619b72e6c65c5257a7dd0325d1bb9930914f) [video] Close video database on early error return in ShowInfo
- [`ea601c84`](https://github.com/xbmc/xbmc/commit/ea601c840b0b749b8ce1096e78db5c4120eac10c) Merge pull request #31686 from weblate/weblate-kodi-add-ons-skins-skin-estuary
- [`96c16622`](https://github.com/xbmc/xbmc/commit/96c16622767cfcac76c002a0550991b768002b26) [NFS] Limit the keep alive and closing a file with libnfs 6.0 and later.
- [`53370b89`](https://github.com/xbmc/xbmc/commit/53370b894a7c2dfe52aa048a9a16b32b8a4de745) [NFS] Fit the reads in flight to what the server gives.
- [`d33ef40c`](https://github.com/xbmc/xbmc/commit/d33ef40c6371fed1cd6f8e74b52c22b8d3a53918) [NFS] Let the NFS tests take a server by its name.
- [`deaab08e`](https://github.com/xbmc/xbmc/commit/deaab08e8c0fd8f12dc589495750075845351d8f) Merge pull request #30853 from smp79/vaapi-dvd-menu
- [`7193df57`](https://github.com/xbmc/xbmc/commit/7193df571ea4bbbb9f18c2f0274077a860620ed0) Merge pull request #31333 from antonic901/guilib-texture-improvements
- [`d22b7a63`](https://github.com/xbmc/xbmc/commit/d22b7a63fe493bffeb62e3395483d34aea075f0b) Merge pull request #31673 from cheeeee/perf-guilib-font-texture-allocs
- [`3300ae83`](https://github.com/xbmc/xbmc/commit/3300ae839089cd6b5416aa1e1551aace54d3a955) Merge pull request #31695 from realcopacetic/claude/android-drives
- [`c8d05963`](https://github.com/xbmc/xbmc/commit/c8d0596334803856401880253cdc87446aa525c9) Merge pull request #31281 from cheeeee/guilib-texturemanager-xbt
- [`793fcc6e`](https://github.com/xbmc/xbmc/commit/793fcc6e508b16af7204d8af5a50ff597baf6be3) Merge pull request #31616 from arash77/fix/kodi-guisounds
- [`c0bdd0e1`](https://github.com/xbmc/xbmc/commit/c0bdd0e1d65eed4faee0171762233c58683a70e0) Merge pull request #29951 from sjq42/vaapi-ffmpegpostproc-sse4-check
- [`b83f2a0d`](https://github.com/xbmc/xbmc/commit/b83f2a0dec8230a647e81167f2c4cdd8e2f7142a) Merge pull request #31743 from cheeeee/gui-media-window-db-leaks
- [`5f7cfe7d`](https://github.com/xbmc/xbmc/commit/5f7cfe7d6c30fac235a69e3467cfdd49cd3068a2) Merge pull request #31737 from 78andyp/smb-login-account-disabled
- [`b520b36d`](https://github.com/xbmc/xbmc/commit/b520b36de0fad426194600e8378aa3ed6beb3f26) [Video] Hide out-of-range chapters in the seek bar and bookmarks dialog (#31251)
- [`fa318b49`](https://github.com/xbmc/xbmc/commit/fa318b491a6a7fb1fb8b71f8db7e942dcae2c8ec) [GUI] Add optional resetonload setting for textboxes (#31364)
- [`abb651e9`](https://github.com/xbmc/xbmc/commit/abb651e9a5402815d82336d8471a710e2fc88064) Merge pull request #31704 from fuzzard/fix_comments
- [`a79ff128`](https://github.com/xbmc/xbmc/commit/a79ff12884a6c0503036f2998b774159e19b1a09) Merge pull request #31738 from 78andyp/mapped-drive-disc-check
- [`ed5c6595`](https://github.com/xbmc/xbmc/commit/ed5c659508e77e87fa512a814655c9fcb65903bb) Merge pull request #31733 from 78andyp/nfs-read-ahead-follow-up
- [`c3b8cdaa`](https://github.com/xbmc/xbmc/commit/c3b8cdaae343a7434d01220fa05faaa416989733) Merge pull request #31714 from clementperon/upstream/wasm-emss-seek-fixes
- [`dcf61cec`](https://github.com/xbmc/xbmc/commit/dcf61cec07bd88dffecd4e88fbdd15de9cca4e95) Merge pull request #29572 from ldzhjn/codex/tvos-vp9-hwdecode
- [`382e3a1a`](https://github.com/xbmc/xbmc/commit/382e3a1a8e19a79b9ec3c1307ee4ca22e4b67530) Merge pull request #31242 from andresiko/video-archive-year
- [`df82ac3a`](https://github.com/xbmc/xbmc/commit/df82ac3a17e2d3fa61090d117505e9e16541f789) Merge pull request #31617 from 78andyp/delete-file-in-use
- [`a3fbb1a8`](https://github.com/xbmc/xbmc/commit/a3fbb1a8ad3e44b33cc1245ced3e2639672e6204) Merge pull request #31687 from 78andyp/disc-menu-choice
- [`8a148b41`](https://github.com/xbmc/xbmc/commit/8a148b41e81411a3508b7710066dff8aca2fcbcd) Merge pull request #31711 from 78andyp/edl-cut-missed
- [`9a449e0c`](https://github.com/xbmc/xbmc/commit/9a449e0c094557e607ab814cac780046c89217f0) Merge pull request #31692 from 78andyp/version-file-id
- [`bd310d88`](https://github.com/xbmc/xbmc/commit/bd310d888c8b0bde7b5c1e38c9d5f5eb1e5fb842) Merge pull request #31515 from popcornmix/gbm-gpu-wait
- [`c2a12016`](https://github.com/xbmc/xbmc/commit/c2a12016e2db5b8075ea30ec6ebd4fd1c352aec0) Merge pull request #31588 from 78andyp/refresh-disc-stack-state
- [`eb1f9493`](https://github.com/xbmc/xbmc/commit/eb1f949392ae21e5d370915886df2acc80188aea) [NFS] Mount with NFSv4.2 where the server refuses NFSv4.0
- [`6952b9a0`](https://github.com/xbmc/xbmc/commit/6952b9a0767b4217d847a54ef56d9b7606b06302) Merge pull request #31558 from luuvasara/nfs-v4-minor-version

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/98a0fe95...6952b9a0)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261229-6952b9a0-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261226-98a0fe95

**Homebrew Version:** `23.26.360`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-27 09:39:35 PST`

**Commits:** 56

### All Commits

- [`375a04ac`](https://github.com/xbmc/xbmc/commit/375a04ac6057c17376c0f53ed0bf7787c55af49d) Fix pixel aspect ratio for adapted subtitles in 3D playback
- [`ecf9f621`](https://github.com/xbmc/xbmc/commit/ecf9f621fba7af66c71b40e9437bd9821f928d86) [docs] Fix source path and links in cmake/README.md
- [`bfe25150`](https://github.com/xbmc/xbmc/commit/bfe251501dd228ee1767d7d7759e6e46a99428ab) [ci] Update GitHub Actions to their Node 24 versions
- [`fad5545b`](https://github.com/xbmc/xbmc/commit/fad5545b45161b19f4c9e0584987d4386fecf61e) [ci] Doxygen: write the branch name to GITHUB_OUTPUT
- [`7176b6ae`](https://github.com/xbmc/xbmc/commit/7176b6ae85e81f3609db6f69e14fbce45e244b6c) [Android][Darwin][FreeBSD] Return nullptr when an aligned allocation fails
- [`b5455558`](https://github.com/xbmc/xbmc/commit/b5455558d7a6be4018c30d53865c169cd1b061c7) Use escaped commas in ListItem entries
- [`74ada81e`](https://github.com/xbmc/xbmc/commit/74ada81e7baa9ceb33f0bf77bb91535b2a1edc2f) [VideoPlayer][Bluray] Read a disc image's blocks in full
- [`37bd4aa9`](https://github.com/xbmc/xbmc/commit/37bd4aa9ce61ea84292b8437903d010135ea3ec0) [windowing/gbm] Estimate display latency from DRM flips and vblank timing
- [`ee4f4f1a`](https://github.com/xbmc/xbmc/commit/ee4f4f1ab17ca5f6167c22181653f6a5247237dc) [JSON-RPC] Move response trees instead of copying them
- [`9dac349d`](https://github.com/xbmc/xbmc/commit/9dac349dba08133b9799fd842b75692be326c661) Remove the dependency on simplejson
- [`e088593c`](https://github.com/xbmc/xbmc/commit/e088593c8323a2666c4172ac3c75536dcd767734) [guilib] Add tests for parsing controls
- [`202f6a0b`](https://github.com/xbmc/xbmc/commit/202f6a0b217b0d25a427599b9f8de5ee059c2ce9) [guilib] Move control parsing to tinyxml2
- [`93f3f039`](https://github.com/xbmc/xbmc/commit/93f3f039cac9f6833bb95eebfed877cc95fa8680) [pictures] Fix black screen after a video with smart redraw
- [`b8c48136`](https://github.com/xbmc/xbmc/commit/b8c48136d92837fa089a77be808e6bfbe8523475) [github] Require a tier label on pull requests to master
- [`cedb73e2`](https://github.com/xbmc/xbmc/commit/cedb73e25c44ae4cf0e65c4b9ee37459f0575d08) [docs] Explain review tiers to contributors
- [`adecd401`](https://github.com/xbmc/xbmc/commit/adecd4013428d9d277623222c5fbb521b5e6c418) [TCPServer] Test the oversized-request drop without the pipeline wait
- [`4bb1f75a`](https://github.com/xbmc/xbmc/commit/4bb1f75af5744d68eff56b47a3bf934538e66432) [Docs][Android] Correct the build, install and debugging steps
- [`62e93e67`](https://github.com/xbmc/xbmc/commit/62e93e678d5eaf5bb8d41b4435272c795813fcdc) Merge pull request #31589 from alephnot/pr/tcpserver-oversized-flake
- [`70c63d38`](https://github.com/xbmc/xbmc/commit/70c63d38b992aff5ee1e25c87f1111187fdf1429) [Settings] Clarify double refresh rate help
- [`24088cdc`](https://github.com/xbmc/xbmc/commit/24088cdc6ff9f62420ee7c869354b0482fa2e73a) [guilib] Lock graphics context for control add/remove messages
- [`91a3afc9`](https://github.com/xbmc/xbmc/commit/91a3afc980b24ce70c026c385ab8c37692dcf8c3) [guilib][test] Add uncontended lock checks to TestGUIWindowOnMessage
- [`a07bd1b7`](https://github.com/xbmc/xbmc/commit/a07bd1b7300548b5627ea43cc67f745ac64ec809) [AudioEngine] Fix out-of-bounds reads in CAEPackIEC61937
- [`248de959`](https://github.com/xbmc/xbmc/commit/248de95948cfbc15e5aba257e1ad78b49a71a267) [AudioEngine] Avoid redundant DTS-HD and burst-retention copies
- [`f82f0bd7`](https://github.com/xbmc/xbmc/commit/f82f0bd70ee664f74eb28e4a734038c4a2c041d5) [AudioEngine] Reuse AVFrame and AVPacket in FFmpeg encoder and filter
- [`560d9e6e`](https://github.com/xbmc/xbmc/commit/560d9e6ecb28189951bad2686731b839cf3f5f59) [AudioEngine] Pool 61440-byte MAT output buffers in CPackerMAT
- [`204ae35c`](https://github.com/xbmc/xbmc/commit/204ae35cf9ae61581cc15877343fbb9f23d6f7f5) [AudioEngine] Avoid redundant volume, DRC, and limiter work on hot path
- [`cd750d78`](https://github.com/xbmc/xbmc/commit/cd750d783f8d9c39ed3f0b15e1d6388cec558c27) [Android][AudioTrack] Write audio without intermediate copies
- [`5d45f198`](https://github.com/xbmc/xbmc/commit/5d45f19807c9cf6856f0b322f7c793080bbe79dc) [AudioEngine] Do not fall back across RAW and IEC passthrough modes
- [`a58dae53`](https://github.com/xbmc/xbmc/commit/a58dae5317bc96854c89f1dea68c5ef668d5db95) Merge pull request #31675 from cheeeee/fix-activeae-passthrough-fallback
- [`0c84cfd3`](https://github.com/xbmc/xbmc/commit/0c84cfd36000968bec182c2fbbc0cb53ce0a6b74) Merge pull request #31270 from Snuffpig/fix/gbm-presentation-latency
- [`1ab6590b`](https://github.com/xbmc/xbmc/commit/1ab6590bcaef882527a2ceaab3d32a13ad570e63) [Windows] Deinterlace without the future frames a driver refuses
- [`f5182213`](https://github.com/xbmc/xbmc/commit/f5182213d0d776f4b3a559d0e48fb9d03f071e5f) Translated using Weblate (Swedish (sv_se)) (#31682)
- [`8dbfa7f3`](https://github.com/xbmc/xbmc/commit/8dbfa7f3a839ba5d845cd664f03de32f7c68eebb) Merge pull request #31434 from neo1973/tinyxml2/g2-controls
- [`1cf80d17`](https://github.com/xbmc/xbmc/commit/1cf80d17531c4a8eead771263928a2e0556bc5e6) Merge pull request #31668 from cheeeee/perf-activeae-mix-limiter
- [`cbdaa87a`](https://github.com/xbmc/xbmc/commit/cbdaa87aa5c7abe619196144c4bdb224131da219) Merge pull request #31667 from cheeeee/perf-ffmpeg-audio-encoder-filter
- [`14e96ec9`](https://github.com/xbmc/xbmc/commit/14e96ec9daf9edbb8340c61c2eabbf5805de8150) Merge pull request #31666 from cheeeee/perf-ae-iec61937-packer
- [`39ec71bf`](https://github.com/xbmc/xbmc/commit/39ec71bf364636b21bff7b89385e955c5354d00f) Merge pull request #31665 from cheeeee/perf-ae-packermat-pool
- [`d74f4b3a`](https://github.com/xbmc/xbmc/commit/d74f4b3a1e58a000e64da47ffdde912fc6c5ccfd) Merge pull request #31674 from cheeeee/perf-android-audiotrack-direct-write
- [`c723996f`](https://github.com/xbmc/xbmc/commit/c723996f3f23da671add2381b062698cc575abda) Merge pull request #31659 from xbmc4lyfe/fix/guiwindow-control-message-lock
- [`1668f9fc`](https://github.com/xbmc/xbmc/commit/1668f9fc14fb0eba487f206f8406d285ddae39dc) [ScraperUrl] Fix a crash on an episode guide with another root
- [`857ade24`](https://github.com/xbmc/xbmc/commit/857ade240eb9ab6c2f947749b60b4c90c572be87) Merge pull request #31684 from 78andyp/dxva-refused-future-frames
- [`9adc0309`](https://github.com/xbmc/xbmc/commit/9adc030925d2299c39f65ef8864c8321e015dbc2) Merge pull request #31400 from jvoisin/nosimplexjson
- [`dc22ffe2`](https://github.com/xbmc/xbmc/commit/dc22ffe2c5aa440d59b8d0d31baca1ac94822fc2) Merge pull request #31631 from RivageByte/docs/clarify-refresh-double-27360
- [`15dd1718`](https://github.com/xbmc/xbmc/commit/15dd17187ad44f488794c2c66b099a7b297f3fc3) Merge pull request #31605 from sloan111/docs/android-build-install
- [`568dabbb`](https://github.com/xbmc/xbmc/commit/568dabbbada26586bb0a0196ad3dbedf2a31b9e9) Merge pull request #30592 from scott967/Doxygen_GUIinfomanager_escapes
- [`c06c935d`](https://github.com/xbmc/xbmc/commit/c06c935d1fc5f5ec3bcd2a1ffdb279e624796a8f) Merge pull request #30374 from ZainnQureshii/docs/cmake-readme-paths
- [`a780e2aa`](https://github.com/xbmc/xbmc/commit/a780e2aaf66501c66bfcc2f953d27ee85de808c4) docs: cover only Ubuntu 24.04 and 26.04 in the Ubuntu build guide
- [`e8e045de`](https://github.com/xbmc/xbmc/commit/e8e045de5ba18dce9e3aac581ee8ac3c66dc9092) Merge pull request #31689 from neo1973/fix-episodeguide-root
- [`33a44dee`](https://github.com/xbmc/xbmc/commit/33a44dee36eb4a6f7a5c05c14604dc4e8bacce63) Merge pull request #31586 from neo1973/fix-smartredraw-slideshow-next
- [`789b47b7`](https://github.com/xbmc/xbmc/commit/789b47b74fd5b551a898280b1b26cdf44c396552) Merge pull request #29990 from kontell/fix/aligned-malloc-failure
- [`a48ae1c8`](https://github.com/xbmc/xbmc/commit/a48ae1c8055e4b5ac28d8139295175eba6f35b78) Merge pull request #30547 from isarrider/workflows-node24
- [`39e4899e`](https://github.com/xbmc/xbmc/commit/39e4899e56e4e9c74b05060e514702e66b6a3ba4) Merge pull request #31346 from alephnot/pr/jsonrpc-response-moves
- [`159e51f1`](https://github.com/xbmc/xbmc/commit/159e51f11a1da2dd4a3d86088d92551fd97eab35) Merge pull request #31312 from kontell/videoplayer/bluray-short-reads
- [`31a14c45`](https://github.com/xbmc/xbmc/commit/31a14c453f02e926ddb28157f0f5ee1d88e84052) Merge pull request #30243 from hej456git/fix-3d-subtitle-pixel-aspect
- [`535c8dee`](https://github.com/xbmc/xbmc/commit/535c8dee2322fbfed814bd85c2d151db4c7f1a58) Merge pull request #31577 from keithah/pr-tier-check
- [`98a0fe95`](https://github.com/xbmc/xbmc/commit/98a0fe95753f9f06a8c3075b04a90802b8c1e973) Merge pull request #30269 from clementperon/docs-ubuntu-releases

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/45f368d3...98a0fe95)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261226-98a0fe95-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261225-45f368d3

**Homebrew Version:** `23.26.359`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-25 10:09:08 PST`

**Commits:** 68

### All Commits

- [`553311bb`](https://github.com/xbmc/xbmc/commit/553311bbf579f8c6830b7f8e34d5a18573624ea0) [docs] Add merge and review policy proposal
- [`a8ad108b`](https://github.com/xbmc/xbmc/commit/a8ad108b44d7867458669986e7ecaf77c35fa245) docs: clarify review tiers, agreement and escalation
- [`eee15ddf`](https://github.com/xbmc/xbmc/commit/eee15ddfc7d4b14c236382fdef4cd892c90e4681) [addons][CSkinInfo] Announce the reload when updating the skin in use
- [`9db3b924`](https://github.com/xbmc/xbmc/commit/9db3b924ea6ed956b3de78f144cbfd02fba08b95) [docs] Record risk-based review tiers and end the merge moratorium
- [`27f9ed6c`](https://github.com/xbmc/xbmc/commit/27f9ed6cb676df8d38181cf491639e6293647464) [websocket] Plug leaks in the JSON-RPC transport
- [`7a9073f2`](https://github.com/xbmc/xbmc/commit/7a9073f2a66a4bc87c72baec80e1f952e5da2e1b) [Music] Fix loss of artist metadata from incomplete scrapes
- [`697d9f18`](https://github.com/xbmc/xbmc/commit/697d9f18eca53ebbb930e93da0381f89f919af30) [docs] Clarify merge waits and record policy agreement
- [`9cb5dd31`](https://github.com/xbmc/xbmc/commit/9cb5dd31e88dea2fa88f20ffd85abaf2cd33dbec) [video] Remove episode unique IDs that JSON-RPC sets to null
- [`af03975b`](https://github.com/xbmc/xbmc/commit/af03975bfc5769b96c5217d9fc21e2fbf91b71ea) [python] Reset a window's control objects when it deletes its controls
- [`59930c90`](https://github.com/xbmc/xbmc/commit/59930c907be896fdcf03d600736fac2d4b752f56) [python] Don't remove a control of another window
- [`a35da420`](https://github.com/xbmc/xbmc/commit/a35da4207e0d401b7e14b068fe678a4188655840) [test] Let the waiting invoker's execution end as a Python one's does
- [`93f1dae6`](https://github.com/xbmc/xbmc/commit/93f1dae61366416225ac486f82dea19bbcff0a8c) [Bluray] Keep the movie among shuffled copies of it
- [`fc900599`](https://github.com/xbmc/xbmc/commit/fc900599ee77f4cf997d524cf0e8600ef926df6a) [Bluray] Log how a playlist's clips follow on from each other
- [`edd36988`](https://github.com/xbmc/xbmc/commit/edd36988048c111f8947cc6ee9b157ec25337b00) [VideoDatabase] Apply music video album details only to new items
- [`7538020f`](https://github.com/xbmc/xbmc/commit/7538020f99296329c4688d6a4e962417f6ef3e04) [VideoDatabase] Speed up music video album listing
- [`00d27264`](https://github.com/xbmc/xbmc/commit/00d272648457baea9b287cd790ded9b36f0815d9) [music][video] Tell FFmpeg when a file has ended
- [`7ac57070`](https://github.com/xbmc/xbmc/commit/7ac5707076bc8469dcca659109f7b753f6b0eec5) [Application] Don't mark a stack watched when its first playlist ends
- [`07f37842`](https://github.com/xbmc/xbmc/commit/07f37842168fc44acd3eb4c36a8922779025c11f) [Bluray] Mark a short playlist watched when it is the item itself
- [`2925fc5a`](https://github.com/xbmc/xbmc/commit/2925fc5a74e8e24a5d60834a5f799db80c1aee6d) [VideoPlayer] Don't deadlock when playback is stopped as it goes full screen
- [`79a5035e`](https://github.com/xbmc/xbmc/commit/79a5035e083a12580930fbdaab426adf5b0f7d5c) [music] Finish the progress handle on two early returns
- [`5019f474`](https://github.com/xbmc/xbmc/commit/5019f474d2fbb4e1952e1669ad8d34b653de7638) [python][test] Import all the binding modules, as Kodi does
- [`e8b79867`](https://github.com/xbmc/xbmc/commit/e8b79867316b8374a95a23a47e93abd270c465c9) [ExternalPlayer] Don't lose a stop while the player is launched
- [`fde790cd`](https://github.com/xbmc/xbmc/commit/fde790cd2e3d29d9dd3fe31edc1532fa494af5fe) [depends] Unset GCC_TREAT_WARNINGS_AS_ERRORS for FFmpeg configure
- [`fa9fe8a9`](https://github.com/xbmc/xbmc/commit/fa9fe8a95722941861e4bbe40fd7c6bd1cb4000f) [cmake] Build sub projects in parallel with the Xcode generator
- [`e4cf2fc0`](https://github.com/xbmc/xbmc/commit/e4cf2fc042d4d60bf2ff886ce4f571348c3e54b6) Merge pull request #31318 from alephnot/pr/musicvideo-albums-nav-lookup
- [`66d76248`](https://github.com/xbmc/xbmc/commit/66d762489258a572cac5878e088bea045fe3a9d9) Merge pull request #31321 from alephnot/pr/websocket-send-leaks
- [`01dc3453`](https://github.com/xbmc/xbmc/commit/01dc3453318689adeb786daa76d119b6b4d94b2b) [video] Let add-ons deny changing the watched state of their items
- [`97fde6d1`](https://github.com/xbmc/xbmc/commit/97fde6d10371373d725a335e2591c9e0014231d2) Merge pull request #31204 from keithah/merge-policy
- [`4f38b6fb`](https://github.com/xbmc/xbmc/commit/4f38b6fb3a6fdcac05f95524b8022660a792bb68) [filesystem] Preserve 64-bit disk cache availability
- [`4b7918b3`](https://github.com/xbmc/xbmc/commit/4b7918b3ac62904b4bf7248cea9e82e9868cca9d) [test] Cover disk cache reads at 4 GiB boundaries
- [`ecddc54e`](https://github.com/xbmc/xbmc/commit/ecddc54e80871fb628f2ace853eef7fbd5be9417) [pictures] Allow the slides to be cleared while a picture is open
- [`c58891c0`](https://github.com/xbmc/xbmc/commit/c58891c0808e032ffb86c84c65bb82f17edacc02) [pictures] Allow the slides to be cleared while a video opens
- [`64636937`](https://github.com/xbmc/xbmc/commit/64636937bfcf84196bac1527d23a81be6667020a) [application] Forget a cancelled playback when something is played
- [`c633fcce`](https://github.com/xbmc/xbmc/commit/c633fcce2394eb1d7e3ab0d436a2e0ff8022a1e0) Merge pull request #31560 from 78andyp/videoplayer-stop-fullscreen-deadlock
- [`880e6079`](https://github.com/xbmc/xbmc/commit/880e6079a363098eedcd86b833cace970d036039) [PVR][EPG] Do not spin on EPG changes for channels that are not loaded yet
- [`843d2a80`](https://github.com/xbmc/xbmc/commit/843d2a809a8c84e21a10831c14facebc5b227d94) [ExternalPlayer] Wait for its thread when it is closed
- [`cce3db99`](https://github.com/xbmc/xbmc/commit/cce3db99aedf8b2bae8074951484986f5501f5fa) Merge pull request #31540 from kel-mo/ffmpeg-vfs-eof
- [`a1019c98`](https://github.com/xbmc/xbmc/commit/a1019c982a757738f0c3df42f8c44badacd53f95) Merge pull request #31572 from lrusak/ffmpeg-xcode-werror
- [`565c2a79`](https://github.com/xbmc/xbmc/commit/565c2a79f25e0a267cd449d823b120503988efb8) Merge pull request #31570 from lrusak/xcode-parallel-subprojects
- [`9cdf4cbe`](https://github.com/xbmc/xbmc/commit/9cdf4cbe5edda06ca3f09df41b45ca3aa0e32a95) Merge pull request #31493 from 78andyp/episode-uniqueid-null
- [`e41d0640`](https://github.com/xbmc/xbmc/commit/e41d0640bb77621dc054d891d82c7cbb0058ba27) Merge pull request #31536 from 78andyp/bluray-shuffled-copies
- [`7cb42d85`](https://github.com/xbmc/xbmc/commit/7cb42d85358efefad07dd9ec02275fe7a958c369) Merge pull request #31559 from 78andyp/bluray-short-playlist-watched
- [`15aac154`](https://github.com/xbmc/xbmc/commit/15aac15420694b7a1864eba9ef8326ec44f6836a) [application] Don't take a file for the song queued before it
- [`35c34248`](https://github.com/xbmc/xbmc/commit/35c34248e2fc42da343d9502e9dad9a6db0a0d4c) [Slideshow] Don't start a video again that was stopped
- [`179673f6`](https://github.com/xbmc/xbmc/commit/179673f6672effb25976fb7497c3c10cf76a9e08) [JSON-RPC] Play the stopped video of a slideshow when asked to
- [`9b40c5ba`](https://github.com/xbmc/xbmc/commit/9b40c5bab9f4ec5155a15b4402ab6bc93c45c8c4) [JSON-RPC] Shuffle a slideshow on the application's thread
- [`95c8a8fc`](https://github.com/xbmc/xbmc/commit/95c8a8fc3507391664100f19920107ca003ec5a5) [guilib] Decode one video thumbnail at a time using job queues
- [`100311a8`](https://github.com/xbmc/xbmc/commit/100311a83d975d7031e1c5c70b6c5e3818633621) Merge pull request #31574 from ksooo/video-supports-watched-changes
- [`077e89d3`](https://github.com/xbmc/xbmc/commit/077e89d32046bd7c2fda30aea3861e0567c2c2bd) Merge pull request #31580 from RivageByte/fix/disk-cache-read-size-31533
- [`0d27635f`](https://github.com/xbmc/xbmc/commit/0d27635f2eb80e022379bf3bdc441c900eb799de) Merge pull request #31567 from kel-mo/progressbar-finish-handles
- [`5e597b6b`](https://github.com/xbmc/xbmc/commit/5e597b6bb70cac42ef05ae6f226e6c984697e3ce) Merge pull request #31582 from kel-mo/picture-clear-crashes
- [`31885408`](https://github.com/xbmc/xbmc/commit/3188540842c61f932a6cc17817db281d31ffa5eb) Merge pull request #31596 from ddimension/pvr-epg-deferred-changes
- [`f16b00a8`](https://github.com/xbmc/xbmc/commit/f16b00a82e3e3cb104180831214a5758f1088ca3) Merge pull request #31568 from 78andyp/slideshow-stopped-video
- [`42b8c628`](https://github.com/xbmc/xbmc/commit/42b8c6282a669e24c1496e2b548585519abfb783) Merge pull request #31553 from 78andyp/externalplayer-wait-for-thread
- [`fca17156`](https://github.com/xbmc/xbmc/commit/fca17156b2ec3eca657daeeb1b41c12b9a9cf28d) [PlayListPlayer] Don't stop a file with the one it replaces
- [`2658c085`](https://github.com/xbmc/xbmc/commit/2658c085afb0a37d544720a75f999b440e98743e) [ExternalPlayer] Report a stop when it is closed
- [`f84da3b7`](https://github.com/xbmc/xbmc/commit/f84da3b748268ba44764e1321d344cf830411011) [application] Let a file that waits for another player be stopped
- [`b87da30f`](https://github.com/xbmc/xbmc/commit/b87da30fa6b7061d0f41fda8ca149ae916f11d4f) [application] Stop a waiting video where a playing one is stopped
- [`d7168b14`](https://github.com/xbmc/xbmc/commit/d7168b145a6eb6df43a3f97957c701b57e36ebaf) Merge pull request #31391 from alexlancaster/skip-writing-blank-tags
- [`3ce41805`](https://github.com/xbmc/xbmc/commit/3ce418059174a5a395ab92b4876775317315cc1a) [guilib] Wait for a running video decode before the cache lookup
- [`f7cd3b62`](https://github.com/xbmc/xbmc/commit/f7cd3b62ad0f8d0a0495b2c9cd3378b5f27b5295) [test] Fix the Blu-ray stream test not compiling with GCC 13
- [`a6169487`](https://github.com/xbmc/xbmc/commit/a6169487c70f9897c9e89a3e2253c72fa6fd8909) [application] Keep a waiting file when the last player ends by itself
- [`11ec8283`](https://github.com/xbmc/xbmc/commit/11ec8283e329c9fda928abe79a9de855077a4a3f) Merge pull request #31613 from 78andyp/bluray-test-close-name
- [`e2d9f1e1`](https://github.com/xbmc/xbmc/commit/e2d9f1e13c0c7e0c78474ae6b35abba21801956a) Merge pull request #31563 from 78andyp/python-bindings-test-imports
- [`84079439`](https://github.com/xbmc/xbmc/commit/840794397f3c1cc04ffa3b44f303467e1be6082f) Merge pull request #31561 from 78andyp/externalplayer-next-file
- [`0114e95c`](https://github.com/xbmc/xbmc/commit/0114e95c5e9cf9dba521dd0973bb3b332ac62beb) Merge pull request #31600 from 78andyp/video-thumb-one-decode
- [`5fb884c6`](https://github.com/xbmc/xbmc/commit/5fb884c66c44cacd00c66eaee0be01b7b051728b) Merge pull request #31215 from kel-mo/skin-update-events
- [`45f368d3`](https://github.com/xbmc/xbmc/commit/45f368d3c98917a36bdde3498dc204d634c9772d) Merge pull request #31517 from neo1973/fix-flaky-kept-threads-test

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/83d6cc29...45f368d3)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261225-45f368d3-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261222-83d6cc29

**Homebrew Version:** `23.26.356`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-23 10:28:37 PST`

**Commits:** 70

### All Commits

- [`b8f392e7`](https://github.com/xbmc/xbmc/commit/b8f392e7973a13eeeb53fa68bf2b93ba09caa448) [Wayland] Handle mouse side and extra buttons
- [`687ccf74`](https://github.com/xbmc/xbmc/commit/687ccf740a3366a563cd3f9bf2f098b94b860d15) Fall back to Kodi's mirror for add-on dependencies
- [`bb45c179`](https://github.com/xbmc/xbmc/commit/bb45c179504eabb4db613ac6e304960f4534ba4a) [guilib] Measure label text with the scale of the window on refresh
- [`8b28e386`](https://github.com/xbmc/xbmc/commit/8b28e386f318bcba058723e34ffd620e9ac6b115) [GLES] Use a vertex array object for GUI texture quads
- [`6cf0c1fb`](https://github.com/xbmc/xbmc/commit/6cf0c1fbddaa3f09fe0e7bae8b892886aa114674) cleanup: use 'CGUIWindow::SetLoadType' instead of direct assigning
- [`75a571ac`](https://github.com/xbmc/xbmc/commit/75a571ac5c1defa70f0421bfd6917ac9988ca80e) [addons] Read an add-on's strings again when it is enabled
- [`fc9e3e71`](https://github.com/xbmc/xbmc/commit/fc9e3e716ec6eb3561197a3922597b1e8aa39989) [VideoPlayer] Latch HDR10+ per stream to avoid renderer rebuilds
- [`8564cca5`](https://github.com/xbmc/xbmc/commit/8564cca5fb999dae4bd11165eaaa0c306ca56c58) [VideoPlayer] Compare mastering primaries and white point in VideoPicture
- [`bde399a8`](https://github.com/xbmc/xbmc/commit/bde399a8734513340f271877e6c6014e76514e5d) [Android] Fix unaligned writes and metadata guards in HDR static info
- [`c50168a9`](https://github.com/xbmc/xbmc/commit/c50168a9e8ad1dcffcd5c862bd4d074b3ea29341) [utils] TimeUtils: accumulate the frame time step with fractional precision
- [`4e62256b`](https://github.com/xbmc/xbmc/commit/4e62256bdea6fb8f383af066636f65a1e17dc390) [games] Fix crash when a repository is installed before game services
- [`f546adab`](https://github.com/xbmc/xbmc/commit/f546adabbddd38cafa06b7df1b21d02cbb66bcd9) [filesystem][CFileCache] Report source read errors instead of EOF
- [`d4a4406a`](https://github.com/xbmc/xbmc/commit/d4a4406a32fc2b4057e0255662f017877784d3be) [TCPServer] Cap the JSON request buffer
- [`9990f785`](https://github.com/xbmc/xbmc/commit/9990f785b899a5bd2534688e2cfa106127297a5d) [RetroPlayer] Do not set the path of savestate items when filling them in
- [`1c8866c5`](https://github.com/xbmc/xbmc/commit/1c8866c5a75927b9125c3bf0d4933caff5cd9ac4) [games] Do not change the path of a copy to play a game in an archive
- [`8b400560`](https://github.com/xbmc/xbmc/commit/8b40056012d1b2ee306749d7347f2022cdc5ea88) [VideoPlayer] Reset the display time of the streams for a new file
- [`75d3eb15`](https://github.com/xbmc/xbmc/commit/75d3eb15ee2161c9d87d5ec3335a535b4fa11437) [XAudio2] Update queued frame count before signaling buffer end
- [`82ac665a`](https://github.com/xbmc/xbmc/commit/82ac665a88b31bb6761f0086475dd6ece1fe189c) [XAudio2] Proper destructor invocation to avoid memory leaks; fix m_framesInBuffers accounting
- [`10c3dd33`](https://github.com/xbmc/xbmc/commit/10c3dd33031294aaf726b11a0531dc1944807995) [XAudio2] Fix memory leaked by voice failing to start
- [`e54e5774`](https://github.com/xbmc/xbmc/commit/e54e57744b1769c2875c2cea7c9268a0068253f0) [XAudio2] Remove exception handlers - XAudio doesn't raise exceptions
- [`c8f5254d`](https://github.com/xbmc/xbmc/commit/c8f5254defdab38caf467881c8b793e9e575a476) [XAudio2] Log abnormal outstanding buffers after drain
- [`fc846ef1`](https://github.com/xbmc/xbmc/commit/fc846ef10d747bd53cf63fa5085d61654c309919) [XAudio2] Refactor sink drain and deinitialization
- [`16572f52`](https://github.com/xbmc/xbmc/commit/16572f52ff9c7e53f06b3472963b72b8c8c93692) [XAudio2] Get a sink in unknown status recreated
- [`177a4c5a`](https://github.com/xbmc/xbmc/commit/177a4c5ae2d7d57ad3dac9c4999d3d6db2cf9c3d) [XAudio2] Don't wait for a StreamEnd not submitted successfully
- [`272124cc`](https://github.com/xbmc/xbmc/commit/272124cc591a7f3aa8fdc35d93ecf3d6c99e86f7) [VideoPlayer] Treat a permanently failed file read as end of file
- [`051da92f`](https://github.com/xbmc/xbmc/commit/051da92f5c05796c6dd8573f4c231434376c3de5) [VideoPlayer][DRMPRIME] Mark GetDescriptor as an override
- [`0b61dae1`](https://github.com/xbmc/xbmc/commit/0b61dae1b2ac1b562d87d2af7a46e10914e48aaf) [TCPServer] Raise the JSON request buffer cap to 4 MiB
- [`9f73ef9a`](https://github.com/xbmc/xbmc/commit/9f73ef9a699c6cef06721097001a814ea30cb2df) [filesystem][VideoPlayer] Scope permanent EIO to CFileCache and order EndOfInput
- [`b2231daf`](https://github.com/xbmc/xbmc/commit/b2231daf811071b2a27a4df2a07430848c64c944) [filesystem][CurlFile] Handle a refused reconnect when seeking
- [`926ec57c`](https://github.com/xbmc/xbmc/commit/926ec57c7172b217c8c637ddffa87aaf89de2849) [addons][skin] Fix deadlock during add-on migration
- [`8995e6da`](https://github.com/xbmc/xbmc/commit/8995e6da16c0d8e6b4e570b90d76695aef8c8c95) [FileItem] Remove CFileItem::SetURL()
- [`c53c8308`](https://github.com/xbmc/xbmc/commit/c53c83087011044c74035ad0022b8f78a64cd4d3) [video] Construct the remaining items from a tag under their path
- [`f5f16eed`](https://github.com/xbmc/xbmc/commit/f5f16eed451aae2bf0f3a2ebc7e0088db7ceb709) [addons] Do not change the path of a list item through SetPath()
- [`68d36ebf`](https://github.com/xbmc/xbmc/commit/68d36ebf38d56dba869e6259a9a05e0d1d64567e) [interfaces] Clear Python callbacks on exit and test waiting Stop()
- [`4f14ba75`](https://github.com/xbmc/xbmc/commit/4f14ba75b1473a25323f35145406422ec74e74d7) Merge pull request #31413 from Portisch/fix/videoplayer-disptime
- [`cf81b314`](https://github.com/xbmc/xbmc/commit/cf81b314593718e4bb5d31a1f44a3b10215082ed) Merge pull request #30736 from glizzy5oblin/wayland-mouse-fix
- [`e580da3a`](https://github.com/xbmc/xbmc/commit/e580da3a5630f0c8c066bc0202190d6a0d7157bb) Merge pull request #31442 from CrystalP/fix-xaudio2-shortpacket
- [`d6c4d663`](https://github.com/xbmc/xbmc/commit/d6c4d66310a3fc00d5c29ddeed340dda383ffd66) Merge pull request #31487 from malard/drmprime-descriptor-override
- [`d741ddbd`](https://github.com/xbmc/xbmc/commit/d741ddbd0deca6b9a022cebdcde97a1e0a624005) Merge pull request #30870 from sundermann/gles-gui-texture-vao
- [`7e526a04`](https://github.com/xbmc/xbmc/commit/7e526a04d18ed723d67129d10d3cd61d2c0da91e) Merge pull request #31112 from antonic901/guilib-set-load-type
- [`75c09bce`](https://github.com/xbmc/xbmc/commit/75c09bce61696dc0da89b597552c05e8c4266f35) Merge pull request #30784 from arcsur/fix-invoker-stop-lock-and-callback-cleanup
- [`f981d603`](https://github.com/xbmc/xbmc/commit/f981d6033a87207d78b04024e04b470e60488dd2) Merge pull request #31500 from sundermann/fix-skin-update-migration-deadlock
- [`00bfede4`](https://github.com/xbmc/xbmc/commit/00bfede4a9edaec520613e34e63fcb3f322c7f0f) Merge pull request #31366 from ksooo/fileitem-savestate-item
- [`1ba3c553`](https://github.com/xbmc/xbmc/commit/1ba3c55361af82b0e8316d0920334ef526f01918) Merge pull request #31367 from ksooo/fileitem-games-play
- [`11421b6c`](https://github.com/xbmc/xbmc/commit/11421b6ccf3fd176323152fd840cb77dd3467005) Merge pull request #31501 from ksooo/fileitem-list-seturl
- [`22231d83`](https://github.com/xbmc/xbmc/commit/22231d836f59859cd7c71c19664ea8c3c535f02a) Merge pull request #31502 from ksooo/fileitem-tag-path-rest
- [`1cce8f4e`](https://github.com/xbmc/xbmc/commit/1cce8f4e025a17b0d4088fccf21b7e3a6d0926da) Merge pull request #31505 from ksooo/fileitem-addon-listitem-path
- [`d2312469`](https://github.com/xbmc/xbmc/commit/d23124690a4a9ecf04d6cb57e55aedcfb2315edf) [FileItem] Make CFileItem::SetPath() protected
- [`56b53e1f`](https://github.com/xbmc/xbmc/commit/56b53e1fd669d5e55148b3d5b2b707761e142190) [WASM] List USB storages on Samsung TVs
- [`1766439a`](https://github.com/xbmc/xbmc/commit/1766439ac6de395b760213918dea61600db22f9a) [URIUtils] Count device:// inside archives and discs as local
- [`89754524`](https://github.com/xbmc/xbmc/commit/89754524fcfe4cea1caa5f9d585d25d4bfca3ee6) Merge pull request #31124 from larena1/fix/addon-strings-on-enable
- [`c1714568`](https://github.com/xbmc/xbmc/commit/c17145684459cf85930fb9d412b6915f8bf4e678) [FileItem][JSON-RPC] Keep the path of an item in SetFromSong()
- [`25756450`](https://github.com/xbmc/xbmc/commit/257564508cf82fc14e889f101a2261e4736aabd7) [WASM] Fix seeks in the browser's player without a duration
- [`765e8e29`](https://github.com/xbmc/xbmc/commit/765e8e29edeabe8226bb22c55fb1b44ea706f4fb) [WASM] Fix freezes after seeks in the browser's player
- [`3b3e2612`](https://github.com/xbmc/xbmc/commit/3b3e261204e24ca88bac08ca102c7a4fac906f1d) [WASM] Export the symbols of four more binary add-ons
- [`09900b8f`](https://github.com/xbmc/xbmc/commit/09900b8f953fd4b26c44df56a94b2c6a0dd97f93) Merge pull request #30783 from samnazarko/fix-dep-dl-issue
- [`ceddc0a9`](https://github.com/xbmc/xbmc/commit/ceddc0a9538d8afeb4318aa3288dcffc0d4f4856) Merge pull request #30703 from alephnot/pr/filecache-read-errors
- [`7602e627`](https://github.com/xbmc/xbmc/commit/7602e627266f41935afe48fc9d81474c97f66f35) Merge pull request #31323 from alephnot/pr/json-buffer-cap
- [`53e30044`](https://github.com/xbmc/xbmc/commit/53e30044c6a90f7f0d27593077fb376b1783637f) Merge pull request #31308 from alephnot/gameservices-repo-hook-crash
- [`75936748`](https://github.com/xbmc/xbmc/commit/7593674849d9f3fc4349bbf65fc72821fb83f0c8) Merge pull request #31143 from cheeeee/videoplayer-hdr-metadata-fixes
- [`9491d456`](https://github.com/xbmc/xbmc/commit/9491d456d95f40243e951988ccd921d3d77c13a1) Merge pull request #31526 from ksooo/fileitem-setfromsong-path
- [`958a39b1`](https://github.com/xbmc/xbmc/commit/958a39b1eb2a59af9412f366517d5e79de205f93) Merge pull request #31524 from ksooo/fileitem-setpath-protected
- [`a2311185`](https://github.com/xbmc/xbmc/commit/a2311185290d6dabe896103ce2d1e714288b249d) Merge pull request #31530 from clementperon/upstream/wasm-addon-exports-fixed-addons
- [`fbe3cf94`](https://github.com/xbmc/xbmc/commit/fbe3cf945c03f447a7308fb402c38cad812440a5) Merge pull request #31529 from clementperon/upstream/wasm-mse-seek-fixes
- [`3fe13028`](https://github.com/xbmc/xbmc/commit/3fe13028bfe8097a408ad1a929719fb743269894) Merge pull request #31349 from clementperon/upstream/wasm-tizen-usb-storages
- [`bbe84d84`](https://github.com/xbmc/xbmc/commit/bbe84d8466cc99325899b9c8185041a9d896214b) Merge pull request #31291 from subsgisms/frametime-fractional-step
- [`84703743`](https://github.com/xbmc/xbmc/commit/84703743ef5d5d8b1e70bbab592984f36c15a1e9) Merge pull request #31390 from jiandongchen/curlfile-seek-connection-limit
- [`f02c98cc`](https://github.com/xbmc/xbmc/commit/f02c98ccad2ccd53077e5b7994ef526dcb1e89c9) Merge pull request #30851 from neo1973/fix-smartredraw-label-scale
- [`b7ca9e05`](https://github.com/xbmc/xbmc/commit/b7ca9e05f45d143eb2f2ae4987218a0c34d921ac) Translated using Weblate (Sardinian (Italy) (sc_it))
- [`83d6cc29`](https://github.com/xbmc/xbmc/commit/83d6cc2977a42391e797746c8947c2d4d7212d2a) Merge pull request #31557 from weblate/weblate-kodi-add-ons-skins-skin-estuary

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/575c8718...83d6cc29)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261222-83d6cc29-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261221-575c8718

**Homebrew Version:** `23.26.355`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-21 12:38:32 PST`

**Commits:** 237

### All Commits

- [`f1ace42b`](https://github.com/xbmc/xbmc/commit/f1ace42b61f268fa1629eb386979b3bbb526b2e3) [cmake] Add FindNVDEC
- [`ee3056ec`](https://github.com/xbmc/xbmc/commit/ee3056ec806154cb56baa1b0cf5d6bbe3a27d8f9) [depends] Add nv-codec-headers
- [`bfb213e4`](https://github.com/xbmc/xbmc/commit/bfb213e445c6b81d067135297af063a0f2493fa1) [VideoPlayer] Add NVDEC hwaccel
- [`40415968`](https://github.com/xbmc/xbmc/commit/404159682e7ed4faaee314bce11b43d32e914df4) [VideoPlayer] Add NVDEC GL renderer
- [`9df152ca`](https://github.com/xbmc/xbmc/commit/9df152ca0d717db064bf918ec4e7acd23024ef1b) [VideoRenderers] VDPAU: check the buffer type in ConfigChanged
- [`3aebb26b`](https://github.com/xbmc/xbmc/commit/3aebb26b9cee608cd4efe92e7200c879845c3e74) [windowing] Register NVDEC on X11, Wayland and GBM
- [`387f59a0`](https://github.com/xbmc/xbmc/commit/387f59a00b102594955d6fe61e0515f2b1b79153) [VideoPlayer] NVDEC: use the CUDA device that drives the display
- [`ef28cbdb`](https://github.com/xbmc/xbmc/commit/ef28cbdb65798377bb64570ebe9600ec41181abd) [cmake] Add ENABLE_NVDEC_X11
- [`7912897d`](https://github.com/xbmc/xbmc/commit/7912897d92a7b52b9cc449956b99a8e21b812ded) [VideoRenderers] NVDEC: move the CUDA-GL interop out of the GL renderer
- [`825b8016`](https://github.com/xbmc/xbmc/commit/825b8016543107025844ddd0b3434e28f993f3c8) [VideoPlayer] Add NVDEC GLES renderer
- [`c8585c85`](https://github.com/xbmc/xbmc/commit/c8585c8582934e79ef9e0bfef178911cc73949ea) [cmake] NVDEC: define HAVE_NVDEC_X11 without a value
- [`e786c029`](https://github.com/xbmc/xbmc/commit/e786c0294d156fa424b64dcfb801080ac0e9a8fd) [windowing] X11: register NVDEC with EGL too
- [`5fa876eb`](https://github.com/xbmc/xbmc/commit/5fa876eb9ac57cd3d010e3c7b930f70f6ef70d17) [games] Define CControllerNode constructors out of line
- [`8026460a`](https://github.com/xbmc/xbmc/commit/8026460ad74cd28b140e08ee252d0e4618f42d62) [network] Define CWakeOnAccess destructor out of line
- [`e6d48bf6`](https://github.com/xbmc/xbmc/commit/e6d48bf6cd40c3cdcead92b01d439e9179bec2a3) [android] Define CWinSystemAndroidGLESContext destructor out of line
- [`9a0ed2ea`](https://github.com/xbmc/xbmc/commit/9a0ed2ea36e3aa631f54e89c209d7534e4edb3c7) [RetroPlayer] Define shader LUT destructors out of line
- [`feb52faf`](https://github.com/xbmc/xbmc/commit/feb52faf7b17df89f4cf38e3bcaea1d446197e35) [AudioEngine] Define CActiveAEStream destructor out of line
- [`9bf816e3`](https://github.com/xbmc/xbmc/commit/9bf816e30b70a89cc32242de9f48c8ef5a489f79) [BackgroundInfoLoader] Drop braced initializer from m_thread
- [`3e7aa03a`](https://github.com/xbmc/xbmc/commit/3e7aa03a950b39ea21273234b829fcc5ba62739f) [games] Define dialog destructors out of line
- [`a057a11d`](https://github.com/xbmc/xbmc/commit/a057a11da3d08d799d4bf32e58af309477c7bdd4) [darwin] Define CPUInfo destructors out of line
- [`87ef3027`](https://github.com/xbmc/xbmc/commit/87ef3027180612fae2e504f285af102833016fae) [pictures] Define CGUIDialogPictureInfo destructor out of line
- [`8b99456f`](https://github.com/xbmc/xbmc/commit/8b99456f2feef60e3eaf863fbec333271859778e) [PVR] Define destructors out of line
- [`daaa11c1`](https://github.com/xbmc/xbmc/commit/daaa11c11fb3d632533694ab9e48df67089e280b) [video] Define CGUIDialogVideoManager destructor out of line
- [`949d5e0f`](https://github.com/xbmc/xbmc/commit/949d5e0f737ed54ae6d00d5d03e26919456d2bc0) [AudioEngine] Define CAESinkPipewire destructor out of line
- [`ceac7fb8`](https://github.com/xbmc/xbmc/commit/ceac7fb89fa92b029b4e48404fd31b94cdd4f7c2) [windowing][gbm] Define CWinSystemGbmGLContext destructor out of line
- [`a07cc444`](https://github.com/xbmc/xbmc/commit/a07cc4440fa9a311e4e23bf3a6f20dfed43372c2) [input] Define CKeymapHandler destructor out of line
- [`a0d8cc87`](https://github.com/xbmc/xbmc/commit/a0d8cc873e95e16ba34cd52f368dd6dfe61f1c58) [guilib] Define CGUIVisualisationControl destructor out of line
- [`aa7c58b8`](https://github.com/xbmc/xbmc/commit/aa7c58b8f110cb3669cda7cab22188d6facc813b) [PVR] Define CGUIEPGGridContainer destructor out of line
- [`3e079989`](https://github.com/xbmc/xbmc/commit/3e079989165395d4fc189fa928c43bdf49767cd7) [PVR] Define CPVRGUIInfo destructor out of line
- [`c073ec0b`](https://github.com/xbmc/xbmc/commit/c073ec0b27c208bd56ca5d80a2351bffba4ef94f) [windows] Define CGUIWindowScreensaver destructor out of line
- [`c56daad7`](https://github.com/xbmc/xbmc/commit/c56daad780cd6f2d8e9a9ac9152f3ffeb52cb51d) [depends] Require a C++23 compiler
- [`952d1fa8`](https://github.com/xbmc/xbmc/commit/952d1fa824664ebf30f789b5fb7d89ad2552a099) [cmake] Switch to C++23
- [`83fa470e`](https://github.com/xbmc/xbmc/commit/83fa470e3265a585dce6cd0569d2e26156604b8f) [docs] Add design process proposal
- [`83377a61`](https://github.com/xbmc/xbmc/commit/83377a61c26875f60b470ffc77e219b2989d1e11) docs: clarify design RFC agreement and escalation
- [`c46cadd8`](https://github.com/xbmc/xbmc/commit/c46cadd83fa96a9e818e038aaa564dc8ba7e9155) Estuary: Color controller batteries by charge state and level
- [`db1516fd`](https://github.com/xbmc/xbmc/commit/db1516fd6ecd00b800d50cf6a409f4dd91819fa6) [Peripherals] Notify observers of controller battery changes
- [`049d61d3`](https://github.com/xbmc/xbmc/commit/049d61d3a7c4c3e7f4768680ba38a82d816456c4) [CMake] Avoid repeatedly scanning binary add-on sources for API dependencies
- [`1c2ced08`](https://github.com/xbmc/xbmc/commit/1c2ced0879668924e2b5220375570501bd9fba86) [docs] Clarify design requirements and archive completed designs
- [`b5bad16f`](https://github.com/xbmc/xbmc/commit/b5bad16fa9d849a493e074622b1f3a778eac2e52) [AudioEngine] ActiveAE: Do not adjust audible samples after measuring the sync error
- [`b7850322`](https://github.com/xbmc/xbmc/commit/b78503226f5e9e7d254843c91d38cf38c63b3c34) [VideoPlayer] Use av_packet_side_data_free in FreeDemuxPacket
- [`7208abe6`](https://github.com/xbmc/xbmc/commit/7208abe6f1e303a76508eefae5e072c51396973d) [Windows][UWP] Use FILE_READ_ATTRIBUTES in CWin32File::Stat
- [`5ad3b64a`](https://github.com/xbmc/xbmc/commit/5ad3b64a6320f75aa0819b502c9472af38a7bdc1) [VideoPlayer] Transfer AVPacket side_data ownership in ReadInternal
- [`706f8462`](https://github.com/xbmc/xbmc/commit/706f846285f6d3eb830b949672c900e52fe1a7f5) [VideoPlayer] Store CDVDMessageQueue items in std::deque
- [`4af7d456`](https://github.com/xbmc/xbmc/commit/4af7d4564ebc971df368cbdc91da9d8b69a6db14) [VideoPlayer] Coalesce m_hEvent.Set() calls in CDVDMessageQueue
- [`25d7b54d`](https://github.com/xbmc/xbmc/commit/25d7b54d93c728ce53a86877d4bcd7a0d882cbe8) [VideoPlayer] Avoid shared_ptr copies in CDVDMessageQueue packet casts
- [`e054b7e3`](https://github.com/xbmc/xbmc/commit/e054b7e3aec3640aea6dedf0677fb1afdd94f731) [VideoPlayer] Avoid re-locking m_section in GetLevel and GetTimeSize
- [`5fdf0659`](https://github.com/xbmc/xbmc/commit/5fdf0659a18f9f149a6e51b7ee2ef3114792d5db) [Android][AudioTrack] Cache AudioTimestamp framePosition and nanoTime
- [`a5955c2a`](https://github.com/xbmc/xbmc/commit/a5955c2a34f1310d8e0d38aa4d5cdcc27db033bc) [Android][AudioTrack] Skip redundant getLatency() during raw passthrough
- [`aaf8474f`](https://github.com/xbmc/xbmc/commit/aaf8474f8c93853abf6a322c4cd11197bed90dac) VideoLayerBridgeDRMPRIME: don't align the CRTC rect to even coordinates
- [`645da07a`](https://github.com/xbmc/xbmc/commit/645da07af58f71d8830781534feb04bdb918ff6c) [addons] Fix AddonInstaller job tracking on cancel and abort
- [`be4a634e`](https://github.com/xbmc/xbmc/commit/be4a634e2aa0069263a46a28d807553d18b59fe6) [addons] Test AddonInstaller cancel and abort during install
- [`d08100d1`](https://github.com/xbmc/xbmc/commit/d08100d1cbfcf7f3deea69845675ba175db265d2) [GLES] Keep text and outlines aligned on large font atlases
- [`0c739dd5`](https://github.com/xbmc/xbmc/commit/0c739dd5fe7185ae46e61609eec6180763e34d7b) [GLES] Preserve texture coordinates when clipping GUI images
- [`b6cfa258`](https://github.com/xbmc/xbmc/commit/b6cfa25803bcc38e53ddfdf820b09fb23e92545a) [GLES] Preserve texture coordinates for cropped RGB video
- [`117f638a`](https://github.com/xbmc/xbmc/commit/117f638a39c720d4e72562231e2f65bf2e1b9fd6) [GLES] Preserve YUV sampling coordinates and packed pixel positions
- [`1d6bbe3c`](https://github.com/xbmc/xbmc/commit/1d6bbe3c6150e406e4f2c54afd17d7604910b50d) [GLES] Fix FAST scaler shader compilation on strict GLES 3.1 drivers
- [`73acc941`](https://github.com/xbmc/xbmc/commit/73acc941674ca1bd194a4992dda617c5bfc479fd) [guilib] Reuse cached text geometry during fades and zooms
- [`ee19c39b`](https://github.com/xbmc/xbmc/commit/ee19c39b0a671c9b2c5cf6c1da630f44d45a6ee2) [Wayland] Wake the idle GUI on input and process events earlier
- [`9fa90df5`](https://github.com/xbmc/xbmc/commit/9fa90df5ce999ae30ae28b0da928797c295f6442) [guilib] Keep GLES text geometry when the font atlas grows
- [`5ff465a6`](https://github.com/xbmc/xbmc/commit/5ff465a6e3a121bfac8ec8b45339668149331263) [guilib] Skip fully clipped textures before renderer setup
- [`17148691`](https://github.com/xbmc/xbmc/commit/171486918fc03d66bea1802e6240313a43ce1a79) [Bluray] M2TSParser: Take TrueHD's AC-3 core as data without a codec
- [`1e73b894`](https://github.com/xbmc/xbmc/commit/1e73b89434f3c5928a6e3b15ba289a0bbfe09887) [FileItem] Replace original_listitem_url with unresolved_path
- [`46560a65`](https://github.com/xbmc/xbmc/commit/46560a65129cd4e4af00ef8447958c987d84ac2b) [WASM] Add device:// for folders chosen in the browser
- [`1a4f9971`](https://github.com/xbmc/xbmc/commit/1a4f99715d4cbecb397f43fd2162470253b54665) [depends] Bump libffi to 3.8.3
- [`e975084d`](https://github.com/xbmc/xbmc/commit/e975084d6b749c432c2acd23c252009db2b7d599) [depends] Bump SQLite to 3.55.0
- [`496fbd10`](https://github.com/xbmc/xbmc/commit/496fbd10e60dbe1190fb33f56ebb617dc44257b8) [depends] Bump Python to 3.15.3
- [`3050c668`](https://github.com/xbmc/xbmc/commit/3050c66801c90a57e65567cd4c9e82f861ddb5a1) [depends] Bump PyCryptodome to 4.8.0
- [`ed841ada`](https://github.com/xbmc/xbmc/commit/ed841adaa6057f1e567db4ef2d2422655bc23c27) [depends] Bump PCRE2 to 10.50
- [`0e4dadd2`](https://github.com/xbmc/xbmc/commit/0e4dadd2b8403a3aa85c6865ae68a960824b23e9) [depends] Bump Samba to 4.25.4
- [`a5ad75ed`](https://github.com/xbmc/xbmc/commit/a5ad75ededec32d2b3518a0704ca047bf994c7d5) [depends] Bump FlatBuffers to 26.12.11
- [`722ba9f8`](https://github.com/xbmc/xbmc/commit/722ba9f882db9379e95def39fd5baa682f29271b) [depends] Bump curl to 8.24.0
- [`b61419fb`](https://github.com/xbmc/xbmc/commit/b61419fb6cde280243e396d85b841d6e85fac9c7) [depends] Bump libgcrypt to 1.12.5
- [`900a0a6a`](https://github.com/xbmc/xbmc/commit/900a0a6a6f85bbf7610c07902693b59323bdaec0) [depends] Bump libjpeg-turbo to 3.2.2
- [`20c3a2c1`](https://github.com/xbmc/xbmc/commit/20c3a2c10438844bc0ca5e0b580b69e8e60e36c6) [depends] Bump eudev to 3.3.2
- [`50175ac2`](https://github.com/xbmc/xbmc/commit/50175ac236659977448f5f6829ebc3d53406d18e) [depends] Bump libxkbcommon to 1.13.3
- [`9c8332b9`](https://github.com/xbmc/xbmc/commit/9c8332b991b5b7553f8ffe25362611418771f0fb) [depends][native] Bump rustup to 1.29.4
- [`1d086879`](https://github.com/xbmc/xbmc/commit/1d0868794f6f02062ba3fdddf50642f050c7e9b9) [depends][native] Bump Rust toolchain to 1.100.1
- [`b474b82f`](https://github.com/xbmc/xbmc/commit/b474b82f1631938a17fc07161843f9e2f0233cc6) [VideoPlayer] Do not demux the interactive graphics of a Blu-ray menu
- [`7ce50910`](https://github.com/xbmc/xbmc/commit/7ce5091040c067452045f5e8af3d9728149a75fe) [WASM] List device folders as local drives
- [`fbb291d2`](https://github.com/xbmc/xbmc/commit/fbb291d2302b8385275b3defb0a7ea8099da99df) [WASM] Add "Add folder from this device..." to the file browser
- [`9d6e9569`](https://github.com/xbmc/xbmc/commit/9d6e9569a199d3cebdc0dd483029a4a941313aec) [WASM] Allow removing a chosen device folder
- [`631da19d`](https://github.com/xbmc/xbmc/commit/631da19d00f975f1077482cad446bcad85c4f537) [dialogs] Media source: Replace an edited path's item
- [`f0d5005a`](https://github.com/xbmc/xbmc/commit/f0d5005ac23bd07dc124030c27edfbb125da9f10) [filesystem] Replace listed items instead of changing their paths
- [`39c15d53`](https://github.com/xbmc/xbmc/commit/39c15d53e2ae52fa51df2ed900588efd1afdd330) [filesystem] Copy DAV and UPnP items under their listing path
- [`eadf3a0d`](https://github.com/xbmc/xbmc/commit/eadf3a0de27525a1b09080fbc09b4f80335795e4) [FileItem] Add a constructor for an add-on's item under a path
- [`8ca71751`](https://github.com/xbmc/xbmc/commit/8ca71751e1153f85b5d7c282764b69401b040dbb) [filesystem][playlists] Create RSS and PLS items under their path
- [`6c2e4767`](https://github.com/xbmc/xbmc/commit/6c2e4767d8bba617e2761f161b96d832e1133f90) [Music] Look up a cue sheet track's tag by its start offset
- [`07a7cb04`](https://github.com/xbmc/xbmc/commit/07a7cb04a3ddca842221b7dbf21416bf7519b194) [filesystem] Normalize VFS archive items by copying them
- [`115bea21`](https://github.com/xbmc/xbmc/commit/115bea212b44cb56c3621635bb94750e6556166d) [Video] Give new items their path when constructing them
- [`6aae4b09`](https://github.com/xbmc/xbmc/commit/6aae4b0976c505166e6ed02e87117cfffe059897) [Bluray] Report a 3D player so that a 3D disc's menu plays
- [`a930e40f`](https://github.com/xbmc/xbmc/commit/a930e40fddad3a24b7510697eb37c66d4de6f293) [depends] Fix libgcrypt assembly on iOS and tvOS
- [`a0ae470a`](https://github.com/xbmc/xbmc/commit/a0ae470a02a33515d593aa04d8ca4494b2d880c3) [depends] Publish verified tarballs atomically in the shared cache
- [`ed7ffd4c`](https://github.com/xbmc/xbmc/commit/ed7ffd4c33655e771dc3b8f71db137abaa404c3b) [video] Copy items under their new path instead of changing it
- [`77a4ad5a`](https://github.com/xbmc/xbmc/commit/77a4ad5a0d66c7c04470609ba0fa9b05d80a874e) [GUI] Use the login just entered when the file browser lists again
- [`67d96b6a`](https://github.com/xbmc/xbmc/commit/67d96b6af525b51c7bdb89cbc345f7cec3007cae) [VideoRenderers][MediaCodec] Rebuild the MediaCodec renderer when the buffer type changes
- [`17e7a055`](https://github.com/xbmc/xbmc/commit/17e7a055d0ad3015cae02f808971516c9aea75f4) [DVDCodecs][MediaCodec] Render rotated videos with EGL on TVs
- [`0134b637`](https://github.com/xbmc/xbmc/commit/0134b637f8b231fbbec7df5ae55987610c1b409d) [VideoRenderers][MediaCodec] Drop the unused surface rectangle widening
- [`3f8c1901`](https://github.com/xbmc/xbmc/commit/3f8c19018013430a6edcc261e9ddcc2171e9f9e2) [video] Give local helper items their path when constructing them
- [`168469a3`](https://github.com/xbmc/xbmc/commit/168469a3acff5e2835b6ca879b335681a6f8bc64) [video] Do not change the path of items given to helpers
- [`cdcf83b7`](https://github.com/xbmc/xbmc/commit/cdcf83b7a5dbe3aa3324ee47c707ffe8d18c74f6) [video] Replace rewritten list items with copies under their new path
- [`bd812493`](https://github.com/xbmc/xbmc/commit/bd812493edb3b046588c6fa877327fe45b85fd92) [music] MusicDatabase: Create song items with their path
- [`39a65773`](https://github.com/xbmc/xbmc/commit/39a657734356a6b3686e3955a0db971e29d8d9c7) [json-rpc] Replace items instead of changing their path
- [`d8cf7ec7`](https://github.com/xbmc/xbmc/commit/d8cf7ec76fd288c5ccff91679c0931e23de48333) [PVR] Create timer items with their listing path
- [`9f1904b0`](https://github.com/xbmc/xbmc/commit/9f1904b0697a03e798df0719f48ff556c0b4a2d8) [FileItem] Create items with their final path
- [`0ef8cbfe`](https://github.com/xbmc/xbmc/commit/0ef8cbfe8952b80304a7cc1d43d44797a6ef7502) [NFS] Keep reads in flight ahead of a reader of whole chunks.
- [`8fa94df5`](https://github.com/xbmc/xbmc/commit/8fa94df50bed14cf56ffc388d9ef7999ba64fa25) [Bluray] Count a menu shown outside the top menu title as a menu
- [`0d304a9f`](https://github.com/xbmc/xbmc/commit/0d304a9f8a15c637d56aa818c2adae186cca84ca) [VideoPlayer] Keep whether a Blu-ray menu shows subtitles
- [`aba3b7cf`](https://github.com/xbmc/xbmc/commit/aba3b7cf5d759c046b727f960a7fd2b4ce0aa638) [Bluray] Keep playing a disc without titles when its menu is asked for
- [`4d17f6d0`](https://github.com/xbmc/xbmc/commit/4d17f6d0631887fe1112f74b6eb37967b6e1409b) [filesystem][upnp] Create parsed items with their path
- [`11063c50`](https://github.com/xbmc/xbmc/commit/11063c5040b42c52a0c0246d2702f8d4a1367efe) Merge pull request #30676 from alephnot/pr/addon-installer-job-fixes
- [`2b10a86b`](https://github.com/xbmc/xbmc/commit/2b10a86be5637fcb29c7b05c4c49d28f745af4dc) Merge pull request #31433 from ksooo/fileitem-pvr-timer-items
- [`022265ee`](https://github.com/xbmc/xbmc/commit/022265eef8374c7fb42d16a24689976e87afc9ac) Merge pull request #31348 from ksooo/fileitem-dialog-paths
- [`fd5bf50e`](https://github.com/xbmc/xbmc/commit/fd5bf50e52abfaa7bef8b621386dbaaab81e2cd3) Merge pull request #31379 from ksooo/fileitem-ctor-video
- [`dd035cea`](https://github.com/xbmc/xbmc/commit/dd035ceaefc3e1a1a9502bfa61bff81eee7e85ff) Merge pull request #31393 from ksooo/fileitem-unresolved-path
- [`722d2803`](https://github.com/xbmc/xbmc/commit/722d2803f675a609cbc531e331aa46e68bb5d836) Merge pull request #31394 from ksooo/fileitem-listing-copies
- [`9b0ef560`](https://github.com/xbmc/xbmc/commit/9b0ef560c13ca1741b863f5a0004ea20c5030cff) Merge pull request #31377 from 78andyp/m2ts-core-codec-id
- [`8e511a8f`](https://github.com/xbmc/xbmc/commit/8e511a8fddb61064eeadb26b50413d7738492941) Translated using Weblate (Spanish (Spain) (es_es)) (#31438)
- [`1b3dd6a3`](https://github.com/xbmc/xbmc/commit/1b3dd6a3f3d31a78fa95b2f5422f0de4132b39ab) [Windows] Update TexturePacker tool and required dependencies
- [`5e6d695e`](https://github.com/xbmc/xbmc/commit/5e6d695eef2a097eb2eccc49f11da25ec9434f31) [Video] Look in a .tar.gz beside a video, not play it as its audio.
- [`ff699b41`](https://github.com/xbmc/xbmc/commit/ff699b419acd347b66b7d4d34239e525924a5b68) Merge pull request #31248 from sundermann/cmake-addon-api-scan
- [`e2f9c8a6`](https://github.com/xbmc/xbmc/commit/e2f9c8a626571bc1cd8cc8ebf1e7c0f6fe37e5c7) VideoPlayer: play Dolby Vision through Media Source Extensions
- [`e5235aa7`](https://github.com/xbmc/xbmc/commit/e5235aa74d58c0ee9749fc06572df2c86cba9623) Merge pull request #31411 from 78andyp/nfs-reads-in-flight
- [`a0637403`](https://github.com/xbmc/xbmc/commit/a0637403b24bd5bed6cb9a0115b8d3283d72bf4b) Merge pull request #31286 from ksooo/activeae-sync-early-start
- [`5af25a64`](https://github.com/xbmc/xbmc/commit/5af25a6487634711e9f72e4d49eddb013568e959) Merge pull request #31370 from sundermann/gles-texture-precision
- [`2c030a64`](https://github.com/xbmc/xbmc/commit/2c030a64b7b7406e8c616391c7e58c1d0146f0da) Merge pull request #31371 from sundermann/gles-fast-texture
- [`f1a68973`](https://github.com/xbmc/xbmc/commit/f1a6897321c0a63c5942e2c992c82ba779fcbabc) Merge pull request #31373 from sundermann/font-cache-animations
- [`db3679f5`](https://github.com/xbmc/xbmc/commit/db3679f51995627e0fc55298b6398555f7af987e) Merge pull request #31374 from sundermann/wayland-input-latency
- [`03efe3d2`](https://github.com/xbmc/xbmc/commit/03efe3d2a216bbdad6884982819252afee189365) Merge pull request #31375 from sundermann/gles-skip-clipped-textures
- [`cc68354b`](https://github.com/xbmc/xbmc/commit/cc68354b41273b8b59c97e8fd06b16f4070f9ac3) Merge pull request #31376 from sundermann/gles-font-atlas-growth
- [`63483ccf`](https://github.com/xbmc/xbmc/commit/63483ccf364acb6e0f8fdf6496cef0b7cbc490f2) [WASM] Report the HDR types of the display
- [`b74ba4e5`](https://github.com/xbmc/xbmc/commit/b74ba4e5a70613f562dc9844e050a0e62d36b98f) [guilib] Avoid redrawing labels while waiting to scroll
- [`cbfa8945`](https://github.com/xbmc/xbmc/commit/cbfa8945ec141adbdb64b8d8e500c126b32b66ff) [FileItem] Give items made from a library tag their path when constructing them
- [`7a9e8a94`](https://github.com/xbmc/xbmc/commit/7a9e8a9404e5d43888f44b01a32eb299d8134e35) Merge pull request #31410 from sundermann/depends-bumps-2026-12-18
- [`a0519d28`](https://github.com/xbmc/xbmc/commit/a0519d285e1086ccc4210ecc75d60a1475713e62) Merge pull request #31414 from ksooo/music-loadmusictag-start-offset
- [`4377d5d8`](https://github.com/xbmc/xbmc/commit/4377d5d8517a05f47aa2f85639a55b059703e618) [FileItemList] Do not update ".." with the item it leads back to
- [`8a05bf22`](https://github.com/xbmc/xbmc/commit/8a05bf2235d193f44e8838b99c17ba57d2ebeaed) [Music] Info dialog: Do not change the item's path to browse for art
- [`57f086d4`](https://github.com/xbmc/xbmc/commit/57f086d4b17aab4779519c5fafe12bc94e30c39b) [Music] Do not change the path of cue sheet tracks to count their plays
- [`c5d65b19`](https://github.com/xbmc/xbmc/commit/c5d65b19439d7bf944c0d414f00df94b7c46de3b) Merge pull request #30886 from clementperon/upstream/wasm-device-folder
- [`d82229ad`](https://github.com/xbmc/xbmc/commit/d82229ad66cf6076dfef75d65e9ce29872d97f25) Merge pull request #31396 from ksooo/fileitem-copy-new-path
- [`84a36094`](https://github.com/xbmc/xbmc/commit/84a3609449228e03df92fbb180db464a4f4c9c06) Merge pull request #31397 from ksooo/fileitem-parsed-items
- [`b1c208fe`](https://github.com/xbmc/xbmc/commit/b1c208fe6d1df7599c8b19ece41763cea94e2fa7) Merge pull request #31418 from ksooo/fileitem-vfs-wrapper-items
- [`f3a4206d`](https://github.com/xbmc/xbmc/commit/f3a4206de62f7f1541b6a666f8d05425c0851442) Merge pull request #31422 from ksooo/fileitem-video-copies
- [`dca5ee1c`](https://github.com/xbmc/xbmc/commit/dca5ee1c16da416e45758c1acf17468dee058a08) Merge pull request #31426 from ksooo/fileitem-video-local-items
- [`f5e7857b`](https://github.com/xbmc/xbmc/commit/f5e7857b585edc66baf2e71ff344dcc1aafb7851) Merge pull request #31427 from ksooo/fileitem-video-list-rewrites
- [`44af7b2e`](https://github.com/xbmc/xbmc/commit/44af7b2e236e399a616a7878bedb966ee70c5d80) Merge pull request #31428 from ksooo/fileitem-video-helpers
- [`f991faa0`](https://github.com/xbmc/xbmc/commit/f991faa072ff2fd0d2387425bfbdb413647bbd0e) Merge pull request #31429 from ksooo/fileitem-music-dataset-items
- [`8c7f0c27`](https://github.com/xbmc/xbmc/commit/8c7f0c2776e772e1a0dff29e88cc117147e4078b) Merge pull request #31431 from ksooo/fileitem-jsonrpc-copies
- [`1851aa30`](https://github.com/xbmc/xbmc/commit/1851aa30bd00b5a12c644bff1e138d255686e223) Merge pull request #31432 from ksooo/fileitem-misc-final-paths
- [`17067060`](https://github.com/xbmc/xbmc/commit/1706706067bfdd8f23bbeb650b22f97e63481785) [VideoPlayer] Seek external audio files only where the video goes.
- [`3c491537`](https://github.com/xbmc/xbmc/commit/3c4915375cda86dfe77f1e5d5b23716bb8cc3fd7) [Subtitles] Fix defaultStyle string leaks in Libass
- [`6aa08afa`](https://github.com/xbmc/xbmc/commit/6aa08afa67a0cd5851cd2c1c11b3d08af780e1e7) [Subtitles] Fix DeleteEvents bounds in Libass
- [`d0d6fd0f`](https://github.com/xbmc/xbmc/commit/d0d6fd0f22c5fa803752305140f7c1992f817bda) [VideoPlayer] Snapshot CVideoSettings once in frame output paths
- [`da948e74`](https://github.com/xbmc/xbmc/commit/da948e74b6a742701842ddd2097afa4d35f250a8) [VideoPlayer] Skip redundant SetRenderClockSync updates in CProcessInfo
- [`33d37604`](https://github.com/xbmc/xbmc/commit/33d37604daa32f1d2d52c036267d58c548bb90dd) [Android] Preserve overlapping sleep/wake power transitions
- [`d535e14b`](https://github.com/xbmc/xbmc/commit/d535e14b9b59ce91a5d3b4cd57643bb46b2ca894) [docs] Record agreement on the design process
- [`7c474f1e`](https://github.com/xbmc/xbmc/commit/7c474f1edf7ea618151c111cf4068c26d21090c0) [docs] Adopt the agreed design process (#31203)
- [`7e16ff01`](https://github.com/xbmc/xbmc/commit/7e16ff0140c6338eacacb6eaec14dbf8f8b15623) Merge pull request #30499 from mskpluk/nvdec
- [`8f914d5b`](https://github.com/xbmc/xbmc/commit/8f914d5b30d5320a3fd63908f34495e4a5a58451) [video] Info dialog: Give a refreshed library item the path of its new id
- [`84323838`](https://github.com/xbmc/xbmc/commit/8432383827b23e7f04e3a911e1d4098ed64b07f0) [video] Keep the path of items given season and set details
- [`65daca88`](https://github.com/xbmc/xbmc/commit/65daca8852c85adebd62b291afb3854fc00cbe5a) [filesystem] Include sys/socket.h in TestCurlFile
- [`181ef645`](https://github.com/xbmc/xbmc/commit/181ef645e67e0c7e0a7812fdcbcac87c9e4e8544) Merge pull request #31177 from garbear/battery-colors
- [`6e9eedd2`](https://github.com/xbmc/xbmc/commit/6e9eedd228d1491a50e44ae5c21406a7ab738db2) Merge pull request #31389 from 78andyp/bluray-menu-fixes
- [`57bc201a`](https://github.com/xbmc/xbmc/commit/57bc201a31c142795758414886330dd9cddf378f) Merge pull request #31423 from 78andyp/filebrowser-login-credentials
- [`aeb031f8`](https://github.com/xbmc/xbmc/commit/aeb031f84d264bb5bd86ab554de3bea0dd5bc163) [VideoPlayer] Cancel the jobs when the TestVideoPlayer suite ends
- [`005cb9ef`](https://github.com/xbmc/xbmc/commit/005cb9ef90ad3a8dfad644eaa5613fac07c2b2f0) Merge pull request #31256 from cheeeee/win32-stat-readonly-open
- [`77493ba2`](https://github.com/xbmc/xbmc/commit/77493ba29b42eb40801ca1ce0865393163d0e2e2) Merge pull request #31231 from cheeeee/subtitles-libass-leaks-bounds
- [`2b45d92e`](https://github.com/xbmc/xbmc/commit/2b45d92eafdc344e5f271832f448311b69928c2e) Merge pull request #31439 from thexai/texturepacker
- [`d5cc8b33`](https://github.com/xbmc/xbmc/commit/d5cc8b33857f3104e2b8dc8c5249a0e8f04798db) Merge pull request #31149 from cheeeee/android-sleep-wake-fixes
- [`1e10acdb`](https://github.com/xbmc/xbmc/commit/1e10acdb8f0e06ff0149589cb5b2949e543879ca) Merge pull request #31282 from cheeeee/dvdmessagequeue-deque
- [`35f21853`](https://github.com/xbmc/xbmc/commit/35f21853fdbab3a8aa7c7ac1881d3e9f63fb16d4) Merge pull request #31372 from sundermann/guilib-scroll-delay
- [`662a28ac`](https://github.com/xbmc/xbmc/commit/662a28aceb67015a4e3c092e8dcc576a45ad986d) Merge pull request #31279 from cheeeee/demux-ffmpeg-sidedata
- [`368b19f5`](https://github.com/xbmc/xbmc/commit/368b19f58df22a58cd919705230157bee408fd75) [depends][configure] Align configure summary output and wrap long values
- [`6b4d7521`](https://github.com/xbmc/xbmc/commit/6b4d7521b387e9f3180ccd18f6e97ade5775774f) Merge pull request #31465 from lrusak/freebsd-curlfile-test-includes
- [`03242b20`](https://github.com/xbmc/xbmc/commit/03242b20e668aa5e88cd395e39f27332f337123e) Merge pull request #31430 from ksooo/fileitem-parsed-network-items
- [`5e25058f`](https://github.com/xbmc/xbmc/commit/5e25058f9a603cd776c2fdcb8040dc76eed64b87) Merge pull request #31342 from ksooo/fileitem-music-paths
- [`867d3f53`](https://github.com/xbmc/xbmc/commit/867d3f533f4445208c00b36257df154fa069a86e) Merge pull request #31152 from sundermann/cxx23
- [`adcd02c0`](https://github.com/xbmc/xbmc/commit/adcd02c0c7d1973a5e4f9469ba418cdcdfe574a4) [Music] Count a cue sheet track's play by its start offset
- [`7e284060`](https://github.com/xbmc/xbmc/commit/7e284060142bbfc8b78de6c45c8676b25b58c45e) [depends][python3] Fix socket netdb_lock crash with subinterpreters
- [`5a3138c2`](https://github.com/xbmc/xbmc/commit/5a3138c2a8d4c52ef005b3803fea95f5bdf513f2) Merge pull request #31424 from sasha-spb-ru/fix-android-tv-video-rotation
- [`656fb9e0`](https://github.com/xbmc/xbmc/commit/656fb9e0119b3e16b97dd09a60d9f94283b46b93) [WASM] Keep the preloaded filesystem LZ4-compressed in memory
- [`55eafbce`](https://github.com/xbmc/xbmc/commit/55eafbce6a1845fc6259301690921b45197d2d31) [WASM] Build only the FFmpeg filters, encoders and muxers Kodi uses
- [`8f4fb990`](https://github.com/xbmc/xbmc/commit/8f4fb9902ec323307f7047b4d1f3b9869c22f688) Merge pull request #31416 from ksooo/fileitem-refreshed-item-path
- [`bc8b92c1`](https://github.com/xbmc/xbmc/commit/bc8b92c1c93223c5a864c292732ec31dc01fdccb) Merge pull request #31436 from ksooo/fileitem-season-set-details
- [`15e4d0bb`](https://github.com/xbmc/xbmc/commit/15e4d0bbe3e72b27bc01ee1bb797854f36a2e7bb) Merge pull request #31470 from joseluismarti/configure
- [`be772283`](https://github.com/xbmc/xbmc/commit/be772283aa1b0451874e3dc4a4d1a330204e7dba) [interfaces][legacy] Set the path of a listitem through the ListItem
- [`5c36b936`](https://github.com/xbmc/xbmc/commit/5c36b9368bfbfd4fe9c812b06b6e6af10495e22b) Merge pull request #31471 from ksooo/python-socket-netdb-lock
- [`22b28e19`](https://github.com/xbmc/xbmc/commit/22b28e19827a2e896df1aa3aa69c9f15e93855fa) [FileItem] Replace the current directory item of the file browsers
- [`f4d72027`](https://github.com/xbmc/xbmc/commit/f4d72027a56cb31ab661c91402d221fc8a9ab1ee) [GUIMediaWindow] Replace folder items to apply the filter option
- [`325ba201`](https://github.com/xbmc/xbmc/commit/325ba2018256c800ce47a5fff0e69a019cd8d5d3) [FileItem] Give new items their path when constructing them
- [`e9be5503`](https://github.com/xbmc/xbmc/commit/e9be5503b11481b4d77955954c0911bd5c9e23a3) [test] Give file items their path when constructing them
- [`3e647395`](https://github.com/xbmc/xbmc/commit/3e647395f9d24a441dedfa3aaae6abddd1036c95) [VideoPlayer] CC: Don't report a 708 screen that stays empty
- [`47547834`](https://github.com/xbmc/xbmc/commit/47547834b456401dfd25a0184527495e0eb99c36) [VideoPlayer] CC: Clear a 708 caption when the screen empties
- [`3edc6be3`](https://github.com/xbmc/xbmc/commit/3edc6be3d2693137711c934dbf367a0a2c07ab87) [VideoPlayer] CC: Ignore a 708 CR when there's no current window
- [`7f9e0895`](https://github.com/xbmc/xbmc/commit/7f9e0895ae020749b0545669fe18edb0da62af72) [VideoPlayer] CC: Scroll a 708 window only on a CR on its last row
- [`0cbec33d`](https://github.com/xbmc/xbmc/commit/0cbec33d04b2070622b6511017901dc6f4e1adb1) [VideoPlayer] CC: Act on a repeated 708 DefineWindow
- [`f7824056`](https://github.com/xbmc/xbmc/commit/f78240569f75ab56db45e9cb142f2f0307edb2b3) [VideoPlayer] CC: Keep a 708 window on the screen grid
- [`4e198055`](https://github.com/xbmc/xbmc/commit/4e1980553e9af1d17721efc8f316c75f150163f9) [VideoPlayer] CC: Show 708 text written into any visible window
- [`661fbc75`](https://github.com/xbmc/xbmc/commit/661fbc75f377f736ec3d1ccb963881a99e5185bf) [VideoPlayer] CC: Drop the 608 stream when 708 captions replace it
- [`f9669b67`](https://github.com/xbmc/xbmc/commit/f9669b67d8ebad11811fe0b725f2b0f75cd51f62) [addons] Remove installed add-ons of a removed type
- [`5b4e4580`](https://github.com/xbmc/xbmc/commit/5b4e4580bcbfa5ad86ec02b455f9db820823220b) Update translation files (#31474)
- [`660d75f0`](https://github.com/xbmc/xbmc/commit/660d75f057acf0a41eb0eb80b4be7aa7841ce567) [WASM] addon_exports.py: add to the export lists by default
- [`816895ee`](https://github.com/xbmc/xbmc/commit/816895eef653eb801a5c763a4c146b0b9ba86531) [WASM] Regenerate the symbols exported to binary add-ons
- [`1418b87f`](https://github.com/xbmc/xbmc/commit/1418b87f3215b3b3baf6c270fb279818cc568b00) Merge pull request #30601 from clementperon/upstream/wasm-lz4-package
- [`cd5522a2`](https://github.com/xbmc/xbmc/commit/cd5522a26d60415908bb1d8a60cf0f2967b98a47) [JSONRPC] Only warn about a type that can't be parsed at all
- [`740d0355`](https://github.com/xbmc/xbmc/commit/740d0355cbadc900da78786a71554a855a334f42) bump libandroidjni
- [`b9e7ccfe`](https://github.com/xbmc/xbmc/commit/b9e7ccfeba062459eb9fece9cfe22c014de1684e) wasm/filesystem: report an HTTP status line for XHR files
- [`2eabd40d`](https://github.com/xbmc/xbmc/commit/2eabd40d72aa8fe2c1835280f49fec54943a52b7) [Android] Replace direct JNI call with CJNIPowerManager.isInteractive
- [`1479740a`](https://github.com/xbmc/xbmc/commit/1479740ad30203e8b669f6383d6830d8a79c82d5) Merge pull request #31449 from ksooo/music-playcount-start-offset
- [`58953558`](https://github.com/xbmc/xbmc/commit/589535584b4795314d5fb8d0883274170080cf76) wasm/filesystem: report the download speed of XHR files
- [`e3cee0ae`](https://github.com/xbmc/xbmc/commit/e3cee0ae0961290e965cb87ee8604cc3a1d2180d) VideoPlayer: report the display resolution to input streams on wasm
- [`c1972f6e`](https://github.com/xbmc/xbmc/commit/c1972f6e4730c10e3379e6a5a1590818faeb86a6) Merge pull request #31444 from 78andyp/multisource-seek-main
- [`99c00925`](https://github.com/xbmc/xbmc/commit/99c009258df2e71be7810ff19c763f404357bec4) Merge pull request #31443 from 78andyp/archive-compound-associated
- [`af4f2443`](https://github.com/xbmc/xbmc/commit/af4f2443ce641c49ccdac4bdb3d67df528beaebf) [VideoPlayer] Offer no seek where the demuxer can't make one.
- [`43d94222`](https://github.com/xbmc/xbmc/commit/43d9422213f8e36de661d91234fffae9de6edff3) [Video] Keep a DVD's play count on the drive's file
- [`8b65e5bf`](https://github.com/xbmc/xbmc/commit/8b65e5bfa6fe1de82722d968c18afada14f408d9) [addons] Say when a repository does not support this Kodi version
- [`6862bd82`](https://github.com/xbmc/xbmc/commit/6862bd82aae5b33bbeed229cd1a1b7b3d9bd0f8f) Merge pull request #31468 from lrusak/testvideoplayer-cancel-jobs
- [`75e516dd`](https://github.com/xbmc/xbmc/commit/75e516ddd225e7c6d78754a4f22e2fcfdb572078) Merge pull request #31421 from ksooo/fileitem-tag-path-items
- [`111d1105`](https://github.com/xbmc/xbmc/commit/111d11054949ef66589975c926fb99be7eb8b652) Merge pull request #31478 from ksooo/fileitem-wasm-new-items
- [`d2646d82`](https://github.com/xbmc/xbmc/commit/d2646d82fabfa8ac599ce37074096d1511b8222e) Merge pull request #31479 from ksooo/fileitem-legacy-listitem-path
- [`a95f94a3`](https://github.com/xbmc/xbmc/commit/a95f94a39f195d5e46924cbf856cb45828b8ecb9) Merge pull request #31480 from ksooo/fileitem-browser-directory-items
- [`10cde998`](https://github.com/xbmc/xbmc/commit/10cde9981d13f30051d5ba374f629db8f72735f4) Merge pull request #31481 from ksooo/fileitem-filter-folder-items
- [`b8b3b6b3`](https://github.com/xbmc/xbmc/commit/b8b3b6b36edb09a53e1c6e9d3cf878125943a578) Merge pull request #31482 from ksooo/fileitem-test-items
- [`866c9dcd`](https://github.com/xbmc/xbmc/commit/866c9dcd60775b4f4055f4ef3fb9f7ac881badd1) Merge pull request #31484 from ksooo/addons-remove-removed-types
- [`b427f304`](https://github.com/xbmc/xbmc/commit/b427f3042842d0f4a12f9300aacb787a0be3f316) Merge pull request #31489 from ksooo/jsonrpc-deferred-type-warning
- [`d368f1c9`](https://github.com/xbmc/xbmc/commit/d368f1c9446e6c09e9c07280f7918cc8b3f88185) Merge pull request #31491 from joseluismarti/CJNIPowerManager
- [`fb4574df`](https://github.com/xbmc/xbmc/commit/fb4574df6a927e22d15a7dee048de4ed9574789c) Merge pull request #31275 from cheeeee/android-audiotrack
- [`8ee5d8a3`](https://github.com/xbmc/xbmc/commit/8ee5d8a3037a240b83888c8f2f55a2cb503bdcd1) Merge pull request #31146 from cheeeee/videoplayer-info-updates
- [`3e66ea15`](https://github.com/xbmc/xbmc/commit/3e66ea15e76789452e1ad711ae473c6fb72c833d) Merge pull request #31306 from alephnot/repo-version-gate-message
- [`658d49a2`](https://github.com/xbmc/xbmc/commit/658d49a2ff4ab65e9735d1cd56b0b7a3e4e73eb1) Merge pull request #31295 from popcornmix/drm-crtc-rect-unaligned
- [`916bc2ff`](https://github.com/xbmc/xbmc/commit/916bc2ff5dfc4720c182332fa4c859969b37e23e) Merge pull request #31014 from 78andyp/cc708-decoder-fixes
- [`23c21638`](https://github.com/xbmc/xbmc/commit/23c216387979506c27c9e7cc67a8d4de7ce0f2b9) Merge pull request #31445 from 78andyp/demux-canseek
- [`006bd458`](https://github.com/xbmc/xbmc/commit/006bd4585835b5518296b8a63934da96e21d42cf) Merge pull request #31454 from 78andyp/dvd-play-count-drive-file
- [`b3588e6f`](https://github.com/xbmc/xbmc/commit/b3588e6f8f68ebb6540baa47e43afcbfabecbfb8) Merge pull request #30600 from clementperon/upstream/wasm-ffmpeg-allowlist
- [`4892f8cb`](https://github.com/xbmc/xbmc/commit/4892f8cb752542c00c76497d6eafabf684675747) Merge pull request #31446 from clementperon/upstream/wasm-mse-dolby-vision
- [`55107bcf`](https://github.com/xbmc/xbmc/commit/55107bcf5df104b3d0f859793a587a5e45a24a1c) Merge pull request #31477 from clementperon/upstream/wasm-addon-exports-pvr
- [`a3a5fb2c`](https://github.com/xbmc/xbmc/commit/a3a5fb2c656ed8a3359b29a3441f7cc740b1f620) Merge pull request #31495 from clementperon/upstream/wasm-adaptive-selection
- [`575c8718`](https://github.com/xbmc/xbmc/commit/575c8718ae134cfb098306a1577fe20f8bbc040f) Merge pull request #31490 from clementperon/upstream/wasm-xhr-status-line

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/c20f23af...575c8718)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261221-575c8718-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261219-c20f23af

**Homebrew Version:** `23.26.353`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-19 08:19:40 PST`

**Commits:** 256

### All Commits

- [`f8eea96d`](https://github.com/xbmc/xbmc/commit/f8eea96d9d3aa60c0399313f8f6e6a11f816be7a) [addons][CRepositoryUpdater] Don't hold the lock while installing updates
- [`e39dea92`](https://github.com/xbmc/xbmc/commit/e39dea9258379be2c9d5777fc185b1afdb574013) Add artist sort-name parsing to scraper metadata
- [`29f9db02`](https://github.com/xbmc/xbmc/commit/29f9db024fa211ef2525348e889ed81b602b407b) [VideoPlayer] MediaCodec: signal HLG in the HEVC SPS
- [`2d87e4ad`](https://github.com/xbmc/xbmc/commit/2d87e4adbb2094ee3bda87dbe497cbbb9871fd71) RepositoryUpdater: drop jobs rejected by a stopped JobManager
- [`137ecdef`](https://github.com/xbmc/xbmc/commit/137ecdef02ae7693a8464e9f25f324b6f8f87b71) [filesystem][CCacheStrategy] Synchronize cache position access
- [`6d761f18`](https://github.com/xbmc/xbmc/commit/6d761f18a39472ed0de88b972d179c0967356de2) RepositoryUpdater: cover jobs aborted at shutdown
- [`8dced9af`](https://github.com/xbmc/xbmc/commit/8dced9af43ade6f79d873c4cfcdb920a641a972a) [addons] Null-check restart callback in CAddonStatusHandler
- [`86b3ae67`](https://github.com/xbmc/xbmc/commit/86b3ae6738ac5525e62ce6220522d1f5433b8675) [addons] Lock m_critSection in CBinaryAddonManager::ReleaseAddonBase
- [`1b59dc8b`](https://github.com/xbmc/xbmc/commit/1b59dc8b445566f1be603a082d5b177ce584923e) RepositoryUpdater: attach progress from the job, not a stored pointer
- [`ba04594b`](https://github.com/xbmc/xbmc/commit/ba04594b9b1a701fdb9ee26e67b6defde4b82a52) [addons] Skip repository directories with invalid digest configuration
- [`6615c0d8`](https://github.com/xbmc/xbmc/commit/6615c0d8204e60da22d6a06f64600e6c40464bc1) [SeekHandler] Fix labels for custom seek steps
- [`63dc7390`](https://github.com/xbmc/xbmc/commit/63dc7390781cd70e1c3c150e60f01f9b1da80948) [Network] CGUIDialogNetworkSetup: wrong translation used on error
- [`0e829668`](https://github.com/xbmc/xbmc/commit/0e829668d7db648d88c1663c18afafe082ad8fa1) [windowing][wasm] Pass touch input to the generic touch handler
- [`d8f271b5`](https://github.com/xbmc/xbmc/commit/d8f271b5b94149f44246c44eef8a21f1ca39d56f) [Subtitles] Release raw SSA stream buffer after libass track creation
- [`9513d8a2`](https://github.com/xbmc/xbmc/commit/9513d8a201ed5d93d35d77a28e75b8c88549296c) [Subtitles] Free temporary buffers and avoid copies when loading streams
- [`c1275c68`](https://github.com/xbmc/xbmc/commit/c1275c68da86206244a6181bdacbdb93259f8325) [Subtitles] Cap libass bitmap cache to 64 MiB
- [`784f508c`](https://github.com/xbmc/xbmc/commit/784f508c83af94401610492fa828327aa7da87ba) [UDF] Keep a disc image's volume mounted only once it is read
- [`cc3adde9`](https://github.com/xbmc/xbmc/commit/cc3adde944feb82d61e9c2064ecc9cf8337b281e) TextureCache: wait for the image-clean job, not the progress dialog
- [`ed0dd81a`](https://github.com/xbmc/xbmc/commit/ed0dd81ae78f9cf9fe32e98f1d2f65cf8775c414) [Video][Database] Keep the settings of the file an item moves onto
- [`51cb1cf7`](https://github.com/xbmc/xbmc/commit/51cb1cf75c8baefffa5021ecf78742c11647902f) [VideoPlayer] Save a disc closed for another video as the title played
- [`2941c2e2`](https://github.com/xbmc/xbmc/commit/2941c2e2460e3cc6e0460f403716ef6a1f477842) [VideoPlayer] Keep no settings for a Blu-ray closed before a title played
- [`255b1983`](https://github.com/xbmc/xbmc/commit/255b1983c8ebcb19d190eb2750823c7a8c185dde) [Video][Database] Move stream details with a statement MySQL accepts
- [`5c1e23d5`](https://github.com/xbmc/xbmc/commit/5c1e23d5fe71248445a160bca046bcd8a5c86434) [guilib] Fall back to arial.ttf for letters the font lacks
- [`4cc3bbde`](https://github.com/xbmc/xbmc/commit/4cc3bbde7cf95aa6a6e3251fd90a5f9115af3d28) [application] Release the playback start wait when quitting
- [`f29278f0`](https://github.com/xbmc/xbmc/commit/f29278f08604b1a9f1e9f371a122f4e746c1ddd1) [filesystem][CurlFile] Keep connections alive on HTTP error probes
- [`ae5f0662`](https://github.com/xbmc/xbmc/commit/ae5f0662e769ed41d3fa885ce8fd20064df5ad19) [filesystem][CFileCache] Seek the source for out-of-cache seeks with an unknown file size
- [`019e4660`](https://github.com/xbmc/xbmc/commit/019e4660a3cf2afe4c5c85dfe369a36017d8d8b1) [Windows] Drop /GL for Release binary add-ons
- [`4f9c3a53`](https://github.com/xbmc/xbmc/commit/4f9c3a536ed69ae05fd669b4aabd7718bf5954ec) [guilib] Remove unmatched glMatrixModview.Pop() in GUIFontTTFGLES
- [`80fde900`](https://github.com/xbmc/xbmc/commit/80fde90035038fb6d6e1a37c9692fed682de4432) [Android] Remove unused key-repeat polling thread from CWinEventsAndroid
- [`2c5e81c0`](https://github.com/xbmc/xbmc/commit/2c5e81c015d2cbc14fe8d61369dae57905ce7136) [AudioEngine] Fix out-of-bounds reads in CAEStreamParser::SyncTrueHD
- [`3af790de`](https://github.com/xbmc/xbmc/commit/3af790de7cf0fc60ef24f4dc7d73ecc9bd9eceba) [Android] Make m_frameTimeNanos atomic and cache rect dims in XBMCApp
- [`810b8a49`](https://github.com/xbmc/xbmc/commit/810b8a49d8bd80a40bf7212cadce30e4ffc4fbfb) [VideoPlayer] Reuse AVPacket in FFmpeg audio and video codecs
- [`67693167`](https://github.com/xbmc/xbmc/commit/67693167134c2a2584f847e805ad7156046365f8) [Subtitles] Reuse AVPacket and skip PGS zero-fill in FFmpeg overlay
- [`df256e3d`](https://github.com/xbmc/xbmc/commit/df256e3d4550b246a591889b5833ce9bfbb8d0ba) [VideoPlayer] Avoid per-frame RESOLUTION_INFO and SPU vector copies
- [`4cf89d01`](https://github.com/xbmc/xbmc/commit/4cf89d0159db24a299a84170b6b10ecce5867c43) [WSDiscovery] Use one XAddrs URL and list only computers
- [`3de3ffaf`](https://github.com/xbmc/xbmc/commit/3de3ffaf870eccd86348db8aeecf5f942bb005a0) [Zeroconf][Avahi] Ignore replies from timed-out resolves
- [`07eaf9e9`](https://github.com/xbmc/xbmc/commit/07eaf9e9df91671ef316a8385a7f070af7074901) [VideoPlayer] Probe an MP4 by its path without its protocol
- [`dfc615fd`](https://github.com/xbmc/xbmc/commit/dfc615fdd836a9655a5afe61e1ff84b1ee4b7308) [guilib] Fix origin stack imbalance in GUI control group list
- [`d59d819b`](https://github.com/xbmc/xbmc/commit/d59d819bab0b7327b280a98a6effa788126ccd89) [guilib] Report video library when only TV shows exist
- [`8ebdb88f`](https://github.com/xbmc/xbmc/commit/8ebdb88f50a07fb4a86a6041564120ca312b8bad) [Zeroconf][Avahi] Prefer an IPv4 address when resolving
- [`d58fa17c`](https://github.com/xbmc/xbmc/commit/d58fa17c0c81f26e26e6cdf0d2695d010c172676) [Zeroconf] Let RemoveServiceType remove the type
- [`36887c18`](https://github.com/xbmc/xbmc/commit/36887c18cb9f8f16e25cbadf80ca1ceafcb1c255) [Zeroconf] Report changes of the found services
- [`c1112508`](https://github.com/xbmc/xbmc/commit/c111250853e65617ce44eed95533568fd69a5990) [Zeroconf][Android] Remove lost services
- [`09b4b9bf`](https://github.com/xbmc/xbmc/commit/09b4b9bfacb0e93ba3cac5934850483091f71de3) [jobs][CJobManager] Fix cancel and merge races in job tracking
- [`e674154f`](https://github.com/xbmc/xbmc/commit/e674154f439ac7d2d912879446868edc7cd7fa2b) [DX11] Eliminate per-frame shader, buffer map, and effect lookup overhead
- [`9ad33233`](https://github.com/xbmc/xbmc/commit/9ad3323362b5efe08ac5b9634d23704d7346254b) [Windows] Build binary add-ons with Ninja
- [`8d25bdc1`](https://github.com/xbmc/xbmc/commit/8d25bdc12023486e24e6524cfdd625697beda700) [Windows] Use ccache for Ninja add-on builds
- [`6c7be19b`](https://github.com/xbmc/xbmc/commit/6c7be19b506cae800b0d8343c1d812d77c4e8aeb) [Windows] Cache installed binary add-on dependencies between builds
- [`2fa14e65`](https://github.com/xbmc/xbmc/commit/2fa14e65091dad82c8f595f8150abbcd4d6658ca) [Windows] Limit add-on builds when MAXTHREADS is unset
- [`0f169b93`](https://github.com/xbmc/xbmc/commit/0f169b93aea73f7e1777cc258a20c836b32b15f7) [GUI] Defer path updates that arrive during a listing
- [`fbc65f72`](https://github.com/xbmc/xbmc/commit/fbc65f72e0276e8bda0752c3fad00093bec0ecfa) [SMB] List servers announced over mDNS under smb://
- [`01050a70`](https://github.com/xbmc/xbmc/commit/01050a70be4a48dcdd73347e0c670f8d4ff56cbc) [GUI] Ask for a login again in the file browser
- [`d33cc81c`](https://github.com/xbmc/xbmc/commit/d33cc81ca07572aae18c1f99ec9b817904b14e82) [WSDiscovery] Don't resolve a ResolveMatches without XAddrs again
- [`7d338d32`](https://github.com/xbmc/xbmc/commit/7d338d326c9f27948a070e685390855d37bf1c6e) [WSDiscovery] Refresh smb:// when its servers change
- [`0a7376c6`](https://github.com/xbmc/xbmc/commit/0a7376c67f98ccc1c939854581255b0a14cba1a6) [addons] Fix unbounded traversal in CAddonMgr::GetDepsRecursive
- [`c98837d0`](https://github.com/xbmc/xbmc/commit/c98837d01b7699dcfcf55621b081866dd4db6015) [VideoPlayer] Reuse buffers in CPtsTracker pattern detection
- [`9c799ded`](https://github.com/xbmc/xbmc/commit/9c799dedddfc30b2a3644378d2529692db661082) [Android] Fix CJNIMediaCrypto and buffer leaks in MediaCodec audio
- [`8fe24305`](https://github.com/xbmc/xbmc/commit/8fe243052ca20ec8872eee6d6c5adfad168075dc) [Android] Pass primitives directly in MediaCodec JNI callbacks
- [`2e809a27`](https://github.com/xbmc/xbmc/commit/2e809a27924994b643776343e2a6f74cb4d2ded4) [Windows] Fix CGUIFontTTFDX waste, leaks and redundant state binds
- [`2a8cad61`](https://github.com/xbmc/xbmc/commit/2a8cad6143d0a7bb6b9faeda5c0c919c5f6590af) [VideoPlayer] Check the frame interval only between two timestamps
- [`94497b31`](https://github.com/xbmc/xbmc/commit/94497b313c8cbad0d8faefe9dc21d920102d3f14) [Android] Call UI thread callbacks through the type they are passed as
- [`a2d540ed`](https://github.com/xbmc/xbmc/commit/a2d540ed257ce8045d71dbbca9745076819bf18b) [guilib] Fix InfoBool race and per-item cache poisoning
- [`2b7c01aa`](https://github.com/xbmc/xbmc/commit/2b7c01aa54e09240a59c4d7e08a70c47ee2a6880) [Windows][DXVA] Fix leaks, double free, lock order and refs recovery
- [`a298d3bf`](https://github.com/xbmc/xbmc/commit/a298d3bf17589cc5b11b2947ffd9ac74dd5232a3) VideoPlayer: drop read-ahead data when a seek past the end forces eof
- [`10966de2`](https://github.com/xbmc/xbmc/commit/10966de2ce4f4caf8942ceb35f7a506696191964) [AudioEngine] Fix SSE ClampArray formula, clamping, and tail loop
- [`bfe625b7`](https://github.com/xbmc/xbmc/commit/bfe625b78a6e4b000f41bc974c823e1cdf149e2c) [filesystem] Fix FileCache overflow and CDoubleCache space wakeup
- [`7dc3c4c4`](https://github.com/xbmc/xbmc/commit/7dc3c4c4dd34f0e6f56e8dc13dbca358f2f9b61e) [guilib] Avoid per-frame full-list scans in list containers
- [`b44ec6e7`](https://github.com/xbmc/xbmc/commit/b44ec6e706a4a38c11b2e2a5da0495edb496b4d4) [Bluray] M2TSParser: Take stream details from FFmpeg
- [`0751ba6a`](https://github.com/xbmc/xbmc/commit/0751ba6a19bd68d07b78c43fa166a69ea168845b) [Android] Start Kodi's thread only once
- [`30bee96e`](https://github.com/xbmc/xbmc/commit/30bee96ef0ec77999777eb510c458281ce9474eb) [messaging] Don't queue a message after the messenger is cleaned up
- [`4dacddb7`](https://github.com/xbmc/xbmc/commit/4dacddb7b777f528de3cd1d7bec19710ea03dbae) depends: add a switch for the target platform
- [`b6f15c29`](https://github.com/xbmc/xbmc/commit/b6f15c29f7e2d531d44b3f8807eb9c279f3e53da) [VideoPlayer] Defer audio debug formatting and trim per-frame work
- [`8fdacbd8`](https://github.com/xbmc/xbmc/commit/8fdacbd81d9df1c638c5e3372fbeba63bd13e2f3) [DataCacheCore] return content lists by value, cache GUI ranges
- [`a686e1e9`](https://github.com/xbmc/xbmc/commit/a686e1e9be69d9d645aa4777b21de519dae3119e) GUIInfoManager: avoid copying CGUIInfo in GetMultiInfoLabel
- [`6f1018d2`](https://github.com/xbmc/xbmc/commit/6f1018d20c5f49b75a124388930243f270c99657) [NFS] Stop CNFSFile::Write spinning on a zero-byte write
- [`811e673e`](https://github.com/xbmc/xbmc/commit/811e673e3d65e1acfef7c13250646713976f1653) [NFS] Resolve absolute symlinks on the pooled contexts
- [`47cbb7dc`](https://github.com/xbmc/xbmc/commit/47cbb7dc6793f1f7b5daffbd49f7c35fc0c22338) [utils] Reuse SEI scratch buffers and linearize emulation prevention
- [`1bb7a6cc`](https://github.com/xbmc/xbmc/commit/1bb7a6ccca802d67fb6601547a3b5a3de871f77e) [DX] Cache stencil depth-stencil and blend states in CGUIShaderDX
- [`4aa55b14`](https://github.com/xbmc/xbmc/commit/4aa55b14b4ebddd3fd77a27414c4332f5b9bfca9) [DX] Cache output color parameters in CGUIShaderDX
- [`300248dd`](https://github.com/xbmc/xbmc/commit/300248dd8d635e6789b5a6f2abab3d9d756235f2) [DX] Skip redundant ClipToScissorParams recomputation in CGUIShaderDX
- [`5689dedd`](https://github.com/xbmc/xbmc/commit/5689deddd633f202a6a8c81f31dec6b9e0d854f3) [DX] Skip redundant WVP constant buffer updates in CGUIShaderDX
- [`aec738a6`](https://github.com/xbmc/xbmc/commit/aec738a6d9557bbf1fdd0b7e23d4040272e048db) [DX] Avoid redundant DeviceResources and ComPtr copies in draw path
- [`074e9079`](https://github.com/xbmc/xbmc/commit/074e9079ab594e21538d3ce85bf52c057c3fa5ce) [Android] Build with the Java 21 toolchain
- [`b205ce9e`](https://github.com/xbmc/xbmc/commit/b205ce9e4a0ca0b7555ebc69377ca13f06fd6ee8) [interfaces] Wait on a condition variable instead of polling script completion
- [`80c3fa57`](https://github.com/xbmc/xbmc/commit/80c3fa576f79fd82b482df10fc6ba64a08c88470) [guilib] Add tests for resolving skin includes
- [`0cb93ced`](https://github.com/xbmc/xbmc/commit/0cb93cedd37c36c97c4ff65fd924447abbf933ea) [guilib] Move skin include resolution to tinyxml2
- [`0d2dc5ec`](https://github.com/xbmc/xbmc/commit/0d2dc5ecc8e94e091e07f47b6676519514ac23e0) [webOS] Fix timestamps for transcoded audio
- [`50860497`](https://github.com/xbmc/xbmc/commit/50860497a17f96e29f65deb39e568a1b57505550) [webOS] Reset the bitstream converter when switching video streams
- [`e6be9e80`](https://github.com/xbmc/xbmc/commit/e6be9e801933a4909e5db6c72d93c800bdf3bf05) [webOS] Validate packet timestamps before converting to nanoseconds
- [`45c6785f`](https://github.com/xbmc/xbmc/commit/45c6785fbf679a45bed6a2e2e1e90198319eb6d2) [UDF] Keep several read-ahead windows of an image
- [`1f57a5fc`](https://github.com/xbmc/xbmc/commit/1f57a5fc6b518a3b6f7fed25b97d755da4d993df) [Bluray] Know a cached disc image is a bluray without mounting it
- [`911e51da`](https://github.com/xbmc/xbmc/commit/911e51da89b697919f64dccfa330fce9d3983468) Merge pull request #31278 from cheeeee/ae-sse-clamp
- [`e5afbaf8`](https://github.com/xbmc/xbmc/commit/e5afbaf8d34bdba6278f9182c74720195a1eef61) Merge pull request #31235 from cheeeee/subtitles-pgs-ffmpeg-allocs
- [`f674625b`](https://github.com/xbmc/xbmc/commit/f674625b56d0e6ea925e9295f7c296865ba81fad) Merge pull request #31230 from cheeeee/ae-truehd-sync-bounds
- [`dc02d4ba`](https://github.com/xbmc/xbmc/commit/dc02d4ba64ad54beea9f54206a2063ff3e798fc5) Merge pull request #31228 from cheeeee/guilib-font-gles-stray-pop
- [`6cae548d`](https://github.com/xbmc/xbmc/commit/6cae548d732ac07d5b2123cdb24a185e1567be43) Merge pull request #31144 from cheeeee/subtitles-ssa-memory
- [`a736bad3`](https://github.com/xbmc/xbmc/commit/a736bad3912d3fc560afb55741f5bb9dd21923dd) Merge pull request #31236 from cheeeee/android-mediacodec-jni-primitives
- [`48bdd6d4`](https://github.com/xbmc/xbmc/commit/48bdd6d4c0bfa821f80fc4eaa36593a604720024) Merge pull request #31233 from cheeeee/android-mediacodec-audio-leaks
- [`7511995e`](https://github.com/xbmc/xbmc/commit/7511995ee84bcd0c503359d5009a2c32e84a5f82) Merge pull request #30728 from alephnot/pr/addonstatus-null-callback
- [`d850cd4f`](https://github.com/xbmc/xbmc/commit/d850cd4f960a784eb0e3789d231e6425587d4678) Merge pull request #30729 from alephnot/pr/binaryaddon-release-lock
- [`d6b8305e`](https://github.com/xbmc/xbmc/commit/d6b8305ec24b2097b55d7be50cad20a7889b0e99) Merge pull request #30757 from alephnot/pr/repository-digest-config
- [`22f63b86`](https://github.com/xbmc/xbmc/commit/22f63b864bc79ed4b0807f6bdb8985d2dc80524c) Merge pull request #30704 from alephnot/pr/filecache-unknown-size-seek
- [`ff6c15a3`](https://github.com/xbmc/xbmc/commit/ff6c15a397895052754154fa04b9e8ef47f0e9d5) Merge pull request #31229 from cheeeee/android-winevents-remove-thread
- [`89e5cf63`](https://github.com/xbmc/xbmc/commit/89e5cf63156d5e0e96340bf7e435cafc015b685d) Merge pull request #31232 from cheeeee/android-xbmcapp-atomic-frametime
- [`b7f9ea3d`](https://github.com/xbmc/xbmc/commit/b7f9ea3dda2b3a4c845dd4b7b5c2e6fa4d64bd6e) Merge pull request #31253 from larena1/fix/seek-beyond-eof-flush
- [`7a9c5b00`](https://github.com/xbmc/xbmc/commit/7a9c5b00d9f1386777dec0fd678817495ff20536) Merge pull request #31273 from savek-cc/videoplayer-dropcontrol
- [`5421cfcc`](https://github.com/xbmc/xbmc/commit/5421cfcc74e0446e13ba319dfae91460ca43aa89) Merge pull request #31272 from savek-cc/android-uithread-callback
- [`6b42c48a`](https://github.com/xbmc/xbmc/commit/6b42c48a39417a47cc473f0974c7195d6ccb118b) Merge pull request #29915 from antonic901/network-dialog-wrong-string-id
- [`6172216f`](https://github.com/xbmc/xbmc/commit/6172216fafac10f2a79ef7e86bdcdb2294d5f80b) [Settings][NFS] Use NFS v4 by default
- [`bad8dd4e`](https://github.com/xbmc/xbmc/commit/bad8dd4ea0be193cc163ab3c481685d8d08cabd6) [AdvancedSettings] Change ``scanirserver`` (IR Server Suite) default off
- [`362f844d`](https://github.com/xbmc/xbmc/commit/362f844d04586647ab2eab2a34d5fd60bab09277) [Xbox] Make FFmpeg use the bundled CA certificates
- [`212e6a73`](https://github.com/xbmc/xbmc/commit/212e6a73d2bf4edb185d49241abbbfe6fd48fa63) [addons] Keep updating repository directories that respond again
- [`633456ac`](https://github.com/xbmc/xbmc/commit/633456aca73cdd5dd77af74b04a5956e9e0b5c63) [TextureCache] Speed up used-image matching
- [`b1f20985`](https://github.com/xbmc/xbmc/commit/b1f209853fcc41484edf4ee125bc48250094940c) [PVR] Apply batch updates to unsaved tail events
- [`0fa45daa`](https://github.com/xbmc/xbmc/commit/0fa45daa82b9c8ebe9d3082ab5007fba51bc9db2) Merge pull request #31238 from cheeeee/hevcsei-bitstream-scratch-reuse
- [`57c95e53`](https://github.com/xbmc/xbmc/commit/57c95e534b442a92af92d33a76dece0c4ec67295) Merge pull request #31237 from cheeeee/renderers-resinfo-spu-copies
- [`952b0fa3`](https://github.com/xbmc/xbmc/commit/952b0fa3c22b2af4d54830c80424fc46a3b7bca5) Merge pull request #31234 from cheeeee/ffmpeg-codecs-reuse-avpacket
- [`cb00b940`](https://github.com/xbmc/xbmc/commit/cb00b9406af829a140ec16a6924f1472aa214194) Merge pull request #31257 from cheeeee/guilib-render-fixes
- [`33c85a5f`](https://github.com/xbmc/xbmc/commit/33c85a5fdb8718d94953d9fab7300c5de0e59c91) Merge pull request #31258 from cheeeee/fix-infoexpression-race
- [`ac4e4216`](https://github.com/xbmc/xbmc/commit/ac4e42162925ee7adb9b6bba3eeb2c5b818777df) Merge pull request #31263 from cheeeee/fix-datacache-uaf-race
- [`c105dc5d`](https://github.com/xbmc/xbmc/commit/c105dc5d61d3a6f3ca640d163df011389f94462f) Merge pull request #31276 from cheeeee/videoplayeraudio-hotpath
- [`2e4c1572`](https://github.com/xbmc/xbmc/commit/2e4c1572f779c4cceca00bb660808e76c08fcd4c) Merge pull request #31280 from cheeeee/filecache-overflow-wakeup
- [`ef88ed1e`](https://github.com/xbmc/xbmc/commit/ef88ed1ef5706098196175f5ab3b4ddd1c54e176) [Android] Let calls from Java threads in only while Kodi runs
- [`8c5e1c12`](https://github.com/xbmc/xbmc/commit/8c5e1c12a92680cf1091316f95482d2091424f0b) [Android] Update display modes and handle intents on Kodi's thread
- [`5bfa8864`](https://github.com/xbmc/xbmc/commit/5bfa8864760851159657ff2a2f110d76d79b69bb) [Android] Hand over the main window under a lock
- [`1f2078f0`](https://github.com/xbmc/xbmc/commit/1f2078f06bc0aae12cf150d9a6e83a886ad305ed) [Android] Don't use Kodi's services in Android callbacks before it has started
- [`6e4e3a2b`](https://github.com/xbmc/xbmc/commit/6e4e3a2b634a230ab8e99c6c6cb0ecb2da424bbe) [Android] Let Kodi follow the activity's main window
- [`8e8893db`](https://github.com/xbmc/xbmc/commit/8e8893db66922575b162e23112915e02956c63d6) [Android] Wait for the main window as long as the activity lives
- [`f22b866e`](https://github.com/xbmc/xbmc/commit/f22b866e8e2515e641068287f7c83f5d84e3b079) [Android] Compare display modes in one place in UpdateResolutions()
- [`3455d1cb`](https://github.com/xbmc/xbmc/commit/3455d1cb4a771fd5064e238c0e9aa3c787fab44b) [Android] Keep the GUI on its display mode when the mode list is rebuilt
- [`a678530c`](https://github.com/xbmc/xbmc/commit/a678530cddffa56a02824adb691105cc490011b8) [Android] Don't abort on an intent whose content provider rejects the query
- [`62e1778e`](https://github.com/xbmc/xbmc/commit/62e1778eb0cdfe99715211391be3f68b723a2777) [Android] Don't wait for the UI thread while it waits for Kodi's thread
- [`287a29d1`](https://github.com/xbmc/xbmc/commit/287a29d102507c13320276e5e3b276987ae68aad) Merge pull request #31184 from kel-mo/quit-player-event
- [`65213535`](https://github.com/xbmc/xbmc/commit/652135358ead27babe67cff32e879304d1863a2f) [AudioEngine][tvOS] Keep the AC-3/E-AC-3 passthrough ring at 12288 bytes or more
- [`a87519f9`](https://github.com/xbmc/xbmc/commit/a87519f9d200cedd0c74b9e110ff95345f1c7e84) [AudioEngine] AEStreamInfo: fix the reported frame size for AC-3 and E-AC-3
- [`9ab1ab9a`](https://github.com/xbmc/xbmc/commit/9ab1ab9a6379551a96eb96fc3b5b0e503f30a9a4) [settings] Fix deserialization of text-only conditions in dependencies
- [`77268d01`](https://github.com/xbmc/xbmc/commit/77268d01392e3554564b3767de97bb7c823a93af) RetroPlayer: Convert GLES frames without swizzle in a copy
- [`0cf3f0bf`](https://github.com/xbmc/xbmc/commit/0cf3f0bf37b105bb050ba566e3a8603e66fd2e8f) RetroPlayer: Upload GLES frames without row padding in one call
- [`c05e82e3`](https://github.com/xbmc/xbmc/commit/c05e82e33de420c6952c9c6c0e0810042a0bac47) wasm: register the RetroPlayer process info and renderer
- [`c14462da`](https://github.com/xbmc/xbmc/commit/c14462da6c5235086a29364c159018bf7ad1e846) wasm: export the functions peripheral.joystick imports from Kodi
- [`fb60752a`](https://github.com/xbmc/xbmc/commit/fb60752a6094613ff247b34fcf50ad97302107de) Merge pull request #31319 from alephnot/pr/epg-unsaved-tail-update
- [`d5e14021`](https://github.com/xbmc/xbmc/commit/d5e14021e545b72b3386ae81e76e470294fa60d0) [PVR] Speed up batch EPG tag updates
- [`e617db9c`](https://github.com/xbmc/xbmc/commit/e617db9cf32f2dd0e7d7a3845f42a54912ce5488) Merge pull request #31317 from alephnot/pr/epg-updateentries-start-lookup
- [`f1398e92`](https://github.com/xbmc/xbmc/commit/f1398e9260aec0d0c120a8282fe42792be2fb296) [network] Only define AddOrUpdateUPnPServer with HAS_UPNP
- [`0098a2b0`](https://github.com/xbmc/xbmc/commit/0098a2b0f2a2ecba1f1fc17ad39408c73f7ce8a7) Merge pull request #31331 from lrusak/wol-upnp-unused-function
- [`165b4b62`](https://github.com/xbmc/xbmc/commit/165b4b6274d68099bdc4f4572ee0ea90e74cf8fd) Merge pull request #31300 from sundermann/webos-reset-bitstream-converter
- [`c8e76e26`](https://github.com/xbmc/xbmc/commit/c8e76e26a586332821148c98754ab7987132c206) Merge pull request #31299 from sundermann/webos-transcode-pts
- [`2f1f8839`](https://github.com/xbmc/xbmc/commit/2f1f88399e9af9bb08f3f6569700dcffc8c9aa9f) Merge pull request #31301 from sundermann/webos-validate-packet-timestamps
- [`04fd004a`](https://github.com/xbmc/xbmc/commit/04fd004a9e8d9a2eb7e0e1b7fddd291913b4aeaa) [webOS] Reset audio transcoding on seek and flush
- [`6f5b8f21`](https://github.com/xbmc/xbmc/commit/6f5b8f2169e25ea9a5940469b62b3b10c2dc4481) [wasm] Package the binary add-ons built by depends
- [`efd43f31`](https://github.com/xbmc/xbmc/commit/efd43f314e9e2cd44751df316e1e5296d0f979aa) [PlayerCoreFactory] Match selection rules against the dyn path
- [`293be36e`](https://github.com/xbmc/xbmc/commit/293be36e1a4cc309cd1458696f7637774a52ef2d) [VideoPlayer] CDVDFileInfo: Check extractable location of the dyn path
- [`7876774c`](https://github.com/xbmc/xbmc/commit/7876774c718f2b831d5dcda2d6360add20915f49) [PAPlayer] Choose cache size and decoder by the dyn path
- [`b0b0419c`](https://github.com/xbmc/xbmc/commit/b0b0419cb5447d4e06cc07f8a81e23049415be53) [Music] Do not change item paths when saving the playlist
- [`b4ccdf77`](https://github.com/xbmc/xbmc/commit/b4ccdf7713f185b219f0c09e0a83b8cdf6759f49) [Video] Do not change the listed item's path when deleting its file
- [`b8e8560e`](https://github.com/xbmc/xbmc/commit/b8e8560ee77f8f5c3935c199b0717926d84af0b2) [WASM] Document the binary add-ons build
- [`0c9fa1aa`](https://github.com/xbmc/xbmc/commit/0c9fa1aa34a4733d8544aefe1c3bd4c78522b0f4) [FileItem] Add a constructor copying an item under another path
- [`13182cec`](https://github.com/xbmc/xbmc/commit/13182cec1bf653d28616fb4302046bf3169f561e) [playlists] Do not change the path of expanded playlist entries
- [`d5fdb49b`](https://github.com/xbmc/xbmc/commit/d5fdb49b2c42ea620c2c8e58b82483b9df267705) Merge pull request #31288 from clementperon/android-java21-toolchain
- [`cf1a79d3`](https://github.com/xbmc/xbmc/commit/cf1a79d3dbfe8a69bc3f29200de8534cd986da07) Merge pull request #31302 from sundermann/webos-reset-transcoder-on-seek
- [`b04a6c82`](https://github.com/xbmc/xbmc/commit/b04a6c82cdc6f512d686b759f9ba61dfcf1eab80) Merge pull request #31341 from lrusak/wasm-binary-addons
- [`cace3f81`](https://github.com/xbmc/xbmc/commit/cace3f81929b6e38e1cebe012c36840d7adafc4c) Merge pull request #31325 from clementperon/upstream/wasm-retroplayer
- [`4685ab84`](https://github.com/xbmc/xbmc/commit/4685ab84f4d005b726bbbfe3291e06a7e951ae4a) [Utils] Add CVariant::find() for non-mutating member lookup
- [`e1a2fbb0`](https://github.com/xbmc/xbmc/commit/e1a2fbb0fd05d3315cda1c51311a78dd192dd954) [posix] Close inherited descriptors in spawned children
- [`34c9226c`](https://github.com/xbmc/xbmc/commit/34c9226c39c00ea205c02654617017450466b3fb) Merge pull request #31255 from cheeeee/shaderdx-hotpath-cache
- [`69b5d342`](https://github.com/xbmc/xbmc/commit/69b5d34207d2c2eeb0e3778bedd7538192153162) Merge pull request #31314 from thexai/uwp-ffmpeg-ca-certs
- [`7a5fa17c`](https://github.com/xbmc/xbmc/commit/7a5fa17cfddb65846ba29fe71f3eb1b2ec05f011) Merge pull request #31268 from cheeeee/fix-dx-font-ttf-leaks
- [`cfaa81a7`](https://github.com/xbmc/xbmc/commit/cfaa81a70afb89a63b936546b9d2c0d8110e4266) Merge pull request #31261 from cheeeee/dx11-hotpath-allocs
- [`ba7813a6`](https://github.com/xbmc/xbmc/commit/ba7813a6103b47cb1e74c7da95ec2fad66473b3d) Merge pull request #31259 from cheeeee/ptstracker-buffer-reuse
- [`cd19e2ea`](https://github.com/xbmc/xbmc/commit/cd19e2eaed0f5fa8219333c2adf2565a585eda05) Merge pull request #31260 from cheeeee/fix-dxva-leaks-deadlock
- [`c3e4f38a`](https://github.com/xbmc/xbmc/commit/c3e4f38a46977bfff57fbbd989c8255f883ce99e) Merge pull request #31265 from cheeeee/nfs-write-underflow
- [`959d3c80`](https://github.com/xbmc/xbmc/commit/959d3c808327bfd96c2e81a9140468fe2f531a23) Merge pull request #31283 from cheeeee/fix-container-freememory-scans
- [`14285101`](https://github.com/xbmc/xbmc/commit/142851011dc7202af8f7b883a3a714d6e5d5c02b) Merge pull request #31316 from alephnot/pr/image-cache-used-lookup
- [`65f51aa8`](https://github.com/xbmc/xbmc/commit/65f51aa8f7c792ac22294593f3f92e8b3477cfeb) Merge pull request #31310 from thexai/ir-server-suite
- [`d86d7767`](https://github.com/xbmc/xbmc/commit/d86d77671f703cba5f02cc92e7d17360529b0fb3) [Windows] Fix build error in CRendererShaders::ResetShaderResources
- [`aa1645b8`](https://github.com/xbmc/xbmc/commit/aa1645b87a970b038f3a726a3ced031661644bf5) Merge pull request #31355 from thexai/fix-renderershaders-build
- [`3145f482`](https://github.com/xbmc/xbmc/commit/3145f482887c50a559220679ae5fb9ccfa4f8fc4) Merge pull request #31326 from agsaaved/pr1-ac3-framesize
- [`676342ad`](https://github.com/xbmc/xbmc/commit/676342ad1d6d9617e7635747b169022856e7469d) Merge pull request #31252 from savek-cc/android-lifecycle2
- [`59e33c26`](https://github.com/xbmc/xbmc/commit/59e33c2600b9b3d701487e5f97505e043a3de52f) Merge pull request #30702 from alephnot/pr/script-waitfor-script
- [`8d0890b1`](https://github.com/xbmc/xbmc/commit/8d0890b1b26c09a060085c1d54c5834ffb14f710) [video] Refresh: Do not change the path of the item being refreshed
- [`02201248`](https://github.com/xbmc/xbmc/commit/02201248d54d55c460308c7c10b3205b43d20e6b) [Video] Subtitles: Take the stack parts from the dyn path
- [`d42c2998`](https://github.com/xbmc/xbmc/commit/d42c29981f4261c60d28fc3190f355a3b0b80238) [Music] Do not overwrite music video artists and albums to show their info
- [`710bc56d`](https://github.com/xbmc/xbmc/commit/710bc56d957e6b4168ee6f3857b589373c169c59) [FileItemList] Do not change the path of items when stacking
- [`ff79e20d`](https://github.com/xbmc/xbmc/commit/ff79e20dc451a6b97c737cb373b8f1adda4cf1be) [Application] Do not change the path of a stack part when it resolves
- [`d88f006d`](https://github.com/xbmc/xbmc/commit/d88f006db94713a87de33f3314f0e5538d023e44) Merge pull request #31086 from 78andyp/bluray-ffmpeg-streams
- [`b3efdf38`](https://github.com/xbmc/xbmc/commit/b3efdf386490cc75f1bc96d3becc09ebd6a93040) Merge pull request #31091 from 78andyp/split-udf-bluray
- [`f453d0ff`](https://github.com/xbmc/xbmc/commit/f453d0ffef76990cfee3989cf63b8de2cd43bf1b) Merge pull request #31137 from 78andyp/probe-mp4-url
- [`d901cea1`](https://github.com/xbmc/xbmc/commit/d901cea1c9b51d42c62020512bd511223d2b67aa) Merge pull request #31208 from 78andyp/smb-mdns-discovery
- [`5e7772f9`](https://github.com/xbmc/xbmc/commit/5e7772f9e384f749d584a646fd926b9c34887730) [Bluray] Open an FMTS clip as .m2ts when the disc has no .fmts file
- [`2e84adab`](https://github.com/xbmc/xbmc/commit/2e84adaba4ab4c2ee323223fec050fc7069cb5c7) [jobs] Cover cancel and merge races in job tests
- [`04ab2718`](https://github.com/xbmc/xbmc/commit/04ab271840567b163541e8b80606848a6e03c31b) TextureCache: test that the image clean finishes when the dialog closes
- [`a36c9449`](https://github.com/xbmc/xbmc/commit/a36c94492719eaccc6768f93ecbe34be48623507) Merge pull request #30072 from alexlancaster/artist-sort-musicbrainz
- [`6bd040a0`](https://github.com/xbmc/xbmc/commit/6bd040a03f759960ebcaac892060551b2cd649ef) Merge pull request #30016 from sjq42/e4-repo-updater-unlock
- [`47fc9635`](https://github.com/xbmc/xbmc/commit/47fc9635a3e530c99bccd0c0359e0e4bdf38eaa9) Merge pull request #30788 from EbonyBirch/fix/seek-step-labels
- [`fe825516`](https://github.com/xbmc/xbmc/commit/fe82551630390ad6595ae4f439b953594d9eca8f) Merge pull request #30744 from sunlollyking/text-font-fallback
- [`385cc675`](https://github.com/xbmc/xbmc/commit/385cc6750c5ac3269c610e99ce9c5cfeab0bc380) Merge pull request #31035 from dangowrt/posix-close-descriptors
- [`b2be1f73`](https://github.com/xbmc/xbmc/commit/b2be1f73146cdd56ad5dc2568d2de414c4463752) [JSON-RPC] Do not set paths the items already have
- [`9643a0c5`](https://github.com/xbmc/xbmc/commit/9643a0c5f082ce4ac738b0be0fea85a222202459) [FileItem] SetFromVideoInfoTag: Do not change the path of an item
- [`4194865a`](https://github.com/xbmc/xbmc/commit/4194865aab0b5cb3f7113ca615016eb0dbb418e6) [Video] Do not change the movie's path when changing its default version
- [`93ced7e8`](https://github.com/xbmc/xbmc/commit/93ced7e8aa7ac212337333198d8edee46efa5a06) [filesystem] Do not change the item given to CFileDirectoryFactory
- [`792ea44e`](https://github.com/xbmc/xbmc/commit/792ea44e8c724e89e5617b5d44e8f78f83ec3bf4) Merge pull request #31296 from 78andyp/bluray-fmts-clip-fallback
- [`b70cb0b7`](https://github.com/xbmc/xbmc/commit/b70cb0b716ecca36e749b04deee75d95acc1516f) Merge pull request #31218 from sundermann/windows-addon-build
- [`a657a945`](https://github.com/xbmc/xbmc/commit/a657a94576bb0309b9e47d5d6a1144793fd269f9) [Video] Do not change the path of library items to play them
- [`e46bcf7d`](https://github.com/xbmc/xbmc/commit/e46bcf7d9b5fe933bbe77cfc8fb8c7916830ba6e) [Application] Do not change the stack's path when a part resolves
- [`8f27a2fe`](https://github.com/xbmc/xbmc/commit/8f27a2fe75bafc55e02d23f26baf51254f71c199) [Plugin] Do not keep original_listitem_url for resolved add-on items
- [`055d37cb`](https://github.com/xbmc/xbmc/commit/055d37cb9937cf7a71d09b6b4e2350a914890f10) [UPnP] Do not keep original_listitem_url for UPnP items
- [`86feab44`](https://github.com/xbmc/xbmc/commit/86feab44a0b22fd77c0bbb753413596169cbec1b) [Music][Video] Take the library path of an item from its path only
- [`4e5af299`](https://github.com/xbmc/xbmc/commit/4e5af29988ce386244f8312aaebd32d92d7048a4) [FileItem] Add a constructor taking a path and a label
- [`25f1bd46`](https://github.com/xbmc/xbmc/commit/25f1bd46126309fa9cc504ba266e82d780658fbd) [filesystem] Give new items their path when constructing them
- [`c2d762bc`](https://github.com/xbmc/xbmc/commit/c2d762bc0d81ba174cf8776c0324b010a07d5fc5) [Music] Give new items their path when constructing them
- [`85813f67`](https://github.com/xbmc/xbmc/commit/85813f6792192a7e4d38f0b77621f27c7643d9d2) [Video] Open music video director search results in the directors node
- [`7f541b9a`](https://github.com/xbmc/xbmc/commit/7f541b9a083771a59f8d526fa36f6d15b8c6b7c8) [playlists] Give new items their path when constructing them
- [`7a0ad8b6`](https://github.com/xbmc/xbmc/commit/7a0ad8b6854c16a9cf216235e52b61560e265586) [platform] Give new items their path when constructing them
- [`e8799884`](https://github.com/xbmc/xbmc/commit/e8799884bb69118742b23e87edf67fd6b147e14e) [PVR][network] Give new items their path when constructing them
- [`41818705`](https://github.com/xbmc/xbmc/commit/41818705823f085c6c1fcffd48985204bbad9b5e) Merge pull request #31210 from lrusak/depends-target-platform
- [`d9493191`](https://github.com/xbmc/xbmc/commit/d9493191c429d550703f9a8445780e0c29bdc7f9) Merge pull request #30855 from lrusak/wasm-touch
- [`8df09dcb`](https://github.com/xbmc/xbmc/commit/8df09dcb661cf2078c303a3a98b1e81ef411950f) [Video][Stacks] Log the previous stack total time
- [`59333986`](https://github.com/xbmc/xbmc/commit/59333986b61dab6707638e4a7f9e98e778e54513) Merge pull request #30705 from alephnot/pr/filecache-strategy-locking
- [`5d63ed58`](https://github.com/xbmc/xbmc/commit/5d63ed589d7d59bd5f906c00e15314cabf441c28) Merge pull request #31129 from alephnot/curl-probe-conn-reuse
- [`b452884b`](https://github.com/xbmc/xbmc/commit/b452884bd4c708c1d2508b30dcb7344defec4c22) Merge pull request #31309 from thexai/nfs-v4-default
- [`8dcaad32`](https://github.com/xbmc/xbmc/commit/8dcaad325974de44384c62636edadf6a5ee2078d) Merge pull request #31328 from joseluismarti/settings
- [`5dc84f5f`](https://github.com/xbmc/xbmc/commit/5dc84f5f43a149798ef3d70143e8e26f6f54e48c) Merge pull request #30079 from danog/mediacodec-hlg-transfer
- [`29b888a4`](https://github.com/xbmc/xbmc/commit/29b888a44f61f35a0894da0777853fdd595b2f26) Merge pull request #31337 from ksooo/fileitem-dynpath
- [`8be8d520`](https://github.com/xbmc/xbmc/commit/8be8d520f5fbb2c0aa19ec89dfcd181dba2ea18d) Merge pull request #31338 from ksooo/fileitem-original-listitem-url
- [`5f7bdd89`](https://github.com/xbmc/xbmc/commit/5f7bdd89fa3151d8831bc358dbd380acf2ea9f35) Merge pull request #31388 from 78andyp/stack-total-time-log
- [`d96c91b5`](https://github.com/xbmc/xbmc/commit/d96c91b5b671f3f50aed35252a55ff6f20f568b9) [filesystem][DAV] Drain PROPFIND probe bodies, reject empty replies
- [`04488fff`](https://github.com/xbmc/xbmc/commit/04488fffc80198f3fcff4e49610405ab03dea297) Merge pull request #31381 from ksooo/videodb-musicvideo-director-search
- [`30bf5708`](https://github.com/xbmc/xbmc/commit/30bf5708b10777a53fa394539320ac0751450815) Merge pull request #31339 from ksooo/fileitem-setfromvideoinfotag
- [`5e64b0e3`](https://github.com/xbmc/xbmc/commit/5e64b0e3fa37bd40810a0e3184cb69ca571051bf) [FileItem] Give new items their path when constructing them
- [`c7d4f39f`](https://github.com/xbmc/xbmc/commit/c7d4f39fd02642a119d5faa9eaf243e624eeab47) [FileItem] Give stepwise built items their path when constructing them
- [`d932e4e0`](https://github.com/xbmc/xbmc/commit/d932e4e01c483688c7abb67ce17d35c85f8ec647) Merge pull request #31126 from 78andyp/bluray-settings-menu
- [`c4263678`](https://github.com/xbmc/xbmc/commit/c42636785331350aa745e5e3f09d0e044c9a3f73) Merge pull request #31131 from alephnot/dav-exists-consume-response
- [`1093d9f7`](https://github.com/xbmc/xbmc/commit/1093d9f7d2ec1698a6517b6c61498a9f481af6cc) Merge pull request #30681 from alephnot/pr/texture-cache-clean-wait
- [`f079fa05`](https://github.com/xbmc/xbmc/commit/f079fa0588f04a2719f41f45468197066c2d7d92) [github] CODEOWNERS: remove malard
- [`38ac88cc`](https://github.com/xbmc/xbmc/commit/38ac88cc738bbf2d22b6e6ec404ce2262985a4b5) Merge pull request #31415 from malard/codeowners-remove-malard
- [`00560c47`](https://github.com/xbmc/xbmc/commit/00560c4778cede5bfcc686016cccd44634d60fd7) Merge pull request #31343 from ksooo/fileitem-refresh-identity
- [`35606324`](https://github.com/xbmc/xbmc/commit/35606324f2f9effa9346f3c94cce0e13380a4ede) Merge pull request #31345 from ksooo/fileitem-playlist-expand
- [`ffbdf72c`](https://github.com/xbmc/xbmc/commit/ffbdf72c567bb40143d97205397e51e3ca382171) Merge pull request #30679 from alephnot/pr/repo-updater-addjob-zero
- [`7f82fa2b`](https://github.com/xbmc/xbmc/commit/7f82fa2bb16ce81d2a4bee2df02fa26717a7c366) Merge pull request #31356 from ksooo/fileitem-musicvideo-info
- [`b0832808`](https://github.com/xbmc/xbmc/commit/b0832808b4f0c532b967795b96b2e6a032268b64) Merge pull request #31357 from ksooo/fileitem-stack-paths
- [`bbca5bd1`](https://github.com/xbmc/xbmc/commit/bbca5bd1157a0c4394b457e5ab599d5ddaa19949) Merge pull request #31358 from ksooo/fileitem-stack-part-path
- [`eb75f537`](https://github.com/xbmc/xbmc/commit/eb75f5374a168bc7b9dcc861d95ae810e6225ba3) Merge pull request #30667 from alephnot/pr/addon-deps-cycle-fix
- [`3c51500a`](https://github.com/xbmc/xbmc/commit/3c51500af7d3be51bd5ea6afa3e6d1e49e72eeb7) Merge pull request #30653 from alephnot/pr/repository-dead-dir-skip
- [`ace79403`](https://github.com/xbmc/xbmc/commit/ace79403748fe1371a5cc7a653d7b71f2e63404e) Merge pull request #30620 from alephnot/pr/job-system-fixes
- [`ea5ca7c0`](https://github.com/xbmc/xbmc/commit/ea5ca7c0ff4a69af75d7f600c1b076e1aa5ec40b) Merge pull request #31365 from ksooo/fileitem-file-directory-factory
- [`fb1e7fac`](https://github.com/xbmc/xbmc/commit/fb1e7facf6c5a048bf06718e616fa659c3935622) Merge pull request #31368 from ksooo/fileitem-noop-setpath
- [`ad33f9ce`](https://github.com/xbmc/xbmc/commit/ad33f9ce503d401f7a206d7aad7da05972d565db) Merge pull request #31378 from ksooo/fileitem-ctor-filesystem
- [`522ba8ff`](https://github.com/xbmc/xbmc/commit/522ba8ffbf5af006a4a955003e735f3886743b7f) Merge pull request #31380 from ksooo/fileitem-ctor-music
- [`2082d373`](https://github.com/xbmc/xbmc/commit/2082d37374a4264d9a5bf825edf898fe027ea688) Merge pull request #31382 from ksooo/fileitem-ctor-playlists
- [`4027a433`](https://github.com/xbmc/xbmc/commit/4027a433b81ed124d1951458cc0877583466333e) Merge pull request #31383 from ksooo/fileitem-ctor-platform
- [`d9b73c91`](https://github.com/xbmc/xbmc/commit/d9b73c91cde74493320576f19f7235268740c2a9) Merge pull request #31384 from ksooo/fileitem-ctor-pvr-network
- [`600c88df`](https://github.com/xbmc/xbmc/commit/600c88dfd77fd9ce5433ae868eb18ee24b2daeec) Merge pull request #31386 from ksooo/fileitem-ctor-rest
- [`58aaaebd`](https://github.com/xbmc/xbmc/commit/58aaaebd543041c936cdb7c095ac3e98d1359156) Merge pull request #31352 from alephnot/pr/cvariant-find-accessor
- [`69c9c627`](https://github.com/xbmc/xbmc/commit/69c9c627b9dc9f115195496856244020320d7bef) Merge pull request #31264 from cheeeee/reduce-guiinfo-copies
- [`90ed23eb`](https://github.com/xbmc/xbmc/commit/90ed23eba2eb0310f3867e3a6e6916197c751e6c) Merge pull request #31395 from ksooo/fileitem-ctor-stepwise
- [`c20f23af`](https://github.com/xbmc/xbmc/commit/c20f23af39a2dc44285da4797659077d9dcc8a27) Merge pull request #31298 from neo1973/tinyxml2/g1-includes

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/76044043...c20f23af)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261219-c20f23af-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261215-76044043

**Homebrew Version:** `23.26.349`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-15 01:14:14 PST`

**Commits:** 86

### All Commits

- [`18543151`](https://github.com/xbmc/xbmc/commit/18543151ad90a447727d4c3b52ddc8c09e09f71b) [guilib] Mark a control dirty when its enabled state changes
- [`6ed2ce60`](https://github.com/xbmc/xbmc/commit/6ed2ce60522ba5a8c73f5a040774a3038efa48c4) [music] Add tests for saving albums, artists and song history as XML
- [`e53f732b`](https://github.com/xbmc/xbmc/commit/e53f732bf4427958202917ea8421c0d46eefce49) [music] Move album and artist saving and library export to tinyxml2
- [`43580fbf`](https://github.com/xbmc/xbmc/commit/43580fbfa304efd341c05a38e8bedb2820d5f8ee) CDRMObject: test the immutable flag directly
- [`e3ee0d91`](https://github.com/xbmc/xbmc/commit/e3ee0d914f5efc40b3b36cdae9ad52cabb551722) [Bluray] Log the PID and language of playlist and clip streams
- [`9ba161b4`](https://github.com/xbmc/xbmc/commit/9ba161b48d0b677f366c4ba76933822ab62c0561) [guilib] GUIFadeLabelControl: Show scrolling text before its pause at end
- [`8636c4b7`](https://github.com/xbmc/xbmc/commit/8636c4b7edb9e0c37dc0b1b3821260aca00c1751) [guilib] GUIFadeLabelControl: Pause at the start as long as at the end
- [`3f712334`](https://github.com/xbmc/xbmc/commit/3f712334faf17a931c3a01162e0b7581d7f668a1) [VideoDatabase] Build season_view on tvshow, not tvshow_view
- [`6a94d666`](https://github.com/xbmc/xbmc/commit/6a94d666cf44fb94716a15e134c02f48b4433d80) [GLES] Pass SDR peak via uniform instead of recompiling GUI shaders
- [`b81b7bcb`](https://github.com/xbmc/xbmc/commit/b81b7bcb1717d6a7624e4b7423364c96ab1e7adc) [GLES] Use highp precision in gles_tonemap.frag when supported
- [`388d3fa9`](https://github.com/xbmc/xbmc/commit/388d3fa9b5c420b9187d4a0c5da643b14df1b0b3) [VideoPlayer] Keep multipass video behind the GUI with front-to-back
- [`94d95d57`](https://github.com/xbmc/xbmc/commit/94d95d579ecdd3cb29e430b51951a100d8491e0d) CDRMObject: log failed property sets
- [`387913a3`](https://github.com/xbmc/xbmc/commit/387913a35d400a77e0b5956c46bc1f08658103cb) [VideoPlayer] Offer only the Blu-ray streams the playlist presents
- [`0eabdd23`](https://github.com/xbmc/xbmc/commit/0eabdd23c3673fe93bca40b9133bba2a579f7836) [Bluray] Keep copies of the movie that present other streams
- [`0b0e1578`](https://github.com/xbmc/xbmc/commit/0b0e157887b9dbeeb802d5e7284bbf19e8d8e87f) [PVR] Recordings paths: Add an option to leave out watched ones
- [`b413f5e8`](https://github.com/xbmc/xbmc/commit/b413f5e88f0f632ddf494d95915411b1a5084234) depends: provide OpenSSL to wasm binary add-ons
- [`fae5235f`](https://github.com/xbmc/xbmc/commit/fae5235f6a2f1a49e0b96f601cad9f02f3544ded) wasm: export the functions vfs.sftp imports from Kodi
- [`e059f480`](https://github.com/xbmc/xbmc/commit/e059f4804712c49bf2681111a291e0495358501b) [utils] Move the bitstream code to utils/BitStream
- [`9d146d84`](https://github.com/xbmc/xbmc/commit/9d146d8438a9f5a014d84668d74b604ddfccbf79) [VideoPlayer] CC: Read each SEI unit's captions once
- [`144cf596`](https://github.com/xbmc/xbmc/commit/144cf596337e6872ddd2c182d9d7380776777fd6) [VideoPlayer] CC: Remove emulation prevention bytes from SEI units
- [`4e622c89`](https://github.com/xbmc/xbmc/commit/4e622c8939907df5801e5655b191ee250ce61ee4) [VideoPlayer] CC: Read AVCC NAL unit lengths of the size avcC gives
- [`4bd63c5d`](https://github.com/xbmc/xbmc/commit/4bd63c5da30e4404a8497084f2c624662dc5837d) [utils] BitstreamConverter: Test the packets it passes on and rewrites
- [`00dcf779`](https://github.com/xbmc/xbmc/commit/00dcf7798a0d88ce08e8c80aa1cf59dc3c3cd8b1) [utils] HevcSei: Keep payload types past 255
- [`f0f6aafd`](https://github.com/xbmc/xbmc/commit/f0f6aafde8fa043683e0215628cc0eed6acd2523) [PVR] Radio RDS: radio text sent again becomes the current line
- [`c77137e1`](https://github.com/xbmc/xbmc/commit/c77137e1b99d3d0b8b2df47397a08f760dadd23a) [Windows] Fix premultiplied alpha in DX image overlays
- [`99bcce87`](https://github.com/xbmc/xbmc/commit/99bcce8708d9fe6ef53a60a6063f6d62712438ce) [SMB] Remove per-read overhead from CSMBFile
- [`0d38392c`](https://github.com/xbmc/xbmc/commit/0d38392cb72193e3d9c1e87025750ad74434d37c) [win32] Use native UTF-8 conversion in Win32Directory and path helpers
- [`d9ff2d33`](https://github.com/xbmc/xbmc/commit/d9ff2d3325a16cb6c1a72329beab9984687711c6) [DX11] Skip redundant Dolby Vision copies and cache DXVA plane SRVs
- [`f2e7b7e3`](https://github.com/xbmc/xbmc/commit/f2e7b7e3c0e6c5ac6d482004095a9c5408f2937e) [utils] Add ItuT35, one reader of ITU-T T.35 messages
- [`5fca89ee`](https://github.com/xbmc/xbmc/commit/5fca89eed480d2ef91f4bc392239353761ff9599) [Bluray] Take HDR10+ as FFmpeg's decoders take it for a file
- [`d40001a5`](https://github.com/xbmc/xbmc/commit/d40001a554c5838630ddd66f4d20f4e0970986d4) [Bluray] Report HDR10+ for discs
- [`7e802970`](https://github.com/xbmc/xbmc/commit/7e80297015c004c9825a15b84cdd4e070b8fc4ee) [utils] Add NalUnits, one reader of H.264 and HEVC NAL units
- [`42f9181f`](https://github.com/xbmc/xbmc/commit/42f9181f154d8126a6e9f19686e49aa09ae43be9) [VideoPlayer] VideoHdrBitstream: Split HEVC packets with NalUnits
- [`ddf4c9c1`](https://github.com/xbmc/xbmc/commit/ddf4c9c15152654a5eec16e55011c5dcd3250071) [VideoPlayer] WebCodecs: Find keyframe NAL units with NalUnits
- [`c7994f24`](https://github.com/xbmc/xbmc/commit/c7994f2427ecbb7f7258c3ff8266b1111a2c1e3a) [utils] BitstreamConverter: Read NAL units with NalUnits
- [`33fe0a72`](https://github.com/xbmc/xbmc/commit/33fe0a72dc3b8e6d35832de2a5720a418e920ffd) [utils] Add SeiMessages, one walker of H.264 and HEVC SEI messages
- [`ec87c0a5`](https://github.com/xbmc/xbmc/commit/ec87c0a56dcfae0a1a31ce958a0448f154dd823b) [VideoPlayer] CC: One H.264 parser for start codes and sizes
- [`43bbde92`](https://github.com/xbmc/xbmc/commit/43bbde9291d440594fd970e0d049ef6907c89788) [Bluray] M2TSParser: Read NAL units and SEI with NalUnits and SeiMessages
- [`1d427bf0`](https://github.com/xbmc/xbmc/commit/1d427bf049a12b4b7177fc167d63cc0c6ed026fa) [VideoPlayer] CC: Empty the temp buffer after moving its captions
- [`98c31621`](https://github.com/xbmc/xbmc/commit/98c316217181661271eb3709167443baa113e4e0) [Bluray] M2TSParser: Read the subset SPS of the second view of 3D video
- [`89c43061`](https://github.com/xbmc/xbmc/commit/89c4306159d1d35c697f676f7b1788aa003a2075) [Bluray] Take the HDR type from the transfer function as for a file
- [`25823ca0`](https://github.com/xbmc/xbmc/commit/25823ca023466c03864febe9b42b793b4f142619) [VideoPlayer] WebCodecs: Take no HEVC unit shorter than its header for a keyframe
- [`3abf79ad`](https://github.com/xbmc/xbmc/commit/3abf79ad84108a691c9d2441d413210991179f5d) [Bluray] Replace a playlist's stream details even without its video
- [`2220250c`](https://github.com/xbmc/xbmc/commit/2220250c50303da1d4546b91af2c864a60419f59) [Bluray] Take no HDR type from HDR10+ metadata alone, as for a file
- [`f39798d3`](https://github.com/xbmc/xbmc/commit/f39798d3475bc062e5ff24107b9712997a28609e) [Bluray] Take HDR10 from mastering display metadata only, as for a file
- [`bdd3260d`](https://github.com/xbmc/xbmc/commit/bdd3260d3f8df1710fc20208a1b0d3efd971a376) [Bluray] Take HDR10 from a mastering display message of 24 bytes or more
- [`56285890`](https://github.com/xbmc/xbmc/commit/56285890be2d5ca0e7b07842e1a35d27fa4f6852) [Bluray] Take HDR10 only from a prefix SEI unit the decoder reads
- [`79a6b665`](https://github.com/xbmc/xbmc/commit/79a6b665d14dd192eff7724a30fe778123e8ba26) [utils] NalUnits: Say that a start code at the end of the data ends the reading
- [`3f42e5e3`](https://github.com/xbmc/xbmc/commit/3f42e5e30f01d56a29f9e30117d9fd40223f0218) [Bluray] Keep a playlist's video details owned until they are added
- [`1366a570`](https://github.com/xbmc/xbmc/commit/1366a57013e2f0140c0fb0061b8c6f84709ddb01) [utils] ItuT35: Tell rejected HDR10+ metadata from no memory to read it
- [`fdd59fa9`](https://github.com/xbmc/xbmc/commit/fdd59fa9ddd2e079561a2da509211b0a2c89e7a8) [utils] SeiMessages: Read the messages one at a time
- [`5f7d1158`](https://github.com/xbmc/xbmc/commit/5f7d1158fdcc133997c872c58d13d9e5e00efcd7) [utils] NalUnits: Add emulation prevention bytes in place
- [`16d8f9ae`](https://github.com/xbmc/xbmc/commit/16d8f9ae756c883ee3fa95f3f897854a33e98770) [PVR] Recordings window: Don't reopen an unwatched-only listing
- [`2cca6366`](https://github.com/xbmc/xbmc/commit/2cca63668470e45797d483f43ba2f363f7990c9c) [Bluray] Give every video stream of a disc its duration
- [`73ee9298`](https://github.com/xbmc/xbmc/commit/73ee9298aeb00fc63ee9eb9eb656483e862f5adc) [Video] Map an episode once, however many video streams its file has
- [`090ca989`](https://github.com/xbmc/xbmc/commit/090ca98998ad6f74fc174743fac0e76a44941c66) [Bluray] M2TSParser: Read the POC LSBs of long-term pictures at their length
- [`70265813`](https://github.com/xbmc/xbmc/commit/702658138f9f28718e8b38c0b52dc3ea6db7aac3) [Android] Read /proc/cpuinfo line by line
- [`e3c48274`](https://github.com/xbmc/xbmc/commit/e3c482742801d5181f6a702aaa675b25a364b519) Merge pull request #31139 from cheeeee/gles-sdr-peak-uniform
- [`5cca95b1`](https://github.com/xbmc/xbmc/commit/5cca95b16f06417c7e5dedf7756ff5221891581b) [GLES] Optimize subtitle palette encoding and glyph vertex building
- [`2c45ef3e`](https://github.com/xbmc/xbmc/commit/2c45ef3ebf06db50691e3904b0fc1474d234880d) [DX11] Cache default SRV and skip IsFormatSupport on cached views
- [`15d34417`](https://github.com/xbmc/xbmc/commit/15d3441727454f97ec1bf166bb77e949a0f51df1) Merge pull request #30242 from MikeSiLVO/video-season-view
- [`36b1b2b3`](https://github.com/xbmc/xbmc/commit/36b1b2b3796c08bc789a0c6add5aa7f296e67f37) Merge pull request #30990 from 78andyp/bitstream-shared-layer
- [`a9d30c11`](https://github.com/xbmc/xbmc/commit/a9d30c11aea0f4e4bc833bb3605f972c2b25a248) Merge pull request #30996 from 78andyp/blurayaudio
- [`da3e58ea`](https://github.com/xbmc/xbmc/commit/da3e58eab885b1eef48ee3a41f5e40e22fdfcc63) Merge pull request #31016 from larena1/fix/fadelabel-initial-pause
- [`d40da0db`](https://github.com/xbmc/xbmc/commit/d40da0dbed5cfcb5ea72c3979c16b90c753e4212) [rendering/capture] Split CCaptureBlit per render system
- [`3f14a538`](https://github.com/xbmc/xbmc/commit/3f14a538b6e05860c2ed9864af9d4dff5b29b144) Merge pull request #31269 from savek-cc/android-cpuinfo
- [`6e21ef2e`](https://github.com/xbmc/xbmc/commit/6e21ef2e82d3baade86e7b6724448edbf04002fc) Merge pull request #31266 from cheeeee/smbfile-reduce-locking
- [`0beb285f`](https://github.com/xbmc/xbmc/commit/0beb285fa4d36cabee915c02a28921ba6078a97b) Merge pull request #31216 from kontell/pvr/unwatched-recordings
- [`96ed1082`](https://github.com/xbmc/xbmc/commit/96ed10827380d626d9800934b9baa3713909f312) Merge pull request #31239 from L-S-D/pvr-rds-repeated-radiotext
- [`9a70068c`](https://github.com/xbmc/xbmc/commit/9a70068c44a453ee09ea57d799d57bd3ed57269a) Merge pull request #31277 from cheeeee/gles-overlay-renderer
- [`b677d2c3`](https://github.com/xbmc/xbmc/commit/b677d2c3aa6927059b4d85ccd7b6ee7fac9ca55a) Merge pull request #30818 from clementperon/upstream/17-wasm-addon-openssl
- [`1fb9071c`](https://github.com/xbmc/xbmc/commit/1fb9071c81c124d4be3b275ee0df942130f52273) Merge pull request #31254 from cheeeee/dv-copy-srv-cache
- [`bf938710`](https://github.com/xbmc/xbmc/commit/bf9387103118843d20e9f49623521a17baefa405) Merge pull request #31262 from cheeeee/fix-dx-overlay-alpha
- [`c0040eaf`](https://github.com/xbmc/xbmc/commit/c0040eaf370b4f009cdbacfe15723ff09546a9f2) Merge pull request #31274 from cheeeee/dx11-default-srv-cache
- [`996a4bfd`](https://github.com/xbmc/xbmc/commit/996a4bfd6cd84c5313f8d4cacab06b382b2748f5) Merge pull request #31267 from cheeeee/win32-utf8-paths
- [`a69e7bc4`](https://github.com/xbmc/xbmc/commit/a69e7bc4b814d9551e9177edfadddb61b6814d65) Update translation files (#31287)
- [`6f80cfeb`](https://github.com/xbmc/xbmc/commit/6f80cfebd6b155fbec917cdace2396f2f3301372) [video] Add tests for saving video and set tags as XML
- [`ff3b0699`](https://github.com/xbmc/xbmc/commit/ff3b06995ee5952d7ec9aad585d645f0932b073e) [video] Move video tag saving and library export to tinyxml2
- [`4abaee5b`](https://github.com/xbmc/xbmc/commit/4abaee5b47dc8453d8df5a34af5003bb19993efe) Merge pull request #31209 from lrusak/capture-blit-split
- [`8935afe8`](https://github.com/xbmc/xbmc/commit/8935afe8b2e553f528fd9bf96176f9070ac90a4d) Merge pull request #30948 from neo1973/tinyxml2/l4-video-export
- [`0f092779`](https://github.com/xbmc/xbmc/commit/0f092779c30b454486c364ea5c00eb0542bf9d4b) Merge pull request #30950 from neo1973/tinyxml2/l5-music-export
- [`0edc5087`](https://github.com/xbmc/xbmc/commit/0edc5087a9547033bb7c22e7825fe5b8d49aad0f) [Video] Read a listed video's streams uncached
- [`b9403032`](https://github.com/xbmc/xbmc/commit/b9403032da755914f5574643f49ae469aa244083) Merge pull request #30944 from neo1973/fix-smartredraw-setenabled
- [`4d147fa2`](https://github.com/xbmc/xbmc/commit/4d147fa27ca427d297acb78202472a97af054cc3) Merge pull request #31294 from 78andyp/listed-streams-uncached
- [`d017fd79`](https://github.com/xbmc/xbmc/commit/d017fd796ba50f08bb6eeb5555bef0205ca67ee5) Merge pull request #30963 from neo1973/fix-drm-immutable-property
- [`76044043`](https://github.com/xbmc/xbmc/commit/7604404305b18a255eecba7c3d99ad0022df0b08) Merge pull request #31153 from neo1973/fix-videofilter-f2b-depth

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/d1c9a259...76044043)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261215-76044043-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261212-d1c9a259

**Homebrew Version:** `23.26.346`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-13 18:59:42 PST`

**Commits:** 60

### All Commits

- [`cefdb079`](https://github.com/xbmc/xbmc/commit/cefdb079db947c01da5bd2a9a488bf4344361865) video: Preserve episode bookmarks at the beginning of a file
- [`d547216f`](https://github.com/xbmc/xbmc/commit/d547216f3b1dcc3a3075e5cb68d0f4382754f9cc) [GUI] Keep Home's library reload from dropping every widget's artwork
- [`7c1a2c2e`](https://github.com/xbmc/xbmc/commit/7c1a2c2e8702182eabcff7b03b7bc684f0996bcc) video: Handle legacy zero episode bookmarks
- [`9ef401d8`](https://github.com/xbmc/xbmc/commit/9ef401d8b4a11e6b3c5422fb4ead61c46df752d9) [depends][python3] Build native python with pymalloc
- [`94010cb4`](https://github.com/xbmc/xbmc/commit/94010cb41e2d8855fa01579c01526049d6dd35c0) [webOS] Don't set the pipeline speed from the audio player
- [`0c77af4e`](https://github.com/xbmc/xbmc/commit/0c77af4e03ef1d2748f1e3e78b5bf82ccb0dc94f) [settings] Do not hold the settings lock while running callbacks
- [`e3046589`](https://github.com/xbmc/xbmc/commit/e304658998402212ca5c171f3dae80ab0c099696) [settings] Do not ask to confirm a mode change the compositor made
- [`6c28b494`](https://github.com/xbmc/xbmc/commit/6c28b49444a08d67e69c644b8d9bf7d727d58a2e) [settings] Close the remaining paths that hold the lock across callbacks
- [`3add55b2`](https://github.com/xbmc/xbmc/commit/3add55b2dbaa69b0c6cc96e8972a709082b51bf5) [settings] Confirm the mode change where it is applied, not where it is recorded
- [`481f27f4`](https://github.com/xbmc/xbmc/commit/481f27f42293ca5e93a3a6ec3cb99a474ff9bc22) [settings] Deserialize with the settings lock released
- [`3c675a52`](https://github.com/xbmc/xbmc/commit/3c675a52e7fb743609851b4fcd6e7fad2c1be92c) [guilib] Ask the window system which keyboard to use
- [`49b4f061`](https://github.com/xbmc/xbmc/commit/49b4f061225e490a272a661649af0edc3d653afc) [Video] Show an add-on item's own information at a TV show source root
- [`c65f3aa5`](https://github.com/xbmc/xbmc/commit/c65f3aa57fe9491fea2b5618e9167bd26331bdaa) [webOS] Handle native seeks and synchronize pipeline timing
- [`26ab4676`](https://github.com/xbmc/xbmc/commit/26ab4676163b55e922ca488ef19eaf286b9d0859) [jobs] Wait in ~CJobQueue for a callback into it that is already running
- [`15319fdf`](https://github.com/xbmc/xbmc/commit/15319fdf91aae6d1397eaf1c5f7c8fdd2900a035) [interfaces] Let an add-on's kept threads go when it is disabled
- [`ee023611`](https://github.com/xbmc/xbmc/commit/ee02361148b8f5c4284207cd681f22deb560fa8a) [Bluray] Open a disc image as a stream when resuming
- [`cc1d2641`](https://github.com/xbmc/xbmc/commit/cc1d26419e93e4769301cc2f4d3ff969c64beb44) [filesystem][DAV] Provide stat data for WebDAV resources
- [`816411a4`](https://github.com/xbmc/xbmc/commit/816411a4a56e05fa1a5fa72138e8c16436d24c0d) [GUIMediaWindow] Go back past a path listed under another path
- [`aca569d3`](https://github.com/xbmc/xbmc/commit/aca569d3c07c0a948383b46bdd2c29d1aa0223e5) [filesystem][CFTPParse] Read an unparsable size or date as 0
- [`054267ba`](https://github.com/xbmc/xbmc/commit/054267ba9adf7d97c2b181b3c6f3d6bc6d49936f) [filesystem][DAV] Add tests for DAV date and response parsing
- [`91b04e2d`](https://github.com/xbmc/xbmc/commit/91b04e2d92b4e65ddee90d4d5f7accd6e763b0ec) [python] Don't sweep the callback queue from a handler's destructor
- [`8f4cfd53`](https://github.com/xbmc/xbmc/commit/8f4cfd53f8a8e454face5c739f61e4aeea9fb0a6) [python] Queue a thread's Python callbacks on their own queue
- [`650d1acb`](https://github.com/xbmc/xbmc/commit/650d1acb7dca49fc4c9fc370a621511251ad16e6) [GraphicContext] Don't copy RESOLUTION_INFO for per-frame queries
- [`6a8c561d`](https://github.com/xbmc/xbmc/commit/6a8c561d18f9cc308a681c9740117fb3dcd6afee) [GUIFontTTF] Only allocate temporary vertices on a cache miss
- [`a47c5219`](https://github.com/xbmc/xbmc/commit/a47c521978a39ecc17f78db591525fff2edd30cf) [BitstreamConverter] Make Dolby Vision RPU the last NAL of the AU
- [`bcd05fbc`](https://github.com/xbmc/xbmc/commit/bcd05fbc9abe330d1546889ba2ecc5714fb71225) [Bluray] Open a disc image as a stream for every bluray:// path
- [`a6ac9ac0`](https://github.com/xbmc/xbmc/commit/a6ac9ac0bf0a17d8f6ca71ec77457e2f11b82dc7) [depends] Drop redundant libaacs AACS_HOME patch
- [`463daf19`](https://github.com/xbmc/xbmc/commit/463daf193557241fb1dde57729e885abc74c7f4b) [threads] Fix TestTimer.RestartPostponesTimeout on slow machines
- [`50fa48ed`](https://github.com/xbmc/xbmc/commit/50fa48ed9c121331b22550a5a78c915136972ddc) [jobs] Remove a timed-out worker before releasing the lock
- [`332da8f2`](https://github.com/xbmc/xbmc/commit/332da8f22f494b93ab1cab2ba68eb2d1a91c959b) [depends] Bump libandroidjni
- [`4a7f58c5`](https://github.com/xbmc/xbmc/commit/4a7f58c58a27aa96838a187a9efaee22ab5c437f) [Android] Hide the battery level on a device without a battery
- [`17243dbd`](https://github.com/xbmc/xbmc/commit/17243dbd734cd201cca2434a822a1d835583d85a) [GraphicContext] Don't copy RESOLUTION_INFO for the FPS override
- [`556ed007`](https://github.com/xbmc/xbmc/commit/556ed00763d92716f3815da58219a5a7dc55fbd0) [GraphicContext] Correct the GetResInfo() overload's doc comment
- [`753d69ac`](https://github.com/xbmc/xbmc/commit/753d69acd4bbf4d783d2238fdb541a77ccad5ca9) Merge pull request #31187 from clementperon/upstream/jobmanager-worker-exit-race
- [`82b8e176`](https://github.com/xbmc/xbmc/commit/82b8e176fc8fe22f054f548c4fad6294de8f797a) Merge pull request #31165 from clementperon/upstream/timer-restart-atomic
- [`d7f7d037`](https://github.com/xbmc/xbmc/commit/d7f7d037a576b3776d7c2de529ac3e628a433111) Merge pull request #31167 from clementperon/upstream/gui-per-frame-copies
- [`5e67c9a4`](https://github.com/xbmc/xbmc/commit/5e67c9a4f2221f04b69fd45e60e90f4c5431876d) [video] Probe an add-on item's streams from its resolved path
- [`cf94ad89`](https://github.com/xbmc/xbmc/commit/cf94ad8916111a9b350a4f6b7f87f059ac5b4091) [video] Store an add-on library item's streams when played
- [`d985af83`](https://github.com/xbmc/xbmc/commit/d985af837d76874215c1e0a1c2309a45fdeef432) Merge pull request #30642 from kontell/fix/widget-flicker
- [`0d8aa72e`](https://github.com/xbmc/xbmc/commit/0d8aa72eadb5d0b547ecae73585cf735c4ec022f) Merge pull request #30713 from kontell/fix/android-no-battery
- [`68134365`](https://github.com/xbmc/xbmc/commit/68134365faced9133e0d6ad6c91d9bd0052b1e6e) Merge pull request #31190 from kontell/python/callback-queue-per-thread
- [`c588bdef`](https://github.com/xbmc/xbmc/commit/c588bdef163b50a530ed7a6eee2a1c59c0163c70) Merge pull request #31179 from garbear/libaacs-fix
- [`5ff071d2`](https://github.com/xbmc/xbmc/commit/5ff071d241816312c82d83d8b4323f4dfec757bd) Merge pull request #31168 from sundermann/webos-dovi-rpu-last
- [`c290eff9`](https://github.com/xbmc/xbmc/commit/c290eff96a73fd113cd7036e6cf4388f12cb9ed4) Merge pull request #31125 from larena1/fix/kept-threads-addon-events
- [`8e0ec1bd`](https://github.com/xbmc/xbmc/commit/8e0ec1bd94fc7cfa7f68de7fe791680b07efe769) Merge pull request #31063 from davidheitman/fix/settings-lock-held-across-callbacks
- [`d2327fad`](https://github.com/xbmc/xbmc/commit/d2327fada2514938ea4df0d074bf53441bec6116) Merge pull request #31064 from davidheitman/fix/no-confirm-for-compositor-mode-change
- [`8eed2657`](https://github.com/xbmc/xbmc/commit/8eed26578c490d594b3fa0f72965e7db3e273b51) Merge pull request #31105 from savek-cc/jobqueue-completing-callback
- [`5d25a8e1`](https://github.com/xbmc/xbmc/commit/5d25a8e1d1022365b5647babbac7b6f1453906d8) Merge pull request #31077 from da-anda/fix/plugin-streamdetails
- [`b99f6244`](https://github.com/xbmc/xbmc/commit/b99f6244b4ec41c87d20d755a79ba087cd0c23c4) Merge pull request #31157 from da-anda/fix/back-to-listed-library-nodes
- [`d7508f4a`](https://github.com/xbmc/xbmc/commit/d7508f4a51731b23167b7a5e9ce48dce649c30c5) Merge pull request #31080 from clementperon/upstream/keyboard-factory-platform
- [`d143bf61`](https://github.com/xbmc/xbmc/commit/d143bf61027b2ded7df5873de19e733a68ab8bd3) [webOS] Add keyboard wayland extensions
- [`30cfa144`](https://github.com/xbmc/xbmc/commit/30cfa144ee686a8310e17f18ffd022994c103c6f) [webOS] Add native on-screen keyboard
- [`a05cb31e`](https://github.com/xbmc/xbmc/commit/a05cb31e043f27faa36bdaf7207f4544b4538689) Merge pull request #31060 from nalor/fix/bluray-iso-resume-only
- [`42291ef5`](https://github.com/xbmc/xbmc/commit/42291ef59bc15636265c387aa0f1457a340d0fe9) Merge pull request #30731 from alephnot/pr/ftpparse-exception-safe
- [`b22621df`](https://github.com/xbmc/xbmc/commit/b22621dfe392282b99530b855545c78033f9647c) Merge pull request #30657 from alephnot/pr/webdav-dir-stat
- [`84df6def`](https://github.com/xbmc/xbmc/commit/84df6def1764c27e9f3001984f5c2751c413486f) Merge pull request #31099 from kel-mo/video-info-addon-root
- [`e54b3a74`](https://github.com/xbmc/xbmc/commit/e54b3a74bb734b1443c643c7d10ab1822ebf6b02) Merge pull request #31043 from sundermann/depends-native-python-pymalloc
- [`bd71c9df`](https://github.com/xbmc/xbmc/commit/bd71c9df40aa9dfe1bff734bad46ba4ed403bb49) Merge pull request #28206 from sundermann/webos-improved-pts
- [`79410062`](https://github.com/xbmc/xbmc/commit/79410062d9d9a5b97be0fe0a129e22ec1f6a8a0e) Merge pull request #28792 from sundermann/webos-keyboard
- [`d1c9a259`](https://github.com/xbmc/xbmc/commit/d1c9a259827f557d09125be1ae1f6d0c8ca49902) Merge pull request #30885 from Kodi-Allen/fix/episode-bookmark-zero

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/9c3d3053...d1c9a259)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261212-d1c9a259-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261210-9c3d3053

**Homebrew Version:** `23.26.344`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-11 20:53:27 PST`

**Commits:** 74

### All Commits

- [`e57c0535`](https://github.com/xbmc/xbmc/commit/e57c0535587a9ed09eb73dea6e8a4e5bc19ebada) [RetroPlayer] Return freed memory to the system when a game closes
- [`0a3dbcc2`](https://github.com/xbmc/xbmc/commit/0a3dbcc2dff59fb97d301e52f2d92e85f638abc3) FFmpegImage: Use the picture's own YCbCr matrix
- [`792c0194`](https://github.com/xbmc/xbmc/commit/792c01948ef87b6342b23825765b7274a939c58c) RetroPlayer: Keep pacing off for a second after a slow frame
- [`731c1681`](https://github.com/xbmc/xbmc/commit/731c1681cd0eef4bd8f13f4c66180766a4d19aa6) [filesystem] Fix division by zero in CZipManager::GetZipList
- [`71b676c0`](https://github.com/xbmc/xbmc/commit/71b676c0ba91030e1a2192c0f847c0d526b77907) [python] Let an add-on's subclass set its class attributes
- [`a6b3e64f`](https://github.com/xbmc/xbmc/commit/a6b3e64fc349ac6cdb11dabb154c2bb08b90c019) GUIFontTTFGL: draw a font batch with its own shader, texture and blending
- [`a8f19a26`](https://github.com/xbmc/xbmc/commit/a8f19a26bdde1837afdcfe766eb685292d016218) Don't deadlock when playback is stopped while an OK dialog is open
- [`e507db53`](https://github.com/xbmc/xbmc/commit/e507db533b97dd5fdaa4d64853bf59c5ec26d0b3) Close a modal dialog when the thread waiting for it is stopped
- [`1a00021e`](https://github.com/xbmc/xbmc/commit/1a00021e846a73c52c53c06e9ce9f7f88e2f0159) [AudioEngine] ActiveAE: Put a period of silence ahead of a game's sound
- [`3073ba0e`](https://github.com/xbmc/xbmc/commit/3073ba0e0bbf3b62dc9cea137de0c49199518e99) ImageDecoder: refuse an add-on picture too large to scale down
- [`201dede9`](https://github.com/xbmc/xbmc/commit/201dede9e853469a52b22ff1c5c0a0c19cea1e9f) [RetroPlayer] Fix a crash when Kodi quits while a game is opening
- [`cb7ff1fa`](https://github.com/xbmc/xbmc/commit/cb7ff1fad6e4cb94f212c2288b05cff65c52da1a) [messaging] Let the app thread act before a waiting sender wakes
- [`8ebd262d`](https://github.com/xbmc/xbmc/commit/8ebd262db1ad85611be6b3fd7bebbfa5a1f9ea51) [guiinfo] Give other threads the list item the GUI thread published
- [`90b37252`](https://github.com/xbmc/xbmc/commit/90b372522f177935b1c81c41ac7274e7acfbb980) [python] Publish the list item before a script can read it
- [`55ece2f7`](https://github.com/xbmc/xbmc/commit/55ece2f74c26b4e8255b2bff74773d6baf3de611) RetroPlayer: Frame a game with its bezel
- [`40ad8aa1`](https://github.com/xbmc/xbmc/commit/40ad8aa12cafc41b00b99c5430d29033110200b9) [FFmpeg] Keep decoder error messages readable in Kodi logs
- [`45893293`](https://github.com/xbmc/xbmc/commit/45893293322578fe69d76bb33da7b40975042683) [VideoPlayer] Report the returned DRM PRIME decoder pixel format
- [`4a4a698c`](https://github.com/xbmc/xbmc/commit/4a4a698c3b95ae03025156068e9036dfe7bbb7a5) [RetroPlayer] Preserve rotation when restoring a paused frame
- [`aaa5905c`](https://github.com/xbmc/xbmc/commit/aaa5905c97685034040a4860c19cb52cfc91cbb8) [VideoPlayer] Gate viewport tracing on video component logging
- [`5f9093a1`](https://github.com/xbmc/xbmc/commit/5f9093a1e6196d9d5a38279c21439267fce79d62) [filesystem][CurlFile] Send the body given to SetPostData
- [`dd9b6149`](https://github.com/xbmc/xbmc/commit/dd9b6149fe0997bb47128997879fd047e055337a) [filesystem][CFileCache] Read unknown forward capacity as empty cache
- [`6229c79b`](https://github.com/xbmc/xbmc/commit/6229c79b101023fe4e7a5839ee9bb455ac5b0b0a) [filesystem][test] Cover unknown-size sources with the disk cache
- [`1684446e`](https://github.com/xbmc/xbmc/commit/1684446e027fdc6eea27b6e46a6000e987a78174) [utils] BitstreamConverter: skip no-op NAL walk and reuse buffers
- [`7eb5eef5`](https://github.com/xbmc/xbmc/commit/7eb5eef5d692542d0ba3b917fc0614660bb97751) [utils] BitstreamConverter: fetch libdovi header only when converting
- [`370fe081`](https://github.com/xbmc/xbmc/commit/370fe0817c1b9f66901a666b28846df06e447741) [VideoPlayer] Prevent 32-bit integer overflow in CDVDMessageQueue::GetLevel
- [`2818d885`](https://github.com/xbmc/xbmc/commit/2818d8857b97ab23bdbdc544c220ca4342a34e3a) [guilib] Fix texture refcount leak in CGUITextureManager::Load
- [`8790b501`](https://github.com/xbmc/xbmc/commit/8790b501d2b897b2c2d7566b912f97db0ccfa513) [utils] HevcSei: allow moving result vector in RemoveHdr10PlusFromSeiNalu
- [`7496b076`](https://github.com/xbmc/xbmc/commit/7496b07620cc24b9b51605e336f22494e93daee2) [filesystem][CFileCache] Make cross-thread state atomic
- [`356588fb`](https://github.com/xbmc/xbmc/commit/356588fb64390dbf81cc299691fcb627cfbd9ed6) [posix][smb] Don't take a session check without an answer for a refusal
- [`424cc68d`](https://github.com/xbmc/xbmc/commit/424cc68d257c50b0fbe0c9d6ecb891c7e567fec2) [posix][smb] Give calls new contexts as the device wakes from sleep.
- [`a7efe5c6`](https://github.com/xbmc/xbmc/commit/a7efe5c611096da83a24cf89c03a84bbb8cbf241) [posix][smb] Leave a file whose read gets no answer to its context to close
- [`7652477c`](https://github.com/xbmc/xbmc/commit/7652477cf6db6f44f60cc64f7ae7d80668a38668) Merge pull request #31068 from garbear/fix-ffmpeg-error-strings
- [`c2b33280`](https://github.com/xbmc/xbmc/commit/c2b332808c0af5c980f94c4ef67e7f373b8132dd) Merge pull request #31134 from alephnot/filecache-adaptive-level-zero-size
- [`b82239c1`](https://github.com/xbmc/xbmc/commit/b82239c182969dd5c5347e889bc701ce76fa7b72) Merge pull request #31132 from alephnot/filecache-cross-thread-atomics
- [`82b00686`](https://github.com/xbmc/xbmc/commit/82b0068697443c2e4c8068f0a54f1f16736f8aa6) [depends] libdvdread: backport the wasm off64_t fix
- [`da019d56`](https://github.com/xbmc/xbmc/commit/da019d568fa4d50e5b98e1782337c43d651aa22a) Merge pull request #31087 from 78andyp/smb-sleep-wake
- [`c955bae0`](https://github.com/xbmc/xbmc/commit/c955bae0eeb563ae7fc4733fd02354f99ab6e3af) Merge pull request #31140 from cheeeee/bitstream-hevcsei-hotpath
- [`18fdfab5`](https://github.com/xbmc/xbmc/commit/18fdfab53372977bb51aa14c076f88ebd34ebacb) [Windows] Bump Python to 3.15.3 / pycryptodome to 4.7.0 / OpenSSL to 3.5.10 / expat to 2.11.0
- [`3935e4c4`](https://github.com/xbmc/xbmc/commit/3935e4c49a450d4e30b52544b8329ede3bc92bff) [depends][python3] Use depends zlib, bzip2 and sqlite3 on wasm
- [`7f248d42`](https://github.com/xbmc/xbmc/commit/7f248d42a235ec2b7f7b593124f303629eb878d5) [WASM] Bump the Emscripten SDK to 7.0.4
- [`a47e3300`](https://github.com/xbmc/xbmc/commit/a47e33006166df0c80f5fc5cbf5904cc0cbdf3d6) Merge pull request #31156 from clementperon/upstream/libdvdread-wasm-off64
- [`2bbbff19`](https://github.com/xbmc/xbmc/commit/2bbbff19811fb810898cfb5f6e776eefb2d6e960) [filesystem][CCircularCache] Restore read position after a failed seek wait
- [`30684971`](https://github.com/xbmc/xbmc/commit/306849719aaaae4a58ba9245035af9496b2105c7) [filesystem][test] Cover failed forward seeks on non-seekable sources
- [`b10c8d35`](https://github.com/xbmc/xbmc/commit/b10c8d358478bbb58aa774b7724f1d43244c5fbc) [filesystem][test] Cover in-window seek success and window boundary
- [`36201a97`](https://github.com/xbmc/xbmc/commit/36201a976db14b55f051d280be0736f8853f34da) [filesystem][CCircularCache] Reject reads after seek rollback loses data
- [`70604a5f`](https://github.com/xbmc/xbmc/commit/70604a5f275066d023fd38f83e0d4cb5321b21ee) [filesystem][test] Cover failed seek rollback after cache wrap
- [`f5240765`](https://github.com/xbmc/xbmc/commit/f524076539dfed98449c5fa5359caf5316fffcb9) [filesystem][FileCache] Reject no-op seeks on an invalid cache cursor
- [`f066918c`](https://github.com/xbmc/xbmc/commit/f066918c76d04a0384620d4e62c61691726585a8) [filesystem][test] Cover same-position seek after cache wrap
- [`c0867dc8`](https://github.com/xbmc/xbmc/commit/c0867dc8baa9c075fec02d35bc3d3027e3edf460) Merge pull request #31164 from clementperon/upstream/wasm-emscripten-7.0.4
- [`e0904647`](https://github.com/xbmc/xbmc/commit/e0904647e5a05dbf9a7c97b866b9cd95c5189d80) [ActiveAE] Keep the engine sync tests from stalling on a slow builder
- [`275fa1dd`](https://github.com/xbmc/xbmc/commit/275fa1dd76a57a44a98e964701dd6bb293fee04d) [threads] Avoid needless wakeups and allocations in CEvent and CJobManager
- [`f3744c21`](https://github.com/xbmc/xbmc/commit/f3744c2172d3fedf6ebb9f88585497f264a98203) Merge pull request #30416 from sunlollyking/gl-font-batch-shader
- [`30f4627c`](https://github.com/xbmc/xbmc/commit/30f4627c5e6d968ae82be89b3fbec5562ee12506) Merge pull request #30746 from sunlollyking/pacing-resume-delay
- [`ea737a71`](https://github.com/xbmc/xbmc/commit/ea737a715022bb5cc233d431826452ccc1a2a282) Merge pull request #30767 from sunlollyking/python-subclass-class-attributes
- [`dac329c7`](https://github.com/xbmc/xbmc/commit/dac329c7b93e186893810a8eed3fac5207aadfd6) Merge pull request #30903 from kel-mo/retroplayer-open-closed
- [`acf945e7`](https://github.com/xbmc/xbmc/commit/acf945e78bf0d38739f3f19f16ac2218317b59d6) Merge pull request #30762 from kel-mo/published-list-item
- [`acecabb4`](https://github.com/xbmc/xbmc/commit/acecabb419ebac6594be248246d59dc6e3db08a3) Merge pull request #30613 from kel-mo/ffmpegimage-matrix
- [`8a9d92e9`](https://github.com/xbmc/xbmc/commit/8a9d92e9950144ba8b7071cf067c6669b4916e59) Merge pull request #30544 from kel-mo/addon-dialog-stop-deadlock
- [`81231e54`](https://github.com/xbmc/xbmc/commit/81231e54406f5cef0b8cf0314f7e102132cf0e6d) Merge pull request #31072 from garbear/fix-paused-frame-rotation
- [`9f339e02`](https://github.com/xbmc/xbmc/commit/9f339e028b5f99768695f1e46a1f8507c9750c29) Merge pull request #30452 from kel-mo/retroplayer-audio-realtime
- [`d1fbf29e`](https://github.com/xbmc/xbmc/commit/d1fbf29ee6b41fd7c90bba72cde2212e0b12b77d) Merge pull request #31070 from garbear/fix-drmprime-process-info
- [`88581002`](https://github.com/xbmc/xbmc/commit/88581002867c7c268c90a09b4d22dd9c537be9b4) Merge pull request #31069 from garbear/gate-viewport-logging
- [`62db97cc`](https://github.com/xbmc/xbmc/commit/62db97cc44c29ba6e9765238a35e2c6c8d526bc5) Merge pull request #30156 from sunlollyking/retroplayer-bezels-master
- [`3c28edbb`](https://github.com/xbmc/xbmc/commit/3c28edbbe729624d027e475c0f794e2c4ebdba99) Merge pull request #30455 from sunlollyking/retroplayer-trim-after-game
- [`b11b69b2`](https://github.com/xbmc/xbmc/commit/b11b69b221f6732033a4fef0e8924ff2ba9045df) Merge pull request #31133 from alephnot/circular-cache-seek-rollback
- [`66a3a498`](https://github.com/xbmc/xbmc/commit/66a3a498c293a40efb5a5fee68039c0230391088) Merge pull request #31158 from thexai/python-3.15.3
- [`b1deb06d`](https://github.com/xbmc/xbmc/commit/b1deb06d90d73d0ddbe76b3391803818b2be3d11) Merge pull request #30793 from kel-mo/imagedecoder-size-check
- [`7d42e7f0`](https://github.com/xbmc/xbmc/commit/7d42e7f0f9862199e335f85d4c32887c49eaee0f) Merge pull request #31142 from cheeeee/videoplayer-msgqueue-overflow
- [`492728f0`](https://github.com/xbmc/xbmc/commit/492728f02c93c9fdf8e4ff90e42af79ca9692076) Merge pull request #31141 from cheeeee/guilib-texture-refcount-leak
- [`8bb94115`](https://github.com/xbmc/xbmc/commit/8bb94115776ebf763ed2d83fff33178f65aa8f53) Merge pull request #30727 from alephnot/pr/zipmanager-eocd-divzero
- [`7274d51c`](https://github.com/xbmc/xbmc/commit/7274d51c20e9c95ec7c2895c1f65ca6ec90ffe6e) Merge pull request #31130 from alephnot/curl-setpostdata-body
- [`e30b2b5d`](https://github.com/xbmc/xbmc/commit/e30b2b5d7d9242b1e84ead11349a84e2438f7f3e) Merge pull request #31162 from clementperon/upstream/wasm-python-depends-libs
- [`a11935c0`](https://github.com/xbmc/xbmc/commit/a11935c02f8c96f0a43b66a60bc6176f36c9fb20) Merge pull request #31166 from clementperon/upstream/jobmanager-idle-wakeups
- [`9c3d3053`](https://github.com/xbmc/xbmc/commit/9c3d30538c7d4585b8431cad0df0fac1f457a17a) Merge pull request #31136 from popcornmix/activeae-sync-test-pacing

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/3f76ce43...9c3d3053)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261210-9c3d3053-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261208-3f76ce43

**Homebrew Version:** `23.26.342`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-09 18:00:34 PST`

**Commits:** 46

### All Commits

- [`8daf55ab`](https://github.com/xbmc/xbmc/commit/8daf55ab32fa8252fece846e1b291e3b0b547a39) cc_decoder708: clamp col_count and pen position to prevent heap out-of-bounds write
- [`e7c53b5a`](https://github.com/xbmc/xbmc/commit/e7c53b5a28f716d2cfa59b2c7bd892633f472b1f) [Estuary] Hide keyboard suggestions while the text is empty
- [`3efe2db1`](https://github.com/xbmc/xbmc/commit/3efe2db18a2c34e7ce10bab71839ebc739d30439) DVDFileInfo: check the result of the plain swscale conversion
- [`9fbc21fc`](https://github.com/xbmc/xbmc/commit/9fbc21fc2a164db4a047863464f02d4cfe5fd710) DVDFileInfo: scale thumbnails bilinear on the plain swscale path
- [`1d02fdfe`](https://github.com/xbmc/xbmc/commit/1d02fdfec37807ac328d137afa74146126c94ca2) DVDFileInfo: use color managed swscale only for HDR and other gamuts
- [`3ee9d91c`](https://github.com/xbmc/xbmc/commit/3ee9d91c653067116d43e65fa19fd78e3dce8f6c) [gbm] Tell the display when a game is on screen
- [`82555db3`](https://github.com/xbmc/xbmc/commit/82555db36be360321abf4052217da106b367d6fa) [VideoPlayer] Give post-processing its own system memory buffers
- [`18c66ad8`](https://github.com/xbmc/xbmc/commit/18c66ad879a435649e53349f27c478a50a2fca3f) [input] Let the pinch detector follow every touch pointer update
- [`c621825f`](https://github.com/xbmc/xbmc/commit/c621825f8ac5cedf4085fcff2da22e473b316c5a) [input] Start a multi touch gesture when any of its pointers moves
- [`90f07317`](https://github.com/xbmc/xbmc/commit/90f0731727cef45aedb7cb67b261a387e475bc0e) [Android] Replace usage of the NDK cpufeatures library
- [`5604b6a1`](https://github.com/xbmc/xbmc/commit/5604b6a1c7f95cdf607536daee91281f53ea34ad) [input] Keep ignored touch pointers out of the gesture detectors
- [`3f7084d7`](https://github.com/xbmc/xbmc/commit/3f7084d759b0ceb2946b53cb590b05041d3f9083) [input] Start a new multi touch gesture from where its pointers are
- [`ce94bc8c`](https://github.com/xbmc/xbmc/commit/ce94bc8c58fd9d89365ee6c5a74e99d78418c72f) [Android] Fix Pillow multi-phase extension loading
- [`f0e69ea0`](https://github.com/xbmc/xbmc/commit/f0e69ea0b2571a9080a2438550514f2c9b66784d) [network] Test GetIpStr, GetMaskByPrefixLength and IsLocalHost
- [`593c54d9`](https://github.com/xbmc/xbmc/commit/593c54d9409b00163f972e2bf5633c3443435bad) [network] Move GetIpStr and GetMaskByPrefixLength to KODI::NETWORK
- [`ca1096a9`](https://github.com/xbmc/xbmc/commit/ca1096a9fe6e220c07dbcaf91035019fc4aae98f) [network] Don't shift by 32 bits for a /0 netmask
- [`98e96074`](https://github.com/xbmc/xbmc/commit/98e96074e1ea1c0b062caaa654d88239d8c57aa2) [depends] Bump pycryptodome to 4.7.0
- [`9d3d5a87`](https://github.com/xbmc/xbmc/commit/9d3d5a87d72f544a76fc611fd0f5c23a670cd854) [depends] Bump xz to 5.8.5
- [`21802354`](https://github.com/xbmc/xbmc/commit/21802354dd2828893aab58f64e034c703ad8d4be) [depends] Bump samba to 4.25.2
- [`044a06ac`](https://github.com/xbmc/xbmc/commit/044a06ac543be39ace608224cd81bdc0126a8527) [depends] Bump libgpg-error to 1.62
- [`92e2ed35`](https://github.com/xbmc/xbmc/commit/92e2ed35f4efe54ef289822989f102beadd2e456) [depends] Bump libbluray to 1.5.2
- [`acc25c17`](https://github.com/xbmc/xbmc/commit/acc25c170ef8814b2917131029542b877fea21fe) [depends] Bump OpenSSL to 3.5.10
- [`ff5e9893`](https://github.com/xbmc/xbmc/commit/ff5e98934d419793ff7de6e4413e739e057e7e1f) [depends] Bump libdvdread to 7.1.1
- [`94ef2bcd`](https://github.com/xbmc/xbmc/commit/94ef2bcd509b9cca601ef91ae2f6d2f2c0c81459) Merge pull request #31052 from joseluismarti/pillow
- [`801b94f7`](https://github.com/xbmc/xbmc/commit/801b94f74618feffc07d94e042b3eedede90d4f9) Merge pull request #31038 from joseluismarti/cpufeatures
- [`3dd6244e`](https://github.com/xbmc/xbmc/commit/3dd6244e23d6da5dbd44e9b65d5e31b2adfa5bac) Merge pull request #30993 from kel-mo/pp-sysmem-buffers
- [`4ea49197`](https://github.com/xbmc/xbmc/commit/4ea491973343de0924473b9ea9df60a50e403b19) [network] Rename the ICMP PingHost to IcmpPing
- [`36f5c506`](https://github.com/xbmc/xbmc/commit/36f5c5062f3eb95026396050062bf820b91c76b3) [network] Take the IcmpPing timeout as std::chrono::milliseconds
- [`4dcea6ac`](https://github.com/xbmc/xbmc/commit/4dcea6ace155cf8ac81d70d7ecf874c8e93d2a8c) Merge pull request #29544 from TristanInSec/fix/cc708-col-count-oob-write
- [`b57240b3`](https://github.com/xbmc/xbmc/commit/b57240b36951be6ab8b054f038b51d828c2d7c66) Merge pull request #30350 from sunlollyking/gbm-game-content-type-master
- [`5e433c28`](https://github.com/xbmc/xbmc/commit/5e433c2807cd89b4f482afd8e4a1f1b0bf1e52dc) Merge pull request #30096 from AnonTester/estuary-keyboard-stale-suggestions
- [`ed65e5ba`](https://github.com/xbmc/xbmc/commit/ed65e5bab6206409423a4ceca28047a9d57392b7) [posix][smb] Make all calls but reads, writes and seeks one at a time
- [`f20094a6`](https://github.com/xbmc/xbmc/commit/f20094a64bcad4d6ec3645241348a1ad2eeefbe0) [ActiveAE] Keep the atempo tempo for small sync corrections
- [`2631c9b7`](https://github.com/xbmc/xbmc/commit/2631c9b7d1ab1b7f5c598a853261951e3ca49dd3) [ActiveAE] Test that the delay stays put while in sync at a tempo
- [`7d1c779b`](https://github.com/xbmc/xbmc/commit/7d1c779b59561d6146d7069137e915932b64fe34) Merge pull request #31114 from popcornmix/atempo-keep-tempo
- [`52b6e286`](https://github.com/xbmc/xbmc/commit/52b6e28679c81b7ce9bdbecf55af4024e6fb123f) Merge pull request #31003 from lrusak/network-utils
- [`03941453`](https://github.com/xbmc/xbmc/commit/03941453c201235c431ca7a200a69a62470b4681) Merge pull request #31004 from lrusak/network-icmp-ping
- [`22db49d9`](https://github.com/xbmc/xbmc/commit/22db49d980a5e2fff09234ddc403a2d0c2fb79fc) Merge pull request #31030 from lrusak/touch-pinch-update
- [`3eb85432`](https://github.com/xbmc/xbmc/commit/3eb854325e320e6365bae5e84efeb205e173acfb) [network] Fix the IsLocalHost test after the IcmpPing rename
- [`401ea9f8`](https://github.com/xbmc/xbmc/commit/401ea9f812576a3f534129117df56fcc20ffe1d1) Merge pull request #31138 from lrusak/network-test-icmpping-fix
- [`d3015eca`](https://github.com/xbmc/xbmc/commit/d3015eca7c7b6182b6ad3e774888f8a65673a188) Merge pull request #31057 from sundermann/depends-bumps-2026-12
- [`c8ca4d59`](https://github.com/xbmc/xbmc/commit/c8ca4d59b86164ec4bbf3e3a84852cca8f58ab7a) Merge pull request #31058 from sundermann/depends-libdvdread-7.1.1
- [`9e4ba55d`](https://github.com/xbmc/xbmc/commit/9e4ba55d7a1b17aee15978bd4bc2ec4c45d8d571) Merge pull request #31116 from 78andyp/smb-calls-one-at-a-time
- [`a6de645a`](https://github.com/xbmc/xbmc/commit/a6de645a11cca49d1e0f1fd2c12dcaf73c1f91c0) Merge pull request #30039 from Portisch/fix/thumbnail-decode-memory
- [`0a237236`](https://github.com/xbmc/xbmc/commit/0a237236508b747002fba98e509125c0b8c719b1) Update translation files
- [`3f76ce43`](https://github.com/xbmc/xbmc/commit/3f76ce4360eb8b45e2d6a92bbd88f73296411ef1) Merge pull request #31118 from weblate/weblate-kodi-add-ons-skins-skin-estuary

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/0b6d749a...3f76ce43)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261208-3f76ce43-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261206-0b6d749a

**Homebrew Version:** `23.26.340`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-07 17:01:37 PST`

**Commits:** 31

### All Commits

- [`63eca06b`](https://github.com/xbmc/xbmc/commit/63eca06bf5bc6cbbf2699f6f582344f292beadac) [FileItemList] Free cleared items outside the list lock
- [`d2e31d0e`](https://github.com/xbmc/xbmc/commit/d2e31d0e0e9b8927452b3cbe2adda709d2092f2b) [guilib] Give each thread its own control group ID collector
- [`46d116c2`](https://github.com/xbmc/xbmc/commit/46d116c227f0508d00162c974bb381635bfe0fd8) [GUIMediaWindow] Read the list size once in GetCurrentListItem
- [`1c8d6238`](https://github.com/xbmc/xbmc/commit/1c8d62385cb9f295fc70e112e2e8a2febb3ac17b) [Wayland] Don't set a source rectangle on the main surface viewport
- [`0db3dfe1`](https://github.com/xbmc/xbmc/commit/0db3dfe1e93b5530424d5ef215fe006a2d5cceb8) [Application] Don't schedule a skin reload while Kodi stops
- [`0489e2a0`](https://github.com/xbmc/xbmc/commit/0489e2a0a712c9341dd162144ad3476862870ec1) [AudioEngine][ActiveAE] Run on the null sink when no sink is registered
- [`35750737`](https://github.com/xbmc/xbmc/commit/3575073737ed6580a532f5c54c39fc1a194b5a24) [cmake] FindFFMPEG.cmake: remove WITH_FFMPEG
- [`ddfe0866`](https://github.com/xbmc/xbmc/commit/ddfe086628a643536c7e14ce421027c740b7fd2f) [cmake] FindFFMPEG.cmake: search FFMPEG_PATH first
- [`8f883188`](https://github.com/xbmc/xbmc/commit/8f88318871d85d199bf1edc9ef0987c6b931bb8f) [VideoPlayer] Only use the Wayland DMA buffer pool with DRM PRIME
- [`b8df5ed9`](https://github.com/xbmc/xbmc/commit/b8df5ed96413b3a5ea297010a9f2d23244bd277a) Darwin: Forward Game Controller motion samples to joystick input
- [`f03f67b7`](https://github.com/xbmc/xbmc/commit/f03f67b7e0b5d82bad348eed400bedeb4918a8ea) [VideoPlayer] Hide the DRM PRIME settings on x86 while they are off
- [`3463d435`](https://github.com/xbmc/xbmc/commit/3463d4350c3ded116368c0d3a32fcff01e801824) [filesystem] Move platform file systems out of the factories
- [`6ee56481`](https://github.com/xbmc/xbmc/commit/6ee564816edb527de0990b962fce95291482089e) DisplaySettings: rescale calibrations made at another GUI size
- [`dab33907`](https://github.com/xbmc/xbmc/commit/dab33907feb06898d0e9f8202e39803e328f5b29) [utils] Clear failed buffer mappings before retrying
- [`9e3be127`](https://github.com/xbmc/xbmc/commit/9e3be127190a2a706ee5f9a9d96171d2c462d700) [EGL] Accept file descriptor zero when importing DMA buffers
- [`318bfc42`](https://github.com/xbmc/xbmc/commit/318bfc42b516eb6dbe5a46d666677cdd6286029c) [GBM] Fail buffer creation when dma-buf export fails
- [`167464a5`](https://github.com/xbmc/xbmc/commit/167464a587289dae6ea848e76cd5003f9634722b) [utils] Retry interrupted DMA-BUF sync ioctls
- [`bf862108`](https://github.com/xbmc/xbmc/commit/bf8621087f55944433351cf07ab83763ac9daaa1) Merge pull request #31067 from garbear/retry-dmabuf-sync
- [`2bc19a6c`](https://github.com/xbmc/xbmc/commit/2bc19a6c6fd2f0ef97b9c2f4c205c08708bf93bd) Merge pull request #31066 from garbear/fix-gbm-export
- [`d4580581`](https://github.com/xbmc/xbmc/commit/d458058112ec24d3d9f28ed48c0669d8ca60cff2) Merge pull request #31065 from garbear/fix-dma-buffers
- [`d03ac72c`](https://github.com/xbmc/xbmc/commit/d03ac72c30b1334980036f5845a0d96b89527122) Merge pull request #30982 from garbear/darwin-motion
- [`3ca724b2`](https://github.com/xbmc/xbmc/commit/3ca724b200edaf195f1810bfdbb6029eb356e1a8) Merge pull request #29855 from popcornmix/guicalib
- [`48907594`](https://github.com/xbmc/xbmc/commit/48907594a422b1f7d2028c7d99fb07d849a17a0f) Merge pull request #31001 from clementperon/upstream/filesystem-factory-platform
- [`92b0d867`](https://github.com/xbmc/xbmc/commit/92b0d8679a266017c93ff1ec1442a1aa69538723) Merge pull request #27570 from lrusak/cmake-ffmpeg
- [`a3b009ee`](https://github.com/xbmc/xbmc/commit/a3b009ee4e989f96f43dc3189bb27843a125c324) Merge pull request #30827 from lrusak/null-audio-backend
- [`29909d1f`](https://github.com/xbmc/xbmc/commit/29909d1f8b0ac568bb7800938fa690ccc1443c54) Update translation files (#31002)
- [`723a5d8a`](https://github.com/xbmc/xbmc/commit/723a5d8ad3b6653595a740b1202f3b74806c2671) Merge pull request #30971 from kel-mo/wayland-dma-pool-gate
- [`ca69f9fd`](https://github.com/xbmc/xbmc/commit/ca69f9fd70384e68247b1817ee6d7afccc2c1991) Merge pull request #30998 from kel-mo/drmprime-hide-on-x86
- [`b15f9c72`](https://github.com/xbmc/xbmc/commit/b15f9c7212e7c350fb31343d5082d79d1de9af86) Merge pull request #30904 from kel-mo/skin-reload-stopping
- [`54a018cd`](https://github.com/xbmc/xbmc/commit/54a018cdd424c26bb5dbf2f5acb3b6d0e46518a6) Merge pull request #30759 from troyfolger/wayland-viewport-source
- [`0b6d749a`](https://github.com/xbmc/xbmc/commit/0b6d749a4314e3ef76da4bf55dd48582fd984af4) Merge pull request #30735 from kel-mo/list-clear-unlocked

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/93786e1a...0b6d749a)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261206-0b6d749a-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261204-93786e1a

**Homebrew Version:** `23.26.338`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-05 11:43:01 PST`

**Commits:** 50

### All Commits

- [`11b18a01`](https://github.com/xbmc/xbmc/commit/11b18a01859ceb66ba7fdc088f60b9fa1205c0ad) [guilib] Keep thin vertical quads visible
- [`fbd28c77`](https://github.com/xbmc/xbmc/commit/fbd28c77929fec352de285ce25e445da7238f705) [dialogs] Release GUI locks while waiting on a busy job
- [`cf3ca7c1`](https://github.com/xbmc/xbmc/commit/cf3ca7c156befed45968d1ee97fd4f80fa8b419a) [RetroPlayer] Keep a game in SDR when its video filter can't be loaded
- [`cfe75adb`](https://github.com/xbmc/xbmc/commit/cfe75adb34490b4d901a91c1d59c16bdbfb66808) [buildsteps] freebsd: build the internal SWIG
- [`3fadc3dc`](https://github.com/xbmc/xbmc/commit/3fadc3dcbe52725a4e8862be0b316932e7c4d1d8) [cmake] Look for FreeBSD pkg-config files in libdata/pkgconfig
- [`90657e1f`](https://github.com/xbmc/xbmc/commit/90657e1fbcc2d022e9ace7628d5f11ee3c6b236d) [cmake] Map the amd64 CPU to the x86_64 meson cpu family
- [`3f3d8121`](https://github.com/xbmc/xbmc/commit/3f3d81214912368866bf6b925d419192fc576033) [utils] Fall back to CLOCK_MONOTONIC without CLOCK_MONOTONIC_RAW
- [`1dae049e`](https://github.com/xbmc/xbmc/commit/1dae049e8c736ddaea300953666e91a328b5c683) Replace deprecated zip_get_num_files function
- [`1b324b24`](https://github.com/xbmc/xbmc/commit/1b324b24bebb1ba3494521a0c44702fe70e0bf7d) RetroPlayer: Fix log spam
- [`50add9b4`](https://github.com/xbmc/xbmc/commit/50add9b4b2d291327092bcb3f4b87174e32664cd) [GLES] Fix nullptr crash in when field rendering with FAST scalers
- [`d58f5955`](https://github.com/xbmc/xbmc/commit/d58f59558604cc0e1f6d5f11c664f55e194f9207) [Android] Look for a supported launcher among those installed
- [`c41d0af9`](https://github.com/xbmc/xbmc/commit/c41d0af988edf4e1f3474a274f2447ae7a8a61d9) [depends] Build OpenSSL with assembly
- [`11da2715`](https://github.com/xbmc/xbmc/commit/11da2715d81b23cf195d0ec1a7afb42947f658f6) [depends] Remove the gplv3 option
- [`67ec26fd`](https://github.com/xbmc/xbmc/commit/67ec26fd7bef7b1279db55de8e0d97bd5d05b311) [depends] Rename samba-gplv3 and libcdio-gplv3
- [`b96fd2ad`](https://github.com/xbmc/xbmc/commit/b96fd2ad74755c93d6622922712b591aed0f6fa2) [docs] Remove --enable-gplv3 from the depends options
- [`3a69bac6`](https://github.com/xbmc/xbmc/commit/3a69bac60c9dfbf3660b68c9ccc779fb0ac81e00) [PVR] CPVRTimers: Do not notify timer states without a text
- [`7a6c0f2c`](https://github.com/xbmc/xbmc/commit/7a6c0f2c3abd94096dc44a02cfa0fc4de59c23e9) [PVR] Keep EPG changes queued by clients when the PVR manager starts
- [`fb6134c8`](https://github.com/xbmc/xbmc/commit/fb6134c8d92afd166fbe312dc7f71faf229dfcea) [PVR] Apply queued EPG tag changes in batches per EPG
- [`2abcb4e9`](https://github.com/xbmc/xbmc/commit/2abcb4e942af4b57383b111eda9f8704f6c087b0) [PVR] EPG container: Don't wait between cycles while tag changes are queued
- [`6da0687f`](https://github.com/xbmc/xbmc/commit/6da0687f293d3c1cfd4f5dc89046b9a18d404352) Merge pull request #30973 from kontell/fix/android-channel-launcher
- [`3ce9d5ca`](https://github.com/xbmc/xbmc/commit/3ce9d5ca05204c2880c470cc5e7c92476311d337) Merge pull request #30989 from joseluismarti/zip_deprecated
- [`10f112eb`](https://github.com/xbmc/xbmc/commit/10f112eb4af7e3b9163eb075ebe7468be09f7dd9) Revert "[playlists] Format the lines this change wrote"
- [`e92d607a`](https://github.com/xbmc/xbmc/commit/e92d607ae9aff6336fc30aca16aacafb6b38ca2a) Revert "[playlists] Fix two more regressions found in review"
- [`2908f125`](https://github.com/xbmc/xbmc/commit/2908f125c9245b8dee01a8cab54108e69d8f78e9) Revert "[playlists] Fix the regressions found in review"
- [`659e41e4`](https://github.com/xbmc/xbmc/commit/659e41e4c8cb97b6d95c8d5c2bb1af0dda5bd766) Revert "[playlists] Correct comments, drop dead code, bump xbmc.python"
- [`fadbaa20`](https://github.com/xbmc/xbmc/commit/fadbaa20f93dbe2579e9fcd5c525231dbae71b04) Revert "[Estuary][xbmc.gui] Show next with VideoPlayer.HasNext and bump xbmc.gui"
- [`38794901`](https://github.com/xbmc/xbmc/commit/38794901b889cb71072d70524e6a12c6fabc9c50) Revert "[JSON-RPC] Port the v14 Player and Playlist handlers to the playlists"
- [`fb4b5ecc`](https://github.com/xbmc/xbmc/commit/fb4b5eccf7c6aa237540ce2f69fecb3988eef8dd) Merge pull request #31017 from larena1/fix/pvr-empty-timer-notification
- [`d40a96a6`](https://github.com/xbmc/xbmc/commit/d40a96a695a28175d4e170bfb64c7c34cd098baf) Revert "[playlists][application] Replace CPlayListPlayer with CApplicationPlayLists"
- [`98bc95f8`](https://github.com/xbmc/xbmc/commit/98bc95f80680581c7fbee8d60262a68fb09e6ea6) Merge pull request #31036 from garbear/revert-30866
- [`90a5269e`](https://github.com/xbmc/xbmc/commit/90a5269e831727f1304199538c5493cc6cd2303c) Merge pull request #31020 from savek-cc/pvr-epg-keep-queued-changes
- [`18ace139`](https://github.com/xbmc/xbmc/commit/18ace139de03bc6a3a5f34d0b90ab2baa3bcd0c3) Merge pull request #30987 from savek-cc/pvr-epg-batch-tag-changes
- [`10c6db34`](https://github.com/xbmc/xbmc/commit/10c6db34fd7c386a4be806366dc88ca0f41aa7d0) Merge pull request #31013 from sundermann/depends-remove-gplv3-option
- [`dc7d306b`](https://github.com/xbmc/xbmc/commit/dc7d306beace11f1e7aa872149e0d6c2525e70bc) Merge pull request #30984 from lrusak/freebsd-internal-swig
- [`20f7c2e6`](https://github.com/xbmc/xbmc/commit/20f7c2e6e0c142cbb7f2d198973d7edc5eb6a158) Merge pull request #29938 from kel-mo/gui-thin-quad-push
- [`5c488c5a`](https://github.com/xbmc/xbmc/commit/5c488c5ad49250c43e227731c294a52ad79dc696) [PVR] Fix crash on exit after an aborted PVR manager start
- [`068bde7c`](https://github.com/xbmc/xbmc/commit/068bde7ca61c3957e242e38541859f7b6d461852) Merge pull request #30809 from smp79/fast-scalers-nullptr
- [`684214f5`](https://github.com/xbmc/xbmc/commit/684214f5f3c26d7c80b7c073c2cc840951d89f26) Merge pull request #30801 from popcornmix/busy-dialog-unlock
- [`f9c262b3`](https://github.com/xbmc/xbmc/commit/f9c262b31a1678a4ad93e87376ede6829999ea6a) Merge pull request #30881 from sundermann/depends-openssl-asm
- [`f29fbc15`](https://github.com/xbmc/xbmc/commit/f29fbc15eb8ab48a7bf4681dc737b53b6b78545c) [docs] Note that Kodi is tested with BrowserStack
- [`f8a460e5`](https://github.com/xbmc/xbmc/commit/f8a460e530d6e1692d03fd1909d103786c737447) [docs] Include the full GPL-2.0 text in LICENSE.md
- [`aeadd2d8`](https://github.com/xbmc/xbmc/commit/aeadd2d89e4e70485f68a638b3c8bb688d2d1935) [docs] Include the full GPL-2.0 text in LICENSE.md
- [`4321206f`](https://github.com/xbmc/xbmc/commit/4321206fdcf895b4491e2ec6b4ce1fb51e16e0f6) [docs] Include the full GPL-2.0 text in LICENSE.md
- [`aa0ccd2c`](https://github.com/xbmc/xbmc/commit/aa0ccd2c77e419f9e6db6951edb7bbdb682340f3) Merge pull request #31055 from xbmc/docs/browserstack-acknowledgement
- [`825872c1`](https://github.com/xbmc/xbmc/commit/825872c1131578bd1eb53299b82433ea143440ab) Merge pull request #31056 from xbmc/docs/full-gpl-license-text
- [`e54f240d`](https://github.com/xbmc/xbmc/commit/e54f240d1daf794e7be9b8ef0ea95f21e8d4ace4) [profiles] Let services stop before taking the profile lock
- [`449c5335`](https://github.com/xbmc/xbmc/commit/449c533594d4eb3c4b19e2e37ea20fb4333b4510) Merge pull request #31053 from savek-cc/pvr-client-destroy-not-ready
- [`f46c3e93`](https://github.com/xbmc/xbmc/commit/f46c3e93975e10089882417f2f258ffcd9022bdd) Merge pull request #30992 from garbear/rp-log-spam
- [`6addfb96`](https://github.com/xbmc/xbmc/commit/6addfb9615216016ed1015def4327bb0df5c92d5) Merge pull request #30669 from sunlollyking/profiles-stop-services-first
- [`93786e1a`](https://github.com/xbmc/xbmc/commit/93786e1aee89b75f41ec4ecf5b006f87eb81ca3a) Merge pull request #30832 from sunlollyking/retroplayer-hdr-failed-filter

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/12432b7d...93786e1a)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261204-93786e1a-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261202-12432b7d

**Homebrew Version:** `23.26.336`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-03 06:14:29 PST`

**Commits:** 180

### All Commits

- [`57230f43`](https://github.com/xbmc/xbmc/commit/57230f4333482ec91507a5bf7091a46537a66fe1) [Estuary] add settings to hide the script.embuary.info buttons
- [`7ed402a1`](https://github.com/xbmc/xbmc/commit/7ed402a1c10d12f445fbcddb8e49dc0cd4f8a975) Update Includes_SettingsDialog.xml
- [`bdd9581c`](https://github.com/xbmc/xbmc/commit/bdd9581ca0b3f53570f0c5922991dc0db0e7a10b) Update strings.po
- [`e36b2517`](https://github.com/xbmc/xbmc/commit/e36b2517cea7339f71e45658cc16858ef3754622) Label update
- [`3274b6c5`](https://github.com/xbmc/xbmc/commit/3274b6c564a93da08a2612630ddfa2a4408fc2eb) Menu order change
- [`68f3539f`](https://github.com/xbmc/xbmc/commit/68f3539f8796bbb1da11b972a0b900fdbef4c291) Pass ftp credentials to curl as options
- [`1fbeab6e`](https://github.com/xbmc/xbmc/commit/1fbeab6eb069744447bbdb68212687665fb1841d) Don't turn an empty ftp path into a lone slash
- [`a9d03de2`](https://github.com/xbmc/xbmc/commit/a9d03de24264820c19153d34ae9b47b816ac139b) [test] Run three disabled tests that can run
- [`c8af07b7`](https://github.com/xbmc/xbmc/commit/c8af07b7a1da0fb24fed6c77767fc186230edde4) [VideoPlayer] Wait on the outbound events queue instead of polling
- [`0f3acb29`](https://github.com/xbmc/xbmc/commit/0f3acb295f3957282c0fb725ba4a4523f80535d0) [test][TestSystemInfo] Skip GetOsVersion where no version is stated
- [`e849f4ce`](https://github.com/xbmc/xbmc/commit/e849f4cee2c126334fe6c007a67380f7411737a3) [test] Skip GetOsVersion where the version is a word
- [`075f7498`](https://github.com/xbmc/xbmc/commit/075f7498f501a378184f55f8e0aa6727dc210d60) [test] Skip GetOsVersion only when os-release states no version
- [`0a49af25`](https://github.com/xbmc/xbmc/commit/0a49af2597b41c1e6d65a57f21a330918a932a57) [XBDateTime] Refuse a date string with no separators in SetFromDBDate
- [`71f02c43`](https://github.com/xbmc/xbmc/commit/71f02c43e64b94cba75e0603a42d547ad803086e) [settings] Redraw an open settings window when the setting level changes
- [`1c79fe80`](https://github.com/xbmc/xbmc/commit/1c79fe80f9efa51954931c056ebc6646cdfc8046) [cleanup] Look the localized strings and advanced settings up once
- [`9a5b7117`](https://github.com/xbmc/xbmc/commit/9a5b71170e4d794e92b31be183d75000f4d1b77a) [test][TestUtil] Set the playlists path with CScopedSetting
- [`1e8f102d`](https://github.com/xbmc/xbmc/commit/1e8f102d458d9e31d060d5b0fb2e12bf65b636f7) [addons][CGUIWindowAddonBrowser] Filter broken add-ons with erase_if
- [`dea61ffd`](https://github.com/xbmc/xbmc/commit/dea61ffddfc47ed15bae6cb33f7870e54cc8c15f) [test][TestAEBitstreamPacker] Check output rates and channels from tables
- [`ff3abc8c`](https://github.com/xbmc/xbmc/commit/ff3abc8cfb16729d72814b0ae04705cfba99de1d) [cleanup] Ask URIUtils whether a path is a library or music database path
- [`7e8ed26c`](https://github.com/xbmc/xbmc/commit/7e8ed26cc6cfa5c066c914a9350be97743578b48) [cleanup] Include what CAddonMgr and StringUtils use
- [`abd99440`](https://github.com/xbmc/xbmc/commit/abd99440ed8fe052bf93f2b84ee810b7617fef51) [test] Brace two conditional test assertions
- [`ba76f0b9`](https://github.com/xbmc/xbmc/commit/ba76f0b92899c86084a19edabb45e9d3f4da17f5) [dialogs][CGUIDialogContextMenu] Make the thumbnail choices with make_shared
- [`86e2f6df`](https://github.com/xbmc/xbmc/commit/86e2f6df1ff9076af812babb61919dec3d2dfa8d) [UPnP] Pick an external subtitle by the language CLanguage resolves
- [`b57cdc76`](https://github.com/xbmc/xbmc/commit/b57cdc76c891cc651a5fa3092db4a43d22ebc0bd) [addons][CAddonsDirectory] Fill Addon.Language from the parsed languages
- [`7c7993a3`](https://github.com/xbmc/xbmc/commit/7c7993a3d7078c5d1316b688846c52d5fee6f54a) [language] Document the subtag registry and tidy two tests
- [`4df5cdc2`](https://github.com/xbmc/xbmc/commit/4df5cdc26d2e9033dd703040c9f823cc91f9440c) [cleanup] Reflow the calls that now fit on fewer lines
- [`08c8af76`](https://github.com/xbmc/xbmc/commit/08c8af764c6a74e97572ffd322bd0f405ba7cb93) [utils][CFileUtils] Keep the always-allowed remote paths in one table
- [`921c2af6`](https://github.com/xbmc/xbmc/commit/921c2af616c87dd1e8c7143b8642858a546f0d90) [guiinfo] Free the per-drive free space label ids
- [`ab6a7d4a`](https://github.com/xbmc/xbmc/commit/ab6a7d4afe5188048762f0d35eb710220467f31c) [windowing] Fix -Woverloaded-virtual for Register() on X11 and Wayland
- [`a5531ac9`](https://github.com/xbmc/xbmc/commit/a5531ac94453365c43df3b5e7558d6fea4335858) [media][CLibraryQueryRule] Fix -Woverloaded-virtual for GetFieldName()
- [`0ba61e19`](https://github.com/xbmc/xbmc/commit/0ba61e19610bc6a4278b326944071e63b96e7805) [cmake] Make -Woverloaded-virtual=1 an error for core code
- [`66e55e35`](https://github.com/xbmc/xbmc/commit/66e55e35e191b5510e656a006fdbfec98cab089b) [utils][CFileUtils] Wrap the playlists path lookup within 100 columns
- [`ef8a817d`](https://github.com/xbmc/xbmc/commit/ef8a817d69ad103e5fe71ba72ec5915c7e9a2509) [settings] Rebuild the settings window once per level change
- [`f880a892`](https://github.com/xbmc/xbmc/commit/f880a8924bf1cd53e9ddbedbd70024fca5917cbd) [cmake][wasm] add a package target that stages a browser build
- [`19978c7e`](https://github.com/xbmc/xbmc/commit/19978c7e0203caea3cbb105f98ae5e51ab18e064) [games] Give games a controller's motion sensor
- [`450ad8e4`](https://github.com/xbmc/xbmc/commit/450ad8e4e7e566ac6bb7b2f433d8be60d56e5d8c) [UPnP][addons] Test the subtitle pick and Addon.Language
- [`39c8933a`](https://github.com/xbmc/xbmc/commit/39c8933a8443e24bd7ef3ac33c2f231802fc6d60) [windowing][wasm] Pass the event handler to the browser callbacks
- [`7a4b41c1`](https://github.com/xbmc/xbmc/commit/7a4b41c12755db5b84c22435e1a51964347515f6) [windowing][wasm] Render at the display's device pixel resolution
- [`95707494`](https://github.com/xbmc/xbmc/commit/957074948bf9ea5c12eb0168932a6dd283e2a3b9) tools/wasm: serve https with --cert and --key
- [`cf81ea88`](https://github.com/xbmc/xbmc/commit/cf81ea88794c4e64bdb5688fbe816de69c18f1a4) [video] Keep the embedded fanart chosen for an item that had none
- [`9f0c564c`](https://github.com/xbmc/xbmc/commit/9f0c564c5c38b1feefa13f40c91576677ceb27f6) [cleanup] Remove dead code and fix doc comments
- [`f70360ec`](https://github.com/xbmc/xbmc/commit/f70360ec255386bce5280dce4ca37085e1e04f7f) [filesystem][CDirectory] Filter listings with erase_if
- [`e8936148`](https://github.com/xbmc/xbmc/commit/e8936148c76fb88063d5068eabd945564bb444a5) [cleanup] Look the settings up once in two video functions
- [`552dfb30`](https://github.com/xbmc/xbmc/commit/552dfb30aede2c3a08e5b170c3fe1f88834f49ec) [upnp] Switch on the media type
- [`880fb294`](https://github.com/xbmc/xbmc/commit/880fb294fa541822f41e616cd94adb84b8c72331) [test][URIUtils] Cover ChangeBasePath from an encoded path
- [`306a1e2a`](https://github.com/xbmc/xbmc/commit/306a1e2a09c07db0dfa978c3d6d3ee6acc1102a8) [video] Apply a chosen remote fanart to the fanart it was listed from
- [`2272c03d`](https://github.com/xbmc/xbmc/commit/2272c03d47fbec04d7a40eb6ddf5bfb6efb58db6) Squashed commit of the following:
- [`2b193b3d`](https://github.com/xbmc/xbmc/commit/2b193b3d7abc6c1e42de22c026ff8f0b6f168528) Revert "Squashed commit of the following:"
- [`b7c5509b`](https://github.com/xbmc/xbmc/commit/b7c5509b76ebe471867b2ae9d2c2dec8b39de6ac) [depends][cmake] Build libzip without crypto
- [`82b6b395`](https://github.com/xbmc/xbmc/commit/82b6b39535c06150d6af2ab5b9707ec7a5edeabc) [video] Test that library updates name the item's type and id
- [`14a41a10`](https://github.com/xbmc/xbmc/commit/14a41a10d4a18be5842f19595bf159c124a2c2f4) Revert "[test][URIUtils] Cover ChangeBasePath from an encoded path"
- [`20255763`](https://github.com/xbmc/xbmc/commit/202557632a7230f645b9977f3c42bfe865d8c371) [webOS] Fix output refresh rate reported in Hz
- [`6325f41a`](https://github.com/xbmc/xbmc/commit/6325f41a16b86ce7dacd7110418edf6e0b68f34e) [video] Document GetStackTimes and SetStackTimes in the header
- [`99837fde`](https://github.com/xbmc/xbmc/commit/99837fde588318b1de1ef9dcc59fa2279c880787) [upnp] Include Variant.h where CVariant is used
- [`e4469d61`](https://github.com/xbmc/xbmc/commit/e4469d61dc7ec8510d5031d3db2b32ab9ed8e822) [Video][ContentGeometry] Rest at the raster stated for a playback
- [`bb9935fc`](https://github.com/xbmc/xbmc/commit/bb9935fc8b39eaf9acefa01f442f6e713a33816d) [music][view] Honour the order of artist smart playlists
- [`c26b64c7`](https://github.com/xbmc/xbmc/commit/c26b64c73a8115b80a68eac1dacf58c284c0cb42) [SmartPlaylistDirectory] Don't sort lists by label that aren't grouped
- [`09037e22`](https://github.com/xbmc/xbmc/commit/09037e228220a7612e89ed928b6063d6e632769c) [SmartPlaylistDirectory] Honour random order of grouped lists
- [`0884cd9e`](https://github.com/xbmc/xbmc/commit/0884cd9ea673cf9e15e9fd75d749ec6a2945884d) [music][video][view] Honour random order of grouped smart playlists
- [`b2bdf69e`](https://github.com/xbmc/xbmc/commit/b2bdf69e9d0435fc7685b467400b4b74726e498f) [SmartPlaylistDirectory] Apply the limit to random grouped lists
- [`41a45439`](https://github.com/xbmc/xbmc/commit/41a454395d28db2ddf406e1d9352af34ee6798cb) [VideoPlayer] Preserve interpolated audio start PTS for PLAYER_STARTED
- [`4030042f`](https://github.com/xbmc/xbmc/commit/4030042ff0b91c72b5d707f94b4bda195b3aa206) [depends] Fix --enable-ccache disabling ccache
- [`bba98feb`](https://github.com/xbmc/xbmc/commit/bba98feb2193c99bf514a5d7f5427287e46831fb) [depends] freetype2: link HarfBuzz instead of loading it at runtime
- [`6b7cd523`](https://github.com/xbmc/xbmc/commit/6b7cd523f71195f5aeb8e03fceaa8dd3e92b44b1) [depends] libgpg-error: use the matching Android lock object header
- [`1b4dfb55`](https://github.com/xbmc/xbmc/commit/1b4dfb556c959c633b1092d8f409265dce7c116a) [depends] Fix rustup, cargo-c and libdovi rebuilding every time
- [`2b72b24e`](https://github.com/xbmc/xbmc/commit/2b72b24e9a8b0d11d97ad290a3f60f0bcbb8d040) [depends] samba-gplv3: depend on libiconv
- [`624ae0b7`](https://github.com/xbmc/xbmc/commit/624ae0b719dcf6b8bad7ca651e1ab1c4b9aa2a12) [depends][native] Add missing expat and tar build dependencies
- [`45be468c`](https://github.com/xbmc/xbmc/commit/45be468c86fa1647070ba605313abc55a03edc8d) [depends] Remove options unknown to the bundled versions
- [`e8ce31e0`](https://github.com/xbmc/xbmc/commit/e8ce31e04a074b750dd5632e4890165cc9dd590e) [depends] Add missing files to freetype2 and gnutls DEPS
- [`159e5738`](https://github.com/xbmc/xbmc/commit/159e5738d0a98efa3ddc1f8efa325c39496ac10c) [depends] ffmpeg: fix dropped and overridden configure options
- [`605ba0ef`](https://github.com/xbmc/xbmc/commit/605ba0ef741fcd186510fb80a3b347f665f89285) [depends] samba-gplv3: pass the libiconv prefix
- [`ccb8ce2f`](https://github.com/xbmc/xbmc/commit/ccb8ce2febd8c6840812446afbcf0983126405dc) [depends] waylandpp: fix rebuild on every make
- [`33717e76`](https://github.com/xbmc/xbmc/commit/33717e76ec0c3e5e876c58eec4037eca5c72c408) [depends] Don't build dependencies nothing uses
- [`671d8b08`](https://github.com/xbmc/xbmc/commit/671d8b085ae49b0013efdcad183089f7c39111c3) [depends] sqlite3: drop unused CXXFLAGS define
- [`c03e6c5b`](https://github.com/xbmc/xbmc/commit/c03e6c5bdd72dfedc2e49de54e43772399b656cd) [Video][Bluray] Name the kind of a playlist's default streams
- [`214a79e8`](https://github.com/xbmc/xbmc/commit/214a79e8265d89990731414f73a3f0367adee775) [PVR][recordings] Lock the video database while deleting metadata
- [`30003a2e`](https://github.com/xbmc/xbmc/commit/30003a2e06b01ccd434f83f75f91cf2584b968eb) [JSON-RPC] Let a handler fail for a declared reason
- [`f8580f41`](https://github.com/xbmc/xbmc/commit/f8580f413dcca70c6d995525e2032f002fedb277) [interfaces] Give what an announcement event carries as data
- [`ab6fd7f9`](https://github.com/xbmc/xbmc/commit/ab6fd7f9785faf87704da78f41027cad5d7025f1) [NFS] Read a folder's listing from the server each time.
- [`33de5701`](https://github.com/xbmc/xbmc/commit/33de5701a8a46456be6e74037835b3958434e4aa) [PVR][recordings] Open the video database only once
- [`bcc7189f`](https://github.com/xbmc/xbmc/commit/bcc7189f2b451fc3ea2506ba909aad0909f5c0d2) [cmake] FindASS: fix libass assembly detection
- [`d2ebf00b`](https://github.com/xbmc/xbmc/commit/d2ebf00b2bd41f2e9ff4059a6b94df2cdc266724) [VideoPlayer] Read a video's HDR10+ and Dolby Vision layer from its keyframe.
- [`52d4e079`](https://github.com/xbmc/xbmc/commit/52d4e079cb86a9f49d636d6fbf08fca7ac8fe4e8) [VideoInfoScanner] Use an edition in a movie's folder name as its version
- [`86884af1`](https://github.com/xbmc/xbmc/commit/86884af1932bfc1cda16c785a948557925f12a64) [Dialogs] Keep the native keyboard dialog open until its thread is done
- [`d19441a5`](https://github.com/xbmc/xbmc/commit/d19441a5ace357690f86650c7e94e9d592ed05e6) [posix] WS-Discovery: don't busy-loop when sendto fails
- [`11d5c30f`](https://github.com/xbmc/xbmc/commit/11d5c30fc93932d4ef9ca0510a239f17443a2e09) [ios] declare published Bonjour service types in Info.plist
- [`3e4ff155`](https://github.com/xbmc/xbmc/commit/3e4ff155b4f7489571a2e01a18d92f5825e50557) [posix][smb] Make each call on its libsmbclient context, with thread support.
- [`12b5801e`](https://github.com/xbmc/xbmc/commit/12b5801ed0063912f5e536661736214fe0c8b5ce) [depends][python3] Do not import _scproxy on tvOS
- [`58619f70`](https://github.com/xbmc/xbmc/commit/58619f705458785ab0635b8304c1674c5328e026) [depends] python3: drop stale configure module overrides
- [`3fabfe4d`](https://github.com/xbmc/xbmc/commit/3fabfe4dbc567f73e551d97b435719a715a452c8) [depends] Remove dead entries from target config.site
- [`a2bb215e`](https://github.com/xbmc/xbmc/commit/a2bb215ef439b6e2f5d8cb42b64fcc29969188ed) [cmake][wasm] stage the splash image in the package
- [`779cc07b`](https://github.com/xbmc/xbmc/commit/779cc07b167e3e617cb8f4516837a7bf58c95fef) [cmake] Change binary addon repo branch to Q.
- [`f2411449`](https://github.com/xbmc/xbmc/commit/f2411449c918cc411e01ae5f4b41293bbdac5b4b) [WASM] Bump the Emscripten SDK to 7.0.1
- [`4fc5e44b`](https://github.com/xbmc/xbmc/commit/4fc5e44b3625ce1f565a29e3d9f263712ae60757) fixup! tools/wasm: serve https with --cert and --key
- [`197bdde8`](https://github.com/xbmc/xbmc/commit/197bdde8f149d221cf8f3ce028600239332dbb3a) fixup! [windowing][wasm] Render at the display's device pixel resolution
- [`c166674d`](https://github.com/xbmc/xbmc/commit/c166674d87d727667329ad5c31383e5e428b1397) Merge pull request #30959 from ksooo/bin-addon-repo-q
- [`8eb9f0c6`](https://github.com/xbmc/xbmc/commit/8eb9f0c64449838ed62517685f933117a2d11d0d) Merge pull request #30826 from xbmc/buildsteps/wasm-package-target
- [`979d27eb`](https://github.com/xbmc/xbmc/commit/979d27ebb81b12e8a6dee6572a5e4eddb74cf3ec) [depends][libmicrohttpd] Fix version in Windows CMake patch
- [`76595ce7`](https://github.com/xbmc/xbmc/commit/76595ce778148cacd4f8e1f4f88fb0e5b37e2d7c) [Estuary] Replace script.embuary.info with script.skin.info.service
- [`d7fa7081`](https://github.com/xbmc/xbmc/commit/d7fa70811ebc930ee6a7b34b8395f9e7dcdc7507) Merge pull request #30954 from keithah/claude/tvos-python-scproxy-8f2723
- [`49d89d3d`](https://github.com/xbmc/xbmc/commit/49d89d3d6f0a5e29d5dc5bfb53623ffe45a1a544) Merge pull request #30914 from keithah/ios-wsdiscovery-zeroconf
- [`1a7d84e5`](https://github.com/xbmc/xbmc/commit/1a7d84e58bbefe05a3074c9a4ddc4e003af0cc39) Merge pull request #30960 from clementperon/upstream/wasm-emscripten-7.0.1
- [`897a785e`](https://github.com/xbmc/xbmc/commit/897a785e59235d59a8efd72ff0733bba371a3485) [depends][python3] Build tvOS as a real Python platform
- [`37e90caa`](https://github.com/xbmc/xbmc/commit/37e90caa1b6f299b88d73ee41a9305f4b2e7af66) [posix][smb] Give each server a libsmbclient context with its own lock and lifetime.
- [`7360feb6`](https://github.com/xbmc/xbmc/commit/7360feb679ca02bbebd97c8b0557484261e613a5) [posix][smb] Let a server have several libsmbclient contexts, used at once.
- [`fd60f695`](https://github.com/xbmc/xbmc/commit/fd60f6952226077fb386d97831e7c453fc7b9db9) Merge pull request #30867 from 78andyp/hdr-details-bitstream
- [`e7dcd0e1`](https://github.com/xbmc/xbmc/commit/e7dcd0e1739369a16c9c4d999fd99469e2304364) Merge pull request #30928 from sundermann/depends-unused-build-deps
- [`6b1a3336`](https://github.com/xbmc/xbmc/commit/6b1a33362a5951942ef54a7d92bdcdd6d45194a4) Merge pull request #30856 from lrusak/wasm-serve-https
- [`21052304`](https://github.com/xbmc/xbmc/commit/210523041f789af58c09f4789de037165ef5061e) [WASM] Relink when a preloaded data file changes
- [`94d1f7b2`](https://github.com/xbmc/xbmc/commit/94d1f7b2d4c20a99f5e278bcf461905aea23220b) Merge pull request #30939 from 78andyp/nfs-listing-uncached
- [`5065bf8d`](https://github.com/xbmc/xbmc/commit/5065bf8dc30d2d7359645d0ec26d1ddd96f0aae5) Merge pull request #30949 from kontell/fix/29975-native-keyboard-close
- [`6d66c66d`](https://github.com/xbmc/xbmc/commit/6d66c66db7d6270e922fc938b72e4ac4bee2a5e2) Merge pull request #30970 from clementperon/upstream/wasm-preload-link-deps
- [`0db73902`](https://github.com/xbmc/xbmc/commit/0db7390223cd2f79b20ee5b312b1634eb576ba54) Replace script.embuary.info with script.skin.info.service
- [`b441ba6d`](https://github.com/xbmc/xbmc/commit/b441ba6d5ac4a8534b1de3a73a3e630776639ae5) Update strings.po
- [`9d4b95d0`](https://github.com/xbmc/xbmc/commit/9d4b95d0f910da8fb0afb2169e367a945f321dab) Update Home.xml
- [`490dc517`](https://github.com/xbmc/xbmc/commit/490dc517e32e600cc99ddbfc3c81cf8abb055f51) Merge pull request #30956 from sundermann/depends-config-site-dead-hacks
- [`b5ee6471`](https://github.com/xbmc/xbmc/commit/b5ee64714a89354475c70517772a6c91769b2f52) Merge pull request #30926 from sundermann/depends-unused-options
- [`225b3d0d`](https://github.com/xbmc/xbmc/commit/225b3d0d60e82e1e87e4b82b0b7a8dd5a4723e3f) Merge pull request #30924 from sundermann/depends-missing-deps
- [`af128d01`](https://github.com/xbmc/xbmc/commit/af128d01a31ad9afb56d676bb2082a4121b3e647) Merge pull request #30922 from sundermann/depends-rust-stamps
- [`db4004e6`](https://github.com/xbmc/xbmc/commit/db4004e67b662dafb959cd6f38518583b381f4b0) Merge pull request #30921 from sundermann/depends-samba-gplv3-iconv-dep
- [`99861fbd`](https://github.com/xbmc/xbmc/commit/99861fbd7688cb6c5a331c3d087111c11a3ffa6c) Merge pull request #30920 from sundermann/depends-native-expat-tar-deps
- [`4076b606`](https://github.com/xbmc/xbmc/commit/4076b6060da08fe6ffc45daed242861e79f16875) Merge pull request #30919 from sundermann/depends-libass-asm
- [`023e39ae`](https://github.com/xbmc/xbmc/commit/023e39ae1a8dc817a34f83cb4ee8b2594e8c68f6) Merge pull request #30925 from sundermann/depends-ffmpeg-options
- [`8d7ec82c`](https://github.com/xbmc/xbmc/commit/8d7ec82c15b6dabfb063472a4cb5a9955df8ce0d) [depends] libinput: set meson buildtype
- [`77397fc3`](https://github.com/xbmc/xbmc/commit/77397fc37ade78dc6ef501f53133dc82573047b2) [depends] libplist: drop unused CFLAGS override
- [`a1ed36b9`](https://github.com/xbmc/xbmc/commit/a1ed36b923922b2985a89aadc6004de0dba283f8) [depends] Fix clean target of meson packages
- [`34def6c2`](https://github.com/xbmc/xbmc/commit/34def6c2d31dced340d25048aad977d3d46789b6) [depends] Remove unused configure options and variables
- [`ab0ff91b`](https://github.com/xbmc/xbmc/commit/ab0ff91bde81a2ecfe192ce4cc37519b900e0f29) [depends] Use SED_FLAG for in-place sed edits
- [`21653dab`](https://github.com/xbmc/xbmc/commit/21653dab99476fb94d848d72cb721cddaa84c331) Merge pull request #30890 from sundermann/webos-refresh-mhz
- [`f8c8fe17`](https://github.com/xbmc/xbmc/commit/f8c8fe1707e80f372d8719adda17f41d17da339c) Merge pull request #30849 from sunlollyking/games-motion-sensors
- [`3aa81ea0`](https://github.com/xbmc/xbmc/commit/3aa81ea054ba39b6a6f58c2d4e0cc4f11c097efb) Merge pull request #30968 from keithah/claude/tvos-python-real-host-8f0eaf
- [`b84d1c2d`](https://github.com/xbmc/xbmc/commit/b84d1c2d8857afa7fee2f0d11875916c1f4247a3) Merge pull request #30967 from keithah/win-libmicrohttpd-version
- [`e89d82b2`](https://github.com/xbmc/xbmc/commit/e89d82b295c672373eae5917b186d90b56054366) Merge pull request #30194 from sasha-spb-ru/fix-smartplaylist-order
- [`d223b24b`](https://github.com/xbmc/xbmc/commit/d223b24b305c7fe496e746199730612eb011a0d4) Merge pull request #30865 from malard/cleanup-sweep-2
- [`f3c565b2`](https://github.com/xbmc/xbmc/commit/f3c565b268224fbc2a14d3389cee64108fe92491) Merge pull request #30819 from malard/remove-drive-space-labels
- [`782958f1`](https://github.com/xbmc/xbmc/commit/782958f188d01593b56c37db7bcb34d250cd4eb9) Merge pull request #30858 from malard/geometry-rest-at-stated-raster
- [`af09c055`](https://github.com/xbmc/xbmc/commit/af09c0557d034e1b467951bd70818d83c81271e4) Merge pull request #30862 from malard/fix-embedded-fanart-primary
- [`6e286895`](https://github.com/xbmc/xbmc/commit/6e286895f66c682dca563310dfb837c76518dcae) Merge pull request #30813 from malard/slice-cleanup-sweep
- [`3ce339b3`](https://github.com/xbmc/xbmc/commit/3ce339b3e498526aba9c9fc10d09248c64e41aeb) Merge pull request #30815 from malard/slice-settings-level
- [`5452dffb`](https://github.com/xbmc/xbmc/commit/5452dffb64c9793bb8ac799d5d83a37de43495f2) Merge pull request #30717 from malard/test-reenable-disabled
- [`3ca18aa5`](https://github.com/xbmc/xbmc/commit/3ca18aa512be51b00fac8da8091a7331e4ba0736) Merge pull request #30825 from lrusak/fix-overloaded-virtual
- [`b3874527`](https://github.com/xbmc/xbmc/commit/b3874527d340edd295ee8e6d373b865a20cee4ec) [PlayListPlayer] Reset before playing a single untyped item
- [`618b92aa`](https://github.com/xbmc/xbmc/commit/618b92aa58f419fd3cd29bf159f0ec529039c2bd) Merge pull request #30569 from MikeSiLVO/estuary-skin-info-service
- [`555dc5a6`](https://github.com/xbmc/xbmc/commit/555dc5a620a5a047200773881267f52b10d358a1) Merge pull request #30945 from 78andyp/edition_folder
- [`8a223b28`](https://github.com/xbmc/xbmc/commit/8a223b28a5861d3322c40c8b6a69bb0b3c485604) Merge pull request #30946 from 78andyp/smb-context-pool
- [`b99ef729`](https://github.com/xbmc/xbmc/commit/b99ef72925037071cc232261612828b9a7583ce0) Merge pull request #30977 from sundermann/depends-libinput-buildtype
- [`ae896536`](https://github.com/xbmc/xbmc/commit/ae8965361b1d125f19098db0731a3c0ec4dd24e2) Merge pull request #30955 from sundermann/depends-python3-stale-modules
- [`464dbbc4`](https://github.com/xbmc/xbmc/commit/464dbbc4d3258e39172bbdabe551e5a920a6eb28) Merge pull request #30929 from sundermann/depends-sqlite3-cxxflags
- [`f9b5e141`](https://github.com/xbmc/xbmc/commit/f9b5e141bc9cfdd3deca96a7fd7d28cc4c866833) Merge pull request #30927 from sundermann/depends-samba-gplv3-iconv-path
- [`b7e5ba11`](https://github.com/xbmc/xbmc/commit/b7e5ba11e40405d81fd9623b2820b1a177c41562) Merge pull request #30918 from sundermann/depends-enable-ccache
- [`c336ab77`](https://github.com/xbmc/xbmc/commit/c336ab7794e7d510352a9ed414dcf36e8cdd99ea) Merge pull request #30916 from sundermann/depends-freetype-harfbuzz-static
- [`44707c72`](https://github.com/xbmc/xbmc/commit/44707c724cbae01a0f95e7385c1870f87fffb37a) Merge pull request #30882 from sundermann/depends-libzip-nocrypto
- [`0dd6dc8e`](https://github.com/xbmc/xbmc/commit/0dd6dc8e62f024d903745dc1d130ae1453d39f5c) Merge pull request #30999 from keithah/playlistplayer-stale-stop-master
- [`017f73a4`](https://github.com/xbmc/xbmc/commit/017f73a451ae4b1b866ffd3ca00aa66e217cc8dc) [playlists][application] Replace CPlayListPlayer with CApplicationPlayLists
- [`75ced1f7`](https://github.com/xbmc/xbmc/commit/75ced1f7f40517478c4447f4aea6734b09ec947f) [JSON-RPC] Port the v14 Player and Playlist handlers to the playlists
- [`b4521153`](https://github.com/xbmc/xbmc/commit/b45211530de9454af5655267b448fd1a21364b9c) [Estuary][xbmc.gui] Show next with VideoPlayer.HasNext and bump xbmc.gui
- [`cf6981b0`](https://github.com/xbmc/xbmc/commit/cf6981b0146209c040ae3d0ce2e9ed91fff2ffd2) [playlists] Correct comments, drop dead code, bump xbmc.python
- [`10cb3d7d`](https://github.com/xbmc/xbmc/commit/10cb3d7db27171647939d56228ce8c6fca7ca4e0) [playlists] Fix the regressions found in review
- [`e52f9729`](https://github.com/xbmc/xbmc/commit/e52f97298f06ca426a7fa7d1528fb21188bc82f4) [playlists] Fix two more regressions found in review
- [`3e9bb4a1`](https://github.com/xbmc/xbmc/commit/3e9bb4a1441e0690826156e571fd57aa349d66a4) [playlists] Format the lines this change wrote
- [`a7c9051e`](https://github.com/xbmc/xbmc/commit/a7c9051ed98fad475762ecbf0ad336101c27c0ba) Merge pull request #30850 from Snuffpig/fix/audio-start-pts-interpolated
- [`88f2b3eb`](https://github.com/xbmc/xbmc/commit/88f2b3eb7117b189aa3501ee10370a0360a74f62) Merge pull request #30700 from alephnot/pr/videoplayer-waitforcompletion
- [`be09e74f`](https://github.com/xbmc/xbmc/commit/be09e74f4c738ab3248b1a088ff0f850836cfe0f) Merge pull request #30866 from malard/playlists-application-playlists
- [`67e73828`](https://github.com/xbmc/xbmc/commit/67e73828df068d73954ee85030a3e94d08ff2c07) Merge pull request #30812 from malard/slice-language-leftovers
- [`ce28df96`](https://github.com/xbmc/xbmc/commit/ce28df968fbceb948418a794f56f82ddb72ca9ca) Merge pull request #30930 from malard/disc-languages-name-stream-kind
- [`da5c1109`](https://github.com/xbmc/xbmc/commit/da5c1109cf933fcf4c921c2a55fe02096fa4cca9) Merge pull request #30932 from malard/pvr-recordings-database-lock
- [`649f1b02`](https://github.com/xbmc/xbmc/commit/649f1b023949a8480f7b4f114cef8a95bd61625c) [video][CVideoDatabase] List recently added videos by type
- [`ff79a660`](https://github.com/xbmc/xbmc/commit/ff79a660557087ea7e36276654ab5a8fd7e1c745) [video] Test each recently added type and read totals as ints
- [`8fb28917`](https://github.com/xbmc/xbmc/commit/8fb289174b121acb0bd3cec4e5b4f368fcd15210) Merge pull request #30935 from malard/jsonrpc-failure-reasons
- [`eb567594`](https://github.com/xbmc/xbmc/commit/eb56759440cb1b4bc94c9ea2aa5e0fc3529f0173) Merge pull request #30817 from malard/video-recently-added-by-type
- [`9d1fdd13`](https://github.com/xbmc/xbmc/commit/9d1fdd137a1ac8f96752cd4a0e4cdd56b20826c7) Merge pull request #30854 from lrusak/wasm-hidpi
- [`f93786e3`](https://github.com/xbmc/xbmc/commit/f93786e3239b584fce627883b4448ab1ef9eecd3) Merge pull request #30917 from sundermann/depends-libgpg-error-android-lockobj
- [`5a362cc5`](https://github.com/xbmc/xbmc/commit/5a362cc550c18490d275a5ae7119188dd308c76d) Merge pull request #29740 from DecalicatanDecalicatan/Estuary_Embuary_Info_radiobuttons
- [`47e53684`](https://github.com/xbmc/xbmc/commit/47e536842295538d244ec5c19c5d6dcba0d72225) Merge pull request #30936 from malard/announcement-event-data
- [`d23ad488`](https://github.com/xbmc/xbmc/commit/d23ad48891ffad553e052d8249216756fa30e0ec) Merge pull request #30923 from sundermann/depends-waylandpp-libdylib
- [`15139f3f`](https://github.com/xbmc/xbmc/commit/15139f3f7e0fdc28ffd41f9b451b763191c0efa5) Merge pull request #30975 from sundermann/depends-libplist-visibility
- [`83f21ea2`](https://github.com/xbmc/xbmc/commit/83f21ea24afc8a5a207c13d8c53a045da9fd1386) Merge pull request #30979 from sundermann/depends-meson-clean
- [`cd4eefa5`](https://github.com/xbmc/xbmc/commit/cd4eefa5a90a0de8775691baed4585b2a5fe001d) Merge pull request #30976 from sundermann/depends-unused-configure-options
- [`a572ce8f`](https://github.com/xbmc/xbmc/commit/a572ce8f06ec6a8989997792f8d302f92e534743) Merge pull request #30978 from sundermann/depends-sed-inplace
- [`12432b7d`](https://github.com/xbmc/xbmc/commit/12432b7d9cb6e214fa5318f93db6cdea5640657d) Merge pull request #30391 from heitbaum/ftp

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/ad81c76a...12432b7d)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261202-12432b7d-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261130-ad81c76a

**Homebrew Version:** `23.26.334`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-12-02 01:52:25 PST`

**Commits:** 66

### All Commits

- [`9c2df9ab`](https://github.com/xbmc/xbmc/commit/9c2df9ab5dc62b717e54d1e43143dbc35be40e29) [VideoPlayer][addons] Let a stream allow passthrough of its realtime audio
- [`a9c748f5`](https://github.com/xbmc/xbmc/commit/a9c748f5044b211811b31a505a6f5c3cf3dc2a87) [VideoPlayer] Pass realtime audio through only for the value "true"
- [`54127cc0`](https://github.com/xbmc/xbmc/commit/54127cc00338447720e6c40f274e7984d487afd5) [addons] Say what an add-on takes on with realtime audio passthrough
- [`0ea58132`](https://github.com/xbmc/xbmc/commit/0ea581326ab6925cee3f688b97477639a839f8da) [VideoPlayer] Take the realtime slow-down off once audio is passed through
- [`5f20b3b5`](https://github.com/xbmc/xbmc/commit/5f20b3b54edb28d41147b953783ab97d52041d9a) [Video][ContentGeometry] Load a listed item's stored geometry
- [`bf2af796`](https://github.com/xbmc/xbmc/commit/bf2af79680fd48e66fcb885b0e23d09712f749cb) [Video][ContentGeometry] Load listed geometry without stream details
- [`159754ce`](https://github.com/xbmc/xbmc/commit/159754cef71c4dc043e7d82e4317f5c5fbf7c5b0) [VideoPlayer] Don't skip the paused drain on a stale OUTPUT_AGAIN
- [`8e20b35d`](https://github.com/xbmc/xbmc/commit/8e20b35da65b94365baa7873d33e021cae57222a) [test] Cut two slow tests' time on Windows CI
- [`83f62b8b`](https://github.com/xbmc/xbmc/commit/83f62b8b332aecb935c3cef01d5bbf9e566bc955) [test] Stop the D3D mask tests waiting on IR Server Suite
- [`8c823b96`](https://github.com/xbmc/xbmc/commit/8c823b960d3689edced9fa0a3351ee0ef3a076c7) bump libandroidjni
- [`4b7d860f`](https://github.com/xbmc/xbmc/commit/4b7d860f8bef4b9120b2683c39bc7db2b293ff33) [guiinfo] Add System.IsRTL boolean condition
- [`378d611d`](https://github.com/xbmc/xbmc/commit/378d611d5be0b57d25d56a77f8968b92dbf9ec96) [test] Add braces to fix -Wdangling-else warnings
- [`172bf5bb`](https://github.com/xbmc/xbmc/commit/172bf5bb6528f4e4cd49d5a1b543cbd079832322) [Android] MediaCodec in asynchronous mode
- [`5ed2d2fa`](https://github.com/xbmc/xbmc/commit/5ed2d2fae855eeec8e8d207cb4de798a9e3127f8) [test] Sleep once through TestBitstreamStats' update window
- [`e1380aa4`](https://github.com/xbmc/xbmc/commit/e1380aa445be935feee81642e074f1c38bcb3123) [NFS] List a symlink under its own path, on every listing.
- [`fb1c8630`](https://github.com/xbmc/xbmc/commit/fb1c8630981bd3c9b88cde6961c01ca937db2c1a) [video][music] Name the NFO roots and type strings, and get artist art in one call
- [`b9a3af7c`](https://github.com/xbmc/xbmc/commit/b9a3af7c1c9164b89f35134c9a1107d20999e3e9) [Video] Reset the default video settings through MakeVideoSettingsDefault
- [`07b6be7b`](https://github.com/xbmc/xbmc/commit/07b6be7bc5fe677edb6fdacddf98f0f384db0ed9) [Estuary] Declare layout aspects as decimals
- [`d8c1aa72`](https://github.com/xbmc/xbmc/commit/d8c1aa72a8a9cd79545fe6ad419571c75d88a9f2) [Video][Bluray] Name a playlist's default stream languages in English
- [`9a66f11a`](https://github.com/xbmc/xbmc/commit/9a66f11af2b0c353dee1d43962e45c25102a1876) [media][video] Name the library's browse kinds as media types
- [`a0e12be1`](https://github.com/xbmc/xbmc/commit/a0e12be142cdf66279dee8d6a6f4b2da9dea0604) [Video][Scanner] Work a show's season art out once, and only as needed.
- [`d2da4694`](https://github.com/xbmc/xbmc/commit/d2da46946449902aa4c418108946bb597fa2c8a0) [python] Wrap the action ids of xbmcgui as constants
- [`b82a5a3d`](https://github.com/xbmc/xbmc/commit/b82a5a3d4a319249395cbafbedeb7e1b0d01c6c0) [GLES] Keep the GUI shader program bound between draws
- [`8c1644f3`](https://github.com/xbmc/xbmc/commit/8c1644f399bcb923f34e9f785c6493c1f10bb804) [dbwrappers] Report a transaction that couldn't be begun, kept or committed.
- [`04c86fa8`](https://github.com/xbmc/xbmc/commit/04c86fa8439c4e9b7def7db20f55ff6541596833) [PVR] Forget known clients when unloading the PVR data
- [`899da196`](https://github.com/xbmc/xbmc/commit/899da19692ebd5b1269fe1f35cc6e23dcf0a3f58) [Android] Package pycryptodome's modules by the names it loads them by
- [`b14ca442`](https://github.com/xbmc/xbmc/commit/b14ca442bae5105f9c0e1b7aec58c3fd43b1150c) Merge pull request #30868 from sundermann/gles-keep-gui-shader-bound
- [`0387361a`](https://github.com/xbmc/xbmc/commit/0387361a5ba674d7dea04698865bc10b2dae0704) Merge pull request #30893 from kel-mo/pvr-known-clients-unload
- [`13777dd0`](https://github.com/xbmc/xbmc/commit/13777dd0779a8d398be4587e4f0642e48d2beb26) [darwin] replace variable length arrays with standard containers
- [`b3d2b9c2`](https://github.com/xbmc/xbmc/commit/b3d2b9c2879edbc773ea09fbe320e9a32c1a99dc) [depends] Bump expat to 2.11.0
- [`71391d32`](https://github.com/xbmc/xbmc/commit/71391d32886eeda9fb4c58b6956e1507195217d9) [depends] Bump harfbuzz to 15.2.0
- [`2646e40f`](https://github.com/xbmc/xbmc/commit/2646e40f0a0422eb92258b31239a8057a18adbee) [depends] Bump libffi to 3.8.2
- [`de5b1463`](https://github.com/xbmc/xbmc/commit/de5b146398c30eaeae93edea1009a72810df1e45) [depends] Bump libmicrohttpd to 1.0.11
- [`9d4cb9a0`](https://github.com/xbmc/xbmc/commit/9d4cb9a0f61f6c5e28fe610ac96ec8121e22e8c8) [depends] Bump pycryptodome to 4.6.0
- [`75ad91f5`](https://github.com/xbmc/xbmc/commit/75ad91f5127025b5817ec063dec037bb046e1f3c) [depends] Bump zstd to 1.6.0
- [`954786e3`](https://github.com/xbmc/xbmc/commit/954786e35f511a44dc241493b58d405e84a9a767) [depends][native] Bump cargo-c to 0.10.28
- [`8c4f7fe1`](https://github.com/xbmc/xbmc/commit/8c4f7fe1a78928300ef08d2ec8c08a14398d15dc) [depends] samba: Use library names in smbclient.pc Libs.private
- [`847dedaf`](https://github.com/xbmc/xbmc/commit/847dedaf63cab5038f679c847a2f6868e73798b3) [depends] Add libtasn1 4.21.0
- [`2e6c6ba7`](https://github.com/xbmc/xbmc/commit/2e6c6ba77f6786a51c7b2e9013b3e469fe9116b2) [depends] Bump gnutls to 3.8.14
- [`c359b409`](https://github.com/xbmc/xbmc/commit/c359b409b50a929f4afc3ee9a83267aeb04e5784) Merge pull request #30666 from joseluismarti/async-mode
- [`faeba95c`](https://github.com/xbmc/xbmc/commit/faeba95c546f04086447bef4a5300b030f6cdab2) Merge pull request #30874 from sundermann/depends-bumps
- [`e7e3fa81`](https://github.com/xbmc/xbmc/commit/e7e3fa8145000bfe3eb84c405134eb0fd8c7c6ae) windowing/gbm: create the GPU fence after eglSwapBuffers
- [`33cf29cf`](https://github.com/xbmc/xbmc/commit/33cf29cf75f3163c314510feea6fd56ee733241e) [VideoPlayer] DRMPRIME GLES: create the buffer fence between frames
- [`895810e2`](https://github.com/xbmc/xbmc/commit/895810e2dd9431c515ce968fd1cbc30f2956d9f2) Merge pull request #30848 from 78andyp/nfs-symlink-path
- [`eb878b64`](https://github.com/xbmc/xbmc/commit/eb878b648db533dc4e63459a10df1a489dc83c09) Merge pull request #30795 from 78andyp/paused_stale
- [`a9dc449f`](https://github.com/xbmc/xbmc/commit/a9dc449f755516ca05dd7142223c5b6b1e9d240c) [AE][ios] stop using the deprecated AudioSession C API
- [`cf5978f1`](https://github.com/xbmc/xbmc/commit/cf5978f14541f35ab3af63d4097b6b1548c6d6e1) Merge pull request #30805 from malard/tests-windows-sleep-and-d3d-skip
- [`5e61b868`](https://github.com/xbmc/xbmc/commit/5e61b8688813318f266313400f1d5416f2cb9672) Merge pull request #30687 from malard/stream-realtime-audio-passthrough
- [`0ef3046b`](https://github.com/xbmc/xbmc/commit/0ef3046bdfe73c7f8629c86f461516bc4de48d71) Merge pull request #30863 from malard/fix-disc-playlist-language-names
- [`07b1d845`](https://github.com/xbmc/xbmc/commit/07b1d845c77615984b4a4141575b8bfa3ab487f8) [Estuary][xbmc.gui] Bump xbmc.gui to 5.19.0 for decimal layout aspects
- [`c0a27fc9`](https://github.com/xbmc/xbmc/commit/c0a27fc9f09ad541ab51d00241748c4c4e0a621b) Merge pull request #30799 from popcornmix/swig-action-constants
- [`5c1ffea7`](https://github.com/xbmc/xbmc/commit/5c1ffea793a0833c9551d4ecd712c783cce7dd43) Merge pull request #30814 from malard/slice-system-isrtl
- [`f4afed42`](https://github.com/xbmc/xbmc/commit/f4afed429ea6c8c289cdba8086f852b35badaba3) Merge pull request #30774 from malard/listed-items-content-geometry
- [`8262fe5f`](https://github.com/xbmc/xbmc/commit/8262fe5f56482209b89f3c3cc7459c09a317dd28) Merge pull request #30860 from malard/video-named-constants
- [`1f0574b9`](https://github.com/xbmc/xbmc/commit/1f0574b98cc8ca11404eaece16765f4dcef1d4d0) Merge pull request #30861 from malard/estuary-decimal-aspects
- [`a8e15cc7`](https://github.com/xbmc/xbmc/commit/a8e15cc7328e32a6a111011c21126f10a14ca394) Merge pull request #30864 from malard/video-settings-default-helper
- [`5356e909`](https://github.com/xbmc/xbmc/commit/5356e9093675e0932f08d680893548c81c174e94) Merge pull request #30907 from kontell/fix/android-pycryptodome-names
- [`22fc0580`](https://github.com/xbmc/xbmc/commit/22fc0580374dddc518161db56db71bc383bdacbd) Merge pull request #30796 from popcornmix/gbm-fence-after-swap-upstream
- [`7f321951`](https://github.com/xbmc/xbmc/commit/7f321951221c9bed88c92449a5f0c4552b9316aa) Merge pull request #30794 from 78andyp/db-transactions
- [`4f5fa67b`](https://github.com/xbmc/xbmc/commit/4f5fa67ba932555bfdb21bfd00338d501d4f3920) [Video][Scanner] Give each nfo entry of a stack a file of its own.
- [`a0ad6af6`](https://github.com/xbmc/xbmc/commit/a0ad6af652f91d96f47cf3bf1591c2efc35824dc) Merge pull request #30876 from 78andyp/split-seasonart
- [`ce00817e`](https://github.com/xbmc/xbmc/commit/ce00817e84d71ca27d6eb1fc10498cc9a0e2df60) Merge pull request #30901 from keithah/fix-ios-clang-warnings
- [`2721f5b8`](https://github.com/xbmc/xbmc/commit/2721f5b8975d4317a19c11ed0a3ec9f7f71a64eb) Merge pull request #30782 from 78andyp/stack-nfo-versions
- [`6e36ffd3`](https://github.com/xbmc/xbmc/commit/6e36ffd3daf694f649e691f8bc21530b3bdba36d) [addons] Change addon repo to Q.
- [`8fb872e9`](https://github.com/xbmc/xbmc/commit/8fb872e9e4a2b78d9b404d01805c19e2a85e9e4b) Merge pull request #30962 from ksooo/addons-repo-q
- [`ad81c76a`](https://github.com/xbmc/xbmc/commit/ad81c76ab04461f7f97e1a6437f4e952f53c7ecb) Merge pull request #30830 from lrusak/fix-dangling-else

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/9fe38e1e...ad81c76a)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261130-ad81c76a-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261129-9fe38e1e

**Homebrew Version:** `23.26.333`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-29 11:45:20 PST`

**Commits:** 55

### All Commits

- [`4ce45b6c`](https://github.com/xbmc/xbmc/commit/4ce45b6c6b5e2ec578f795e258635bc433040879) [VideoPlayer] Keep the subtitle position when applying video settings
- [`72b6b41c`](https://github.com/xbmc/xbmc/commit/72b6b41c99a5e13fac21fbea80022a4b3c3ec663) [Video] Replace the zoom view modes with Stretch to fill, and store a stream's language as its whole tag
- [`2ec9598e`](https://github.com/xbmc/xbmc/commit/2ec9598e5e7061faf7d31db750f4e147956b08d6) [VideoRenderers] Judge Stretch to fill on a rotated picture's shown ratio
- [`7eef98c3`](https://github.com/xbmc/xbmc/commit/7eef98c3de263257733e46b04450d261b4610c6b) [Video][CVideoDatabase] Start the settings INSERT on its assignment
- [`38fde50d`](https://github.com/xbmc/xbmc/commit/38fde50d9fd7e3d02cdbd63ade68c0f2cd04bdb5) [VideoRenderers] Judge Stretch to fill on the window the picture is shown in
- [`c99a3aee`](https://github.com/xbmc/xbmc/commit/c99a3aee4b21e5eba674358e0dba90087361d2f9) [VideoRenderers] Fit the measured picture in Normal and Custom
- [`206cd219`](https://github.com/xbmc/xbmc/commit/206cd219501158556ff00cdfa52551bf2fe5cf8d) [VideoPlayer] Read a misflagged SD frame as the other shape
- [`c72be82a`](https://github.com/xbmc/xbmc/commit/c72be82a365a7b49ddab3f45b417f4a5c895b0c2) [GLES] Clear the colour buffer in InvalidateColorBuffer
- [`b3f320c5`](https://github.com/xbmc/xbmc/commit/b3f320c5208bb8ba136b3d693b8675a37c01b767) [AudioEngine][test] Free the frames the DTS parser tests get from AddData()
- [`e401a002`](https://github.com/xbmc/xbmc/commit/e401a002b94507e0e8bce12358ed37aadf4db68f) [video] Make each GUI library edit one database call
- [`8537e4fb`](https://github.com/xbmc/xbmc/commit/8537e4fb909addd410b2d848dd344e6381096dc4) [python] Fix xbmcgui.Action != comparison under SWIG -builtin
- [`7b48f637`](https://github.com/xbmc/xbmc/commit/7b48f63702bec1b12c6d62e2bd1c10246f9417ce) [GBM][EGL] Don't abort at startup on GPUs without GLES 3.
- [`3966d92e`](https://github.com/xbmc/xbmc/commit/3966d92e68935f985bc51bb240e68120c072c433) [Scraper] Give a python scraper's getartwork the show's unique ids.
- [`47d90f50`](https://github.com/xbmc/xbmc/commit/47d90f50b5c902d611cdd4643e8d40cb5a31d3c6) [PVR] Clean only the EPGs that have cached images
- [`55dcb696`](https://github.com/xbmc/xbmc/commit/55dcb696358353944df7cac2141269d757a46ccc) [Bluray] Open one disc at a time.
- [`68796fc3`](https://github.com/xbmc/xbmc/commit/68796fc3279f8596f48f6c30fdbead2d3d457a04) [video] Format the statements the one-call change rewrapped
- [`2e9dd440`](https://github.com/xbmc/xbmc/commit/2e9dd440d47dd8386b2ff3d134556046760aaa3a) [guiinfo] Compare String.* conditions without lowercasing copies
- [`c1df40a1`](https://github.com/xbmc/xbmc/commit/c1df40a1dc0205ca5c68c7a735c8330afbdee73a) [video] Start a new playlist asset unmeasured, and report a failed title save
- [`e3aa817e`](https://github.com/xbmc/xbmc/commit/e3aa817ee885957bdfe67045a4051fb2326b75b4) [AudioEngine] Passthrough: only sync on the stream's own codec family
- [`5ccd856f`](https://github.com/xbmc/xbmc/commit/5ccd856f135158e9ffb7cad8541259b7ed2eabe3) [AudioEngine] AEStreamInfo: Apply code style
- [`ff2c8cf0`](https://github.com/xbmc/xbmc/commit/ff2c8cf091696a7ee9c5b7b88f7108af337b0746) [AudioEngine] AEStreamInfo: Update the DetectType comment
- [`8619745c`](https://github.com/xbmc/xbmc/commit/8619745c596d6207389f694c85e638fe6807f530) [guilib] Skip hidden controls when assigning depth
- [`a083456a`](https://github.com/xbmc/xbmc/commit/a083456a182a2de18bf9e6c507359cfc543defbd) Merge pull request #30326 from heit88/fix/passthrough-codec-family
- [`f94e6241`](https://github.com/xbmc/xbmc/commit/f94e6241974dff6202035234edcc10d111cd5d3c) Merge pull request #30811 from samnazarko/dts-tests-leak
- [`c1d33288`](https://github.com/xbmc/xbmc/commit/c1d332881b0e8f5f78960a9c2b623938b50de161) [video] Keep the credentials test off the share
- [`ae2fe627`](https://github.com/xbmc/xbmc/commit/ae2fe62754f7e477fb6843e5e9e42cdd3d5bf348) [video][CVideoDatabase] Convert a movie to a version inside the caller's transaction
- [`be2b333f`](https://github.com/xbmc/xbmc/commit/be2b333f6285f1ecd9d6e06a65bd5b81235a43f2) [video] Wrap the resume point reset the format check flagged
- [`b592a86b`](https://github.com/xbmc/xbmc/commit/b592a86baca23cd31dc511a663625b960b9e9ba6) Merge pull request #30686 from malard/video-stretch-to-fill-and-stream-language
- [`e80bfe6c`](https://github.com/xbmc/xbmc/commit/e80bfe6c026aa39cc95af7117d21c0ebcb0a0b34) Merge pull request #30816 from malard/video-gui-one-call
- [`b592e6a1`](https://github.com/xbmc/xbmc/commit/b592e6a18d197b5b5e60125567e81788662b319d) [GL][GLES] Store GUI shaders in an array indexed by shader method
- [`e191b886`](https://github.com/xbmc/xbmc/commit/e191b886b34d8714adad84c383468d70c1a8b407) Merge pull request #30797 from popcornmix/gles-clear-colour-upstream
- [`239c6d74`](https://github.com/xbmc/xbmc/commit/239c6d74c1d505df48326c441d0ea4e58e433db5) [GLES] Use fixed-function friendly alpha blend factors for GUI
- [`5c62f38e`](https://github.com/xbmc/xbmc/commit/5c62f38e1fe352aa5552442312c41d00f3e8fcf8) Merge pull request #30824 from 78andyp/gbm-gles2-fallback
- [`61d5cc93`](https://github.com/xbmc/xbmc/commit/61d5cc935d019fe4f17717726b9c181d21c8fdb4) Merge pull request #30836 from 78andyp/scraper-artwork-uniqueids
- [`1eae04d8`](https://github.com/xbmc/xbmc/commit/1eae04d85d47de716ceef007d2e0531469f6df37) Merge pull request #30835 from 78andyp/bluray-open-lock
- [`37b3a8fe`](https://github.com/xbmc/xbmc/commit/37b3a8fef526cd2ff3fd89b4907bce923cc2dfb2) Games: Show the battery of each player's controller, and pause when one goes
- [`361eb06d`](https://github.com/xbmc/xbmc/commit/361eb06d0f3963ee067a2c4305e3115e9c3ef397) Merge pull request #30842 from sundermann/gles-blend-alpha
- [`4f3cf5e9`](https://github.com/xbmc/xbmc/commit/4f3cf5e9e4315a920b018e0f7b9171f160b89b81) Merge pull request #30841 from sundermann/guiinfo-string-compare-nocase
- [`e628142d`](https://github.com/xbmc/xbmc/commit/e628142de4fba0a3bd5476139f9680ed32b13919) [depends][python3] Build with pymalloc
- [`a500f8d4`](https://github.com/xbmc/xbmc/commit/a500f8d474209ad3d32289f9c65991a5de75f3de) Fix missing includes for Clang 23
- [`4f878ba0`](https://github.com/xbmc/xbmc/commit/4f878ba057bd4240b42e155a0aa401209cef796a) [guiinfo] Check the info id before IsPicture() in pictures labels
- [`4e6c8fe7`](https://github.com/xbmc/xbmc/commit/4e6c8fe71466263e8c8248ef78c7bb37e4325628) [PVR] Check the info id before IsPVRChannelGroup() in item labels
- [`4408a292`](https://github.com/xbmc/xbmc/commit/4408a29244ca4b928593427b220ac6f61e0b43fa) Merge pull request #30843 from sundermann/gl-shader-array
- [`6751b22e`](https://github.com/xbmc/xbmc/commit/6751b22e491d5f510203fe49baf084bcb38138f5) Merge pull request #30838 from sunlollyking/pvr-epg-image-cleanup
- [`810ddbd0`](https://github.com/xbmc/xbmc/commit/810ddbd071e3fc0d89656ef7c215fc0e9274181e) Merge pull request #30883 from hauihau/fix/clang23-transitive-includes
- [`77d24c61`](https://github.com/xbmc/xbmc/commit/77d24c618bf22f96ddb7e8c00df5cda7719d5175) Merge pull request #30428 from sundermann/fix-subtitle-position-next
- [`565245f9`](https://github.com/xbmc/xbmc/commit/565245f9bd99b42d3dc12c8ae481cd1c379d5217) Merge pull request #30844 from sundermann/guilib-assigndepth-skip-hidden
- [`282d3b12`](https://github.com/xbmc/xbmc/commit/282d3b12836d382d8c7540c265dc11cd52f77ac0) Merge pull request #30879 from sundermann/python3-pymalloc
- [`868b1104`](https://github.com/xbmc/xbmc/commit/868b110413d95ed598607053357eb420b337d2f9) Update translation files
- [`fb698e4f`](https://github.com/xbmc/xbmc/commit/fb698e4f857be579bedca619d004b69825cbf6e2) Merge pull request #30880 from weblate/weblate-kodi-add-ons-skins-skin-estuary
- [`02e193ff`](https://github.com/xbmc/xbmc/commit/02e193ff7fee4e55c4a85a4c1068e6eb746fdc41) Merge pull request #30840 from sundermann/gui-info-provider-perf
- [`21c77dfa`](https://github.com/xbmc/xbmc/commit/21c77dfa8791e501da5530a98d5a47e23a3e5486) [VideoPlayer] Don't pass a null startpts to an inputstream add-on
- [`471f8f96`](https://github.com/xbmc/xbmc/commit/471f8f96df27d265f9cdc4ad5fa30e366c1eaa5d) Merge pull request #30179 from sunlollyking/controller-battery-master
- [`76124091`](https://github.com/xbmc/xbmc/commit/76124091595eefc04725690e99c4437bf0a145a7) Merge pull request #30822 from Snuffpig/fix/swig-action-richcompare
- [`9fe38e1e`](https://github.com/xbmc/xbmc/commit/9fe38e1ee0e96e2c5ea0e4a553a7a9f1721c982e) Merge pull request #30887 from kel-mo/inputstream-seektime-null

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/27a746d0...9fe38e1e)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261129-9fe38e1e-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261127-27a746d0

**Homebrew Version:** `23.26.331`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-27 12:30:36 PST`

**Commits:** 73

### All Commits

- [`2a2df22b`](https://github.com/xbmc/xbmc/commit/2a2df22b65b692b9ea2411c2ce4071b8ed50eeab) [video][guilib] Play the chosen item when the watched filter drops it
- [`55013003`](https://github.com/xbmc/xbmc/commit/5501300363153758e4e6ecf4a3cc99ebf9bd412d) [wayland] Factor out FindOrAddCustomResolution()
- [`615f6af5`](https://github.com/xbmc/xbmc/commit/615f6af5498dec28bf47f66b009ed6d43e7ed428) [wayland] Re-apply the GUI resolution after an output hotplug
- [`2fe98728`](https://github.com/xbmc/xbmc/commit/2fe987281fb001750a3ef43f4fe22e2e2fcdf630) PeripheralCecAdapter: skip amp queries without volume control
- [`754f0f6d`](https://github.com/xbmc/xbmc/commit/754f0f6df718bd3ca2c7d873663e11541e68d4b7) [VideoPlayer] Don't wait out the add-data timeout when closing audio
- [`3fb5d2c1`](https://github.com/xbmc/xbmc/commit/3fb5d2c19d3e8173b59d7294a53fcf541c7792a7) [Games] Count a set's completion in achievements, as RetroAchievements does
- [`1f83854f`](https://github.com/xbmc/xbmc/commit/1f83854faeee59c83a5262a179e4ec8f0453ff1e) windowing/gbm: clear the frame committed with a mode change
- [`023cb90b`](https://github.com/xbmc/xbmc/commit/023cb90b3f7a5471f4a4a2a386e2382c1ad2fbf0) [peripherals] Keep the USB monitor across filtered events
- [`88dba13b`](https://github.com/xbmc/xbmc/commit/88dba13bf8e5c2057e580a4cde95e9291bf3ca87) Feed the DTS parser tests in packets so every frame is checked
- [`9b8b75cc`](https://github.com/xbmc/xbmc/commit/9b8b75ccd807dd5571f60a0a2feea35fda7d342c) [guilib] Build a container's letter offsets when a letter action needs them
- [`0b3fc7b4`](https://github.com/xbmc/xbmc/commit/0b3fc7b4458687f50f38c2320b83feab17548b39) [Android][MediaCodec] Extend MediaTek DTS quirk to OMX.MS.* decoders
- [`7705e62d`](https://github.com/xbmc/xbmc/commit/7705e62d7cf9d1757297f2408e075b296ffa3793) Don't publish the deinterlace method from a released decoder
- [`d772f1dd`](https://github.com/xbmc/xbmc/commit/d772f1dd6fe1a4d2fcb375ed8e4c74ea9ce51234) [AE] PipeWire: fix DTS-HD HRA passthrough
- [`5370322f`](https://github.com/xbmc/xbmc/commit/5370322f5b2bfec7ed7556d1fde35021087e67b5) [Wayland] Don't abort on transient eglSwapBuffers() failure
- [`917d56d5`](https://github.com/xbmc/xbmc/commit/917d56d5df4a4e60bfdf8903a93cc026b6c4e8c4) GBM: push updated HDR metadata live
- [`bd1be9e3`](https://github.com/xbmc/xbmc/commit/bd1be9e383f34af2df538df87b49c45d078e6732) addons: accept binary add-ons for the wasm platform
- [`7f55d463`](https://github.com/xbmc/xbmc/commit/7f55d463049a1a3e67bbd6849770f4c69f3a2db8) cmake: build binary add-ons for wasm as side modules
- [`8453e124`](https://github.com/xbmc/xbmc/commit/8453e124e14feb0cfb22227147ca0df57ced1bb9) wasm: do not build unused EGL code
- [`2a90ba79`](https://github.com/xbmc/xbmc/commit/2a90ba79414150104effa787995e7b36bb9de527) wasm: link Kodi as a main module for binary add-ons
- [`72049e35`](https://github.com/xbmc/xbmc/commit/72049e3568aee4c3f7e3a5c9a09956f3d01456c7) buildsteps: build binary add-ons for wasm
- [`bdfbbc19`](https://github.com/xbmc/xbmc/commit/bdfbbc19020cd0494683899bdc81ba8351719440) [network] Drop eager 64KB buffer reserve for websocket clients
- [`8836c856`](https://github.com/xbmc/xbmc/commit/8836c856e3de7791cfc3a6bd9a73928ba1980aa5) wasm: export only what binary add-ons import
- [`6cda0e7e`](https://github.com/xbmc/xbmc/commit/6cda0e7e1e477ed8cda39995490244935f8d70ba) [Android][windowing] Fix HDR display detection without an HDR EGL config
- [`7a1f6faf`](https://github.com/xbmc/xbmc/commit/7a1f6faf9a84cc4b443906dfc46e905eda3ea07d) [Windows][cmake] FindPython: always use prebuilt Python dependency
- [`7687eefa`](https://github.com/xbmc/xbmc/commit/7687eefa353e9afa6601544df0740ce1fe87792c) [ActorProtocol] Release messages removed by PurgeIn and PurgeOut
- [`f438d3e8`](https://github.com/xbmc/xbmc/commit/f438d3e8a2a7b4bbba5cd647de97446c62f5e8e5) [ActiveAE] Discard duplicate device change notifications
- [`5f0389f4`](https://github.com/xbmc/xbmc/commit/5f0389f42cea01b52e95175432b1cbf11f5e07b2) [github] Check pull request rules in a workflow
- [`fe58e725`](https://github.com/xbmc/xbmc/commit/fe58e725a7468dc1ec75180b242b7997d172a7d8) [Estuary] Show the content aspect ratio where one is known
- [`8fce2a18`](https://github.com/xbmc/xbmc/commit/8fce2a1843bbdf02e64bf1d971aa33ab7cebe9bf) [Windows][ffmpeg] Detect zlib 1.4 import library
- [`cba51457`](https://github.com/xbmc/xbmc/commit/cba51457bd8728408514450c6f2f3b304e4f679e) [Windows] Bump prebuilt dependencies
- [`b3586545`](https://github.com/xbmc/xbmc/commit/b358654538ef84b44e1ccf4896a2f06a05894ee6) [VideoPlayer] Guard TrueHD RAW buffer capacity in PackTrueHD
- [`41524373`](https://github.com/xbmc/xbmc/commit/41524373f710f691ec9065ab99c4e7094080268d) [buildsteps] wasm: build Kodi, and take the SDK paths from the environment
- [`9ac624f8`](https://github.com/xbmc/xbmc/commit/9ac624f88d8ac87f56c0a8c6bfa3c28bc8097cd8) [ci] Make the SonarQube report upload survive SonarQube Cloud's delays
- [`3ff15b2d`](https://github.com/xbmc/xbmc/commit/3ff15b2d933f833fdfd84043be7fe48688351b27) Merge pull request #30760 from thexai/fix-windows-python-link
- [`4a49a889`](https://github.com/xbmc/xbmc/commit/4a49a8899e094e53a66416cf10d659018b863e2a) Merge pull request #30743 from thexai/windows-deps-bump
- [`f77456a8`](https://github.com/xbmc/xbmc/commit/f77456a8b487693116c4442365532aac2fdef6f3) Merge pull request #30441 from samnazarko/dts-tests
- [`1f2bb8b5`](https://github.com/xbmc/xbmc/commit/1f2bb8b5e6ae092c26c630fbdde047e0ef53aa12) Merge pull request #29063 from smp79/live-metadata-update
- [`ca22fc39`](https://github.com/xbmc/xbmc/commit/ca22fc39f776040b9ac0d4e1d0bdc5ec625da372) Merge pull request #29331 from sopparus/activeae-coalesce-device-changes
- [`cf4e4ce4`](https://github.com/xbmc/xbmc/commit/cf4e4ce4ccfd39ecf2044f29350f9fe04f4a8780) [WASM] Pack a trimmed, precompiled Python standard library
- [`6106c84b`](https://github.com/xbmc/xbmc/commit/6106c84bb103414137f4d6921365d15b69cd5900) Merge pull request #30585 from clementperon/upstream/15-wasm-binary-addons
- [`6f8107ec`](https://github.com/xbmc/xbmc/commit/6f8107ec4a45c3b6214859a831ff348c86b0d1a0) [interfaces][AnnouncementV14] Add a deduction guide for Overloaded
- [`862465f7`](https://github.com/xbmc/xbmc/commit/862465f7b74a796372ec4f349fae4c18dd8ffdc8) [buildsteps] wasm: resolve the SDK paths before the build identity
- [`93ef8342`](https://github.com/xbmc/xbmc/commit/93ef8342f88dd1125ba1fcac028d0371d50d7494) Merge pull request #30803 from xbmc/buildsteps/wasm-headless
- [`2ab2c9c1`](https://github.com/xbmc/xbmc/commit/2ab2c9c1b0d2505fb81ad79ef5e354ab0d1d8a9f) Revert "Merge pull request #30803 from xbmc/buildsteps/wasm-headless"
- [`22c86978`](https://github.com/xbmc/xbmc/commit/22c86978504ab4622688d2b08999d2e171ca40cb) Merge pull request #30820 from malard/fix-osx-ctad
- [`527d64da`](https://github.com/xbmc/xbmc/commit/527d64da99b7e8d2945a66b078eeffe6fe2d81c2) [guilib] Re-enable window animations on init
- [`99509b9b`](https://github.com/xbmc/xbmc/commit/99509b9bfacc7112bd81c7b5cd2f1133da1abcca) Merge pull request #30823 from xbmc/revert/wasm-legacy-buildsteps
- [`f9b135bf`](https://github.com/xbmc/xbmc/commit/f9b135bf111e8987873fbe2d695cc73a6e76a833) Merge pull request #30802 from clementperon/upstream/wasm-python-stdlib
- [`7d82ea2e`](https://github.com/xbmc/xbmc/commit/7d82ea2e76e253caa88b2ea732e748e03687d981) [VideoPlayer] Keep thumbnail color management affordable on weak CPUs
- [`0d0eb16e`](https://github.com/xbmc/xbmc/commit/0d0eb16ef1290faa1262e03e673f9dea793e555c) [docs] Replace sdkmanager with Android CLI
- [`fb99f34d`](https://github.com/xbmc/xbmc/commit/fb99f34df19149f67a2c3836e36ea680a6fb0cdc) Merge pull request #30773 from xbmc4lyfe/fix/truehd-raw-pack-overflow
- [`aa76a11c`](https://github.com/xbmc/xbmc/commit/aa76a11cca998d9c7e933b0c6db192234774aaef) Merge pull request #30254 from sasha-spb-ru/hdr-tonemap-perf
- [`779f9ce0`](https://github.com/xbmc/xbmc/commit/779f9ce0554a0ce0c978c03b5eca3dfa9e9745e6) Merge pull request #30734 from sasha-spb-ru/fix-android-hdr-display-detection
- [`edb85508`](https://github.com/xbmc/xbmc/commit/edb855087e4702d0896884b2461c5b80a2ecc077) Merge pull request #30775 from malard/estuary-content-aspect-badge
- [`3b3a0445`](https://github.com/xbmc/xbmc/commit/3b3a0445ada1ff09cc8bc96513e3c88bd31e83d6) Merge pull request #30500 from joseluismarti/android-cli
- [`c801227b`](https://github.com/xbmc/xbmc/commit/c801227b1fb51a78bc5f5e9ea44983b82570e173) Merge pull request #30768 from xbmc/fix/pr-rules-workflow
- [`e33320e7`](https://github.com/xbmc/xbmc/commit/e33320e7cd7ecf0927ad7e859a36ff5f323f7be3) Merge pull request #30581 from neo1973/fix-pipewire-dtshd-hra
- [`2d714826`](https://github.com/xbmc/xbmc/commit/2d714826ae36be8de1fa9266c347e08a99d15601) Merge pull request #30450 from sunlollyking/container-letter-index-on-demand
- [`28185125`](https://github.com/xbmc/xbmc/commit/28185125f394a71077134bef4bbb9f7acd6fc639) Merge pull request #30420 from sunlollyking/achievements-percent-by-count
- [`2e22c181`](https://github.com/xbmc/xbmc/commit/2e22c181551ca80479bbc898eee84c9ad40ce499) Merge pull request #30697 from alephnot/pr/websocket-buffer-reserve
- [`c2aaf5bb`](https://github.com/xbmc/xbmc/commit/c2aaf5bb32b2b6f9120dd33c051b1bb2a8672c66) Merge pull request #30584 from Lang45/guilib-restore-window-animations
- [`003aad72`](https://github.com/xbmc/xbmc/commit/003aad7284b4586cd1407bdfcfd89d0cba9fda10) Merge pull request #30611 from adelmonte/wayland-swap-tolerance
- [`1bdac19b`](https://github.com/xbmc/xbmc/commit/1bdac19b98dc3b86d8d4416ac4c5d15d8eb28790) Merge pull request #30563 from smp79/fix-stale-di-method
- [`a8214e02`](https://github.com/xbmc/xbmc/commit/a8214e02e36bba2888b9dcae9d386dfc41970320) Merge pull request #30502 from m3neillos/patch-1
- [`ee9d1b88`](https://github.com/xbmc/xbmc/commit/ee9d1b8830012adcae723bd0c1ae6f411173bdb8) Merge pull request #30467 from dangowrt/peripherals-udev-null
- [`0dee8600`](https://github.com/xbmc/xbmc/commit/0dee86007e68fdebedfa8d4d30044dfbfb764acf) Merge pull request #30466 from dangowrt/gbm-clear-first-frame
- [`b311d98a`](https://github.com/xbmc/xbmc/commit/b311d98a554cdd75a085ddd70c868d393fc87d6e) Merge pull request #30393 from shaneomac1337/fix-audio-close-abort
- [`ba46f0e1`](https://github.com/xbmc/xbmc/commit/ba46f0e1abe6f8ae41658737474b8ad92dcf03cf) Merge pull request #30382 from Portisch/fix/cec-skip-amp-query-upstream
- [`382dce05`](https://github.com/xbmc/xbmc/commit/382dce056c58ebc372d51715f3aac6abcb4c1adb) Merge pull request #30306 from flipperdevices/wayland-hotplug-resolution
- [`3de71d99`](https://github.com/xbmc/xbmc/commit/3de71d9936c575568fd77946066a6826a3b1ba6b) Merge pull request #30274 from TooncesToo/fix/resume-ignores-shuffle-when-item-chosen
- [`4ac4301d`](https://github.com/xbmc/xbmc/commit/4ac4301d2b3369fed0ecebab97243d1db75d7ef1) Merge pull request #30804 from malard/ci-sonarqube-upload
- [`f6d606dc`](https://github.com/xbmc/xbmc/commit/f6d606dc7e3b9033b0d30efb5e9e48700cfaead4) [github] Judge pull request rules on the PR's current state
- [`27a746d0`](https://github.com/xbmc/xbmc/commit/27a746d0d787290dd7ecd0783e29f6fd1656ce3b) Merge pull request #30845 from malard/ci-pr-rules-current-state

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/9d2a18a5...27a746d0)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261127-27a746d0-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261125-9d2a18a5

**Homebrew Version:** `23.26.329`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-25 12:54:25 PST`

**Commits:** 128

### All Commits

- [`5cc3c78d`](https://github.com/xbmc/xbmc/commit/5cc3c78d9caf46cea96ea105038d1b086cdf7a78) [cmake] ModuleHelpers: pass the full CMAKE_PREFIX_PATH to external projects
- [`959fd9b5`](https://github.com/xbmc/xbmc/commit/959fd9b5ae44cc2dfc40498386e7f039ad08d40b) VideoPlayer: don't retry a refused packet every 1 ms while paused
- [`fe66a58b`](https://github.com/xbmc/xbmc/commit/fe66a58b0cb512f250a0fe578d23d2a9c5dc4f86) [ci] Move CodeQL to advanced setup and prune overlay-base caches
- [`825a366d`](https://github.com/xbmc/xbmc/commit/825a366db19cf4be3e10e2d74d53bea224cafb4e) [video] Refresh an item with the folder name setting the scanner uses
- [`e935004b`](https://github.com/xbmc/xbmc/commit/e935004b3b175f535e2be9d9dd8513153dd78b18) [video] Refresh a Blu-ray movie with the settings of its disc's folder
- [`7faa6021`](https://github.com/xbmc/xbmc/commit/7faa60213964885ba16d44781048450007d3419b) [filesystem][CurlFile] Don't wait when libcurl asks to run again
- [`97dc885c`](https://github.com/xbmc/xbmc/commit/97dc885cb6aa1490f5d00029c770970c52dca013) [filesystem] Forget the parent's cached listing when creating a folder
- [`540ccac8`](https://github.com/xbmc/xbmc/commit/540ccac80d8a62e250ae2c21cee437b3a0a8c13a) [playlists] Add smart playlist XML tests
- [`d8483f6a`](https://github.com/xbmc/xbmc/commit/d8483f6a01c9b273efd5bc388f36c3619d15a470) [playlists] Move smart playlists and library nodes to tinyxml2
- [`007984e5`](https://github.com/xbmc/xbmc/commit/007984e541591a1d903102137c5b1a23741b5339) ImageDecoder: scale add-on pictures down to the size asked for
- [`fb8c73ed`](https://github.com/xbmc/xbmc/commit/fb8c73edc02bb9e0ac5ba1b4070d3c93b8f86211) [guilib] Round dirty regions outward to whole pixels
- [`a3aed491`](https://github.com/xbmc/xbmc/commit/a3aed49188be23aecea6cbe160e4f72f27f82010) Fix leak of filter frames in CFFmpegPostproc
- [`35a82003`](https://github.com/xbmc/xbmc/commit/35a82003f532c25115c4a83f827944b072bd639c) [python] Abort scripts after System.OnQuit has been queued for them
- [`089629a8`](https://github.com/xbmc/xbmc/commit/089629a861971f2146a623c95306b59ef8a40949) [application] Send the playback stop when quitting during playback
- [`e1b7ff06`](https://github.com/xbmc/xbmc/commit/e1b7ff06513a32f18e94d1f02780cc35cbc81b21) VAAPI: keep the decoder when FFmpeg asks for the format again
- [`54d80364`](https://github.com/xbmc/xbmc/commit/54d803641b47075010342789f5022bd64991c627) [dialogs][video] Show the new stream name immediately when switching
- [`36ccc5cc`](https://github.com/xbmc/xbmc/commit/36ccc5ccb1c2683fb91ce62330b24ad18352b305) [addons] Stop a plugin's script when Kodi quits during its call
- [`8091ebb0`](https://github.com/xbmc/xbmc/commit/8091ebb03cbb991bea81e8ac56d20f54242b2636) [VideoPlayer] Count only video packets in the probe budget
- [`ec4cc8ee`](https://github.com/xbmc/xbmc/commit/ec4cc8ee57fa03871a564b024ba93ae8429a5189) [VideoPlayer] Do not decode probe packets before the first keyframe
- [`3ccd2d90`](https://github.com/xbmc/xbmc/commit/3ccd2d9075aa1d9f6bdc582df44605fd0c4c4839) [TextureCacheJob] Do not load the target of a special image as a picture
- [`185239b7`](https://github.com/xbmc/xbmc/commit/185239b7dfb4e7a7e5e51d7d5a28698854db00ee) [ActiveAE] Measure the sync error in media time
- [`cb4cff1a`](https://github.com/xbmc/xbmc/commit/cb4cff1a1309f92402c06c441fa5480198e1f41d) [ActiveAE] Correct sync at the clock's speed
- [`bc78fa78`](https://github.com/xbmc/xbmc/commit/bc78fa78b5f43b4b93788bbfbe4392f803eb32b5) [ActiveAE] Change the tempo of a running atempo filter in place
- [`dff544cd`](https://github.com/xbmc/xbmc/commit/dff544cdc6971423f96ec3928524a6d168a5726f) [ActiveAE] Count atempo output as consumed once it is returned
- [`006bc860`](https://github.com/xbmc/xbmc/commit/006bc8608642ce1911961d37991d6865fe55547a) [ActiveAE] Let atempo go above a tempo of 2
- [`074988c6`](https://github.com/xbmc/xbmc/commit/074988c6be5ce322714fae2aa2cabe71a2da5583) [ActiveAE] Convert the sync error at the speed audio was produced at
- [`8a1a0a78`](https://github.com/xbmc/xbmc/commit/8a1a0a7876a999a08c1d6fa2c78ea1769f72cd07) [ActiveAE] Test sync at a tempo through the engine
- [`e238107f`](https://github.com/xbmc/xbmc/commit/e238107f3960f2695b847bf9117308257fc44529) [video] Do not list library folders for local trailers or art
- [`ca5e438e`](https://github.com/xbmc/xbmc/commit/ca5e438e67993dc9ce1a6afd964078326bac204d) [depends] Bump Python to 3.15.2
- [`2c3cfd4e`](https://github.com/xbmc/xbmc/commit/2c3cfd4e8b5fa00d81fca59d832213d505352e2b) [depends][target] Bump pillow to 13.0.0
- [`6721b6d1`](https://github.com/xbmc/xbmc/commit/6721b6d16a4e6ede7c4f00dc234b5893e312503f) [depends][target] Bump pycryptodome to 4.5.0
- [`fc74c1a8`](https://github.com/xbmc/xbmc/commit/fc74c1a87107f0e7bc1f4ca2bb0e9d2a6d331300) [Video][Stacks] Keep the position of a disc stack part left by a seek
- [`fabe138c`](https://github.com/xbmc/xbmc/commit/fabe138c7aa525eef0b52b9a8621e7a708617e64) [Video][Stacks] Test disc stack bookmarks for seeks and partly timed stacks
- [`df817d8c`](https://github.com/xbmc/xbmc/commit/df817d8cfb631a8fe703ef2092e3e511c21ccdc5) [FileItemList] Filter the remaining lists with erase_if
- [`bed21db3`](https://github.com/xbmc/xbmc/commit/bed21db3daebc85b17bd21162c022df1f713dd43) [media] Keep each section's names in one table
- [`5d53c969`](https://github.com/xbmc/xbmc/commit/5d53c969b72a01bddeb7a0676b249199d4e4c1ba) [addons][CAddonsDirectory] Build the category folders through one helper
- [`17cd6dd3`](https://github.com/xbmc/xbmc/commit/17cd6dd3a428739a34aec6154ebf9c10bca5caa2) [dialogs][Test] Use the shared GUI stubs in the busy dialog tests
- [`b265c66d`](https://github.com/xbmc/xbmc/commit/b265c66d8c29a9181dbd0dc54f3ff731605a8950) [dialogs][CGUIDialogNumeric] Replace the if-ladders with switches
- [`797b7784`](https://github.com/xbmc/xbmc/commit/797b77842809e375f0f43e5f9b41d90bb4c73dbe) [dialogs][CGUIDialogSmartPlaylistRule] Browse a rule's values through switches
- [`1abfa277`](https://github.com/xbmc/xbmc/commit/1abfa2772d612f4c73e9825fa9c0e9a30efeca4b) [dialogs][CGUIDialogNumeric] Leave a month out of range alone
- [`b3cf329f`](https://github.com/xbmc/xbmc/commit/b3cf329f4ad07e7fe0c7ad599c176daf3966587b) [macOS] Keep fullscreen video out of the area hidden by the notch
- [`7936fc05`](https://github.com/xbmc/xbmc/commit/7936fc058c815e7c53cd9687b8c629799bfc405d) [Subtitles] Append libass event text with a single realloc
- [`70a9cf3b`](https://github.com/xbmc/xbmc/commit/70a9cf3b7ab5c74bf3c8bc45fbec8580b4dc7794) [guilib] Drain all stale font cache entries on miss
- [`13d29f9e`](https://github.com/xbmc/xbmc/commit/13d29f9eb14e59f52a5c93d4b25471cae0e48b9f) [network] Let permanent DNS overrides replace earlier entries
- [`2b9f1fd3`](https://github.com/xbmc/xbmc/commit/2b9f1fd35c9a7a912800e0540656b5b4bc8c2e55) [VideoRenderers][Windows] Dither to 10 bits on a 10-bit swap chain
- [`23ef46ea`](https://github.com/xbmc/xbmc/commit/23ef46eadd315b10b4cd58f5b48569b944ec8716) [Windows][depends] Build libplist at cmake time for Windows
- [`534cd89f`](https://github.com/xbmc/xbmc/commit/534cd89f55ea9030c551c07418ca3d714f2eec77) [VideoInfoScanner] Test two disc art cases only with libbluray.
- [`13c39dcf`](https://github.com/xbmc/xbmc/commit/13c39dcf7c85a49b86d3701c8f5eba76e35a9d75) [Video][CVideoDatabase] Remove the unused GetVideoItemTitle
- [`477ae11b`](https://github.com/xbmc/xbmc/commit/477ae11be9d7e539b8501f51369af41e582649f2) [test] Restructure the URL and path tests
- [`19fc6761`](https://github.com/xbmc/xbmc/commit/19fc67611e161129a21eaae632a9d6c3f6ac6e6f) [URL] Keep an IPv6 host's brackets when the URL has no port
- [`49a642ee`](https://github.com/xbmc/xbmc/commit/49a642eeca70ad901690ffcf569769fab1143a27) [Video][Bluray] Save the main title played for an item still stored as its disc
- [`a231080b`](https://github.com/xbmc/xbmc/commit/a231080bd50200063fa46ef9094c34eeaea4f134) [Video] Write the resume point to the file an item moves to at playback end
- [`d088865c`](https://github.com/xbmc/xbmc/commit/d088865c29f14ec2c19226b8d3d6557a8faebb81) [ActiveAE] Keep the sink delay when an IEC packet is dropped
- [`3da93134`](https://github.com/xbmc/xbmc/commit/3da931343d31782a3819f1ce108e256842bbeec0) [Video] Keep an item on its file when its resume point can't be written to the new one
- [`fb4238da`](https://github.com/xbmc/xbmc/commit/fb4238da6a8bfa5bfe8dbcffc55fe52c9c805839) [AudioEngine] ActiveAE: Adjust late passthrough audio again
- [`31d0e938`](https://github.com/xbmc/xbmc/commit/31d0e9387980c6c79316992e6f0f52ddbcf06837) AESinkAudioTrack: Relate Stuck-Counter to really called AddPackets
- [`83d356c5`](https://github.com/xbmc/xbmc/commit/83d356c567d912fd931e5d00eccb3cafa2668415) [video] Look up movie versions and extras by file id in videodb paths
- [`eff95159`](https://github.com/xbmc/xbmc/commit/eff95159ff44fceef48cb4904a80110c24c19814) [filesystem] Do not cache video and music library listings
- [`ad3afd19`](https://github.com/xbmc/xbmc/commit/ad3afd199caf2dca26d37e3b19bd99da36add1e2) [VideoPlayer] Suspend presentation through one set of reasons
- [`1792414c`](https://github.com/xbmc/xbmc/commit/1792414c66704e8ee324a6d29ad01bbd395229de) [Util] Name the playlist folders and paths once
- [`2bc07df5`](https://github.com/xbmc/xbmc/commit/2bc07df5336ed303b06aaeec86ba96ac6f8e4559) [VideoDatabase] List the four video types through one listing
- [`ff6f9b50`](https://github.com/xbmc/xbmc/commit/ff6f9b50a408cdccb853b890323f1af7d0d0b3b8) [language] Identify a region by its place, and reach it as a service
- [`8baf75f9`](https://github.com/xbmc/xbmc/commit/8baf75f9f35d4fe687c8972badb4b508055f88db) [AudioEngine] ActiveAE: Inline IsTrueHDPassthrough() again
- [`717e4543`](https://github.com/xbmc/xbmc/commit/717e45438618609c49b6b68d56f7d2319e215304) Merge pull request #30693 from ksooo/macos-notch-fullscreen-video
- [`a26bbd03`](https://github.com/xbmc/xbmc/commit/a26bbd03f438bdbf0ceff4080d672219b1f01ee0) [tools/codesign][darwin_embedded] Don't fake sign Simulator builds
- [`c6cca565`](https://github.com/xbmc/xbmc/commit/c6cca56574312e1e4ca853d1347bd9748ba56cb0) [macOS] Fix media key tap thread racing with disabling the tap
- [`fc62871a`](https://github.com/xbmc/xbmc/commit/fc62871abf76937dc05b8e0751ba690b0794c32e) Merge pull request #30089 from 78andyp/winbuild
- [`07882686`](https://github.com/xbmc/xbmc/commit/07882686fa6a76e854d17e01edd030e6077f139b) Merge pull request #30253 from clementperon/prune-codeql-caches
- [`a61beffd`](https://github.com/xbmc/xbmc/commit/a61beffdb48b64cd7666a5c6092f39398f30ac07) Merge pull request #30680 from sundermann/python-3.15.2
- [`02251fc7`](https://github.com/xbmc/xbmc/commit/02251fc70161d8fcbc7a8ccb9d2b20472f0e6faa) Merge pull request #30644 from 78andyp/nextpartfix
- [`6f0d9683`](https://github.com/xbmc/xbmc/commit/6f0d9683c0156f07467ed7348ad3d0b2fca7ddd6) Merge pull request #30721 from 78andyp/disc-main-title-resume
- [`e17bb6c0`](https://github.com/xbmc/xbmc/commit/e17bb6c0434f6c748437063f0caceb47be9bfdaf) Merge pull request #30348 from popcornmix/dircache-skip-library
- [`1b71a756`](https://github.com/xbmc/xbmc/commit/1b71a756bb2f3f348ace8df58ed9234e9803d7ba) [video] Load library items through one call
- [`6bdc951a`](https://github.com/xbmc/xbmc/commit/6bdc951a9831d8df653ae9fc7ff96fb01d0ff83a) [video] Add the single-call edits JSON-RPC makes to CVideoDatabase
- [`6f07e9ef`](https://github.com/xbmc/xbmc/commit/6f07e9efb7b4bc19df92125c9d32f169d1a269e7) Merge pull request #30692 from ksooo/macos-mediakeys-tap-race
- [`9fcb9508`](https://github.com/xbmc/xbmc/commit/9fcb9508bfed666160e4b4ca05ae098fca12b315) Merge pull request #30739 from fritsch/stuckc
- [`ded61be8`](https://github.com/xbmc/xbmc/commit/ded61be83f3b25dec81107a47ba67b460b44760b) [guiinfo] Answer the library content conditions from one table
- [`380df4c4`](https://github.com/xbmc/xbmc/commit/380df4c4860cfd09fbce996214a1a47a5d6c5117) Merge pull request #30690 from malard/smart-playlist-rule-browse-switches
- [`6ce6bf5e`](https://github.com/xbmc/xbmc/commit/6ce6bf5e6851ffd612c16eda2b05c328302bb3a6) [Video][Test] Assert each listed show before reading it
- [`de06ae88`](https://github.com/xbmc/xbmc/commit/de06ae88cee8e30cc37dba10c063d313a4a4465f) [addons][CAddonsDirectory] Drop two comments that restate the code
- [`3d29e16e`](https://github.com/xbmc/xbmc/commit/3d29e16e63f31021a3df803c4fa1231b29def745) Merge pull request #30689 from malard/numeric-dialog-mode-switches
- [`5e8d3e88`](https://github.com/xbmc/xbmc/commit/5e8d3e8806d5d988101d23cb4d779e2d715d2b00) Merge pull request #30684 from malard/busy-dialog-tests-shared-gui-stubs
- [`6da72d4f`](https://github.com/xbmc/xbmc/commit/6da72d4f3d14110aa00c129504df4a6fa65fabfa) Merge pull request #30683 from malard/media-section-name-table
- [`5fba739a`](https://github.com/xbmc/xbmc/commit/5fba739a16e26f50fc3a6d32b4618b1f1a2fa374) Merge pull request #30682 from malard/fileitemlist-filter-with-erase-if
- [`d6c70804`](https://github.com/xbmc/xbmc/commit/d6c70804fcc7ef0f889ad6e98643ee34bd85df94) Merge pull request #30706 from malard/fix-188-video-dither-caps-bit
- [`bb7ee74a`](https://github.com/xbmc/xbmc/commit/bb7ee74a1ee4719b21d59ec4a7d2e766a4e389ff) Merge pull request #30685 from malard/addons-directory-category-folders
- [`730aded3`](https://github.com/xbmc/xbmc/commit/730aded300a44d2f5eb7a2a6af44af91a29a976f) Merge pull request #30737 from ksooo/activeae-passthrough-late-start
- [`eab34a9a`](https://github.com/xbmc/xbmc/commit/eab34a9ab7180f7fbbb6556f1f188de19e9d8c9b) [video] Name the call that could not open the video database
- [`4dba913e`](https://github.com/xbmc/xbmc/commit/4dba913e4a83034134d5b809e669e072856a11f9) [cmake] FindMicroHttpd: link GnuTLS when building libmicrohttpd
- [`15b908a6`](https://github.com/xbmc/xbmc/commit/15b908a6dc7ed9f237f2966f7117d57a4688736e) Merge pull request #30495 from neo1973/tinyxml2/l3-smartplaylists
- [`f362cd0b`](https://github.com/xbmc/xbmc/commit/f362cd0b200f046bb5fe1d6dd6ba58270fd50d19) Merge pull request #30542 from neo1973/fix-dirtyregions-halfpixel
- [`5ff3de52`](https://github.com/xbmc/xbmc/commit/5ff3de5274f322d44267a15caae394467dd2ab4a) Merge pull request #30543 from smp79/fix-leak-filter
- [`d3190ca2`](https://github.com/xbmc/xbmc/commit/d3190ca29c5dcbeff23d7f55756894b4975eac86) Merge pull request #30267 from 78andyp/paused
- [`ede11502`](https://github.com/xbmc/xbmc/commit/ede1150221dcfae6636f5ab017ff6fd0a570de14) Merge pull request #30215 from 78andyp/root
- [`129e149e`](https://github.com/xbmc/xbmc/commit/129e149ebfc3e4ce43051e731097a8aba61f7fec) Merge pull request #30421 from sunlollyking/directory-create-clears-cache
- [`1f143dc1`](https://github.com/xbmc/xbmc/commit/1f143dc171f504a6d0a40889418778e45928cdc3) Merge pull request #30413 from kris-anderson/curlfile-fillbuffer-zero-timeout
- [`d246cea4`](https://github.com/xbmc/xbmc/commit/d246cea461353c8312905eae3fa9d6440428ed68) [video] Return -1 from AddTag when the video database will not open
- [`d3c5ef09`](https://github.com/xbmc/xbmc/commit/d3c5ef0907529d48701a4008ecb424e556868d75) [video][CVideoDatabase] Keep an edit's writes in its transaction
- [`caf98394`](https://github.com/xbmc/xbmc/commit/caf98394f69241e2c3e101068ac63bc9c660a215) Merge pull request #30471 from noaccOS/push-prvnmkpxtzrp
- [`dcfac749`](https://github.com/xbmc/xbmc/commit/dcfac7497d6d808e09b9306c2d1f5926dcb02a30) Merge pull request #30710 from thexai/libplist-windows
- [`2ce4afb6`](https://github.com/xbmc/xbmc/commit/2ce4afb645e209e266b48135d0badc87e9b56e7f) Merge pull request #30724 from 1358/activeaesink-iec-zero-frame
- [`f3513248`](https://github.com/xbmc/xbmc/commit/f351324866b03807d2eee9fb19a6d8999a0c536a) Merge pull request #30579 from sasha-spb-ru/fix-ts-thumbnails
- [`1fc11685`](https://github.com/xbmc/xbmc/commit/1fc11685343d48484a6c60856ea53ec22330608b) Merge pull request #30714 from clementperon/upstream/ldid-noplist-execseg
- [`a33805ea`](https://github.com/xbmc/xbmc/commit/a33805eaca7cee33915df77ed8b501537e2591a1) Merge pull request #30711 from clementperon/upstream/bluray-art-test-guard
- [`d1e46e92`](https://github.com/xbmc/xbmc/commit/d1e46e924ae841270d12f3cd2804818e0c62532e) Merge pull request #29805 from sbraz/fix-kaitoast-superseded-notifications
- [`ec8f68b9`](https://github.com/xbmc/xbmc/commit/ec8f68b989875ebb77e064bd5743b75c22f8514a) Merge pull request #30553 from kel-mo/vaapi-keep-decoder-new-sps
- [`aa7e6194`](https://github.com/xbmc/xbmc/commit/aa7e6194ca8003ef1aa860921d3ae2ae68c27fa9) Merge pull request #30527 from kel-mo/imagedecoder-decode-scale
- [`288ee332`](https://github.com/xbmc/xbmc/commit/288ee3322a2ee2fd89e3536956214c05003d2e06) Merge pull request #30586 from kel-mo/plugin-stop-on-quit
- [`fc6cb942`](https://github.com/xbmc/xbmc/commit/fc6cb942b9dc2c17692562e71908bd99686a00c4) Merge pull request #30550 from kel-mo/script-abort-after-onquit
- [`f5e9013a`](https://github.com/xbmc/xbmc/commit/f5e9013a0ea7b8cd5598d347746953bcf671ab32) Merge pull request #30699 from alephnot/pr/dns-permanent-override
- [`36621cfa`](https://github.com/xbmc/xbmc/commit/36621cfa36d554c2e026e622c04d8fe96449c0b7) Merge pull request #30695 from alephnot/pr/libass-append-realloc
- [`045f726a`](https://github.com/xbmc/xbmc/commit/045f726abadce547c77a375615c2db572840121a) Merge pull request #30698 from alephnot/pr/fontcache-drain-stale
- [`7200b5a6`](https://github.com/xbmc/xbmc/commit/7200b5a6e9c8ca220217109338875713a67e22cd) [interfaces] Announce typed events instead of variants
- [`13a8cdfd`](https://github.com/xbmc/xbmc/commit/13a8cdfd747e460818d24008077d0da8f165eeaf) Merge pull request #30755 from malard/videoplayer-presentation-suspend
- [`7f5ad8a3`](https://github.com/xbmc/xbmc/commit/7f5ad8a33d7e484d2b27352c7393c1dccca7e434) Merge pull request #30756 from malard/playlist-folders-named-once
- [`b40221ce`](https://github.com/xbmc/xbmc/commit/b40221ce5f8476c046e8a44a1fe9e8e48f406333) Merge pull request #30720 from malard/test-url-suite-restructure
- [`13e85df6`](https://github.com/xbmc/xbmc/commit/13e85df6b1776c678cac4ac8322c83f52c169e14) Merge pull request #30716 from malard/remove-getvideoitemtitle
- [`fd9361c1`](https://github.com/xbmc/xbmc/commit/fd9361c12631cddcd6a97d49c6dcc4443569ae54) Merge pull request #30754 from malard/region-by-place-and-service
- [`db4d2d1e`](https://github.com/xbmc/xbmc/commit/db4d2d1ea2ce5c60d99e00392ce09e0319574cf6) [media] Replace the smart playlist with a library query
- [`642005db`](https://github.com/xbmc/xbmc/commit/642005dbccb81e347280ed97e1f7788b39aeb842) [media] Fix mixed playlist fields and party mode on a refused playlist
- [`bef396dc`](https://github.com/xbmc/xbmc/commit/bef396dca56764e7c50ccf52375c8ec60a1263c3) Merge pull request #30778 from clementperon/upstream/microhttpd-gnutls
- [`618e7e96`](https://github.com/xbmc/xbmc/commit/618e7e9648e4e8db4d4351d07ccdabfc8e5a8bf0) Merge pull request #30753 from malard/video-library-listings
- [`f049d010`](https://github.com/xbmc/xbmc/commit/f049d0104571e14ec796b24d037eee7c7cd32937) Merge pull request #30770 from malard/library-guiinfo-table
- [`51ef17bb`](https://github.com/xbmc/xbmc/commit/51ef17bb62add3a3e02c3378586f7a4cd1064b78) Merge pull request #30763 from malard/typed-announcement-events
- [`13f0fc49`](https://github.com/xbmc/xbmc/commit/13f0fc49f2fc43c2c6e1dc6863f83aee659d7ec7) Merge pull request #30769 from malard/videodb-single-call-edits
- [`2f2ff8f0`](https://github.com/xbmc/xbmc/commit/2f2ff8f09660e053d02f20ab286ebfaafde561e9) Merge pull request #30765 from malard/video-library-one-call
- [`79c1c55a`](https://github.com/xbmc/xbmc/commit/79c1c55a2fea042b1c3a6b08d58baa84994aadff) Merge remote-tracking branch 'origin/master' into library-query
- [`9d2a18a5`](https://github.com/xbmc/xbmc/commit/9d2a18a5c89d7477016d24ba8850c68d52968969) Merge pull request #30771 from malard/library-query

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/6ac03eea...9d2a18a5)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261125-9d2a18a5-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261123-6ac03eea

**Homebrew Version:** `23.26.327`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-23 15:08:30 PST`

**Commits:** 56

### All Commits

- [`e7c80f37`](https://github.com/xbmc/xbmc/commit/e7c80f37af4fa683144595e8d9bba742775005c5) [guilib] Don't mark stale layout regions dirty on a focus change
- [`64db8071`](https://github.com/xbmc/xbmc/commit/64db80713de0ab2e6bb873545232a3266ac7d2ca) [guilib] Keep the scissor when clipping text in the GLES shader
- [`20329269`](https://github.com/xbmc/xbmc/commit/20329269792a037dc04fb06ff0560dcc5afbd1d5) [guilib] Mark children drawn outside of a grouplist dirty with it
- [`e4b0a651`](https://github.com/xbmc/xbmc/commit/e4b0a651a41df3f7e4e5c107dd803e372ed6a6c9) [addons][CAddonMgr] Warn on every start about each incompatible add-on
- [`2fcea6d8`](https://github.com/xbmc/xbmc/commit/2fcea6d82ae856dcfbf7f9f90d03722e4860b162) [VideoRenderers][Dither] Dither to the output depth, up to 10 bits
- [`32f5672d`](https://github.com/xbmc/xbmc/commit/32f5672d5736e7163b51fbaf269b651bf073e79b) [VideoPlayer] Redraw when a disc menu removes part of its images
- [`cffcd438`](https://github.com/xbmc/xbmc/commit/cffcd4389ac22b76f26277f1ed901c796fa1c20b) AEStreamInfo: remove 'm_skipCount' workaround for DTS-HD
- [`7ad63da8`](https://github.com/xbmc/xbmc/commit/7ad63da897b2c803e6ab2e8b7886d7c42ba59c79) [Windows][depends] Build libxml2 at cmake time for Windows
- [`b8cd2d91`](https://github.com/xbmc/xbmc/commit/b8cd2d9116f60e6ec4c49cc807ff32b4c7aa11ca) [Windows][depends] Build libcdio at cmake time for Windows
- [`a46dcf90`](https://github.com/xbmc/xbmc/commit/a46dcf90a422347d2264767afc18410f5de6c864) [depends][target] Update ffmpeg to 9.1
- [`88273a2f`](https://github.com/xbmc/xbmc/commit/88273a2faadc024f7c5f233a9a5ae87f3e0c6dea) [guilib] FFmpegImage: use stream group entries for tile grids
- [`ef488b8a`](https://github.com/xbmc/xbmc/commit/ef488b8abefd0b689d9c0bb137818a37ea6f8f2e) [addons][CRepository] Report a repository's problems once per version
- [`b45ca2b0`](https://github.com/xbmc/xbmc/commit/b45ca2b0703721f94a157d5e369809f00a816ff4) [VideoRenderers][Dither] Follow the output depth through HDR switches
- [`54500384`](https://github.com/xbmc/xbmc/commit/545003846137e635c5d501024db2c5848ff80072) [music][CMusicDatabase] Let SetScraper clear an item's info provider
- [`682566eb`](https://github.com/xbmc/xbmc/commit/682566eb44750f3d557179b80ddc89fe86fbe324) [filesystem] Remove unused DirectoryCache methods
- [`831d0c08`](https://github.com/xbmc/xbmc/commit/831d0c08c30316670a6563689d7a535ad035c729) [PVR] Speed up CPVRCachedImages::Cleanup URL matching
- [`fe67aa38`](https://github.com/xbmc/xbmc/commit/fe67aa386891f0621574097d0ecfce2f20169511) Merge pull request #30673 from thexai/libcdio-windows
- [`b93be94c`](https://github.com/xbmc/xbmc/commit/b93be94c4f3bb2eb46fae8c5117679b4e46d1d56) Merge pull request #30635 from thexai/remove-dts-hd-workarund
- [`5e8bce1b`](https://github.com/xbmc/xbmc/commit/5e8bce1b1e7b1e9ea6afe1633edb33c68cb1fe82) Merge pull request #30661 from thexai/libxml2-windows
- [`7381d55b`](https://github.com/xbmc/xbmc/commit/7381d55b31415b5071dcc51ac9f75be58587cc21) [buildsteps] Clear the binary add-on result markers on every build
- [`094aefe7`](https://github.com/xbmc/xbmc/commit/094aefe7b5347ef449e6475faee207b70163938d) [VideoRenderers][Dither] Leave DirectX's auto depth to #30706
- [`c8757279`](https://github.com/xbmc/xbmc/commit/c87572792bbb46696ed1b7f1702f6ec144892e27) [addons][Test] Give each run of the repository log test its own versions
- [`cdb80bef`](https://github.com/xbmc/xbmc/commit/cdb80befcaf7556cef0037a1c170a6030668400e) Merge pull request #30534 from malard/addons-warn-incompatible-disabled
- [`7cb348de`](https://github.com/xbmc/xbmc/commit/7cb348debd51840dc5624a74afb5be67dff9f4a2) [Video][Scanner] Test the scanner's look-ups with a python scraper.
- [`51bbe031`](https://github.com/xbmc/xbmc/commit/51bbe03108ba2250d1a383fe37b0d6d49cee5323) [Scraper] Make Local information only a scraper with nothing to run.
- [`408d78ce`](https://github.com/xbmc/xbmc/commit/408d78ce91295a5a993a79a47ceab38d983fc528) [addons] Remove the bundled xml scrapers.
- [`7e4ad0ad`](https://github.com/xbmc/xbmc/commit/7e4ad0ad823f03fca3f3035ccae6165fe6369238) [addons] Treat an xml scraper as incompatible.
- [`d4c8564d`](https://github.com/xbmc/xbmc/commit/d4c8564d9210f8b0fa583363f020c20885c7a5a0) [Video][Music] Cope with a scraper Kodi no longer has.
- [`6f5cda43`](https://github.com/xbmc/xbmc/commit/6f5cda43cf2672c37ed36b4f9b68be1d8937112f) [Scraper] Remove the xml scraper engine.
- [`2a0ad822`](https://github.com/xbmc/xbmc/commit/2a0ad822ce16921b88ecaac439812e7a99ef7722) [Video] Remove what only xml scrapers needed.
- [`9af5b4a9`](https://github.com/xbmc/xbmc/commit/9af5b4a903258541748de4e81bf779c13528e9b4) [Music] Remove what only xml scrapers needed.
- [`646fafdc`](https://github.com/xbmc/xbmc/commit/646fafdcf23548dc12905ca0ae1ed05459bafdae) [ScraperUrl] Remove the page fetch only xml scrapers used.
- [`38181c84`](https://github.com/xbmc/xbmc/commit/38181c84fc76b5d805194748408cf242c8d4a6e5) [cmake] Remove libxslt.
- [`9a3ac9cb`](https://github.com/xbmc/xbmc/commit/9a3ac9cb908c3515d8d23ee07fd5654e4bd19062) [addons] Remove the scraper library add-on type.
- [`a64cd5df`](https://github.com/xbmc/xbmc/commit/a64cd5dfc91903eb7814d34078df790d1b52a17e) [test][CZipFile] Check a zip64 member's size from the listing
- [`fa64f439`](https://github.com/xbmc/xbmc/commit/fa64f439b3d80e7a767f90234139d8a8bb558f41) Merge pull request #30674 from sundermann/ffmpeg-9.1
- [`6cca1c1d`](https://github.com/xbmc/xbmc/commit/6cca1c1d36b543f0fa125175f9e33bb91f5be99e) Merge pull request #30696 from alephnot/pr/pvr-cachedimages-cleanup
- [`1bbdd680`](https://github.com/xbmc/xbmc/commit/1bbdd6805fe5ca35bd380e9e9d5b87dd19e77f98) Merge pull request #30694 from alephnot/pr/directorycache-dead-methods
- [`cc9f2f35`](https://github.com/xbmc/xbmc/commit/cc9f2f355ecf2278f60f0fa8141bb1f235edfe58) Merge pull request #30526 from shaneomac1337/fix-overlay-redraw-partial-removal
- [`c2bf8428`](https://github.com/xbmc/xbmc/commit/c2bf84283534eb8e91ac7a8fc4a6e44ebda51aeb) Merge pull request #30632 from 78andyp/xmlscrapers
- [`43446e2e`](https://github.com/xbmc/xbmc/commit/43446e2e0707f28071f772763e91c5627c9e54dc) [language] Split the language pack out of CLangInfo
- [`2fde8e6b`](https://github.com/xbmc/xbmc/commit/2fde8e6bcaa8dfe9c513a3cd09e5c1e78cb636bb) [language] Name the interface language alone for subtitle search
- [`c2eb4a84`](https://github.com/xbmc/xbmc/commit/c2eb4a84591abaeb88636be1f887db9838389d8e) [language][Test] Iterate the collation codes as const char*
- [`146c7d8e`](https://github.com/xbmc/xbmc/commit/146c7d8effc774c724a8b398cbc263db8fdf7616) [addons][Test] Brace the assertion on a parsed add-on
- [`cb745deb`](https://github.com/xbmc/xbmc/commit/cb745debe2aaceffe4274c2883b311381fa24455) Merge pull request #30719 from malard/test-zip64-size-from-listing
- [`f07a2bb6`](https://github.com/xbmc/xbmc/commit/f07a2bb6a90ebbd13ba9135cbd8e9145019efd8e) Merge pull request #30688 from malard/music-setscraper-clear-info-provider
- [`3ab8acc1`](https://github.com/xbmc/xbmc/commit/3ab8acc1f96fc4c3f8be0ecbd336675274711cb4) Merge pull request #30675 from malard/fix-30658-repository-log-once
- [`f2c2f795`](https://github.com/xbmc/xbmc/commit/f2c2f795d6b240cade4d64628fdbcd3084888a17) Merge pull request #30712 from malard/buildsteps-clear-addon-markers
- [`5c7c6a97`](https://github.com/xbmc/xbmc/commit/5c7c6a97b507adce2efc1331141277dddb0ed5dc) Merge pull request #30536 from malard/video-dither-up-to-output-depth
- [`e0f28d21`](https://github.com/xbmc/xbmc/commit/e0f28d21d4461b0c20c5776fe8f5ffecf849d9c9) [github] Block merging a PR labelled "Jenkins: Ignore"
- [`a14078b7`](https://github.com/xbmc/xbmc/commit/a14078b7a0d08d64aa9d861734ca9c4330bc9340) Merge pull request #30747 from malard/github-mergeable-jenkins-ignore
- [`d1c34c1e`](https://github.com/xbmc/xbmc/commit/d1c34c1e0a4ff74d8253a409775d2a3bb40846a9) [language] Format the lines the language split changed
- [`5329d2b1`](https://github.com/xbmc/xbmc/commit/5329d2b1779d378e2d2dfdd8c57635c24e3000f0) Merge pull request #30691 from malard/language-authority-and-loader
- [`019c460a`](https://github.com/xbmc/xbmc/commit/019c460a5e5cc2cceaefc55018b35936e9e8549c) Merge pull request #30400 from neo1973/fix-dirtyregions-stale-layout
- [`c055ab2d`](https://github.com/xbmc/xbmc/commit/c055ab2d9b18c27f8bf47ac7f9072e7ef39ecc6e) Merge pull request #30407 from neo1973/fix-gles-font-scissor
- [`6ac03eea`](https://github.com/xbmc/xbmc/commit/6ac03eea98548d41425b8a625e98678606d2d986) Merge pull request #30439 from neo1973/fix-dirtyregions-grouplist-children

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/150cb6f5...6ac03eea)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261123-6ac03eea-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261121-150cb6f5

**Homebrew Version:** `23.26.325`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-21 10:30:20 PST`

**Commits:** 73

### All Commits

- [`57eb916a`](https://github.com/xbmc/xbmc/commit/57eb916a8aed48be3f4807777008de668dfe168e) RetroPlayer: upload RGB555 frames with a valid GL format
- [`784fae9d`](https://github.com/xbmc/xbmc/commit/784fae9d38c927a7466175c932badeec3888644f) [test] Skip platform-inapplicable tests instead of disabling them
- [`38476415`](https://github.com/xbmc/xbmc/commit/38476415970dc58b40d26f3540bffc9ceb3a73bb) [Video] Prefer a video's own art to its folder's, in any listing order.
- [`ad310a77`](https://github.com/xbmc/xbmc/commit/ad310a77031f30445ef52166251ea35d4d4e3699) [Video][Scanner] Match season art by its whole name, as it's looked up.
- [`274b5cad`](https://github.com/xbmc/xbmc/commit/274b5cada9b636dc8f144c2d9bc47413d141a154) [Video][Scanner] Look up a version's art by the types versions have.
- [`68de878d`](https://github.com/xbmc/xbmc/commit/68de878dd98dd2357e3e1cd41878a0c81492b5c2) [application] Drop setting callbacks nothing handles
- [`fa2d0ce7`](https://github.com/xbmc/xbmc/commit/fa2d0ce76f08063e5f674c06f916e9a1e77d5f2c) [depends] Remove the target setuptools
- [`c81546e0`](https://github.com/xbmc/xbmc/commit/c81546e08f56d0fa583fb0556d1f640595955b84) [depends][python3] Do not install pip's installer and the Tk tools
- [`dbe7186b`](https://github.com/xbmc/xbmc/commit/dbe7186bb66af87e65d1c1daf0600936da1b42ca) [GUIInfo][Bluray] Give a disc's file, not its playlist, as the filename.
- [`09880b7e`](https://github.com/xbmc/xbmc/commit/09880b7e806ed825b62ae3405a2d6d0c285f43fa) [VideoPlayer][RDS] Hold the RDS language as a CLanguageTag
- [`35aa3523`](https://github.com/xbmc/xbmc/commit/35aa3523953e70d50bc34e73dce0e0a3a8415052) [Video][CStreamDetails] Hold stream and original languages as CLanguageTag
- [`86622ae8`](https://github.com/xbmc/xbmc/commit/86622ae8a7eb8cb9c7b7205488be28c3dee622ab) [JSON-RPC][schema] Write the service description in JSON Schema 2020-12
- [`ae73d07d`](https://github.com/xbmc/xbmc/commit/ae73d07d53d01c3a99a3542808099140dbf3582a) [AdvancedSettings] Add mintempo to allow tempo playback below 0.8x
- [`04d5bbfc`](https://github.com/xbmc/xbmc/commit/04d5bbfcd1408052c451909aac71763a7c54a26e) [RetroPlayer] Hide Save / Load for games that can't save their state
- [`3d6b9091`](https://github.com/xbmc/xbmc/commit/3d6b9091ee20c4815c0263f35a92a1c470295492) [GBM][GL] Composite the GUI as HLG over HLG video
- [`c28d53a1`](https://github.com/xbmc/xbmc/commit/c28d53a135f5b19b09659df8747fb8c438455ef4) [VideoPlayer] Don't drop a multi-source input while a stop aborts it
- [`999cc3e0`](https://github.com/xbmc/xbmc/commit/999cc3e0d31b7b33e1a8977b2b44126c27f81ff0) [Video] Look up a refreshed movie with the current smart playlist path
- [`8ea87c40`](https://github.com/xbmc/xbmc/commit/8ea87c40ba893c2fc644dcc28cb0b6d4bc4611ac) [guilib] Stop a video control redrawing the screen when nothing plays
- [`a48ad6f1`](https://github.com/xbmc/xbmc/commit/a48ad6f140bfa714eb5b8a009de048e49a41d69b) [UPnP][CUPnPPlayerController] Send, wait for and check a renderer action in one call
- [`e2317d3d`](https://github.com/xbmc/xbmc/commit/e2317d3debad09500c379924013e7591b13dcd39) [Video][CStreamDetails] Format the audio candidate, drop its parsing comment
- [`2c33ef5d`](https://github.com/xbmc/xbmc/commit/2c33ef5da62b5990414bc092c4a5ea415480556f) [JSON-RPC][schema] Drop the draft-03 "any" type from three schemas
- [`0d207b70`](https://github.com/xbmc/xbmc/commit/0d207b70f61d8d1404415ab5badbc01a811bb0a2) [JSON-RPC][CJSONServiceDescription] Print a notification's types with it
- [`cc5a8c2e`](https://github.com/xbmc/xbmc/commit/cc5a8c2ee81f53998ce5c284174ca8d6cc486642) [GUIInfoManager] Say what RDS.AudioLanguage shows for a reserved index
- [`962bcf13`](https://github.com/xbmc/xbmc/commit/962bcf13d992f12e7aba3e0625c8e1bb43934cc9) [github] Sync addon metadata translations: Update Python and actions
- [`5c0fc6cd`](https://github.com/xbmc/xbmc/commit/5c0fc6cdf5c157a6378cdfbb24c5cfba7eec7f7b) [depends][native] Bump autoconf-archive to 2026.11.11
- [`b4d9f7f6`](https://github.com/xbmc/xbmc/commit/b4d9f7f6b37832f04910a2e8c7e484baf29a8754) [depends] Bump libffi to 3.8.1
- [`dc132c17`](https://github.com/xbmc/xbmc/commit/dc132c177abaabc3a75ae5932247645358fd5c9c) [depends][native] Bump pkgconf to 3.0.11
- [`d9943625`](https://github.com/xbmc/xbmc/commit/d9943625bf72a2d2816bb04a0db80a309f785223) [depends] Bump dav1d to 1.5.5
- [`101c9fae`](https://github.com/xbmc/xbmc/commit/101c9faef6efc8f3c68062af231ec94e3c132671) [depends] Bump fontconfig to 2.18.4
- [`40474e73`](https://github.com/xbmc/xbmc/commit/40474e730fc59322951efac4bcdee49c28afc2ef) [depends] Bump sqlite3 to 3.54.1
- [`9ce1ce49`](https://github.com/xbmc/xbmc/commit/9ce1ce49c73c23db5ab43810075a3a666ddac52d) [depends] Bump harfbuzz to 15.1.0
- [`51b86bb7`](https://github.com/xbmc/xbmc/commit/51b86bb7df5694c89811617802339f760677df7c) [JSON-RPC][schema] Return an empty schema from JSONRPC.NotifyAll
- [`c2f36d1a`](https://github.com/xbmc/xbmc/commit/c2f36d1a6d4766d5f917d2975d04bf7c79098706) Update translation files
- [`5d198b5c`](https://github.com/xbmc/xbmc/commit/5d198b5c166d221433204143daf26ef2e28a17bb) [Video][Scanner] Take a movie set's art as the artwork level allows.
- [`326f1b4b`](https://github.com/xbmc/xbmc/commit/326f1b4b3f6e123f85ae45dbd7a4cbbbf8846b09) Merge pull request #30659 from weblate/weblate-kodi-add-ons-skins-skin-estuary
- [`809db0da`](https://github.com/xbmc/xbmc/commit/809db0daf90386fdb3f02f623a47a7e87f31788c) [pictures] Show Ultra HDR photos in HDR
- [`4feb5b87`](https://github.com/xbmc/xbmc/commit/4feb5b87bfc3f395aa1b40b49c166108c0f3d354) Merge pull request #30625 from ksooo/fix-sync-workflow-python
- [`5f0a3735`](https://github.com/xbmc/xbmc/commit/5f0a3735325352a748a24a78712e9a3eb9452c2a) [depends] Bump gettext to 1.0
- [`9634ff5c`](https://github.com/xbmc/xbmc/commit/9634ff5c5489996c1eef1a8c235ad2c5413cb13e) [depends] Bump libnfs to 8.0.1
- [`f3875827`](https://github.com/xbmc/xbmc/commit/f387582768556d3a85d589601331a24c740e247a) [depends] Bump eudev to 3.3.0
- [`28939676`](https://github.com/xbmc/xbmc/commit/289396767e5f803de813ac8576b4b82ba74aef71) [depends] Bump libevdev to 1.14.0
- [`42307f5f`](https://github.com/xbmc/xbmc/commit/42307f5fe3dc5eb19390a91dba9bba376b22f2f1) [depends] Bump mtdev to 1.1.7
- [`e3921e86`](https://github.com/xbmc/xbmc/commit/e3921e86349f12060c93edc85c9653ccc7162a0b) [depends] Bump libuuid (e2fsprogs) to 1.47.4
- [`3ccb27ec`](https://github.com/xbmc/xbmc/commit/3ccb27eca014c9482b2ec9aeddae467b02007544) [depends] Bump utfcpp to 5.0.0
- [`436eaabe`](https://github.com/xbmc/xbmc/commit/436eaabe0a5783cf19effbc10336b81f691f43a8) Merge pull request #30599 from clementperon/upstream/depends-python-cleanup
- [`a3207281`](https://github.com/xbmc/xbmc/commit/a32072814a8e6487179a07f9fa0dc0d69ab4939d) wasm: play audio through a plain JS AudioWorklet
- [`3d443d53`](https://github.com/xbmc/xbmc/commit/3d443d5353e3a836f58f0a62b640c680292ae760) [Video][Scanner] Carry on past a failed search without asking.
- [`de50755d`](https://github.com/xbmc/xbmc/commit/de50755d5fd347011f6816d3c5d72c5cdbd83f61) Merge pull request #30568 from 78andyp/split-localart
- [`8acc8788`](https://github.com/xbmc/xbmc/commit/8acc8788787fe1a7f23fc6063bff7633a48c9dc6) Merge pull request #30417 from sunlollyking/retroplayer-gl-rgb555
- [`c7027412`](https://github.com/xbmc/xbmc/commit/c702741275d2decf42c33ca6e180cec1587668f1) Merge pull request #30432 from sunlollyking/osd-hide-save-load
- [`cd954324`](https://github.com/xbmc/xbmc/commit/cd954324440edec715560b4b4a59ce219813f39f) Merge pull request #29807 from sunlollyking/slideshow-hdr-pictures
- [`37865525`](https://github.com/xbmc/xbmc/commit/37865525e4cd3088be327a335d323a3ba88cc5e0) Merge pull request #30419 from sunlollyking/videocontrol-idle-redraw
- [`0c7ace11`](https://github.com/xbmc/xbmc/commit/0c7ace1153d64a7734e7bc79c8076e2bed2432b5) Merge pull request #30487 from sunlollyking/gl-gui-composite-hlg
- [`fe2f253a`](https://github.com/xbmc/xbmc/commit/fe2f253a49c8d947f6514728fc969cc903e443d6) Merge pull request #30645 from olympia/video-info-targeted-refresh-playlist-path-db
- [`8673a33b`](https://github.com/xbmc/xbmc/commit/8673a33bf790fa5a79b8d9492f479d823dc5c065) Merge pull request #30639 from kel-mo/multisource-abort-erase
- [`d32d97cc`](https://github.com/xbmc/xbmc/commit/d32d97ccf4fe0607ef9adb3f2e3df98a7f6c8ff6) Merge pull request #30554 from clementperon/upstream/14-js-audio-worklet
- [`8e87394f`](https://github.com/xbmc/xbmc/commit/8e87394f50d172f9e13222bbc749d0cecc540710) [GUIMediaWindow] Move the filter path to a changed library filter node
- [`1368dac5`](https://github.com/xbmc/xbmc/commit/1368dac5ff5224abe69258fd8935fd480fd25267) [ActiveAE] Fall back to the null sink when no audio device opens
- [`cc7cece9`](https://github.com/xbmc/xbmc/commit/cc7cece9d4ac54fccf435e436113eea05962a30f) [AudioEngine][CAESinkNULL] Pace a pass-through stream on its packed frames
- [`f2c120aa`](https://github.com/xbmc/xbmc/commit/f2c120aabb84c49c3760a7d01d8dc3432b0e9043) [pictures][CGUIWindowPictures] Hide every folder.jpg, not every other one
- [`a922b253`](https://github.com/xbmc/xbmc/commit/a922b25310a83bedfc297d909a43b570c4db0e79) Merge pull request #30655 from sundermann/depends-bump-major
- [`c5b03af6`](https://github.com/xbmc/xbmc/commit/c5b03af6ffdf587207b904be078ebbbc825d6f1f) Merge pull request #30672 from olympia/fix-library-filter-node-filter-path
- [`381e4809`](https://github.com/xbmc/xbmc/commit/381e480924404881a4e7f4d8930a11c3e3e0d9e4) Merge pull request #30560 from malard/upnp-controller-one-call-per-action
- [`1813adc4`](https://github.com/xbmc/xbmc/commit/1813adc4efa563c66bbea477bbde9e6f8281f371) Merge pull request #30606 from malard/rds-language-tag
- [`4e9cb533`](https://github.com/xbmc/xbmc/commit/4e9cb533a16a78a058d4e6e726eb64c31a3236b0) Merge pull request #30608 from malard/stream-language-tag
- [`d246ebb3`](https://github.com/xbmc/xbmc/commit/d246ebb31a8e350d6f000878ad049ad4844375bc) Merge pull request #30607 from malard/jsonrpc-schema-2020-12-form
- [`88610ff7`](https://github.com/xbmc/xbmc/commit/88610ff70f66a7733fb1ecb4589d85b3e34c1398) Merge pull request #30538 from malard/fix-audio-engine-no-device-stalls-player
- [`e923c159`](https://github.com/xbmc/xbmc/commit/e923c159b07ae56a021d5d1649d7ca9527b541e0) Merge pull request #30535 from malard/tests-disabled-tests-review
- [`12847e09`](https://github.com/xbmc/xbmc/commit/12847e096b690d44b91dd734a73545846dbaffb3) Merge pull request #30562 from malard/application-drop-unhandled-setting-callbacks
- [`6341963f`](https://github.com/xbmc/xbmc/commit/6341963f5b7462e2496b11b3a980958b78496c0f) Merge pull request #30610 from malard/fix-18709-added-ability-override-mintempo
- [`77377215`](https://github.com/xbmc/xbmc/commit/773772157e6156f54458cdbb3e41a57a8ef3e6ea) Merge pull request #30571 from malard/fix-pictures-stray-folder-jpg
- [`12ce730a`](https://github.com/xbmc/xbmc/commit/12ce730aba39b1c80c975de5c048c787e8cfc588) Merge pull request #30663 from 78andyp/split-failedsearch
- [`150cb6f5`](https://github.com/xbmc/xbmc/commit/150cb6f54a533e3caac24b4d33085629241065fb) Merge pull request #30598 from 78andyp/filename

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/1bf15bbe...150cb6f5)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261121-150cb6f5-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261119-1bf15bbe

**Homebrew Version:** `23.26.323`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-19 11:47:36 PST`

**Commits:** 86

### All Commits

- [`994b0723`](https://github.com/xbmc/xbmc/commit/994b07236d6ec5d10cae8887a72a05abe3661209) [RetroPlayer] Show games with a video filter in HDR
- [`cf38585d`](https://github.com/xbmc/xbmc/commit/cf38585d976ed31c284b9463a376f3245394ddce) RetroPlayer: don't fail an EGL restore over an idle thread's default API
- [`863f0e1d`](https://github.com/xbmc/xbmc/commit/863f0e1d868368e22e464ce25e9e26bd48f9d048) [RetroPlayer] Don't open the game OSD when the mouse moves
- [`63519da9`](https://github.com/xbmc/xbmc/commit/63519da9de2c2138c8c831ae33997edbed351810) [RetroPlayer] Don't wait for the game OSD to close when pausing
- [`8244e4f7`](https://github.com/xbmc/xbmc/commit/8244e4f7de84b6f114d5201e215d31a0f42267d7) [python] Abort a Monitor made after its script was told to stop
- [`6403074f`](https://github.com/xbmc/xbmc/commit/6403074f3f69ad43d3c7e3771d7ab401e11eca8d) [test] Isolate stacked thumbnail test fixtures
- [`e837ee33`](https://github.com/xbmc/xbmc/commit/e837ee3313a948b538f60e888b21a54c65266fe5) [test] Isolate M2TS parser test directories
- [`c237f741`](https://github.com/xbmc/xbmc/commit/c237f741ab9c4b39659626e8ff2df8df7e6d1160) [GLES] Sample HDR GUI LUTs at texel centers
- [`c73452ec`](https://github.com/xbmc/xbmc/commit/c73452ecd9681289c576e69a8b8b4c56c246222e) [NfoFile] Parse only the movie sought of an nfo holding several.
- [`84a29b65`](https://github.com/xbmc/xbmc/commit/84a29b65aed2d3c18974c6afb23ddffcb2467633) [NfoFile] Read no nfo without a scraper to read it for.
- [`aa5aecdb`](https://github.com/xbmc/xbmc/commit/aa5aecdb9486f1ca060fd8e5578c38d305edaa0b) [depends][native] Bump automake to 1.20
- [`d1c3a815`](https://github.com/xbmc/xbmc/commit/d1c3a8150e1380b0a2693de54108f77041c7ed89) [depends][native] Bump Rust toolchain to 1.100.0
- [`54edc6ee`](https://github.com/xbmc/xbmc/commit/54edc6eed9a8b9c3cc72c7d04811dda88394083b) [depends][native] Bump cargo-c to 0.10.26
- [`cfc8deee`](https://github.com/xbmc/xbmc/commit/cfc8deeec14cf87ed2b41cbf556a9e692cfdac37) [depends] Bump apache-ant to 1.10.18
- [`c151da36`](https://github.com/xbmc/xbmc/commit/c151da361dd18d9f87ad10ebaaa67584a9969872) [depends] Bump brotli to 1.2.1
- [`8cd0d20c`](https://github.com/xbmc/xbmc/commit/8cd0d20cd6dc63c64f08e553e54e7481ce498878) [depends] Bump libcec to 8.1.7
- [`bb50199c`](https://github.com/xbmc/xbmc/commit/bb50199c81ecac7e4dc8965deec7cdb8c3b2aff8) [depends] Bump curl to 8.23.0
- [`e277162c`](https://github.com/xbmc/xbmc/commit/e277162c1a4d5312ceedc507ed7ecf6c335e8a5c) [depends] Bump dav1d to 1.5.4
- [`8bce333a`](https://github.com/xbmc/xbmc/commit/8bce333ad7ebba646a338ad5a0d6e1abe1c6113f) [depends] Bump exiv2 to 0.28.9
- [`0fcb1ac2`](https://github.com/xbmc/xbmc/commit/0fcb1ac254113d20dfe5353bf57012e92d7b48c4) [depends] Bump fmt to 12.2.1
- [`7c82e63d`](https://github.com/xbmc/xbmc/commit/7c82e63d454d53177563cab8bf3b27cec4305b04) [depends] Bump fontconfig to 2.18.3
- [`9cc7bae6`](https://github.com/xbmc/xbmc/commit/9cc7bae6a8c239fc77337874b8f4706e5e93ad14) [depends] Bump freetype to 2.15.0
- [`3c3702a8`](https://github.com/xbmc/xbmc/commit/3c3702a820e296e074fc08cf6a6101459713872a) [depends] Bump fribidi to 1.0.18
- [`7d142934`](https://github.com/xbmc/xbmc/commit/7d142934bde67ce057294f05543a59bbd631065b) [depends] Bump gtest to 1.18.0
- [`66ef83ca`](https://github.com/xbmc/xbmc/commit/66ef83cac1019d48ad3552e741f736eeaec1863b) [depends] Bump lcms2 to 2.20
- [`5d46b069`](https://github.com/xbmc/xbmc/commit/5d46b0690450b013fbb560883669cef85562ab40) [depends] Bump libaacs to 0.12.0
- [`55b130c8`](https://github.com/xbmc/xbmc/commit/55b130c8fc9e9d5de565b7ec20d96fceea406149) [depends] Bump libbluray to 1.5.1
- [`2bba472e`](https://github.com/xbmc/xbmc/commit/2bba472e50695ccb4a16715fc5f52681fd82cf58) [depends] Bump libcdio to 2.4.0
- [`4992120f`](https://github.com/xbmc/xbmc/commit/4992120f910e59456cf442aac85bf8205cca625d) [depends] Bump libdovi to 3.4.0
- [`a040f8d5`](https://github.com/xbmc/xbmc/commit/a040f8d5a8ed77c4fbb94c4b23c5d81ca4090277) [depends] Bump libdvdcss to 1.6.0
- [`faa4f616`](https://github.com/xbmc/xbmc/commit/faa4f6160a61cb1d64b7cb1eecc9a38805cec1ea) [depends] Bump libgcrypt to 1.12.4
- [`be4680a4`](https://github.com/xbmc/xbmc/commit/be4680a49d80c370d77d9e41f3574b4bbc3933ad) [depends] Bump libgpg-error to 1.61
- [`9113096e`](https://github.com/xbmc/xbmc/commit/9113096e9296edbe78370f0f742dcb25d612bb66) [depends] Bump libiconv to 1.19.1
- [`ccc463f1`](https://github.com/xbmc/xbmc/commit/ccc463f130b8d230a2bc1740c7f4e9cbe118b8a1) [depends] Bump libplist to 2.8.1
- [`706a66b3`](https://github.com/xbmc/xbmc/commit/706a66b3d129bc6639d7fc203ff7735db2fb58ee) [depends] Bump libva to 2.24.1
- [`d3b974cf`](https://github.com/xbmc/xbmc/commit/d3b974cf1a6d6749a95c9acb4336fc0c6527fe33) [depends] Bump libxkbcommon to 1.13.2
- [`1b95c1c6`](https://github.com/xbmc/xbmc/commit/1b95c1c696589771526133ecc5539dfbbba00969) [depends] Bump libxml2 to 2.15.4
- [`4a58cc5e`](https://github.com/xbmc/xbmc/commit/4a58cc5e2df1717e5245f5b429d9b7a089837062) [depends] Bump libzip to 1.12.1
- [`74ae56cf`](https://github.com/xbmc/xbmc/commit/74ae56cf486b7834059bdcff3b2ca92ce5c50046) [depends] Bump mariadb-connector-c to 3.3.21
- [`a8069840`](https://github.com/xbmc/xbmc/commit/a806984057e5398647f17d74c49621f2a7ae4737) [depends] Bump nghttp2 to 1.71.0
- [`41c9b98e`](https://github.com/xbmc/xbmc/commit/41c9b98e3f84a5ae48ecb3f7dfad66a2be1579db) [depends] Bump samba to 4.25.1
- [`89898d28`](https://github.com/xbmc/xbmc/commit/89898d28c34c9ca3e88e74c6656c18ab00a40aa6) [depends] Bump utfcpp to 4.2.1
- [`0ee67076`](https://github.com/xbmc/xbmc/commit/0ee670767e52cf5bc92d8f6cf70dd19abc875986) [Video] Read a set.nfo as it is, not as an album scraper's nfo.
- [`36562136`](https://github.com/xbmc/xbmc/commit/3656213624f00ca363a1e4659dabd48e650e3ad4) [depends][ffmpeg] Write the last pixel of odd width yuv2rgb rows
- [`f6f82f3d`](https://github.com/xbmc/xbmc/commit/f6f82f3d9b07e757596536d8f48682c6876f7c1d) [network] WebServer: match the URI log callback signature
- [`221a2c23`](https://github.com/xbmc/xbmc/commit/221a2c231877334bf20762f73d4bea85a80784e5) [wasm] Offer the web server on Samsung TVs only
- [`b05c1df5`](https://github.com/xbmc/xbmc/commit/b05c1df55a77724b44e5f5ae4c9deb5953a21712) [webOS] Stop rendering the GUI while minimized
- [`de718e34`](https://github.com/xbmc/xbmc/commit/de718e34cd608d3670866dd3feb1633cf8003a67) [python] Abort a Monitor made after Kodi began to quit
- [`d8ed223e`](https://github.com/xbmc/xbmc/commit/d8ed223e12c1eda3a7c68b5552aa839d61e48806) [interfaces] Keep a thread for each run of a reusable plugin at once.
- [`8d905761`](https://github.com/xbmc/xbmc/commit/8d905761fc3c91e4590d3f796919cb5fd6f5a21f) [Video][Scanner] Add a video in one transaction.
- [`7297b225`](https://github.com/xbmc/xbmc/commit/7297b225a0f3fd4f458371b50690305a36c21345) [CDateTime] Convert dates of any year on POSIX where time_t is 32 bits
- [`f6d13c1e`](https://github.com/xbmc/xbmc/commit/f6d13c1e686421a495397dea9056e2b956bcede4) [AudioEngine] ActiveAE: Do not raise the limit for audible samples at stream start
- [`d46135ca`](https://github.com/xbmc/xbmc/commit/d46135ca506b759886285d897f4e05c5bd1b28d7) Merge pull request #30510 from 78andyp/split-transaction
- [`32076bbe`](https://github.com/xbmc/xbmc/commit/32076bbed6ca0d5fb3543e0d3fd75eb9c42efcf8) [Windows] Recover when the device is lost while re-creating the swap chain
- [`e2f167b2`](https://github.com/xbmc/xbmc/commit/e2f167b21b930c530f448e2d9ba0f2a18695b6d1) windowing/gbm: add a colour range setting and signal it via Broadcast RGB
- [`b85a5a8a`](https://github.com/xbmc/xbmc/commit/b85a5a8a63f4c814a45a8c1cb7ec0a9fbe3d413b) [Estuary] ListLabelVar fix for versions (#30618)
- [`27758a42`](https://github.com/xbmc/xbmc/commit/27758a42d181894c58f893b75123ae2906a150eb) [docs] Fix dead fmt library links in code guidelines
- [`85bc29dc`](https://github.com/xbmc/xbmc/commit/85bc29dc374431e5215d5e5ed947869a34c41f76) Merge pull request #30507 from 78andyp/split-pluginthreads
- [`5e4b100a`](https://github.com/xbmc/xbmc/commit/5e4b100adf5d872de82e19a0f22776764d37f0e4) [Scraper] Tell a python search that fails from one finding nothing.
- [`d949b07c`](https://github.com/xbmc/xbmc/commit/d949b07c033362f342c4bb50860859c73a90c54b) Merge pull request #30479 from garbear/gles-hdr-lut-texel-centers
- [`c6ce9a51`](https://github.com/xbmc/xbmc/commit/c6ce9a51c03ea1d17128a0e29bf28d7d7e6a1fbe) Merge pull request #30178 from sunlollyking/hdr-games-master
- [`70f3d4a4`](https://github.com/xbmc/xbmc/commit/70f3d4a421b1db0a3f40d5db5bfefaf74399eda0) [interfaces] Keep the runs of a plugin made for one purpose to one thread.
- [`6de8da2f`](https://github.com/xbmc/xbmc/commit/6de8da2f461dfd4165eb1d03ee818f1632cd52f8) [interfaces] Stop waiting for an add-on's run once its caller stops.
- [`c1d7d3c0`](https://github.com/xbmc/xbmc/commit/c1d7d3c0987ed2bcee29dbd46c523715b3414177) [interfaces] Read an invoker's state and a kept thread's reuse safely.
- [`200ecae1`](https://github.com/xbmc/xbmc/commit/200ecae1e7d47b0eeb1892c6f6ef38329e92c601) [interfaces] Keep track of each run of a script by its path.
- [`460c2d02`](https://github.com/xbmc/xbmc/commit/460c2d027a5794e2079c965447a9567f8e3a57c1) [interfaces] Let other scripts' kept threads go for a run with its own invoker.
- [`dd1720c8`](https://github.com/xbmc/xbmc/commit/dd1720c891371502dfdda454a016dc7585001268) Merge pull request #30406 from kel-mo/retroplayer-osd-post
- [`84cee51f`](https://github.com/xbmc/xbmc/commit/84cee51f21ec1c62b62d4b0ec846a9bc55d311c4) Merge pull request #30099 from smp79/broadcast-rgb
- [`fef2ccfc`](https://github.com/xbmc/xbmc/commit/fef2ccfc3fac5dd18ff05a9ebf1fd3669a2940a8) Merge pull request #30438 from sunlollyking/game-mouse-move-no-osd
- [`9c4518cb`](https://github.com/xbmc/xbmc/commit/9c4518cb46c097bfa6a174ec1451b0a4f154b589) Merge pull request #30473 from garbear/fix-test-temp-isolation
- [`e413caf1`](https://github.com/xbmc/xbmc/commit/e413caf14d4b2b72e322be943a97c57bc686a478) Merge pull request #30602 from 78andyp/dx-swapchain-device-lost
- [`12124edf`](https://github.com/xbmc/xbmc/commit/12124edfd1f35d3bc42f99cb4e8c5393891e99de) Merge pull request #30418 from sunlollyking/retroplayer-egl-restore
- [`e074d2f2`](https://github.com/xbmc/xbmc/commit/e074d2f296e699f2265b2519499a99dc48a299f9) Merge pull request #30447 from kel-mo/monitor-abort-late
- [`0dccc3a2`](https://github.com/xbmc/xbmc/commit/0dccc3a241bf06e29dce39285183b8a074e1a4c4) Merge pull request #30509 from 78andyp/split-heldnotifications
- [`13872930`](https://github.com/xbmc/xbmc/commit/138729304d5c54c6666d846d25c42b2676eb1d9d) [NfoFile] Read an mkv's url tag and override nfo as text, not a path.
- [`a87cb03f`](https://github.com/xbmc/xbmc/commit/a87cb03fdc904e4a431c4bbe956f5144f58c0a7f) [Video] Load a video file's embedded art with an nfo beside it.
- [`6b6c5855`](https://github.com/xbmc/xbmc/commit/6b6c585543bdd099057f814d1b0768ecbc0a31f8) [Video] Read an m4v's tags as an mp4's.
- [`114d0f2d`](https://github.com/xbmc/xbmc/commit/114d0f2df28e16281c95f5e9e6e9d4926ddcbea8) Merge pull request #30425 from popcornmix/ffmpeg-yuv2rgb-odd-width
- [`0c00cca1`](https://github.com/xbmc/xbmc/commit/0c00cca1f6aad03bd866d93fc1e730836c27b0e9) Merge pull request #30505 from sundermann/depends-bump-minor
- [`31d6a317`](https://github.com/xbmc/xbmc/commit/31d6a317135ac72c5b7222a75410a288f31fdb93) Merge pull request #30604 from malard/fix-posix-datetime-32bit-time-t
- [`5463c985`](https://github.com/xbmc/xbmc/commit/5463c985be049d8720d8e9385f3288face5c1349) Merge pull request #30605 from ksooo/activeae-start-audible-limit
- [`f8cc0e41`](https://github.com/xbmc/xbmc/commit/f8cc0e412e0c902504a4a1a100930a1975b5ec37) Merge pull request #30582 from Redgrave961/webos-minimized-render
- [`81579532`](https://github.com/xbmc/xbmc/commit/81579532d63cf602ea3fa4887ac5f1345d6378ee) Merge pull request #30624 from farisbasha/docs-fmt-dev-links
- [`b856bf52`](https://github.com/xbmc/xbmc/commit/b856bf52ccce3577f3bb5a92dc2b67abe7fbee93) Merge pull request #30572 from clementperon/upstream/wasm-webserver
- [`4c1fd28e`](https://github.com/xbmc/xbmc/commit/4c1fd28e1f258fd5e5abc52d33f73751b5ebf1cb) Merge pull request #30508 from 78andyp/split-affinity
- [`1bf15bbe`](https://github.com/xbmc/xbmc/commit/1bf15bbebeac1851d380eb0febd65306ef887836) Merge pull request #30514 from 78andyp/split-nfofile

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/89a14ef2...1bf15bbe)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261119-1bf15bbe-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261116-89a14ef2

**Homebrew Version:** `23.26.320`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-17 12:17:35 PST`

**Commits:** 75

### All Commits

- [`7dd11459`](https://github.com/xbmc/xbmc/commit/7dd114596f1b88a413ccb7ee10038d559dfedf9f) Add CApplicationMessenger::SendMsgAbortable()
- [`d027212c`](https://github.com/xbmc/xbmc/commit/d027212c694072bb2e88b74228e9392626fa9fa7) Don't deadlock when playback is stopped during the refresh rate switch
- [`03c9ff17`](https://github.com/xbmc/xbmc/commit/03c9ff170342923f6ca841d132ebcc2497456804) FFmpegImage: Convert pictures with an ICC profile to sRGB
- [`ef0db628`](https://github.com/xbmc/xbmc/commit/ef0db628bd390459884beb06bdd7799491326eb3) FFmpegImage: Keep the ICC profile of tile grids
- [`22a619c7`](https://github.com/xbmc/xbmc/commit/22a619c70764fccd9b0505f16690279af6803f13) VideoPlayer: keep stream picks in Blu-ray navigation mode
- [`2ecd4a07`](https://github.com/xbmc/xbmc/commit/2ecd4a0763f46181f25db94e61ddbc3186fcc1c8) AEPackIEC61937: drop a DTS-HD frame that does not fit its burst instead of crashing
- [`d85dfe79`](https://github.com/xbmc/xbmc/commit/d85dfe79a17f2da5549eef4b0e92b8335e95187f) [python] Tell scripts run by path that they should stop
- [`d827d72a`](https://github.com/xbmc/xbmc/commit/d827d72a98972d40bcb6b18987e7444fba653324) [Windows][Renderer] Keep the HDR state when the renderer is replaced
- [`4d75f092`](https://github.com/xbmc/xbmc/commit/4d75f092fc6eefe98a22b7d08d4ebb88ea51af0c) [NFS] Give each context its own lock and lifetime
- [`8d3c5d8b`](https://github.com/xbmc/xbmc/commit/8d3c5d8b708e5171a27ac1999275f525d675496c) [NFS] Give each context its own NFSv4 client name
- [`4f920c52`](https://github.com/xbmc/xbmc/commit/4f920c5229c810a20d624a855436885318a3dc60) [NFS] Count context users and keep maintenance off the UI thread
- [`3cb46c39`](https://github.com/xbmc/xbmc/commit/3cb46c39ce5d235ec89800f82d281d4cdd29d5d4) [NFS] Allow several contexts per export
- [`aae16510`](https://github.com/xbmc/xbmc/commit/aae16510621fe32cb1cd0d5fa4cbcd12a169fe8c) [NFS] Check the result of nfs_rmdir(), not errno
- [`16c4bd17`](https://github.com/xbmc/xbmc/commit/16c4bd1716a8bbdb3b6b2762563fb8b7b758ab0d) [NFS] Recognise an NFSv4 client the server has dropped
- [`038dbc3c`](https://github.com/xbmc/xbmc/commit/038dbc3ce246ae2321f3191d63fc422b2e918bde) [AdvancedSettings] Apply default metadata sources without <videoscanner>
- [`ea8e5c66`](https://github.com/xbmc/xbmc/commit/ea8e5c665f530074cb31772a74df2abf64b20c84) [UDF] Mount an image without holding up the mounts of others.
- [`be625eae`](https://github.com/xbmc/xbmc/commit/be625eae5d10dd7c75c7478e000b6513747f6358) [Bluray] Read a disc's streams once for each clip.
- [`2eaf3242`](https://github.com/xbmc/xbmc/commit/2eaf324267f60ff8a3ed4635807e196c0ac59672) [Video][Database] Open one progress dialog to remove a source's content.
- [`a6ddd8ac`](https://github.com/xbmc/xbmc/commit/a6ddd8ac148df62b8adbc2be544ab2e439d477d4) [FFmpeg] Check a log message's level before taking the log lock.
- [`fa763b8d`](https://github.com/xbmc/xbmc/commit/fa763b8dececfb3821c3e848d32caedf80bff871) [Video] Read the library queue's jobs under its lock.
- [`cf74b11f`](https://github.com/xbmc/xbmc/commit/cf74b11ff262d7d055fca312994f19076dde8243) [interfaces][Video] Announce an added video with one copy.
- [`61044508`](https://github.com/xbmc/xbmc/commit/6104450850422d0db70c848c0382c9c9c5d62f40) [VideoInfoScanner] Use a movie's identifier in its folder name again
- [`04c51cbc`](https://github.com/xbmc/xbmc/commit/04c51cbc2d28ed5e86b9b7a2b07fc8c8db435606) Don't spin a core when paused near the end of a file
- [`7fd703d9`](https://github.com/xbmc/xbmc/commit/7fd703d90130864a79c5a758518fc67d13187766) [linux] Threads: set thread names on Android, truncate long names
- [`931bbaf4`](https://github.com/xbmc/xbmc/commit/931bbaf48befd73bfbd544a428b6b1e56873e340) [VideoPlayer] Repaint the GUI when hidden text subtitles leave the screen
- [`86adcaba`](https://github.com/xbmc/xbmc/commit/86adcaba3f8ea23bdcf6f62e36525fdcae0b51d2) [Video] Find no more episodes in a date or codec after an episode.
- [`3e607207`](https://github.com/xbmc/xbmc/commit/3e607207de2997f5368c0504a5395cd668548659) [Video][Database] Look no further up than the first folder with content.
- [`3814d767`](https://github.com/xbmc/xbmc/commit/3814d76772f45d71b904840956ae3981ad596168) [Video][Scanner] Probe a file once and find subtitles in its listing.
- [`7351958e`](https://github.com/xbmc/xbmc/commit/7351958ec0c500ec3fdafecd6e70a5130c3ff43c) [VideoPlayer] Let a probe of a file's streams say how to open it.
- [`6defead1`](https://github.com/xbmc/xbmc/commit/6defead1719cd1368e249c647b80df123aafcc9b) [FileItemList] Stack a volume once, and either kind without the other.
- [`272691a7`](https://github.com/xbmc/xbmc/commit/272691a77596561e82638d195d78727ec486483f) [FileItemList] Stack a part folder's video, not a folder beside it.
- [`6e0a49cc`](https://github.com/xbmc/xbmc/commit/6e0a49cc7812314b1521b8bf105f98ea47f9a126) [Video] Read 1x05 or Part 5 before a date in the folder's name.
- [`4191f03b`](https://github.com/xbmc/xbmc/commit/4191f03b7068fbbf9737b60bff86b4663917ee2e) [Video][Scanner] Read an AVCHD rip in a show as one episode.
- [`68988aaa`](https://github.com/xbmc/xbmc/commit/68988aaa3e4572cd9fb60e97b9105fdd2f5a4f85) [Video][Scanner] Find a Blu-ray's external subtitles as it is added.
- [`f4d869dd`](https://github.com/xbmc/xbmc/commit/f4d869dd924f26607038c51e957681bb8cc8f5c6) AEStreamParser: keep a DTS-HD MA stream MA when its XLL frames straddle
- [`a2b09fc9`](https://github.com/xbmc/xbmc/commit/a2b09fc9bd7435982672d942dfb9e573138b03e9) Merge pull request #30486 from kontell/fix/30398-subtitle-hide-repaint
- [`77acd666`](https://github.com/xbmc/xbmc/commit/77acd666957758a2be54adebc493d7054e69d263) Merge pull request #30548 from isarrider/android-thread-names
- [`645b2f05`](https://github.com/xbmc/xbmc/commit/645b2f05bebf264a49d952785164f4bcf8a47192) [Bluray] Log no error for a folder a disc needn't have.
- [`1c7d308f`](https://github.com/xbmc/xbmc/commit/1c7d308f742b9238fc9dc7e8272315e9ff3b9d44) Merge pull request #30247 from 78andyp/ids
- [`58f6b82c`](https://github.com/xbmc/xbmc/commit/58f6b82c018aa172dfb8edc1efba91fdcc8f1090) Merge pull request #30076 from Portisch/fix/bluray-navigation-stream-picks
- [`ab81d94d`](https://github.com/xbmc/xbmc/commit/ab81d94def1c35c59a3b140dcacb2ce6aaf9cc4b) Merge pull request #30477 from 78andyp/smbnfs
- [`f44c4bec`](https://github.com/xbmc/xbmc/commit/f44c4bec5397f29054fd38f720ef255512edd459) Merge pull request #30395 from shaneomac1337/fix-win-hdr-keep
- [`9555dc53`](https://github.com/xbmc/xbmc/commit/9555dc538a115f8794f9c91942966a6f380f8b54) [addons][CMediaManager] Keep each section's add-on source in one table (#30561)
- [`c82eb05f`](https://github.com/xbmc/xbmc/commit/c82eb05fac0c12763a064572105fc769de4bb3ff) Merge pull request #30545 from kel-mo/videoplayer-paused-eof-wait
- [`5da301bf`](https://github.com/xbmc/xbmc/commit/5da301bfee0dea6236282b8adea7ed7ef741c8c0) Merge pull request #30283 from kel-mo/videoplayer-stop-open-deadlock
- [`0d063b93`](https://github.com/xbmc/xbmc/commit/0d063b9325fcaa054edf9ba749b9599029f9cad3) [VideoPlayer] Let a stop interrupt the demuxer probe of any input stream
- [`a7f8f4af`](https://github.com/xbmc/xbmc/commit/a7f8f4af242db239483fcf3d1b6061bce0da83f2) Merge pull request #30440 from samnazarko/dts-fixes
- [`0acfd628`](https://github.com/xbmc/xbmc/commit/0acfd628245b00fefbfc6a25fc2e3b7b51f2e9f0) [GLES] Extract shared HDR GUI compositor
- [`33a63346`](https://github.com/xbmc/xbmc/commit/33a6334649b8add8911c12d9f39d0e045779be4e) Merge pull request #30511 from 78andyp/split-announce
- [`858fc285`](https://github.com/xbmc/xbmc/commit/858fc285f0e89a3f85fde4188afd2fecfcc93467) Merge pull request #30513 from 78andyp/split-bluray
- [`b947a030`](https://github.com/xbmc/xbmc/commit/b947a030cea955f860b5d87095a06d88b0be454c) Merge pull request #30564 from 78andyp/split-episodenames
- [`ceb7d3fa`](https://github.com/xbmc/xbmc/commit/ceb7d3fa62396208d693d05c0a66229a9fc60d68) Merge pull request #30565 from 78andyp/split-stacks
- [`6ec72d55`](https://github.com/xbmc/xbmc/commit/6ec72d559cb364987acb4ef9194f29ddb6e29a9a) Merge pull request #30566 from 78andyp/split-paths
- [`5eb9681e`](https://github.com/xbmc/xbmc/commit/5eb9681e6d165e4d2b399639bc71dc5096d70e86) Merge pull request #30515 from 78andyp/split-smallfixes
- [`7c559bec`](https://github.com/xbmc/xbmc/commit/7c559bec84aabac9c1a945bfedadeaf4f264b42b) Merge pull request #30516 from 78andyp/split-probe
- [`954876d7`](https://github.com/xbmc/xbmc/commit/954876d79cce97faea5aa6a874390027e1b1ca71) [UPnP][CUPnPPlayer] Keep the next playlist item when it cannot be queued (#30517)
- [`8f438da2`](https://github.com/xbmc/xbmc/commit/8f438da26ffab552f10ec0707964d880e8dde8ca) [guilib][CGUIWindowManager] Destroy the screen alignment window at shutdown (#30518)
- [`4caff1dc`](https://github.com/xbmc/xbmc/commit/4caff1dcb07bceef8895d43c9f060d1bd881fa8c) [VideoPlayer][RenderManager] Keep the renderer when only the picture size changes (#30520)
- [`887de369`](https://github.com/xbmc/xbmc/commit/887de36980a3096ad6a0e8bb0ad22ad11d8503eb) [Application][Geometry] Apply the stored OSD placement once settings are loaded (#30521)
- [`e29303c6`](https://github.com/xbmc/xbmc/commit/e29303c6babe648bad87697d1111a1bbbd7d562c) [JSON-RPC][PVR] Build a channel's broadcastnow and broadcastnext through the item handler (#30522)
- [`7a317cd4`](https://github.com/xbmc/xbmc/commit/7a317cd4f8fefff9ef48bfe9ed0fb373dcf21d38) [Video][CVideoDatabase] Look a library item of any kind up through one call that tells missing from failed (#30523)
- [`7bbed793`](https://github.com/xbmc/xbmc/commit/7bbed793dee608e9e19d8a4e9e4e4ee7130bb1a6) [playlists] Name the music and video playlists folders through CUtil::PlaylistsPathOf (#30524)
- [`a3672d84`](https://github.com/xbmc/xbmc/commit/a3672d848470dc8daeb993689b487900df96179b) [dialogs][CGUIDialogNumeric] Keep the minutes when the seconds are erased, and reach the seconds after text input (#30525)
- [`5847da40`](https://github.com/xbmc/xbmc/commit/5847da40b7cf0b4b0d9dab8ece79b53ff7c23fcf) [language][CLanguageTag] Parse a tag into its parts and name what each member answers (#30528)
- [`ad7b6bda`](https://github.com/xbmc/xbmc/commit/ad7b6bda42739e807cac6fe9f9aafe6c7e192e97) [JSON-RPC][CFileItemHandler] Return the file and filetype Files.GetFileDetails adds (#30529)
- [`cd94d2a6`](https://github.com/xbmc/xbmc/commit/cd94d2a62dbf7cfccbfa70dba1ca483a4e38a07c) [Windows][RendererSoftware] Run the scaler on several threads (#30530)
- [`a1805976`](https://github.com/xbmc/xbmc/commit/a1805976967a6306b7f80f49a189bea1b2fee660) [JSON-RPC][MethodCall] Give a handler only the parameters it uses (#30531)
- [`afacfece`](https://github.com/xbmc/xbmc/commit/afacfece5cf6babd64fde008a8d51446dd71ca18) [playlists] Name the two playlists, their entries and their shuffle (#30532)
- [`c5e80e6c`](https://github.com/xbmc/xbmc/commit/c5e80e6c218aae261837f3d09572ef3d33deff38) [JSON-RPC][CJSONServiceDescription] Accept JSON Schema 2020-12 keywords beside draft-03 (#30558)
- [`f8b6a08d`](https://github.com/xbmc/xbmc/commit/f8b6a08dc7f6f3bec303f63d875ac369dd33a713) [JSON-RPC][schema] Spell eight types the way the parser reads them (#30559)
- [`da08eb08`](https://github.com/xbmc/xbmc/commit/da08eb08ca337f6f6ef571db2b8601780e2db7c8) [JSON-RPC][tests] Give the description test's stub handler the two-argument form (#30609)
- [`0bf8cc90`](https://github.com/xbmc/xbmc/commit/0bf8cc90e955d48752f5dd64bf658890eaf89e1a) Merge pull request #30036 from kel-mo/ffmpegimage-icc
- [`ded7c6d7`](https://github.com/xbmc/xbmc/commit/ded7c6d7d36b43be69175c476fcfa4a899753401) Merge pull request #29956 from kel-mo/script-abort-notify
- [`c71791c2`](https://github.com/xbmc/xbmc/commit/c71791c21c7acd90eead064920418a1e039869f4) Merge pull request #30301 from kel-mo/videoplayer-probe-abort
- [`89a14ef2`](https://github.com/xbmc/xbmc/commit/89a14ef250357bc93f14bca4346441dc486ada86) Merge pull request #30475 from garbear/hdr-compositor

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/c14c0559...89a14ef2)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261116-89a14ef2-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261114-c14c0559

**Homebrew Version:** `23.26.318`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-15 10:18:52 PST`

**Commits:** 50

### All Commits

- [`1b29882a`](https://github.com/xbmc/xbmc/commit/1b29882a9329d4d64c7cc92ad1e0ba04184f7a74) Revert "VideoPlayer: stop spinning when the source cannot keep up"
- [`81fa4514`](https://github.com/xbmc/xbmc/commit/81fa4514f13a82cf0dce58a55e50679c932f1e6f) [VideoPlayer] Mark empty packets that replace dropped input
- [`5e14903c`](https://github.com/xbmc/xbmc/commit/5e14903cf3125e7bc28b1dea5fda98cd964c1a51) [VideoPlayer] Back off from a demuxer that keeps returning nothing
- [`6ae7210e`](https://github.com/xbmc/xbmc/commit/6ae7210ef23d860c9522fef7c4cdfc45d0a67b61) [VideoPlayer] Ask an add-on demuxer again before passing on an empty packet
- [`b6988838`](https://github.com/xbmc/xbmc/commit/b6988838eeb9409e78d41698ba5d9841027d0354) [dialogs] Process the select dialog list when toggling an item
- [`b888056f`](https://github.com/xbmc/xbmc/commit/b888056ffd4d52b5eb22a39f56819e2c5bb39e8d) [guilib] Don't add the region of a dirty control twice
- [`43efa96b`](https://github.com/xbmc/xbmc/commit/43efa96b6202892ce0483b2a8f9e17a9b29a4517) wasm: add a layer for the <video> of media backends
- [`b4965f38`](https://github.com/xbmc/xbmc/commit/b4965f38fd34f0108c63ddb4b3db18b98b19d422) VideoPlayer: add a renderer for pictures a media player shows
- [`53e221d4`](https://github.com/xbmc/xbmc/commit/53e221d4848dd06b067e005e1b04d2ac219a9237) VideoPlayer: add a media pipeline for platform media players
- [`d58cee0f`](https://github.com/xbmc/xbmc/commit/d58cee0fc897aeec37f24286f15b7692fe77b638) VideoPlayer: play through the Tizen WASM Player on Samsung TVs
- [`f7a06e1b`](https://github.com/xbmc/xbmc/commit/f7a06e1bf5bf810c1b9d7d7008c680925b46acdc) wasm: add a Media Source Extensions bridge
- [`701d4e83`](https://github.com/xbmc/xbmc/commit/701d4e83938c481fc3d8c05551ed793c1d5272ca) VideoPlayer: play through Media Source Extensions in browsers
- [`2767c9f8`](https://github.com/xbmc/xbmc/commit/2767c9f83b5c03f7cf548f22964b2e6def4a0573) VideoPlayer: fall back to Media Source Extensions on Samsung TVs
- [`76105136`](https://github.com/xbmc/xbmc/commit/76105136a0b32112d9840eecdda138ec18a45689) [WASM] Fix Tizen video startup and playback stalls
- [`019b4ac2`](https://github.com/xbmc/xbmc/commit/019b4ac20274f397937fe4ab2522bb60ad544d93) [test] Avoid folder-stack suffixes in fanart fixture paths
- [`fe9250d5`](https://github.com/xbmc/xbmc/commit/fe9250d576873fd0b3e174f7c2141c71d08df666) [WASM] Publish audio processors before creating worklet nodes
- [`af24fb76`](https://github.com/xbmc/xbmc/commit/af24fb76e06d86356e496bb796ff2f06d71e78d4) [WASM] Preserve the audio worklet across sink restarts
- [`a7cee7fa`](https://github.com/xbmc/xbmc/commit/a7cee7fafeee0aac2b84946e22799c7c55182029) [depends][android] Expose NDK major version to binary add-ons
- [`b1ad9694`](https://github.com/xbmc/xbmc/commit/b1ad969440be24ebca3746c3e55cc28b9e431159) [addons][CSkinInfo] Report a layout's aspect once, when the skin loads
- [`595b8524`](https://github.com/xbmc/xbmc/commit/595b85244f032a729bb6433359198ac2830d3ef1) [cmake][depends] Fetch the submodules of git depends with --depth 1
- [`beb99dd8`](https://github.com/xbmc/xbmc/commit/beb99dd8a143192e402fe1521b45e0b08b36242c) [Android] Initialize the desktop resolution from the current display mode
- [`313acbea`](https://github.com/xbmc/xbmc/commit/313acbeaa33dc29bdf379685bf91359e2f534893) Merge pull request #30482 from garbear/set-ndk-version
- [`5288896a`](https://github.com/xbmc/xbmc/commit/5288896acd962fa23989ee3e14440f74ddf2405c) [PVR] Guide, Channels window: Fix channel up/down after group switch w/o channel switch
- [`ff030367`](https://github.com/xbmc/xbmc/commit/ff0303675715d82e2e7849b1cf9861862d38f99a) [PVR] Group manager: Fix channel up/down after closing the dialog
- [`b346e0a0`](https://github.com/xbmc/xbmc/commit/b346e0a0f089cab35e4fb1a385792330eb4f28ef) [ActiveAE][Android] discard AudioTrack RAW sink audio on pause
- [`ff725f0e`](https://github.com/xbmc/xbmc/commit/ff725f0e96f9f90069b50449db78e3349ff05d25) Merge pull request #30490 from thexai/android-transcode-resume-pause
- [`c39f132b`](https://github.com/xbmc/xbmc/commit/c39f132b028bb7cf97f69d044a0ed418e360a130) [ActiveAE][VideoPlayer] Hold playback until an audio format change has settled downstream (#28999)
- [`82a03590`](https://github.com/xbmc/xbmc/commit/82a0359086965e6d54893d407b94ef2b94637352) [Video][ContentGeometry] Know the shape of the picture and of the screen (#29673)
- [`0998993e`](https://github.com/xbmc/xbmc/commit/0998993e2bbc16cdafec44da51aed2127a179c25) Merge pull request #30472 from garbear/fix-stacked-fanart-test
- [`ee3842a9`](https://github.com/xbmc/xbmc/commit/ee3842a90b7bc98edd2c2bb8a4243351ec08b723) Update translation files
- [`8e8a08b9`](https://github.com/xbmc/xbmc/commit/8e8a08b9edec1a3043ae1c863a6a6f907b79e36d) Merge pull request #30506 from weblate/weblate-kodi-add-ons-skins-skin-estuary
- [`8cf78274`](https://github.com/xbmc/xbmc/commit/8cf78274f6aaa99c84c79337739e92ae0348676b) Merge pull request #30497 from ksooo/pvr-guide-group-switch
- [`52041782`](https://github.com/xbmc/xbmc/commit/5204178285f93f9e5fd35df456ea780f52b0f075) [GLES] Bound ASS subtitle atlases to the GPU texture limit
- [`66ccaf22`](https://github.com/xbmc/xbmc/commit/66ccaf22923b54d7aaf5f14b48fa820dad9f51b8) [GLES] Preserve filtering across internal ASS tile boundaries
- [`3dd7db00`](https://github.com/xbmc/xbmc/commit/3dd7db00ca326282cf6e26a61d80595551842446) [language][i18n] Keep the ISO 639 data in one table per standard, behind CIso639 and CLanguageTable (#29715)
- [`8eceaba0`](https://github.com/xbmc/xbmc/commit/8eceaba049d6023d97527fc9ac4b23e83f48ea42) Merge pull request #30370 from neo1973/fix-smartredraw-select-toggle
- [`6e9ee8e3`](https://github.com/xbmc/xbmc/commit/6e9ee8e3fbf85d9cc58f35da31994053e75b0695) Merge pull request #30380 from neo1973/fix-dirtyregions-control-twice
- [`623f24ad`](https://github.com/xbmc/xbmc/commit/623f24ad8cf0c6ceb4a4eaeadc8fea7875239343) Merge pull request #30446 from sunlollyking/depends-shallow-submodules
- [`871c602c`](https://github.com/xbmc/xbmc/commit/871c602c3811fed6306f93ba6359d7f4d08dca11) Merge pull request #30196 from clementperon/upstream/12-media-playback
- [`832b27d6`](https://github.com/xbmc/xbmc/commit/832b27d662b16a291d7b7a0275efb290b61afaec) Merge pull request #30443 from garbear/fix-wasm-audio
- [`89f59a86`](https://github.com/xbmc/xbmc/commit/89f59a8679e21054d9cc9bfee40c886390fe0456) Merge pull request #30485 from malard/skin-aspect-log-once
- [`5ff3643e`](https://github.com/xbmc/xbmc/commit/5ff3643e2bddab26502e6347e3f9612e0c444599) [VideoPlayer][RDS] Name the languages EBU Tech 3244 assigns, in a table a test can read (#29763)
- [`80caf3cf`](https://github.com/xbmc/xbmc/commit/80caf3cf9f824f3b524f71d5c067818d59bcf2d2) [JSON-RPC][VideoLibrary] Keep an item's metadata in Player.GetItem once it has been played (#29766)
- [`b1c8619e`](https://github.com/xbmc/xbmc/commit/b1c8619eb0f33c4afe46dc31e6edd3a66796fba3) [JSON-RPC][Player.Open] Play a directory of media as a playlist, not a slideshow (#29767)
- [`c7bd5b61`](https://github.com/xbmc/xbmc/commit/c7bd5b613de16689171672cb0176b3a219f8eeb2) [utils][CScreenShot] Take a screenshot that is written before the call returns, and delete screenshots (#29770)
- [`f25905b3`](https://github.com/xbmc/xbmc/commit/f25905b3cbea3bc4411f7db5feb607c749edf1e1) [VideoRenderers][Windows] Apply the CMS 3D LUT on the render thread (#30126)
- [`656e6476`](https://github.com/xbmc/xbmc/commit/656e6476fe986d17b75aece8667935b9b98da69a) [Windows] Render planar RGB, 4:2:2 and 4:4:4 with Pixel Shaders (#29780)
- [`f61f443f`](https://github.com/xbmc/xbmc/commit/f61f443fb28eccd6f6babb17345404465a1ea356) Merge pull request #29899 from kel-mo/videoplayer-empty-packet-backoff
- [`6a524b06`](https://github.com/xbmc/xbmc/commit/6a524b06c89168708a9486e01d0125b03737d1f6) Merge pull request #30496 from william-gibson-wg/fix/android-high-motion-smoothness
- [`c14c0559`](https://github.com/xbmc/xbmc/commit/c14c055924ae84b176faf0acec59ddd10ac66efd) Merge pull request #29811 from vincent71711/fix/gles-ass-texture-pages

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/e69b5f35...c14c0559)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261114-c14c0559-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261113-e69b5f35

**Homebrew Version:** `23.26.317`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-13 11:00:08 PST`

**Commits:** 53

### All Commits

- [`863ee0d4`](https://github.com/xbmc/xbmc/commit/863ee0d430ab5aafb547b339814947248028a345) [webserver][CHTTPVfsHandler] Decide whether a file may be served in functions of its own
- [`7a0aa519`](https://github.com/xbmc/xbmc/commit/7a0aa519e7975cc28bac5100dae639f37a8f2753) [cmake][JSON-RPC] Regenerate ServiceDescription.h when its generator changes
- [`965430d2`](https://github.com/xbmc/xbmc/commit/965430d2e15f29c201362b02929ab805a4496830) [JSON-RPC] Declare the fields the PVR, stream and music serializers already send
- [`9b53cac0`](https://github.com/xbmc/xbmc/commit/9b53cac0deac735377f94e5085ed4256df796bcc) [GUI] Let the video show through a videowindow during HDR compositing
- [`fc72357d`](https://github.com/xbmc/xbmc/commit/fc72357dbf01bbeadb9b31002ee4e59ff89b205f) [GUI] Keep opaque GUI opaque when compositing over HDR video
- [`ecf4df2c`](https://github.com/xbmc/xbmc/commit/ecf4df2c2c47f6b6d104d30d065983c56dca4d5d) [filesystem][CSourcesDirectory] Name a section's sources:// path in one place
- [`acbcd33e`](https://github.com/xbmc/xbmc/commit/acbcd33e06db341e26013eb96d4f5eb32906745e) [JSON-RPC][VideoLibrary] Refuse clearing lastplayed on an item left watched
- [`f30e6df6`](https://github.com/xbmc/xbmc/commit/f30e6df67796c47cab6ab1c0e2141a9bba554c87) [JobManager] Run queued abort callbacks under the manager lock again
- [`01302a87`](https://github.com/xbmc/xbmc/commit/01302a87d540957f1cf1d339af77abfffe98c413) [dialogs] Own the file browser's and the media source dialog's lists through unique_ptr
- [`0118f5ce`](https://github.com/xbmc/xbmc/commit/0118f5cec615f780e80af104296019832a8ab601) [filesystem][CSourcesDirectory] Wrap the three lines the sources:// paths took past 100 columns
- [`6ba8fd34`](https://github.com/xbmc/xbmc/commit/6ba8fd34c5fc9ac812cf4d470f83006498e47cae) [python] Raise SystemExit in scripts that won't stop with PyThreadState_SetAsyncExc
- [`c0ce1f15`](https://github.com/xbmc/xbmc/commit/c0ce1f15eb2b8d8367f5f3c8ce2c3ef180c2d872) Don't let a script that won't stop keep Kodi from exiting
- [`122881ea`](https://github.com/xbmc/xbmc/commit/122881ea4f67137b12d8e3eae8e07dd0e138f05c) Don't let a script that holds the GIL keep Kodi from exiting
- [`662fefd4`](https://github.com/xbmc/xbmc/commit/662fefd4dd6bb492fba0925e1a03eadf09e70bbf) Fix deadlock when a script ends while stop() raises SystemExit
- [`828c5bc6`](https://github.com/xbmc/xbmc/commit/828c5bc65f2b9071143a79eeacf7ae08b8839930) Keep XBPython when Python is left running at exit
- [`ae204fa8`](https://github.com/xbmc/xbmc/commit/ae204fa8612ba17c009b06669dfc87775deaca2b) Estuary: Put the game pad icons' buttons the right way round
- [`f8fb7528`](https://github.com/xbmc/xbmc/commit/f8fb752882a3de748336844bdc26c0d302b7f0f1) [cores] Add tests for player core config and selection rules
- [`328f3ad8`](https://github.com/xbmc/xbmc/commit/328f3ad84f68abdb69ec099349e4392c9c495feb) [cores] Move player core factory to tinyxml2
- [`88b4ea7b`](https://github.com/xbmc/xbmc/commit/88b4ea7b3133f4812bbbe17d44c7b816212ba2cf) [VideoPlayer] Invalidate subtitle textures on renderer reconfiguration
- [`a829f325`](https://github.com/xbmc/xbmc/commit/a829f3259b17a5a0fd402a6a9bb25ec28a2e7e25) [Windows] Update meson to 1.12.1 / nasm to 3.02
- [`4a735979`](https://github.com/xbmc/xbmc/commit/4a73597915f6abe48d0a9dca5cda2d49f9b90f6a) [tools/depends] Skip empty sed pattern on macOS hosts
- [`c7919589`](https://github.com/xbmc/xbmc/commit/c7919589983a30f4f4667a440c6363a87ceffbe2) [tools/depends] Disable zlib tests with updated CMake option
- [`78414ca5`](https://github.com/xbmc/xbmc/commit/78414ca565cd6c9a8c4b6231eb4c0cc771356f24) CThreadImplLinux: uClibc-ng provides gettid()
- [`5fd07a65`](https://github.com/xbmc/xbmc/commit/5fd07a65e53d00043737c742ff400061d931f77c) [tools/depends] Fix Exiv2 build with Emscripten 7
- [`a38572f9`](https://github.com/xbmc/xbmc/commit/a38572f961de602e05bac8720fff924c0e76f631) [tools/depends] Build Python without reference types for Chromium 85
- [`79e2a7b8`](https://github.com/xbmc/xbmc/commit/79e2a7b8af480c2c3be0cbb0b51d18b8fb061285) [tools/depends] Fix libnfs callback signatures for WebAssembly
- [`4ca2070e`](https://github.com/xbmc/xbmc/commit/4ca2070e93705bfcb92f573651d643b45ef754ee) [tools/depends] Fix libnfs timeouts on WebAssembly
- [`383db99b`](https://github.com/xbmc/xbmc/commit/383db99b78d5c81453fa3fd5783334b17d9ac984) Merge pull request #29954 from kel-mo/script-stop-timeout
- [`f15fa07a`](https://github.com/xbmc/xbmc/commit/f15fa07a203a83c5b8e16d6082d436a4302c538e) [Android] MediaCodec: don't reuse the decoder for new extradata
- [`7ad52a09`](https://github.com/xbmc/xbmc/commit/7ad52a09e8905ef6602148160b3369e5ca4c3ecd) Merge pull request #30054 from bkuhls/master-uclibc-gettid
- [`9bb8c2e5`](https://github.com/xbmc/xbmc/commit/9bb8c2e5003f1445be56979cca3f81bb3729e53b) Merge pull request #29772 from malard/name-sources-paths
- [`10b8cc07`](https://github.com/xbmc/xbmc/commit/10b8cc07e41e8ed22a015ba868ec665c21f4d307) Merge pull request #29769 from malard/tidy-vfs-handler-access-check
- [`118d9631`](https://github.com/xbmc/xbmc/commit/118d9631f666d1629074fbf984646d78de1e6081) [music][GUIViewStateMusic] Build the music sort attributes and the album sort methods once (#29785)
- [`6b000d52`](https://github.com/xbmc/xbmc/commit/6b000d5243f2354b72707139c7d8e599e792fd5b) [messaging][JSON-RPC] Say who owns a payload handed to the messenger (#29773)
- [`d6b5e417`](https://github.com/xbmc/xbmc/commit/d6b5e417cbd12ca929a187c58a41de1d4d978c21) Merge pull request #29783 from malard/dialogs-own-their-lists
- [`90f4f068`](https://github.com/xbmc/xbmc/commit/90f4f0683dccbf395075502610106cd28585026e) [JSON-RPC] Make WriteSetting the permission the settings writes have always declared (#29768)
- [`e3acfb8f`](https://github.com/xbmc/xbmc/commit/e3acfb8f6b0c209701ffe044ddba6ed578a0b2d7) Merge pull request #29784 from malard/jsonrpc-declare-what-is-sent
- [`68cdfcf7`](https://github.com/xbmc/xbmc/commit/68cdfcf7495809e8201f7d8ea6470aae72e934de) Merge pull request #30031 from malard/jsonrpc-refuse-clearing-lastplayed-on-watched
- [`4f0c7bc5`](https://github.com/xbmc/xbmc/commit/4f0c7bc5970ef9c9eaf19b904afc4a7cec9f03c0) Update translation files
- [`d04ac0e5`](https://github.com/xbmc/xbmc/commit/d04ac0e5f3ac71401ad71ad111d07fc060282b0e) Merge pull request #30456 from weblate/weblate-kodi-add-ons-skins-skin-estuary
- [`680bfa7a`](https://github.com/xbmc/xbmc/commit/680bfa7aa84ab0b0d2f755c756c535dab8e7f69d) Merge pull request #30431 from garbear/fix-wasm-depends
- [`bd9ecad9`](https://github.com/xbmc/xbmc/commit/bd9ecad99c41f54087dc9341b32b335e17cc75ef) Merge pull request #30346 from garbear/fix-pgs-cache
- [`dc101e83`](https://github.com/xbmc/xbmc/commit/dc101e8301d22b5804a3b74ef9137441d6cccf8a) Merge pull request #29463 from cinema-ONE/hdr-gui-composite-alpha-v3
- [`434cec5d`](https://github.com/xbmc/xbmc/commit/434cec5d32cb0b5a91ddf803e0bc48b623f18a8b) Merge pull request #30414 from thexai/build-tools
- [`c208b675`](https://github.com/xbmc/xbmc/commit/c208b675c33eda261e4f6527fa287ecd06219b53) Merge pull request #30453 from thexai/mediacodec-reconfigure-extradata
- [`9d43beeb`](https://github.com/xbmc/xbmc/commit/9d43beeb9ff50c76589b525c76a0ff2d69cfe318) Merge pull request #30355 from sunlollyking/estuary-pad-buttons
- [`003220c6`](https://github.com/xbmc/xbmc/commit/003220c69e7c4c801d15ce6daf089709a61eef68) [settings][utils] Add the members the JSON-RPC settings and log level methods will ask (#29771)
- [`8fa41c61`](https://github.com/xbmc/xbmc/commit/8fa41c61569dfcd6354d37bf80b767fa8ef92406) Merge pull request #29782 from malard/regenerate-service-description
- [`2c17cdd5`](https://github.com/xbmc/xbmc/commit/2c17cdd58fea76d89462902f35e2024889194e7f) [Database] Tell a missing record from a failed lookup in the music and video getters (#29774)
- [`1911699c`](https://github.com/xbmc/xbmc/commit/1911699c8abb6e33ddb1cc6c62091cb5d669f285) [Windows][RendererSoftware] Write packed RGB to its texture without the scaler (#29789)
- [`e7aab944`](https://github.com/xbmc/xbmc/commit/e7aab944a62acf229a032ce51bf03645ffdde743) Merge pull request #30032 from malard/revert-canceljobs-under-lock
- [`2670fe94`](https://github.com/xbmc/xbmc/commit/2670fe94d1a3b036ed15135e2be7fa67c3c77a26) Merge pull request #30399 from neo1973/tinyxml2/l2-playercorefactory
- [`e69b5f35`](https://github.com/xbmc/xbmc/commit/e69b5f35c69ffc81b308d9b4e05f7846d843314a) [UPnP][CUPnPPlayer] Add gapless playback to UPnP renderers (#29288)

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/2a42ccb3...e69b5f35)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261113-e69b5f35-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261110-2a42ccb3

**Homebrew Version:** `23.26.314`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-11 11:10:26 PST`

**Commits:** 87

### All Commits

- [`a3120494`](https://github.com/xbmc/xbmc/commit/a3120494376bbda628be24b368ba4a95007cd969) Don't rely on threads/Timer.h for indirect includes
- [`346e2498`](https://github.com/xbmc/xbmc/commit/346e24981afd636b18884f253025666b2683710f) [PVR] Post the channel switch action instead of sending it
- [`2b923cee`](https://github.com/xbmc/xbmc/commit/2b923ceee0214650380f022de24e45fa8aa14b69) [keyboard] Don't wait for the main thread on idle auto-close
- [`6ff53b78`](https://github.com/xbmc/xbmc/commit/6ff53b782859e75b8a15e0a791c52b59cb93d390) [capture] Preserve floating-point GLES framebuffer samples
- [`63362443`](https://github.com/xbmc/xbmc/commit/63362443735bd151c803662927503085fd3e46d3) DVDInputStreamBluray: keep the title info at the end of a playlist
- [`10748f3d`](https://github.com/xbmc/xbmc/commit/10748f3d547dd3c575cee54bd307fd834cad1575) DVDDemuxFFmpeg: put bluray packets on title time
- [`adb82e7f`](https://github.com/xbmc/xbmc/commit/adb82e7f9d3acec5a39ea00c864e45d2f49b23ca) DVDInputStreamBluray: hold a non-seamless clip start for the reset
- [`e5a50069`](https://github.com/xbmc/xbmc/commit/e5a50069a8e038226ba7668c6b119135e7ce229a) DVDDemuxFFmpeg: let mpegts see a seek done by the input stream
- [`8ad3ce58`](https://github.com/xbmc/xbmc/commit/8ad3ce58aae3d2b27790c4485453056548c24580) DVDInputStreamBluray: hold the play item start in navigation mode
- [`56f59688`](https://github.com/xbmc/xbmc/commit/56f596889f637960febbd24868dca0884e4fd62b) DVDInputStreamBluray: process a held event before draining events
- [`d5ee79b4`](https://github.com/xbmc/xbmc/commit/d5ee79b4d09d5ac3a0b55c92aa9bbaf405589c3a) VideoPlayer: let a bluray play item sync before the next stream
- [`f9e86b65`](https://github.com/xbmc/xbmc/commit/f9e86b65f773ebd2138161880fa9e6f7a53e2412) [Android] Report active output depth and color for captures
- [`1b882ec1`](https://github.com/xbmc/xbmc/commit/1b882ec1d0da91561b67abb345cbf39f9eaf818b) [Video] Refresh the list after an art change of an item moved on from
- [`a9b4224f`](https://github.com/xbmc/xbmc/commit/a9b4224f8eda6363fa9fbb06a93406acbb4f96f8) [Video] Compare a refreshed movie with the list item before the dialog
- [`8af28a5a`](https://github.com/xbmc/xbmc/commit/8af28a5a55b7f129f239c521e13c9568102ac622) [depends][native] Bump tar to 1.35
- [`8a843222`](https://github.com/xbmc/xbmc/commit/8a843222ff969a7ffca323e08baca57b6004b36e) [depends][native] Bump autoconf to 2.73
- [`dbd75998`](https://github.com/xbmc/xbmc/commit/dbd7599875723738a62bcefbb93240e35f0740e4) [depends][native] Bump automake to 1.19
- [`94795257`](https://github.com/xbmc/xbmc/commit/9479525758aa7ff9e11c432c45104b434103f3ed) [depends][native] Bump libtool to 2.6.2
- [`ae8839c1`](https://github.com/xbmc/xbmc/commit/ae8839c111299dcac31e92558053cc8fb4cb78de) [depends][native] Bump gettext to 1.0
- [`27a97e80`](https://github.com/xbmc/xbmc/commit/27a97e80cf6729a1cd1b7c25f4347326670c8851) [depends][native] Bump cmake to 3.31.12
- [`20e2511e`](https://github.com/xbmc/xbmc/commit/20e2511ef56bef04f370c723eab5ef7203e6b45a) [depends][native] Bump meson to 1.12.1
- [`57a20993`](https://github.com/xbmc/xbmc/commit/57a209933f8d69cf4b6bf13069f48fed5b0f31a8) [depends][native] Bump ninja to 1.13.2
- [`157aee32`](https://github.com/xbmc/xbmc/commit/157aee32addb142375f1d7a8e83c82ef9b4a02ec) [depends][native] Bump nasm to 3.02
- [`8f6ef6f7`](https://github.com/xbmc/xbmc/commit/8f6ef6f7385b4c4bbb9a85acb38d70744b407730) [Games] Don't disconnect a port whose saved controller isn't accepted
- [`07ae9bb3`](https://github.com/xbmc/xbmc/commit/07ae9bb3b86b0f76d4ffeb42ac33becd2fd5a8a9) [Video] Update a refreshed movie in place in smart playlists too
- [`38eaf96b`](https://github.com/xbmc/xbmc/commit/38eaf96bfd7c5c0e14d6ad0c7b42b2f94cce225a) [VideoPlayer] Do not interrupt playback on embedded subtitle change
- [`5f15bb03`](https://github.com/xbmc/xbmc/commit/5f15bb0319597fc383526896137fb55cd159f3f8) [depends][native] Bump swig to 4.5.1
- [`c1463332`](https://github.com/xbmc/xbmc/commit/c14633328def18cdb4dc2a22919730ca7dbba774) [depends][native] Bump pkgconf to 3.0.10
- [`01a812d8`](https://github.com/xbmc/xbmc/commit/01a812d8fea0da283853950d88c5a243affb8b01) [depends][native] Bump cargo-c to 0.10.15
- [`6327a0ac`](https://github.com/xbmc/xbmc/commit/6327a0acfb7b0126332251cad6225064f611a140) [depends][native] Bump rustup to 1.29.3
- [`cdeaec99`](https://github.com/xbmc/xbmc/commit/cdeaec995ff328083cc3924dd828cd51844f3d0d) [depends][native] Bump ldid to 2.1.4-b8252d1
- [`9c14ed7a`](https://github.com/xbmc/xbmc/commit/9c14ed7a246d54123d07870bf98d1a40b6ee9b69) [depends][native] Bump pugixml to 1.16
- [`5b7b7941`](https://github.com/xbmc/xbmc/commit/5b7b794163d0652af64b92e688e84e8db3d20422) [depends][native] Bump giflib to 6.1.3
- [`3a2e33bd`](https://github.com/xbmc/xbmc/commit/3a2e33bd5288f15523e2f3c54057cbe02387338b) [depends][native] Bump MarkupSafe to 3.0.4
- [`ec0ffb12`](https://github.com/xbmc/xbmc/commit/ec0ffb12723f9ecce01666ca8715064a8ca6a3ee) [depends][native] Bump Mako to 1.4.3
- [`007e75a8`](https://github.com/xbmc/xbmc/commit/007e75a88ac124e1a08c453672c9dd1b72b17141) [depends][native] Bump pybind11 to 3.1.0
- [`809e18b9`](https://github.com/xbmc/xbmc/commit/809e18b97499eca25475bbe5621f50ba30bcfe2d) [depends][native] Bump setuptools to 84.2.1
- [`d026b7e7`](https://github.com/xbmc/xbmc/commit/d026b7e7b22003ae0bb823374d399303af563394) [depends] Bump OpenSSL to 3.5.9
- [`f98b0be3`](https://github.com/xbmc/xbmc/commit/f98b0be33b1543e11f82a35b4d1526d229e5bb4d) [depends] Bump zlib to 1.4
- [`dc609ff3`](https://github.com/xbmc/xbmc/commit/dc609ff323bd81a28fd2ed0be7f77e51df8c739d) [depends] Bump xz to 5.8.4
- [`d9c3e9b7`](https://github.com/xbmc/xbmc/commit/d9c3e9b75fc9ae9127e2ba061c51193429b1073d) [depends] Bump expat to 2.10.0
- [`e73b8b62`](https://github.com/xbmc/xbmc/commit/e73b8b62d18bfa40cf2605858a7c9fbfebfc38a3) [depends] Bump libffi to 3.8.0
- [`65c9fd8d`](https://github.com/xbmc/xbmc/commit/65c9fd8d3b8e35f101b253294e5b906c05e7a560) [depends] Bump libpng to 1.6.59
- [`6dd54638`](https://github.com/xbmc/xbmc/commit/6dd546386ba0d08140420d510a30258a659aefc4) [depends] Bump libjpeg-turbo to 3.2.1
- [`94ce3288`](https://github.com/xbmc/xbmc/commit/94ce328897921d55e9e48ee05c2f3c36d529b263) [depends] Bump pcre2 to 10.49
- [`11f58690`](https://github.com/xbmc/xbmc/commit/11f5869091fb7aac66912f6c9f464048c4bb06d8) [depends] Bump flatbuffers to 25.12.19
- [`5c5cfe1d`](https://github.com/xbmc/xbmc/commit/5c5cfe1deb806bd24bf90f294adebabfa1a48ec9) [depends] Bump wayland to 1.26.0
- [`e8a3fd90`](https://github.com/xbmc/xbmc/commit/e8a3fd9024d12757a14ce443e8214f026ba4df62) [depends][native] Bump waylandpp-scanner to 1.0.1
- [`c876b0b8`](https://github.com/xbmc/xbmc/commit/c876b0b8b215f7ab4224d113d238bcb584be4691) [input] Don't wait for the touch hold timer with the lock held
- [`845c57d1`](https://github.com/xbmc/xbmc/commit/845c57d123011d8de4e0da7e2fa5c56053ffe302) [addons] Check for repository updates in a job
- [`57aa2d43`](https://github.com/xbmc/xbmc/commit/57aa2d4337a4f4de21a3f6f1c0520b456e6448ff) [pvr] Don't wait for the channel number timer with the lock held
- [`e80ee3f3`](https://github.com/xbmc/xbmc/commit/e80ee3f3c2e753d44781f6149bc8f89fe55be5da) wasm: report TV device identity and manage screensaver inhibition
- [`096e07f1`](https://github.com/xbmc/xbmc/commit/096e07f15b782386a1e0d7a8976428d5d463d576) wasm: package Samsung TV builds and initialize TV web APIs
- [`68321e4c`](https://github.com/xbmc/xbmc/commit/68321e4c32f6f1cec54406db92eb0f85ba80e343) wasm: link with -pthread instead of -sUSE_PTHREADS
- [`984a998b`](https://github.com/xbmc/xbmc/commit/984a998b10f6412f80136f49cd71b04913c8e209) wasm: leave assertions off in release builds
- [`45b87968`](https://github.com/xbmc/xbmc/commit/45b87968c46205a10217f939952d520a359b54ff) wasm: close the Tizen app when Kodi exits
- [`1ff0b181`](https://github.com/xbmc/xbmc/commit/1ff0b181c62a9d848761061eda0bfe861d15cae2) wasm: treat the TV remote's Back as browser_back
- [`e833e170`](https://github.com/xbmc/xbmc/commit/e833e170ccf9e6ab0df31479d770b65776f93b8d) Merge pull request #30387 from olympia/video-info-targeted-refresh-playlist
- [`9ce073e5`](https://github.com/xbmc/xbmc/commit/9ce073e5a148acc31aa5e76743caad4d12a88d44) Merge pull request #30075 from Portisch/fix/bluray-navigation-play-items
- [`f2c3d954`](https://github.com/xbmc/xbmc/commit/f2c3d9549659e03d801b3859bd77474afc9495ba) [threads] Run all CTimers on one shared thread
- [`fbc0ff91`](https://github.com/xbmc/xbmc/commit/fbc0ff910f613fd30f77596695bbc5ccabdb781b) [threads] Document that timer callbacks must not block
- [`8a00f51c`](https://github.com/xbmc/xbmc/commit/8a00f51c2e35487581418690e586c6e69013aae6) Merge pull request #30217 from clementperon/upstream/shared-timer
- [`b52b4984`](https://github.com/xbmc/xbmc/commit/b52b4984e965b3d8579e20102a4d96ba3eacd777) [TextureCache] Reschedule cleanup when the timer callback is still active
- [`073f9f7e`](https://github.com/xbmc/xbmc/commit/073f9f7eda694a1940561c7b260139db5fb593e6) [PVR] Stop the last-watched timer before destroying its members
- [`34dc2104`](https://github.com/xbmc/xbmc/commit/34dc21049769fdcd5c1430a41080b4f07bc4d7a3) [PVR] Restart channel number input with the input delay
- [`0add45c0`](https://github.com/xbmc/xbmc/commit/0add45c029c2cc15d15a19ebcea11826b45370d2) [Video] Do not join the thumb loader when playback starts
- [`6009fa0a`](https://github.com/xbmc/xbmc/commit/6009fa0a7a84d6c1f7b24b99e86df55d20cc68de) Merge pull request #30321 from garbear/android-fp16
- [`38c99bfb`](https://github.com/xbmc/xbmc/commit/38c99bfb927e7b9c59f33f540e6804f5afaab6ee) Merge pull request #30324 from garbear/hdr-meta
- [`84a6c642`](https://github.com/xbmc/xbmc/commit/84a6c64293846e02ee5f281b1878c599002fc56c) Merge pull request #30378 from olympia/video-play-thumb-loader-join
- [`09c6aef2`](https://github.com/xbmc/xbmc/commit/09c6aef2936f9f260f45655a95da9bc6de82a5d1) [GUI] Reload the skin when the screen aspect ratio changes
- [`c5f0bea3`](https://github.com/xbmc/xbmc/commit/c5f0bea3d49f86aa1180abc1d054b8d788c594e1) [PVR] Select the entered channel number on the GUI thread
- [`1cf60f9d`](https://github.com/xbmc/xbmc/commit/1cf60f9dd72fc70519e849dad5af70f6aa14af05) [TextureCache] Don't clear the cleaning flag of a running cleanup
- [`4c02c080`](https://github.com/xbmc/xbmc/commit/4c02c080f9b82c901c770f942a9ea303dc9a2115) Merge pull request #30375 from sasha-spb-ru/fix-subtitle-change-playback
- [`97b85c21`](https://github.com/xbmc/xbmc/commit/97b85c21cc3b00004ae4c759c6002d97e7c856c3) [PVR] Include GUIComponent.h in the guide window
- [`04313013`](https://github.com/xbmc/xbmc/commit/043130135fc6e60f50d7c322fff85ef1f8a1430e) [AudioEngine] Free a stream closed while ActiveAE isn't configured
- [`2e9adbaa`](https://github.com/xbmc/xbmc/commit/2e9adbaacd6a7e9a8e43a5ca5130e4ca788fc7d2) [docs] Improve Tizen SDK installation instructions
- [`c849c053`](https://github.com/xbmc/xbmc/commit/c849c0531ae74f5d32d5ec8f60716c3009cabe58) Merge pull request #30018 from clementperon/upstream/10-tizen-packaging
- [`f635d4ef`](https://github.com/xbmc/xbmc/commit/f635d4ef2f2d38c5e8875132a93c6575acab8bef) Merge pull request #30385 from mskpluk/fix-25875-reload-skin
- [`4a264ee7`](https://github.com/xbmc/xbmc/commit/4a264ee78d4578b936e674ceda5fed2c3a835ca8) Merge pull request #30361 from sundermann/depends-bump-target
- [`5c5d9686`](https://github.com/xbmc/xbmc/commit/5c5d9686381be70089236e8d62b19889461b65da) Merge pull request #30358 from olympia/video-info-other-item-refresh
- [`afe07a11`](https://github.com/xbmc/xbmc/commit/afe07a115c1a9417c8c1e1ed5f423dbbdaf55f7a) Merge pull request #30422 from sunlollyking/activeae-free-stream-any-state
- [`e09c1106`](https://github.com/xbmc/xbmc/commit/e09c1106704e08d8d2ea83f1a3d1b7ee15c2ca12) Merge pull request #30405 from clementperon/upstream/timer-callback-fixes
- [`f3219060`](https://github.com/xbmc/xbmc/commit/f3219060edd424dc1c24ffc57b85e0b25b01167f) [WASM] Fix splash screen layout on older Samsung TVs
- [`96ac9fb2`](https://github.com/xbmc/xbmc/commit/96ac9fb2f737c67409dc2a3f46faa376c5d871a3) [WASM] Target Chromium 85 for Samsung TV compatibility
- [`329d25ff`](https://github.com/xbmc/xbmc/commit/329d25ff1b5b8be76c1867f4bc375fdbdb967fc9) [WASM] Use a fixed 512 MB heap
- [`b2b2c743`](https://github.com/xbmc/xbmc/commit/b2b2c7439c6b65672adec6037353a4dfafb410bb) Merge pull request #30433 from garbear/fix-legacy-tizen
- [`2a42ccb3`](https://github.com/xbmc/xbmc/commit/2a42ccb34d7301d9d62170714743ed7680b1389a) Merge pull request #30369 from kel-mo/ports-keep-default-controller

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/bffa625c...2a42ccb3)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261110-2a42ccb3-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261108-bffa625c

**Homebrew Version:** `23.26.312`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-09 13:47:26 PST`

**Commits:** 50

### All Commits

- [`ac5f045e`](https://github.com/xbmc/xbmc/commit/ac5f045ebf8dd23337dc561084d4b49a9039655b) [VideoPlayer] Match filter threads to a single threaded decode
- [`90359374`](https://github.com/xbmc/xbmc/commit/90359374a6a7fddb5b40ffcdfee248bd8a161b09) [dbwrappers] Check a database exists only when creating it
- [`51afb598`](https://github.com/xbmc/xbmc/commit/51afb598e452ee93533f9107efe4c70716981ae0) [VideoDatabase] Keep the path cleanup's derived tables unmerged
- [`db018b21`](https://github.com/xbmc/xbmc/commit/db018b2123e2ec6078e9158a2c39c3bc0c9c3d90) [depends] Fix crossguid is rebuild even if already exist
- [`f513d8c6`](https://github.com/xbmc/xbmc/commit/f513d8c6e3d4b5a67a7cf4a1c0629b9129462e22) [guilib][video] Add tests for XML colors, profiler and geometry
- [`a6ee461b`](https://github.com/xbmc/xbmc/commit/a6ee461ba8f8b4c568994380a2e0528610ea61ac) [addons] Move manifest loading to tinyxml2
- [`d9998a81`](https://github.com/xbmc/xbmc/commit/d9998a8133b42c688aafd66526b72905f7abf8b8) [games] Move shader preset loading to tinyxml2
- [`2e62051c`](https://github.com/xbmc/xbmc/commit/2e62051c5a145aeff54ccc1620aff73871fc345f) [application] Move custom window loading to tinyxml2
- [`58874297`](https://github.com/xbmc/xbmc/commit/58874297a2f55b2e43f5801e2dea4b55614161e8) [guilib] Move colors, sounds and profiler XML to tinyxml2
- [`030655d5`](https://github.com/xbmc/xbmc/commit/030655d5f330a466debbff367c424a3775934fcd) [video] Move content geometry XML to tinyxml2
- [`05061f98`](https://github.com/xbmc/xbmc/commit/05061f980fd5866d4d06ed84cff45907e9552213) [music][video] Remove unused CXBMCTinyXML forward declarations
- [`58d149ea`](https://github.com/xbmc/xbmc/commit/58d149ea71e330b56703ded6959433814fd2917f) [events] Don't notify the event log window when there is no GUI
- [`fff73188`](https://github.com/xbmc/xbmc/commit/fff731880ba8ddc5d2bba133b89cec951df860c0) [video] Don't report a music video source's folders as not found
- [`7713a5a3`](https://github.com/xbmc/xbmc/commit/7713a5a32881830dcb5b77cea3f64b0a0a388b1d) [video] Log a summary once a library scan has finished
- [`76adbd16`](https://github.com/xbmc/xbmc/commit/76adbd16b77934e6af6df3d81b402ed46e30fcd6) [python] Free the proxy of an existing window
- [`78baeb17`](https://github.com/xbmc/xbmc/commit/78baeb17ad7b1401be1a272029e40e196b383543) [guilib] Allocate the glyph lookup table of each font style on use
- [`36f83ad3`](https://github.com/xbmc/xbmc/commit/36f83ad3ac2836549f4a14b11d28082b24ae85bb) [guilib] Split words longer than a line with a single shaping pass
- [`b44df4aa`](https://github.com/xbmc/xbmc/commit/b44df4aa2f8bd885684cf0727609edd9f5cb1cac) [GUIMediaWindow] Reload a library filter node through the node
- [`46140dc3`](https://github.com/xbmc/xbmc/commit/46140dc36270564b5492f7f903129adcaba78d0d) [Windows] Bump Effects11 to 11.30 and fix CMake config install dir
- [`b4a641c2`](https://github.com/xbmc/xbmc/commit/b4a641c26cc7066907ec90568bfc368baa6fba7f) Merge pull request #30265 from thexai/fix-crossguid-cmake
- [`fc98c48c`](https://github.com/xbmc/xbmc/commit/fc98c48c0aa857579895dbf773e703ddaa637f05) [bitstream] Use FFmpeg BSFs for Annex B conversion
- [`2284fec8`](https://github.com/xbmc/xbmc/commit/2284fec82584ff658f2e64a3c7bbc341539dcc3a) [utils] HevcSei: Stop at an SEI message that runs past the NAL
- [`fbaaebf1`](https://github.com/xbmc/xbmc/commit/fbaaebf1ec6329c476b11625a743245aabfd6d2a) [VideoPlayer] CC: Read the Annex B slice type from the slice header
- [`1a3f7124`](https://github.com/xbmc/xbmc/commit/1a3f71247a779aa07f6293751f2400abc57b4a67) [Bluray] Parse an E-AC-3 header at its sync word
- [`b7daca50`](https://github.com/xbmc/xbmc/commit/b7daca50d08f08fa85b5830521aec49faf372c9e) [utils] Add CBitReader
- [`14e46b10`](https://github.com/xbmc/xbmc/commit/14e46b10f029c709e76cce77619a70889f2cf723) Read CC, MAT, HEVC SEI and MPEG-2 headers with CBitReader
- [`cb358a9a`](https://github.com/xbmc/xbmc/commit/cb358a9a8300d32c9aa8b1b12bf75d4676887836) [utils] BitstreamConverter: Ignore an MPEG-2 sequence header cut short
- [`21fb31ee`](https://github.com/xbmc/xbmc/commit/21fb31ee721c1c986c15780a4af7dd77bae4b471) [VideoPlayer] WebCodecs: Read AV1 headers with CBitReader
- [`43c32d05`](https://github.com/xbmc/xbmc/commit/43c32d050e450a9e266b903cbd24e4418b77cfdc) [Bluray] Read M2TS headers with CBitReader
- [`f587ef7d`](https://github.com/xbmc/xbmc/commit/f587ef7dadeac9b54a257cc35bd1eb86293de1cc) Remove the replaced bit readers
- [`dc3df540`](https://github.com/xbmc/xbmc/commit/dc3df540e4368284c555ce065d8de9e5b6912306) [Bluray] Rename BitReader.h to ByteHelpers.h
- [`b38fe8b9`](https://github.com/xbmc/xbmc/commit/b38fe8b9d1ddb54a1698a210651df9d7c7a01437) Merge pull request #30365 from ksooo/guilib-wrap-long-words
- [`4cc0b8c8`](https://github.com/xbmc/xbmc/commit/4cc0b8c8f0438bf3471641f5e52051a2ed61ae64) Merge pull request #30356 from popcornmix/window-proxy-leak
- [`827060f3`](https://github.com/xbmc/xbmc/commit/827060f3b607eca55f38d9f546dae165b826f92d) Merge pull request #30357 from popcornmix/glyph-table-per-style
- [`40be2590`](https://github.com/xbmc/xbmc/commit/40be25908bc0322480b0dbbd30d00a177a69fc9c) [guilib] Keep font glyph textures alpha only until they hold an emoji
- [`a180da3e`](https://github.com/xbmc/xbmc/commit/a180da3ec890359f0de014d101540c04bec2dec9) Merge pull request #30257 from 78andyp/bitreader
- [`dd6384e8`](https://github.com/xbmc/xbmc/commit/dd6384e8e4c6003ccf5c46f6f592def5fbbf8ccb) Merge pull request #30221 from 78andyp/scans
- [`d222a139`](https://github.com/xbmc/xbmc/commit/d222a1391039f8edc975ce1b6012e9a20c26a522) [AudioEngine] PackerMAT: count the MAT start code in the first TrueHD frame
- [`a858d1e2`](https://github.com/xbmc/xbmc/commit/a858d1e2eaa8dc1c7d45299b9cd7661068c1bb2a) [GUIMediaWindow] Keep the library filter node when its load fails
- [`272e83c1`](https://github.com/xbmc/xbmc/commit/272e83c10f9346a97e73c615ed8a548f2ccc1fb5) [PVR] Coalesce queued epg tag changes per event
- [`7d57d391`](https://github.com/xbmc/xbmc/commit/7d57d3911d6b45f748a38b8d8f9708f93008c437) Merge pull request #30372 from thexai/effects11-11.30
- [`8ab2dc1d`](https://github.com/xbmc/xbmc/commit/8ab2dc1d5b0a8152b346461f7d1e1c5a17d35465) Merge pull request #30381 from shaneomac1337/fix-truehd-96k-mat-offset
- [`40a517b8`](https://github.com/xbmc/xbmc/commit/40a517b8f6cd4d00492dbb2173467ab92cc81b91) Merge pull request #30209 from clementperon/upstream/single-thread-filters
- [`8f7dfaa9`](https://github.com/xbmc/xbmc/commit/8f7dfaa91cbc5a50aa6639561113d0a4294946b2) Merge pull request #30368 from olympia/fix-library-filter-node-reload
- [`a01177bd`](https://github.com/xbmc/xbmc/commit/a01177bdcba648382c20041efa3250987d365efb) Merge pull request #30386 from smp79/epg-coalesce
- [`e629a81f`](https://github.com/xbmc/xbmc/commit/e629a81f3619a0449cebf2e5b1afca6f9424cdb9) Merge pull request #30359 from popcornmix/font-alpha-atlas
- [`bf6d02cf`](https://github.com/xbmc/xbmc/commit/bf6d02cf618302c49f6062c6a7af2de63946a658) [dbwrappers] MySQL: leave derived_merge on, except on MariaDB
- [`fcd3afcd`](https://github.com/xbmc/xbmc/commit/fcd3afcd88e0014482c7a02167c34a1a921acc81) [dbwrappers] MySQL: copy a database without its secondary indexes
- [`cd25bd27`](https://github.com/xbmc/xbmc/commit/cd25bd2779b593908c7a6065f735d10cd02b5293) Merge pull request #30239 from MikeSiLVO/mysql-connection-setup
- [`bffa625c`](https://github.com/xbmc/xbmc/commit/bffa625cc84860f241772d87a654844b98bebb60) Merge pull request #30280 from neo1973/tinyxml2/l1-loaders

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/a12dc19e...bffa625c)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261108-bffa625c-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261106-a12dc19e

**Homebrew Version:** `23.26.310`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-07 09:13:44 PST`

**Commits:** 83

### All Commits

- [`67487276`](https://github.com/xbmc/xbmc/commit/67487276888ed96b6ee8770deb09ac981068a47d) [gbm] Present without queuing ahead while a game is full screen
- [`f55d15d6`](https://github.com/xbmc/xbmc/commit/f55d15d6f682e084ea6f9612183b81b59e016655) [tvOS] Add HDR10 and HLG playback
- [`e67c2351`](https://github.com/xbmc/xbmc/commit/e67c235101c1d11e334098fcea3f7238e751c76e) [tvOS] Normalize compatible Dolby Vision HDR base layers
- [`75a116a6`](https://github.com/xbmc/xbmc/commit/75a116a6913641f303acc713a5e8edb1b1abf09e) [tvOS] Apply rotation to the HDR video layer
- [`e49e1280`](https://github.com/xbmc/xbmc/commit/e49e128085a3d34ae7265c92ddfb4f10e6b09b4d) [tvOS] Display HDR10+ content through its HDR10 base layer
- [`6f8d9315`](https://github.com/xbmc/xbmc/commit/6f8d9315f1818f4ccefb3c1ad6b6c9e4ec7928bf) [tvOS] Restore HDR video view controls
- [`cda9c8d6`](https://github.com/xbmc/xbmc/commit/cda9c8d6a1240fb2fc41cb628faff7fbc3f7e5ad) [tvOS] Capture native HDR video frames
- [`789a0fe6`](https://github.com/xbmc/xbmc/commit/789a0fe67ffdfc023543e7b1008a35645d43b38c) [tvOS] Include native HDR video in composite screenshots
- [`df54465e`](https://github.com/xbmc/xbmc/commit/df54465ec1d5541e3cfd1a06db9a5ef8d98accb7) [tvOS] Fix HDR range, refresh and preview geometry
- [`3cab5a94`](https://github.com/xbmc/xbmc/commit/3cab5a94065605aff7e4f025bd70d317d469946f) [tvOS] Stabilize the presented frame index during capture
- [`aa7ec424`](https://github.com/xbmc/xbmc/commit/aa7ec424e85933fd1e38a3343c35e619340852fb) [application] Drop the 200 ms sleep at the end of CApplication::Stop()
- [`2872e940`](https://github.com/xbmc/xbmc/commit/2872e9403649164da2678edde69c1ee5e85e0c0d) [BitstreamConverter] Reset SPS/PPS context on decode restart
- [`d596f2a2`](https://github.com/xbmc/xbmc/commit/d596f2a291b70e81329071f1172ceb73e8eae4aa) [tvOS] Clarify native video capture geometry
- [`76dcb02f`](https://github.com/xbmc/xbmc/commit/76dcb02f29ac620564b664c6bc49d4c6d39fa0ec) [tvOS] Separate capture scaling and translation
- [`7315ced0`](https://github.com/xbmc/xbmc/commit/7315ced0a2fd1329c3f6f2fe6554b55fd13bde2f) [Windows] Fix liblzo2 is rebuild even if already exist
- [`c1e965b6`](https://github.com/xbmc/xbmc/commit/c1e965b6793205dfd596bc00bcbd0096a2150d77) windowing/gbm: keep the vblank clock running through a modeset
- [`152b9707`](https://github.com/xbmc/xbmc/commit/152b97078d58602005b4ce689d03ecb422d4cdb2) [webOS] Transcode AAC when the stream format is unknown
- [`cd44181f`](https://github.com/xbmc/xbmc/commit/cd44181f7b0d59c0896b94067959d359485bb0dd) Games: Name the leaderboard a timer is timing
- [`18f16598`](https://github.com/xbmc/xbmc/commit/18f16598f2d3370d1696bfeb2a2cf50084857121) [application] Reopen the toast dialog while it is closing
- [`5aae1ef1`](https://github.com/xbmc/xbmc/commit/5aae1ef1814984249c08a179ee943bac02177142) [AudioEngine] Stop every playing copy of a sound
- [`0d8b2f91`](https://github.com/xbmc/xbmc/commit/0d8b2f91b9939d1e31a838d9f46ca03394a57ce9) [UPnP] Fix serving files after the path traversal fix
- [`c543b886`](https://github.com/xbmc/xbmc/commit/c543b886db7a1295dc7219bf44ac7a502e3dca8e) [VideoPlayer] Add ChapterOrSceneOrBigStep actions
- [`c279b23c`](https://github.com/xbmc/xbmc/commit/c279b23c2b66c317877b66a38a710f74186c725f) [keymaps][Estuary] Use ChapterOrSceneOrBigStep for up/down in videos
- [`e3d15f5e`](https://github.com/xbmc/xbmc/commit/e3d15f5e6e04c1cd7f5acd7693c598c9c8285443) [pictures] Play the moving part of Live Photos and Motion Photos
- [`2e41e020`](https://github.com/xbmc/xbmc/commit/2e41e0204c0d6b4a546069774c74df74b0536070) [Games] Show achievements earned before as locked in Encore mode
- [`e8803c29`](https://github.com/xbmc/xbmc/commit/e8803c29ee45b10d9ef147b27884c1c9c64f3b86) [Video][Stacks] Fix Play part always playing part 1 of a disc stack
- [`e1abdfb8`](https://github.com/xbmc/xbmc/commit/e1abdfb89045207f0c15605784b9893a210c35c0) [Video][Stacks] Keep next part bookmarks of disc stacks
- [`6fb368db`](https://github.com/xbmc/xbmc/commit/6fb368dbeae75980ad6ce39f1b2d0921e1cc35fa) [Video][Stacks] Resume a disc stack part played out of order at its position
- [`8ca93458`](https://github.com/xbmc/xbmc/commit/8ca93458fe5276120850068b5b2e6a2011cce956) [VideoPlayer][DVD] Record titles entered without reopening the demuxer
- [`43b39c26`](https://github.com/xbmc/xbmc/commit/43b39c2650fb1e41f49a4ec7b2edf7e175f154f3) [Video][Stacks] Mark a disc stack watched when its last part finishes
- [`521f0fcb`](https://github.com/xbmc/xbmc/commit/521f0fcb4cde8c2357bfe970780f0e92d9ab7967) [Video][Stacks] Show the resume part of a stack from its stack times
- [`6170432f`](https://github.com/xbmc/xbmc/commit/6170432fc25b01d24342570f9b019050c590960c) [Video][Stacks] Handle next part bookmarks in watched and Play part resume
- [`e784f89d`](https://github.com/xbmc/xbmc/commit/e784f89d9fdc9ac6c5acd6504a0f3f86ee0bb0ba) [Video][Stacks] Pass a part's resume state to the item it resumes
- [`b2e07be4`](https://github.com/xbmc/xbmc/commit/b2e07be47b1fb0f1a865289e7ef936368b20349f) [Video][Stacks] Keep the Play part resume offset for bookmarks without a state
- [`0eabcb21`](https://github.com/xbmc/xbmc/commit/0eabcb216699ea1cdb575dde1d88778f09914f13) [AudioEngine] ActiveAE: Keep passthrough muted while measuring sync
- [`ae02bdaa`](https://github.com/xbmc/xbmc/commit/ae02bdaab45b482f13e532f763c5766f318533a3) [Video][Database] Fix a clean of media whose parent path has gone.
- [`5b8af561`](https://github.com/xbmc/xbmc/commit/5b8af56143dea26a8a09234c1a53bdd97b763126) [Video][Database] Fix a clean asking about media of a source it can't name.
- [`43b394b0`](https://github.com/xbmc/xbmc/commit/43b394b0075d319c5bfde52b2992dd50cd7f3562) [Video][Database] Fix a clean missing media whose file has gone.
- [`9824fbfe`](https://github.com/xbmc/xbmc/commit/9824fbfeb2d1b60652ecf995b3f61138fadb10ab) [dbwrappers] Fix MySQL results never holding a NULL.
- [`d714ef65`](https://github.com/xbmc/xbmc/commit/d714ef65ef4af8eafe62d757ebd4abc564ad62f4) [Video][Database] Fix a clean removing media outside the sources that exists.
- [`d7132532`](https://github.com/xbmc/xbmc/commit/d713253289adafc01478fb7091478f9a309e69cd) [Video][Database] Fix a clean removing an episode through another folder of its show.
- [`0f2eb983`](https://github.com/xbmc/xbmc/commit/0f2eb9835abbb29b0548d12cb7d6cd2f92edbaee) RetroPlayer: Add run-ahead to hide a game's own input lag
- [`67316f04`](https://github.com/xbmc/xbmc/commit/67316f04277068dd2fb415fd878ca8c754eb8e9e) [Android] Queue lifecycle playback pause and resume
- [`3eeeb437`](https://github.com/xbmc/xbmc/commit/3eeeb437028aefc669934f980360e9c8e0272ac9) [fonts] Expand UnicodeSymbols to full Noto Sans Symbols 2
- [`81609157`](https://github.com/xbmc/xbmc/commit/816091570422514ddf36aef31d3eacbc0142ed67) Merge pull request #30139 from sunlollyking/gbm-vsync-survive-modeset
- [`4575cca6`](https://github.com/xbmc/xbmc/commit/4575cca621389679cd15300d31b231573b6e5ca6) Merge pull request #29442 from ldzhjn/codex/tvos-hdr-community
- [`a1b85ebc`](https://github.com/xbmc/xbmc/commit/a1b85ebccea966f030de47db75d034b3d2fb21f8) [Windows][Python] Fix ctypes callbacks in Xbox / UWP
- [`be757b99`](https://github.com/xbmc/xbmc/commit/be757b99f802874bb10bde6cf176aea2c68daa8b) [Video][Bluray] Read only NNNNN.mpls files as a disc's playlists
- [`93d509a1`](https://github.com/xbmc/xbmc/commit/93d509a125941e381a7306e7f1ce7e7c59778a0b) Merge pull request #30222 from sunlollyking/cheevos-encore-locked
- [`554db856`](https://github.com/xbmc/xbmc/commit/554db85660683ab2e82a3b6b103b450767cd90f8) Games: Turn on RetroAchievements hardcore mode
- [`f6f0b2ad`](https://github.com/xbmc/xbmc/commit/f6f0b2ad87e63b5447d306d9041683b68b37cdde) [VideoDatabase] Order cast members at the same position by actor
- [`4b748bb7`](https://github.com/xbmc/xbmc/commit/4b748bb763fa4aeeef2f4b51af1f82e8ce27ac1d) [VideoDatabase] Load the details of a list once per list, not per item
- [`abb574e2`](https://github.com/xbmc/xbmc/commit/abb574e21f818226ce37b19e0464e78997614ca7) [tests] TestBluray: fix C4828 warning from non-UTF-8 comment
- [`50662c31`](https://github.com/xbmc/xbmc/commit/50662c313100d7cd66eed6f5288a4601089c3925) Merge pull request #30155 from sunlollyking/runahead-xbmc-master
- [`9ff8905b`](https://github.com/xbmc/xbmc/commit/9ff8905bed0093e76c226295a25f67dde2143bdc) Merge pull request #29981 from sunlollyking/hardcore-enable
- [`fa7d945a`](https://github.com/xbmc/xbmc/commit/fa7d945a4e8e434f0b0206e28843a5585a6676fa) [VideoThumbLoader] Prefetch a list's art and stream details in batches
- [`f5e5c72c`](https://github.com/xbmc/xbmc/commit/f5e5c72c105f3ccb2676a3f1c2400bb98f98dd32) [guilib] CDirectoryProvider: prefetch a widget's art and stream details
- [`67e9811c`](https://github.com/xbmc/xbmc/commit/67e9811c364f6d03842168d443aeceba27ecf05e) [VideoThumbLoader] Load ratings, tags and unique ids for list items
- [`dc02bbe6`](https://github.com/xbmc/xbmc/commit/dc02bbe63c361a148b7a10b3be3dec1ae4a217f3) Merge pull request #29332 from garbear/pause-anr
- [`e859389a`](https://github.com/xbmc/xbmc/commit/e859389a1fab4539731528fc7ada988a3506b2c0) Merge pull request #30263 from ksooo/toast-reopen-while-closing
- [`7708faae`](https://github.com/xbmc/xbmc/commit/7708faae82621674f53c0c8e33477b646163e673) Merge pull request #30282 from ksooo/videoplayer-chapter-or-scene-seek
- [`9dafffb6`](https://github.com/xbmc/xbmc/commit/9dafffb68a25cb65774b7c5a2ff0c5d689c2eb88) Merge pull request #30279 from mskpluk/upnp-serve-root
- [`80c4855f`](https://github.com/xbmc/xbmc/commit/80c4855fccba09a1be3382b98aa086c93e65f524) Merge pull request #30193 from sunlollyking/leaderboard-tracker-title-master
- [`6ea76ce5`](https://github.com/xbmc/xbmc/commit/6ea76ce561fa3fa4b3309eb370aa251552f97d57) Merge pull request #30092 from 78andyp/dvdstackfixes
- [`0a443ed0`](https://github.com/xbmc/xbmc/commit/0a443ed009cd486e0e90922725883ac209708a34) Merge pull request #30318 from 78andyp/cleanfixes
- [`41d9b79d`](https://github.com/xbmc/xbmc/commit/41d9b79de57473b2a2645f47cb08866ebdaeca1d) Merge pull request #29551 from sunlollyking/gbm-game-low-latency
- [`0758b658`](https://github.com/xbmc/xbmc/commit/0758b65820b5db4be76e635b416822ae9ccae323) Merge pull request #30323 from garbear/add-glyphs
- [`3408d9c6`](https://github.com/xbmc/xbmc/commit/3408d9c69879734d27ea4e435b366d8e890d4d70) [cmake] Pass target processor to WindowsStore dependencies
- [`9e57b461`](https://github.com/xbmc/xbmc/commit/9e57b4610cf389a4e8c9e92e4de77fa28083d982) Merge pull request #30344 from thexai/fix-testbluray-utf8
- [`d91d1a21`](https://github.com/xbmc/xbmc/commit/d91d1a21216751454a32499dfd6062bbb4425847) Merge pull request #30332 from heit88/fix/passthrough-sync-mute
- [`a035b515`](https://github.com/xbmc/xbmc/commit/a035b51502e8985100e36e3566ba8c6462fc211d) Merge pull request #30276 from sunlollyking/ae-stop-every-sound-copy
- [`1de3240c`](https://github.com/xbmc/xbmc/commit/1de3240c5b7c748eb5e5c84e3f607101f7c7f975) Merge pull request #30339 from 78andyp/findfix
- [`a5f16f09`](https://github.com/xbmc/xbmc/commit/a5f16f0977bd37517229f9272d005c4dc8ff5ac7) Merge pull request #30240 from MikeSiLVO/video-library-lists
- [`4ecc4bd0`](https://github.com/xbmc/xbmc/commit/4ecc4bd0f95eeac3469591cf9039e8e1e5db2b2a) Merge pull request #30241 from MikeSiLVO/video-list-skin-details
- [`c8554101`](https://github.com/xbmc/xbmc/commit/c8554101d05c19480ab87a2f3f4556f37fb67b4a) Update translation files
- [`ff334be5`](https://github.com/xbmc/xbmc/commit/ff334be51e51bad4b79a2e544f9384d3a85a2840) Merge pull request #30354 from weblate/weblate-kodi-add-ons-skins-skin-estuary
- [`32574fb2`](https://github.com/xbmc/xbmc/commit/32574fb2dd270a4e7aa3f7e6020bfdd2c78b0609) Merge pull request #30353 from garbear/fix-uwp-addons
- [`6da5096f`](https://github.com/xbmc/xbmc/commit/6da5096f6a36531646b76422841fde7791778ac4) Merge pull request #30338 from thexai/fix-ctypes-callbacks-uwp
- [`8c9153e0`](https://github.com/xbmc/xbmc/commit/8c9153e04b94c9a31a4bc3335eeee2dbfe902955) Merge pull request #30205 from thexai/fix-lzo2-rebuild
- [`b3ab8548`](https://github.com/xbmc/xbmc/commit/b3ab85485bf7b4ffee423a8e125cf4dba7db21db) Merge pull request #30225 from sundermann/webos-adts-aac
- [`8e6f510c`](https://github.com/xbmc/xbmc/commit/8e6f510c0f8c61dffffe0ce6f6168437ab04e4b5) Merge pull request #30134 from rcorex/bitstreamconverter-reset-sps-pps-restart
- [`4bd9b927`](https://github.com/xbmc/xbmc/commit/4bd9b927c67bad2c205d9e236e69f21047dd8041) Merge pull request #30104 from kel-mo/app-stop-drop-sleep
- [`a12dc19e`](https://github.com/xbmc/xbmc/commit/a12dc19e8b25d6d35262464bc94412659fcd6a2e) Merge pull request #29804 from sunlollyking/slideshow-moving-photos

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/c61f3fd9...a12dc19e)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261106-a12dc19e-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261104-c61f3fd9

**Homebrew Version:** `23.26.308`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-05 11:16:55 PST`

**Commits:** 79

### All Commits

- [`811501ff`](https://github.com/xbmc/xbmc/commit/811501ff2a804764bcd40c8f5844c16e60a6f70e) [Android][Windowing][GLES] Tag HDR from transfer characteristic, not display metadata
- [`a6ed5b40`](https://github.com/xbmc/xbmc/commit/a6ed5b40184dbce570e80c8c17867f5c2a8b4fe3) [posix][filesystem] Fix Exists() for bare SMB server URLs
- [`fca682a2`](https://github.com/xbmc/xbmc/commit/fca682a23a6f9650d2ddbe55d77322a94e5a6d41) [macOS] Read USB interface class without opening its user client
- [`1cce58f6`](https://github.com/xbmc/xbmc/commit/1cce58f6a171255f69e680fff30d19b8e3c6bf2e) [capture] Tag SDR screenshots as sRGB
- [`7f6d8f85`](https://github.com/xbmc/xbmc/commit/7f6d8f85679d9cf8a63d1dae7c59cebd80966a6b) [macOS] Match USB interface lookup formatting
- [`06ea2cae`](https://github.com/xbmc/xbmc/commit/06ea2caecef53cce5c2d2c1750399161fa50431c) [Storage] Quote mount points for umount so the shell expands nothing.
- [`cd95fda2`](https://github.com/xbmc/xbmc/commit/cd95fda2b0b586e8f8a95549f70958d67b930446) [Disc] Stop playback and unmount a disc before opening its drive's tray.
- [`af95ff4c`](https://github.com/xbmc/xbmc/commit/af95ff4cbb563f35c1cd830b3d3882deacb2f645) [Bluray] Read on past a unit libbluray skips when playing without menus.
- [`3005d1da`](https://github.com/xbmc/xbmc/commit/3005d1da5569924b12dc94f8a60eac2e37d90465) AudioEngine: fix RAW passthrough A/V sync
- [`029a72f2`](https://github.com/xbmc/xbmc/commit/029a72f28cb01ae460fe265e19f9f5af2319dffc) [VideoInfoScanner] Don't delete a movie when its disc is scanned again.
- [`c33841fb`](https://github.com/xbmc/xbmc/commit/c33841fb31cbdfce439cd8b8961df34e3bea7073) [VideoDatabase] Find the movie of a disc image left without one.
- [`e63d67c7`](https://github.com/xbmc/xbmc/commit/e63d67c7aeb4fceb2491d92939479433a9fd5b84) [Video] Keep a movie whose refresh can't read its details.
- [`1bc27c18`](https://github.com/xbmc/xbmc/commit/1bc27c1803de78bb3ca7abd6c9ade1a6bf6a92f3) [Video] Look a refreshed movie up by the ids it already has.
- [`3cbda63c`](https://github.com/xbmc/xbmc/commit/3cbda63c620c8c5f7e3ed87ff5fba9c4a4d93e5d) [Video] Refresh each disc of a source once.
- [`b8b57ad0`](https://github.com/xbmc/xbmc/commit/b8b57ad03b1d0cd4f4eb0aa944b449db33c4392f) [Video] Drop a disc's number from a movie that spans discs again.
- [`4c8bdcf5`](https://github.com/xbmc/xbmc/commit/4c8bdcf5be1881f40077a9135ded5e753bd17ec8) [Video] Make the discs of a movie beside each other one movie.
- [`4ee1de99`](https://github.com/xbmc/xbmc/commit/4ee1de99597062e0ac0b6a927006965c193b41d9) [Video] Keep the assets a movie gained after it was listed in its refresh.
- [`ea1aa0e4`](https://github.com/xbmc/xbmc/commit/ea1aa0e4a878b978f6e5c795ece1b8748ab9bd2a) [Video] Keep the hashes of a refreshed movie's folders.
- [`b1a740a7`](https://github.com/xbmc/xbmc/commit/b1a740a7294ac5099cb0f656f8ceccc5974fbf91) [VideoInfoScanner] Hash a folder holding a disc rip the same each scan.
- [`762e3e21`](https://github.com/xbmc/xbmc/commit/762e3e2157d1bc30eb701ff24e1e553493bbfe2e) [VideoInfoScanner] Find the extras folders of discs whose extras are playlists.
- [`51c2e4f0`](https://github.com/xbmc/xbmc/commit/51c2e4f025ddd43711ee755f997ba037e3bba408) [VideoInfoScanner] Hash an extras folder added with its movie.
- [`3e6e8b67`](https://github.com/xbmc/xbmc/commit/3e6e8b673ea9087fbcabcd7b6e05bd60cabd6bc0) [Video] Test more of the refresh and scan of movies on discs.
- [`92206435`](https://github.com/xbmc/xbmc/commit/92206435ada610d87827a3e7f43c6c0bdd444f3f) [Video] Test refreshes that add the movie again.
- [`a53c5854`](https://github.com/xbmc/xbmc/commit/a53c5854739a5bb0ff8ca9714afdfb78ba66cb80) [Video] Look a refreshed tv show up by the ids it already has.
- [`488f5e54`](https://github.com/xbmc/xbmc/commit/488f5e542321b42e819add42f4c0b6624475e981) [Video] Keep the hashes of a refreshed episode's folders.
- [`6f50216a`](https://github.com/xbmc/xbmc/commit/6f50216ac3a7b03a3d731865ebb4b0bcca343c5e) [VideoTagLoaderNFO] Find the nfo beside a folder rip refreshed from its playlist.
- [`e049dff7`](https://github.com/xbmc/xbmc/commit/e049dff7527dc3dc1d092e6ba59daa015342c8a3) [VideoTagLoaderNFO] Find the nfo beside a folder rip of a movie with versions or extras.
- [`b9e1f93a`](https://github.com/xbmc/xbmc/commit/b9e1f93aaab9bc62d62b1bcff0ee6cd2a0696fad) [Video] Say which movie the discs of a movie become one with.
- [`a9300f1a`](https://github.com/xbmc/xbmc/commit/a9300f1a9a459fcb2bc97dc249df3dfaa7851e13) [Video] Refresh the disc of a movie merged into another before its turn.
- [`0212920d`](https://github.com/xbmc/xbmc/commit/0212920d5b4ae2e6fb615e6a9e8c3d15a43c335f) [depends] Split compiler arguments in Meson cross files
- [`db7ae0c0`](https://github.com/xbmc/xbmc/commit/db7ae0c0aec9d95cdbd9101fb38e239eb3e043bf) [depends] Fix GMP lshift_com configure tests for C23
- [`a9aaf72e`](https://github.com/xbmc/xbmc/commit/a9aaf72ebef9f6d877ac30443a46244262e2857a) [RetroPlayer] Guard border clamp helper on GLES
- [`67b535ad`](https://github.com/xbmc/xbmc/commit/67b535addbc8aaff8854b2f0bfd737153d4ad21b) [RetroPlayer] Use enum-based GLES border clamp extension checks
- [`b8f8815a`](https://github.com/xbmc/xbmc/commit/b8f8815a49ea26264ff6d529bc6c8090e084a6f9) [depends] Preserve compiler commands in ExternalProject environments
- [`9d35eadc`](https://github.com/xbmc/xbmc/commit/9d35eadc56cc35bda78530b520ceb2c178f79ef3) [test] Avoid folder-stack matches in trailer test paths
- [`cbd7bbe8`](https://github.com/xbmc/xbmc/commit/cbd7bbe8747db57d8e894237d67b3bcfd9ece660) [guilib] add support for msked groups
- [`075a377c`](https://github.com/xbmc/xbmc/commit/075a377c44d31f8014df9f5cd675c5addef15d2b) [guilib] Fix rotated masking-group rendering
- [`93cfcff1`](https://github.com/xbmc/xbmc/commit/93cfcff16d9d472a984ff2016f1c4528e4a74e07) [guilib] Propagate list items through masked groups
- [`ff3dcdc5`](https://github.com/xbmc/xbmc/commit/ff3dcdc5cb9f8791ec5155c64555dca1560ed143) [guilib] Add GLES support for masking groups
- [`12f66cc8`](https://github.com/xbmc/xbmc/commit/12f66cc8eb4e77774b29b7463eed4b3160eb9733) [guilib] Add D3D11 support for masking groups
- [`0a12bb01`](https://github.com/xbmc/xbmc/commit/0a12bb0113d4460e60e7642c609ed64476c4095a) [windows] run-tests: fail on a non-zero cmake result instead of only exactly 1
- [`4a53e69e`](https://github.com/xbmc/xbmc/commit/4a53e69e73d090b9760e0e9563d4ba17744cd3b9) Merge pull request #29498 from VuzzyM/raw-drop-sink-delay
- [`ae3dd68a`](https://github.com/xbmc/xbmc/commit/ae3dd68a138441acfa02874b8573c3378cc1cda5) [ActiveAE] Fix clock unit of visualization data timing
- [`34da49e3`](https://github.com/xbmc/xbmc/commit/34da49e31db7855017dcf28b301ab95407a9212c) Merge pull request #30185 from 78andyp/refreshfixes
- [`7a956a48`](https://github.com/xbmc/xbmc/commit/7a956a48b33fb26d72960274f995df9fecb70d53) [Video] Keep a bluray version's art beside BDMV, with the disc's art
- [`d831007a`](https://github.com/xbmc/xbmc/commit/d831007a6c610304df22af4df2f6ee7fc651230b) [Video] Keep the art of an episode on a disc beside BDMV/VIDEO_TS
- [`50c35103`](https://github.com/xbmc/xbmc/commit/50c3510381b654e42badea1c7cce5a2723573401) [Video] Find a bluray version's own subtitles
- [`0fffcdaa`](https://github.com/xbmc/xbmc/commit/0fffcdaae391ffe878c3b97ad768760dec7deb62) [Video] Look for a disc folder rip's trailer beside BDMV/VIDEO_TS
- [`5b598710`](https://github.com/xbmc/xbmc/commit/5b598710188886081893b7dc4f38aac43164bb98) [Video] Find a bluray version's own external audio
- [`1932c066`](https://github.com/xbmc/xbmc/commit/1932c0669dafb7fd49d6a8c627bf9382e7b6fea2) [Video] Offer a version's or episode's own art in Choose art
- [`ef886d57`](https://github.com/xbmc/xbmc/commit/ef886d5729b156f877998eb21ce0652b44af2fa9) [Video] Use all external audio for a bluray when its source does
- [`ef6b0caa`](https://github.com/xbmc/xbmc/commit/ef6b0caa8be653a9753f555977fd0fe19d0a4b76) [Video] Look for a disc's EDL beside BDMV/VIDEO_TS
- [`b478ad79`](https://github.com/xbmc/xbmc/commit/b478ad79394721259f3536483a02970209a31a7c) [Video] Only take movie-trailer for a movie with a folder of its own
- [`eeebb92d`](https://github.com/xbmc/xbmc/commit/eeebb92db5e275230d077c2eace3e946c1fe3de5) [Video] Find an episode's own subtitles, audio and EDL
- [`c19695a8`](https://github.com/xbmc/xbmc/commit/c19695a87c9ca7ca321d3f2d79b2fd4dbb2bfc6f) [Video] Offer an extra on a disc only its own subtitles and audio
- [`bf5d7d10`](https://github.com/xbmc/xbmc/commit/bf5d7d10d85664bdd51657489a7616979473c3c2) [Video] Don't take another episode's file for a disc in a folder named S02
- [`af6a8efa`](https://github.com/xbmc/xbmc/commit/af6a8efab77c4c32a7e27c1ba938aeab4ea549e8) [Video] Fix two comments in the art and trailer tests
- [`4afc120e`](https://github.com/xbmc/xbmc/commit/4afc120e004e9740149bbf2e30e4f8b40bddcf0b) [Video] Keep a disc's own files for an extra that is the whole disc
- [`3da9658b`](https://github.com/xbmc/xbmc/commit/3da9658ba5cb29bdd865f1391e1e479c01efeacb) [Video] Give each of a bonus disc's extras none of the disc's art
- [`0f4637d0`](https://github.com/xbmc/xbmc/commit/0f4637d0e57d2b34f4f1bdf77b0027f4fbf70a89) [Video] Offer no other video's plain art in Choose art
- [`44e7a28d`](https://github.com/xbmc/xbmc/commit/44e7a28dea82ebf45f4fd868c6fdd55c77d64f7d) Merge pull request #30304 from ksooo/activeae-viz-clock-unit
- [`d36044d7`](https://github.com/xbmc/xbmc/commit/d36044d71a5a71231091b38de4835791aa57ef96) [BackgroundInfoLoader] Test an item held twice
- [`33b81a14`](https://github.com/xbmc/xbmc/commit/33b81a14c613010cdeef3fb1fad03784d4af361b) [windows] Fail the build when cmake reports failure
- [`843c5fa9`](https://github.com/xbmc/xbmc/commit/843c5fa9a3b567087869c97a5e854afb7a19149e) [Video] Hold the list item while it is played
- [`3d005da5`](https://github.com/xbmc/xbmc/commit/3d005da5f50c3c5207afdc8f94f7cb42814560af) [Video] Hold the list item while its disc playlist is chosen
- [`635a5f7c`](https://github.com/xbmc/xbmc/commit/635a5f7c4b987937c4d15a07fed8ce340c2758a8) Merge pull request #30302 from xbmc/fix/windows-run-tests-failures
- [`36feb3b1`](https://github.com/xbmc/xbmc/commit/36feb3b1895395b760389b09a240632f8652737e) Merge pull request #30002 from 78andyp/artlocation
- [`bbe78db2`](https://github.com/xbmc/xbmc/commit/bbe78db24f036bae9e0099840c0d6e12ce44d720) Merge pull request #29823 from garbear/stencil-clip2
- [`0c9c8284`](https://github.com/xbmc/xbmc/commit/0c9c8284bfa517a557f3b89ac69765de555fdd52) Merge pull request #30208 from xbmc/fix/windows-build-fail-on-cmake-error
- [`8570fb64`](https://github.com/xbmc/xbmc/commit/8570fb64b0f8803a963fedefe5cb827abab485ed) Merge pull request #30293 from garbear/fix-gles-border-clamp
- [`3e52b7f5`](https://github.com/xbmc/xbmc/commit/3e52b7f5a37893b0e858bee932034aeb19bbba1e) Merge pull request #30292 from garbear/fix-depends-c23
- [`d90d1337`](https://github.com/xbmc/xbmc/commit/d90d1337d0faaf24d76c1e69fc515d1cae6cdf7a) [Video] Hold the list item while it is updated from a message
- [`f542826b`](https://github.com/xbmc/xbmc/commit/f542826b25a6a1cee494146093e7a513dd201e97) Merge pull request #30153 from keithah/codex/macos-usb-registry-current
- [`2c57eda9`](https://github.com/xbmc/xbmc/commit/2c57eda9be770ee8e9984931ba3dae1e9bd75604) Merge pull request #30298 from garbear/fix-trailer-test
- [`95cc298b`](https://github.com/xbmc/xbmc/commit/95cc298bd0fa4789831b5a59eeb97830072fc9aa) Merge pull request #30158 from sunlollyking/screenshot-sdr-srgb
- [`e3b0c184`](https://github.com/xbmc/xbmc/commit/e3b0c18450bf8a6d9129642f4371a03c72371646) Merge pull request #30313 from olympia/video-thumb-loader-play-update-race
- [`e7ead100`](https://github.com/xbmc/xbmc/commit/e7ead100967c9221ddf95568c6a7e970ed82dd5d) Merge pull request #29078 from sasha-spb-ru/android-egl-hdr-detection
- [`06494fe5`](https://github.com/xbmc/xbmc/commit/06494fe52ad41d55448ec9a8bd2af5b8a6f278d3) Merge pull request #30223 from 78andyp/eject
- [`c61f3fd9`](https://github.com/xbmc/xbmc/commit/c61f3fd9e2464a1ac79d0acb34191c55ac4cfca9) Merge pull request #30087 from sasha-spb-ru/smb-exists-server-url

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/159ed6cd...c61f3fd9)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261104-c61f3fd9-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261103-159ed6cd

**Homebrew Version:** `23.26.307`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-03 10:53:00 PST`

**Commits:** 41

### All Commits

- [`9f35f855`](https://github.com/xbmc/xbmc/commit/9f35f8559f616dec64bfb6354b0c9dbae816d40c) FFmpegImage: Decode the primary video stream
- [`172af4ab`](https://github.com/xbmc/xbmc/commit/172af4ab0ed15232faad90edfa716fe4c61db287) FFmpegImage: Split frame decoding from the frame properties
- [`58a74616`](https://github.com/xbmc/xbmc/commit/58a746160fccc2375dc5b00c093529b30de4b579) FFmpegImage: Composite HEIF and AVIF tile grids
- [`f3b62447`](https://github.com/xbmc/xbmc/commit/f3b62447b2a5eef3be18d14a017b655e6328bd7c) FFmpegImage: Apply the rotation of tile grids
- [`9fe55278`](https://github.com/xbmc/xbmc/commit/9fe55278ba14e1ffba9e1c0b672b25054e3ad2c7) [VideoPlayer] Only mark a subtitle stream demuxer-disabled if the demuxer honours it
- [`06004405`](https://github.com/xbmc/xbmc/commit/0600440513b4735d6eaad809647f17caaf50ab8d) [utils] Add charset tests for CXBMCTinyXML
- [`04cf2725`](https://github.com/xbmc/xbmc/commit/04cf27250916f2d3a8c86c2a08da38aaf2d62a90) [utils] CXBMCTinyXML2: add charset detection
- [`946f2850`](https://github.com/xbmc/xbmc/commit/946f28506cee8162fd8db07ee5d991fc101d242f) [AudioEngine][CAEStreamParser] Do not sync on a DTS-HD frame with no type
- [`5f6005e2`](https://github.com/xbmc/xbmc/commit/5f6005e257a34b3caf176ec3b47ffbc91e2917fc) [AudioEngine][CAEStreamParser] Wait for the DTS-HD asset sync before classifying
- [`e2fe395d`](https://github.com/xbmc/xbmc/commit/e2fe395d2abede5323ecb069a7bb12cc3adc67fe) [Games] Lead a worse leaderboard attempt's toast with the best score
- [`9b976e9b`](https://github.com/xbmc/xbmc/commit/9b976e9b4a0235a799fe63c8402c9ea5d345a5cd) RetroPlayer: Run the game in step with the screen
- [`3d2dc109`](https://github.com/xbmc/xbmc/commit/3d2dc109434985eb02c35b3aba91e5059e2a4eb8) [fonts] Add UnicodeSymbols fallback font
- [`3870a6cb`](https://github.com/xbmc/xbmc/commit/3870a6cbd99462b28591883f0219071311343b62) [guilib] Add shared Unicode symbol font fallback
- [`d620f565`](https://github.com/xbmc/xbmc/commit/d620f56541804d6d38ea639c339c80a92c38952e) [VideoPlayer] Keep Blu-ray menu overlays separate from subtitles
- [`8a81ff17`](https://github.com/xbmc/xbmc/commit/8a81ff17185fe3f42dd3043a4002dd3e9553d2ed) [VideoPlayer] Keep Blu-ray menu overlays across flushes
- [`46ea4776`](https://github.com/xbmc/xbmc/commit/46ea47768424c816b126ede9c1a7b10156ed071d) [VideoPlayer] Close the player controls when a Blu-ray opens a menu
- [`fbe019aa`](https://github.com/xbmc/xbmc/commit/fbe019aadab459aaa6b117dc19a4349871997992) [Bluray] Don't read past the end of the BD-J overlay image
- [`f6e5702a`](https://github.com/xbmc/xbmc/commit/f6e5702a658e045a172f0676caba13d09212032b) [games] Rename ReleaseStatus::DEBUG to DEBUG_BUILD
- [`8d1e9245`](https://github.com/xbmc/xbmc/commit/8d1e9245d6f2457901eba0450f1be52b27b262ed) [games] Name regions by Kodi's territories
- [`de1685e3`](https://github.com/xbmc/xbmc/commit/de1685e353cc21f1075f6cf4f875bdef05799b11) [cmake] FindCCache: probe ccache as cl.exe with /help instead of /?
- [`89699a68`](https://github.com/xbmc/xbmc/commit/89699a68b230bddcfdb252b98b84b3583492b50c) Merge pull request #30268 from clementperon/ccache-msvc-probe
- [`fa60598d`](https://github.com/xbmc/xbmc/commit/fa60598db0f9e0f21b674fc8ea8c04ca03fac5fd) [windows] run-tests.bat: fail when kodi-test reports failing tests
- [`8abc5a37`](https://github.com/xbmc/xbmc/commit/8abc5a37f6cfad2b6dd57c285f89c3c5760ed3b1) [windows] run-tests.bat: let the caller choose the build configuration
- [`132400ba`](https://github.com/xbmc/xbmc/commit/132400bafa36f2315bd998271de850caef74c150) [docs] Replace scons with pugixml in waylandpp build dependencies
- [`6a26de1e`](https://github.com/xbmc/xbmc/commit/6a26de1efa2d908d020eec39f9a2c06d554d49a4) Merge pull request #30228 from 78andyp/menus
- [`679ee23a`](https://github.com/xbmc/xbmc/commit/679ee23ab1609e76073a18d0ef84e880872cd061) Merge pull request #30264 from sunlollyking/docs-waylandpp-pugixml
- [`8689fda3`](https://github.com/xbmc/xbmc/commit/8689fda309fdf26e820d4495bd10c086a7ad1933) [windows] make-addons.bat: pass add-on patterns through to CMake
- [`0e033a82`](https://github.com/xbmc/xbmc/commit/0e033a82a53c7f4987014f007d73fb2372365ecd) Merge pull request #30152 from neo1973/tinyxml2/p0-charset
- [`aad001a6`](https://github.com/xbmc/xbmc/commit/aad001a6be1056a77d22e9fe4329d2d496ec710d) Merge pull request #30206 from garbear/unicode-symbols
- [`a620d157`](https://github.com/xbmc/xbmc/commit/a620d157300a467901a369d45b6631c2eee3b790) [games] Show games by their titles in the Games window
- [`3f4312ea`](https://github.com/xbmc/xbmc/commit/3f4312eaf49ab0c6d2f04ee8aed5a54efa9751e4) Merge pull request #30270 from clementperon/windows-buildsteps-ci
- [`ce93c7f3`](https://github.com/xbmc/xbmc/commit/ce93c7f3283169097fadcf60567524ff2865f946) Merge pull request #30218 from cinema-ONE/dts-null-type
- [`612a920c`](https://github.com/xbmc/xbmc/commit/612a920cc376c58309cfb75d8ed3195d4a0f5a13) RetroPlayer: Free the textures of renderers that are no longer drawn
- [`121b18d6`](https://github.com/xbmc/xbmc/commit/121b18d602d24e74aa23c823fa645f225746f9e2) Merge pull request #30090 from smp79/subs-fix
- [`36aefddf`](https://github.com/xbmc/xbmc/commit/36aefddf94ece6702b43686a37d8875dd6762bc1) Merge pull request #30125 from sunlollyking/games-file-names
- [`536575c6`](https://github.com/xbmc/xbmc/commit/536575c6ef8a27f87ff46a3b81d00dc0deaf77c9) Merge pull request #29552 from sunlollyking/retroplayer-display-paced
- [`948f88c3`](https://github.com/xbmc/xbmc/commit/948f88c34398ad6cff9febc9f7b1f9b0899c2e9a) Translated using Weblate (Swedish (sv_se))
- [`87fc1ab5`](https://github.com/xbmc/xbmc/commit/87fc1ab515f91978ded66c85a08de100baf5d41e) Merge pull request #30297 from weblate/weblate-kodi-add-ons-skins-skin-estuary
- [`1f53c6b0`](https://github.com/xbmc/xbmc/commit/1f53c6b0d950ec727bfbd5c1665a33aba7db4481) Merge pull request #30176 from sunlollyking/retroplayer-release-unused-renderers
- [`94ecb53f`](https://github.com/xbmc/xbmc/commit/94ecb53f72bd2df3780418c989aa6cae53b059bf) Merge pull request #30224 from sunlollyking/games-scoreboard-best-first
- [`159ed6cd`](https://github.com/xbmc/xbmc/commit/159ed6cd1515d7825309b390a945dab32904ce70) Merge pull request #29931 from kel-mo/ffmpegimage-tile-grid

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/3eff8d52...159ed6cd)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261103-159ed6cd-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261101-3eff8d52

**Homebrew Version:** `23.26.305`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-11-01 09:27:22 PST`

**Commits:** 40

### All Commits

- [`9a21a0fc`](https://github.com/xbmc/xbmc/commit/9a21a0fc8c0bbc49da4d60a9711f3501e46667de) [VideoPlayer] Detect EDL edits on the current time, not the last play state
- [`e7e395c0`](https://github.com/xbmc/xbmc/commit/e7e395c052b9e167a86ce64f4e07f93932d4c85b) [VideoPlayer] Drop all pictures before the target of an accurate seek
- [`6de6e7e9`](https://github.com/xbmc/xbmc/commit/6de6e7e905533cb784edc4a4e25e79dd0706f14d) [VideoPlayer] Skip commercial breaks ahead by the display latency
- [`69078749`](https://github.com/xbmc/xbmc/commit/6907874961696fffe1626904c93fd739f9e6e5f1) [docs] Add security policy
- [`61fb689f`](https://github.com/xbmc/xbmc/commit/61fb689f090508db4dd8c790fa97dad1df316276) [filesystem] Skip redundant stats for extensionless and stack paths
- [`2d750aa7`](https://github.com/xbmc/xbmc/commit/2d750aa78e2eb75c9da32bf023b9f600a7d3dc4b) [python] Empty the callback queue when Python shuts down
- [`c6efdf74`](https://github.com/xbmc/xbmc/commit/c6efdf741536000a2821958cbe7a3f7f271f3603) [AudioEngine] Negotiate XAudio2 sample rates using device capabilities
- [`9171de02`](https://github.com/xbmc/xbmc/commit/9171de027662e5c9e62821d6dba503a98eccdad4) [Video][Database] Repair versions turned into extras by upgrades < v131
- [`3e428f02`](https://github.com/xbmc/xbmc/commit/3e428f02432cd7de818d501198da73de00bbb386) [Games] Let the mouse play a mouse in a controller port
- [`12e1fd89`](https://github.com/xbmc/xbmc/commit/12e1fd89ecd23a4a8f61bc4a65c503c4afaa0f23) [settings] Migrate video version scanning preference
- [`e6bbcc89`](https://github.com/xbmc/xbmc/commit/e6bbcc89634784df740689d82b0c12380ad0f319) [addons] Fix lock inversion during add-on enumeration
- [`7b2f1b90`](https://github.com/xbmc/xbmc/commit/7b2f1b900d518b3f486682590151f75eb225489c) [PR 30207] [win32] Guard audio notifications when ActiveAE is unavailable
- [`df3e81be`](https://github.com/xbmc/xbmc/commit/df3e81bed824628dfc923dd8c4decbef9f457e7d) [docs] Address security policy review comments
- [`5085cc4a`](https://github.com/xbmc/xbmc/commit/5085cc4a29ab4e0aed23ecda34535ce446ad0770) [VideoPlayer] Seek past commercial breaks that are still to be skipped
- [`5611f1be`](https://github.com/xbmc/xbmc/commit/5611f1be5d9fbef63b915df4a8496029c5be9649) [cmake][addons] Package each Windows add-on in a folder of its own
- [`67edc64a`](https://github.com/xbmc/xbmc/commit/67edc64ac803a8599384b625009e14e99367f160) [Games] Fix an empty leaderboard after submitting a score
- [`0a62df0f`](https://github.com/xbmc/xbmc/commit/0a62df0f35e7ed7993e46b99979b86712eb927ef) [VideoInfoScanner] Test a bluray folder rip only with libbluray.
- [`429f3a7f`](https://github.com/xbmc/xbmc/commit/429f3a7fdf08d5de6c8f44ffb0ca7f2caade048d) [guilib] Keep dirty regions longer when visualizing them
- [`af27e382`](https://github.com/xbmc/xbmc/commit/af27e3828f061f91617f0df3ba0ef388b017f45c) [Games] Show every achievement being attempted
- [`b5f1cd71`](https://github.com/xbmc/xbmc/commit/b5f1cd71c50fa3fc6488403c9f77aff895c1de44) Merge pull request #30133 from clementperon/security-policy
- [`93fe26d3`](https://github.com/xbmc/xbmc/commit/93fe26d35597702d86723b07dab2da41000dc2f0) Merge pull request #30231 from clementperon/upstream/bluray-scan-test-guard
- [`a6b83b09`](https://github.com/xbmc/xbmc/commit/a6b83b09efc358d9ebfba6d7caa470260525d644) [depends][python3] drop the iOS patches Python 3.14.10 already has
- [`c1fd9435`](https://github.com/xbmc/xbmc/commit/c1fd94351968125819a7e2419bb451c08a1be1d0) Merge pull request #30232 from neo1973/fix-dirtyregions-visualize-age
- [`ea0d7088`](https://github.com/xbmc/xbmc/commit/ea0d7088466d01bf28b6c2001e22d3c8b08d1f51) [RetroPlayer] Restore a savestate at the size it was made at
- [`9dfa1a7e`](https://github.com/xbmc/xbmc/commit/9dfa1a7e309ce7671e8e5f36ee133f95ffa26fe7) Merge pull request #30236 from clementperon/depends-python-ios-patches
- [`9fd19019`](https://github.com/xbmc/xbmc/commit/9fd190199c4f33e09797a4a0b5c08d9dca0f6640) [games][tests] Bypass the directory cache when listing special://temp
- [`d1b41ac1`](https://github.com/xbmc/xbmc/commit/d1b41ac1ea63632408bfd5a3b2696bd2739096e8) Merge pull request #30211 from sunlollyking/games-mouse-on-controller-port
- [`b1d06518`](https://github.com/xbmc/xbmc/commit/b1d065187fc5924a1910c44fccbf4346050f6808) Merge pull request #30200 from garbear/fix-deadlock
- [`b58532e3`](https://github.com/xbmc/xbmc/commit/b58532e3ee4535a064c0f7f7f9e47f6ecbdcba06) Merge pull request #29943 from 78andyp/upgrade
- [`72bbaece`](https://github.com/xbmc/xbmc/commit/72bbaecef5d76652e6bbe63bbf3391524fd05be4) Merge pull request #30160 from garbear/fix-video-migration
- [`94c180c6`](https://github.com/xbmc/xbmc/commit/94c180c6cf8d07ffcddadf554110f38997974984) Merge pull request #30165 from garbear/skip-dir-stat
- [`d9509968`](https://github.com/xbmc/xbmc/commit/d9509968a408fc55b1c0631cdfd763de1cba2b5e) Merge pull request #30207 from garbear/fix-ae-notify
- [`7c9b76d9`](https://github.com/xbmc/xbmc/commit/7c9b76d9ad1782397d45bee76d2081383cb885b7) Merge pull request #30131 from ksooo/videoplayer-edl-commercial-skip
- [`9f3cde6f`](https://github.com/xbmc/xbmc/commit/9f3cde6fbc1357753a358c7a02375b1fc65abeef) Merge pull request #30186 from sunlollyking/addons-windows-package-folder
- [`6d2ac9c0`](https://github.com/xbmc/xbmc/commit/6d2ac9c048103aa750201a5227d11d65802ac34c) Merge pull request #30189 from garbear/fix-xaudio-sr
- [`38cdfefb`](https://github.com/xbmc/xbmc/commit/38cdfefbd844dcaa23344b9c187377e8da25bd93) Merge pull request #30183 from sunlollyking/python-callback-queue-exit
- [`4fd05c7e`](https://github.com/xbmc/xbmc/commit/4fd05c7e5cdeca72a083dc424640cc8103f0e936) Merge pull request #30229 from sunlollyking/leaderboard-standings-refresh
- [`3afaf0de`](https://github.com/xbmc/xbmc/commit/3afaf0dea3ec2290b028fe18e701154dd4d436b6) Merge pull request #30244 from sunlollyking/savestate-load-size
- [`0a85d0a3`](https://github.com/xbmc/xbmc/commit/0a85d0a3d82165a215e6cc1f538471be20b5d22b) Merge pull request #30246 from clementperon/fix-gamefileidentity-dircache
- [`3eff8d52`](https://github.com/xbmc/xbmc/commit/3eff8d522011e84c40fce07b3f63daa323b19bc1) Merge pull request #30201 from sunlollyking/challenge-indicators

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/faa2ab57...3eff8d52)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261101-3eff8d52-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261031-faa2ab57

**Homebrew Version:** `23.26.304`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-31 09:36:34 PDT`

**Commits:** 58

### All Commits

- [`ba206368`](https://github.com/xbmc/xbmc/commit/ba20636846e00ec6d18dd58005f7d9bddd107e7f) [pictures] Read only a JPEG's metadata, not its image data
- [`427c4fdb`](https://github.com/xbmc/xbmc/commit/427c4fdb40d8117167f6b8b87558dbd0202f05b4) [guilib] Keep dirty regions independently of the buffer age
- [`85a67f8b`](https://github.com/xbmc/xbmc/commit/85a67f8b79b832d51ef4d33e814f9f23042a9b1d) [guilib] Only mark the changed items dirty when a container moves focus
- [`6efd0da5`](https://github.com/xbmc/xbmc/commit/6efd0da58880f0bffda5a73848c9955b55f45d64) [guilib] Include the alignment offset in the grouplist render region
- [`4b0dddd5`](https://github.com/xbmc/xbmc/commit/4b0dddd558062d54f91a1acd93070b4c39438e1c) [Android] Preserve 64-bit system memory values
- [`7f96f2ce`](https://github.com/xbmc/xbmc/commit/7f96f2ce29b9101e385c9ee4c2373c877d284901) [addons] Preserve memory values until unit conversion
- [`aee5761b`](https://github.com/xbmc/xbmc/commit/aee5761b14dd73e05547a8fff9be929f8b5cccb5) [utils] Utf8Utils: Fix validation of 4-byte sequences starting with F0
- [`58ccd202`](https://github.com/xbmc/xbmc/commit/58ccd2025fe16682cd60b83417154f0279d8c6c3) [utils] CharsetConverter: Don't truncate text at emoji on Darwin
- [`faaa2d32`](https://github.com/xbmc/xbmc/commit/faaa2d321d52df9fdb9561c32db7cc22d4243d6c) [guilib] Keep characters beyond U+FFFF in rendered text
- [`76b2fc72`](https://github.com/xbmc/xbmc/commit/76b2fc72099bf092b8b9eec0466dba2960fb9f87) [utils] CharsetConverter: Keep emoji sequences intact in BiDi conversion
- [`1524ecd7`](https://github.com/xbmc/xbmc/commit/1524ecd7cb25ac4b0f79096cdeee2aa0756c468f) [media] Add Twemoji Mozilla font
- [`f55c4c91`](https://github.com/xbmc/xbmc/commit/f55c4c9151ee364c95071bdd0186845611ffa74d) [guilib] Fall back to the emoji font for missing glyphs
- [`981b5cbe`](https://github.com/xbmc/xbmc/commit/981b5cbe516ee1e83bc5c582484dd548469eabeb) [guilib] Render emoji in their own colors
- [`20236c0b`](https://github.com/xbmc/xbmc/commit/20236c0b9b6c5186deb866fd0704479081b34a3b) [guilib] Don't mark hidden controls dirty for their animations
- [`5fbd06d1`](https://github.com/xbmc/xbmc/commit/5fbd06d1fd4097f21a83d40c86fa390d4933df04) [android] CPUInfo: report Kodi's own CPU usage per core
- [`f06ab312`](https://github.com/xbmc/xbmc/commit/f06ab312e5a042463f9962cba3b9dd8c172db04b) Widen operands before multiplications assigned to larger types
- [`fa7876d4`](https://github.com/xbmc/xbmc/commit/fa7876d480b2d88777abb28e2fef4287742ad8c9) [network] Fix IPv6 port range check in CPosixUDPSocket::CheckIPv6
- [`38685bcd`](https://github.com/xbmc/xbmc/commit/38685bcd076af2d571a21c2ef8fa7eb9f9efe9e3) [pvr] Fix unsigned subtraction in HasNonRecordingTimers
- [`b7a603de`](https://github.com/xbmc/xbmc/commit/b7a603de337c862a80fc3cf896a285e9d6bea665) [upnp] Fix format specifier in ProcessSubscribeResponse log prefix
- [`10fd0dc7`](https://github.com/xbmc/xbmc/commit/10fd0dc77d11b29de576caebd04c527464ff8c27) Fix new/free mismatches
- [`08fbb5fc`](https://github.com/xbmc/xbmc/commit/08fbb5fc9e49cee8a9ccf4a6d71e47731dc74e6e) [webinterface] Harden URL parameter validation in videoPlayer.html
- [`72deff59`](https://github.com/xbmc/xbmc/commit/72deff59315212c74af472221f5ed394be0cc80d) [ci] Restrict GITHUB_TOKEN permissions in SonarQube workflow
- [`239ae7f2`](https://github.com/xbmc/xbmc/commit/239ae7f2d5416129aa210aeff8b9025329302393) [webinterface] Escape all brackets in getParameterByName
- [`c9197d83`](https://github.com/xbmc/xbmc/commit/c9197d8338c7f817ed088a8eb5197b232730c79e) [utils] Decode lossless URI filenames in titles
- [`f1e8fe75`](https://github.com/xbmc/xbmc/commit/f1e8fe7567e0e85c8aecb88b0344cd334b377dca) [depends] Bump Python to 3.14.10
- [`f7e580c2`](https://github.com/xbmc/xbmc/commit/f7e580c2ffbce63635f75053db4385fadf43f70e) [gui] Skip legacy filter options for lossless URIs
- [`93464bb6`](https://github.com/xbmc/xbmc/commit/93464bb602b5201c62bd801dd4de3a0573dcce62) [gui] Clang-format media source validation condition
- [`5660c3c9`](https://github.com/xbmc/xbmc/commit/5660c3c9d5fb8cb4e361fc4dd15053233201376d) [Video] Find a movie's nfo when refreshing it from its folder
- [`9a63ddab`](https://github.com/xbmc/xbmc/commit/9a63ddab265b5bea0a54009fd14e8dbd963c899a) [Video] Stop the thumb loader before the list item is read
- [`aa0fc6b2`](https://github.com/xbmc/xbmc/commit/aa0fc6b2d6c9d47d27319fcf89850a6c1f1a46dc) [Video] Do not take an unmatched copy of the list item for the movie
- [`5df166f0`](https://github.com/xbmc/xbmc/commit/5df166f042b5d3f935b4fd0884814861a16ed104) [VideoPlayer] Don't flush on a Blu-ray playlist stop while opening the demuxer
- [`9d82ebaf`](https://github.com/xbmc/xbmc/commit/9d82ebaf5d9636066e8a4f5a4d2fb7dab207c3c1) fixed: list local drives when browsing for a subtitle
- [`49904419`](https://github.com/xbmc/xbmc/commit/49904419e40a8c410b4c92bdc7c54275ca961cae) [Subtitles] Add the item folder to the subtitle browser root
- [`e60a2c62`](https://github.com/xbmc/xbmc/commit/e60a2c625bc0ff46d435f629d8230b5cecf593b5) Merge pull request #30170 from olympia/fix-video-refresh-folder-nfo
- [`cb89aacc`](https://github.com/xbmc/xbmc/commit/cb89aaccb9b2ac7e9822ec556ac776690e0d8982) Merge pull request #30190 from olympia/video-targeted-refresh-fixes
- [`ecbe4b81`](https://github.com/xbmc/xbmc/commit/ecbe4b8127ff82c44d489db9b6d5ced1ab6cff99) Merge pull request #30162 from thexai/python-3.14.10
- [`71280bd7`](https://github.com/xbmc/xbmc/commit/71280bd74076f1b6f747a3bc03c6b84ff4f8b76d) Merge pull request #30114 from kontell/fix/android-memory-status
- [`7b12e7be`](https://github.com/xbmc/xbmc/commit/7b12e7be164ddee838efb1d6272c720b5e23b187) Merge pull request #30132 from isarrider/android-cpu-usage
- [`adffd930`](https://github.com/xbmc/xbmc/commit/adffd93027ff41a9f17a564b1af3e65bd6a946fb) [RetroPlayer] Browse video filters by category
- [`9c2c2b3c`](https://github.com/xbmc/xbmc/commit/9c2c2b3cb71c83a569c30fd5daafde2dd8800afc) Merge pull request #30034 from ksooo/emoji-support
- [`8fda5587`](https://github.com/xbmc/xbmc/commit/8fda558703078697b949c1b612a181e15ffcec93) [tests] Stabilize TCP server tests on Windows
- [`4b139d9f`](https://github.com/xbmc/xbmc/commit/4b139d9f8ba91cbba14ab341251915ed0756e68f) Merge pull request #29813 from sunlollyking/pictures-exif-header
- [`09907b39`](https://github.com/xbmc/xbmc/commit/09907b391a3a514ca99544417b0439a588aa0089) Merge pull request #30084 from sunlollyking/shader-categories-master
- [`278d5bb4`](https://github.com/xbmc/xbmc/commit/278d5bb40e2e4c7dc9f7281f0b723756981628cc) Merge pull request #30174 from garbear/fix-tcp-windows
- [`af9ff93d`](https://github.com/xbmc/xbmc/commit/af9ff93d022fedceaff6b5a256b3a8345f4263d5) Merge pull request #30159 from garbear/lossless-uris
- [`eac86e36`](https://github.com/xbmc/xbmc/commit/eac86e3655e1f74d805705a797c0928c24a53bf8) [Video] Skip the local information question if the answer has no effect
- [`7e4f39d2`](https://github.com/xbmc/xbmc/commit/7e4f39d2b70dcc3abfd97e9e8f8e1b4785f8d617) Merge pull request #30033 from 78andyp/subtitles
- [`6014cd8b`](https://github.com/xbmc/xbmc/commit/6014cd8b9ef38297a488567f1e1ec23c20da0e96) Merge pull request #30169 from olympia/fix-video-refresh-nfo-prompt
- [`6220ac2a`](https://github.com/xbmc/xbmc/commit/6220ac2a28afa9d713eaaa779b64eb0a725772d2) [BackgroundInfoLoader] Allow an item to be held back from the loader
- [`29870e8a`](https://github.com/xbmc/xbmc/commit/29870e8a30dd809ac26efe57ff28e661384c85af) [Video] Hold the list item while the information dialog is open
- [`2f091e12`](https://github.com/xbmc/xbmc/commit/2f091e12ba0910ee02e9e8ca9b766eb64ae1e236) [Video] Hold the list item while it is managed
- [`3e272339`](https://github.com/xbmc/xbmc/commit/3e2723398a197c18452e0c44ab4924c105829f9f) Merge pull request #30197 from olympia/video-thumb-loader-dialog-race
- [`db8b2562`](https://github.com/xbmc/xbmc/commit/db8b2562ad71f1a1a9ae1bcba946c6d31f5359c2) Merge pull request #30049 from neo1973/fix-dirtyregions-buffer-age
- [`3dd48105`](https://github.com/xbmc/xbmc/commit/3dd4810575f4a928b962843b3ec7f79a318490a3) Merge pull request #30051 from neo1973/fix-grouplist-render-region
- [`3f7c8ad1`](https://github.com/xbmc/xbmc/commit/3f7c8ad1385ed0c0a26c819c15eb20f9e26ef02b) Merge pull request #30052 from neo1973/fix-smartredraw-container-cursor
- [`0ef9ca91`](https://github.com/xbmc/xbmc/commit/0ef9ca911e80d46fdc83caff80ef515cb0c24499) Merge pull request #30088 from neo1973/fix-dirtyregions-hidden-animations
- [`34ce01f3`](https://github.com/xbmc/xbmc/commit/34ce01f3744cfbb125e0b5d0cd6b09a5f75223ac) Merge pull request #30129 from 78andyp/security
- [`faa2ab57`](https://github.com/xbmc/xbmc/commit/faa2ab5781ce8d306e6b5ee95ac1a559b07a135d) Merge pull request #30191 from 78andyp/menucrash

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/3868348c...faa2ab57)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261031-faa2ab57-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261028-3868348c

**Homebrew Version:** `23.26.301`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-29 10:51:02 PDT`

**Commits:** 49

### All Commits

- [`dda16027`](https://github.com/xbmc/xbmc/commit/dda16027517701bc7bf0c5e7d334a4a71cb41abc) [EDL] Allow a plugin to supply an EDL file via the EDLPath property
- [`43cacbd7`](https://github.com/xbmc/xbmc/commit/43cacbd7443f2d32e25cf56191624c5ce5cdb8c0) [python] Bump xbmc.python to 3.1.2 for the EDLPath ListItem property
- [`f2c6bf7b`](https://github.com/xbmc/xbmc/commit/f2c6bf7bf6a1ad4ee74ac3cf7abb490e4d77dd33) [Android] MediaCodec: Don't release output buffers invalidated by flush
- [`6f51b006`](https://github.com/xbmc/xbmc/commit/6f51b0068c0d103e97a887ace0c3094ff47d3420) [AE] PipeWire: don't wait for a paused stream to drain
- [`95159f4c`](https://github.com/xbmc/xbmc/commit/95159f4cef10fddab8963011f9752baf4b8d36a1) [pvr] Let the cached image clean-up stop when PVR manager stops
- [`c4b1f4eb`](https://github.com/xbmc/xbmc/commit/c4b1f4eb2550d625f29a7f29adb3bc276f926c4a) [webOS] Always respond to screensaver requests with a timestamp
- [`657d93f8`](https://github.com/xbmc/xbmc/commit/657d93f87134b92f813e621b50cc3fc42961173e) [Video] Do not refresh the list when the Manage menu is cancelled
- [`92cc9747`](https://github.com/xbmc/xbmc/commit/92cc9747e1a576b81a5e11935ec382b4c89aeb39) RetroPlayer: Remove obsolete stretch-mode logging
- [`e03d83c4`](https://github.com/xbmc/xbmc/commit/e03d83c481248d7277399f2957cb866a1648bb39) [Video] Reset the updated items flag of the information dialog
- [`6807623b`](https://github.com/xbmc/xbmc/commit/6807623b8d3d5b2e1285ba92a4edc8fdb8a68362) [Video] Do not skip a requested refresh after a user rating change
- [`ef07d4a4`](https://github.com/xbmc/xbmc/commit/ef07d4a41c5cef27d8b3bddf0cee1455b6affd41) [Video] Keep the change flags when the information dialog reopens
- [`ea1593d2`](https://github.com/xbmc/xbmc/commit/ea1593d23914220c12a52dec0053f4badff818cd) [Video] Save the user rating before the information dialog moves on
- [`4b5aa9d3`](https://github.com/xbmc/xbmc/commit/4b5aa9d38a256a529004b69c1346363ca2053f47) [Video] Report art changes of every art type chosen in a row
- [`b8656b6f`](https://github.com/xbmc/xbmc/commit/b8656b6f0d729cf03d566620d1ecf91b0b31f7c2) RetroPlayer: Give every savestate a thumbnail and show it in game
- [`b57fd8a4`](https://github.com/xbmc/xbmc/commit/b57fd8a49b471cb4bff90d71d17d1359c2d2d343) [filesystem] DirectoryFactory: don't stat internet streams
- [`8ad609fc`](https://github.com/xbmc/xbmc/commit/8ad609fc45da1dfbe5c4e2185b82c89a23166976) [i18n] Read the subtag registry file into memory before parsing
- [`a87267fd`](https://github.com/xbmc/xbmc/commit/a87267fdd1b8bb12b8d2061d0271bd3f4a3b7722) [filesystem] Add data: URI support
- [`34363863`](https://github.com/xbmc/xbmc/commit/34363863b0ac377d66b97bd31bbf1575403716d8) [Video] Add hue and saturation video settings.
- [`102cb53c`](https://github.com/xbmc/xbmc/commit/102cb53cdad7282008e1f17d58d37a26fa1563bc) [VideoPlayer] Apply hue and saturation in the YUV to RGB matrix.
- [`2a89dcd9`](https://github.com/xbmc/xbmc/commit/2a89dcd95a485a2a5c87602c59acc38d79df50ba) [Windows] Pass hue and saturation to the DXVA video processor.
- [`5d549b0a`](https://github.com/xbmc/xbmc/commit/5d549b0a65c0e19e3b5177a0c19653a71b7fb15c) [VideoPlayer] Add a linear light hue and saturation matrix.
- [`718fc09f`](https://github.com/xbmc/xbmc/commit/718fc09fff73a21503d18c3ee7c74ddfd0903c8e) [Windows] Apply HDR hue and saturation in linear light.
- [`5af231c9`](https://github.com/xbmc/xbmc/commit/5af231c91dd386767fd8269b193ff7bc84869441) [GL][GLES] Apply HDR hue and saturation in linear light.
- [`f2881457`](https://github.com/xbmc/xbmc/commit/f2881457ddd9024deff55f382c4549af9ae12e70) [Video] Add an image adjustment granularity setting.
- [`a0e96d90`](https://github.com/xbmc/xbmc/commit/a0e96d90aca4ff7c5918d4a7e367d5ae987d6e66) [VideoPlayer] Apply the gamma video setting.
- [`c2aeabca`](https://github.com/xbmc/xbmc/commit/c2aeabca694ef0cafcaeef021f1dac37271c247c) Merge pull request #30116 from garbear/fix-rp-log
- [`80d63c51`](https://github.com/xbmc/xbmc/commit/80d63c51b9d423501edd455560e5d8f66cdb89ec) Merge pull request #29550 from popcornmix/addon_edl
- [`551d5470`](https://github.com/xbmc/xbmc/commit/551d5470bebf650151f01dbd4795f719daa53411) Merge pull request #30102 from sunlollyking/pvr-cleanup-cached-images-stop
- [`a4e533f0`](https://github.com/xbmc/xbmc/commit/a4e533f01adc75ff113dae705b7437cf885a59a4) AudioEngine: discard sink output on explicit stream flush
- [`82c624be`](https://github.com/xbmc/xbmc/commit/82c624be6ca85d718f370073c364c9d1e34abca7) AudioTrack: discard stale RAW audio on stream flush
- [`a1ce1231`](https://github.com/xbmc/xbmc/commit/a1ce1231cee182ae43184ee578fc556e4753a36b) Merge pull request #30019 from clementperon/upstream/subtag-registry-load
- [`4ea24c74`](https://github.com/xbmc/xbmc/commit/4ea24c74748767e1390171a9df811106b918980d) Merge pull request #30138 from olympia/video-info-reset-updated-items
- [`dff18352`](https://github.com/xbmc/xbmc/commit/dff183522236e2d32d3a6044dfcefdc510176a58) Merge pull request #30124 from olympia/fix-video-manage-cancel-refresh
- [`837cad72`](https://github.com/xbmc/xbmc/commit/837cad7298cafcf582013d48158c49309da9bee8) [GUI] Allow GUI_MSG_REFRESH_THUMBS to be limited to one item
- [`c6060625`](https://github.com/xbmc/xbmc/commit/c6060625e238631bd063d630166798b9d6f4a643) Merge pull request #30073 from danog/directoryfactory-skip-internet-stat-master
- [`932590be`](https://github.com/xbmc/xbmc/commit/932590be1ecd314a4fe43168df51037080a312c6) Merge pull request #30101 from kel-mo/pipewire-drain-paused
- [`989331a6`](https://github.com/xbmc/xbmc/commit/989331a6e2461d647be823e097bd3dcdab55335f) Merge pull request #28888 from garbear/data-uri
- [`9f1d7972`](https://github.com/xbmc/xbmc/commit/9f1d797231531e50a2d0f9143098da50b621762e) Merge pull request #29610 from 78andyp/hsl
- [`cc179fed`](https://github.com/xbmc/xbmc/commit/cc179fed9eee1037096738d2b52fd7db0a407cbf) Merge pull request #30106 from marsli-jpg/audio/sony-raw-discard
- [`1208a566`](https://github.com/xbmc/xbmc/commit/1208a56691d08b287933e3e036f5ea40a363c724) Merge pull request #30113 from sundermann/webos-screensaver-timestamp
- [`1b9680bd`](https://github.com/xbmc/xbmc/commit/1b9680bdbd81d1e03f56db069740a91f771eac7c) Merge pull request #29911 from sunlollyking/retroplayer-hw-savestate-thumbnails
- [`bfdf0149`](https://github.com/xbmc/xbmc/commit/bfdf0149fb1fb0e93ff266b92caecea53526c706) [games] Start a game from its own media, not saved disc state
- [`801c5353`](https://github.com/xbmc/xbmc/commit/801c5353e4f8c5a43ea151505527e9d629ee2fa0) Validate VFS add-on directory metadata safely
- [`99210feb`](https://github.com/xbmc/xbmc/commit/99210febae142a0502b3e6a2570459d12c26a1c3) Merge pull request #30141 from sunlollyking/games-drop-disc-persistence
- [`3294b709`](https://github.com/xbmc/xbmc/commit/3294b709ca23b3fd67a7784951246fefecc1dd34) Merge pull request #30059 from ksooo/mediacodec-flush-invalidate
- [`9f784728`](https://github.com/xbmc/xbmc/commit/9f784728da26093af8cd3d3fce433e83d03fe471) [Video] Update only the changed movie after the information dialog
- [`2ab8074a`](https://github.com/xbmc/xbmc/commit/2ab8074a9d6ef5943f25ddfbbc1c095d275c9b80) [Video] Update only the changed movie after Manage > Choose art
- [`61d03f37`](https://github.com/xbmc/xbmc/commit/61d03f37ed19334bfdc97404d880bb22620597c3) Merge pull request #30164 from olympia/video-info-targeted-refresh
- [`3868348c`](https://github.com/xbmc/xbmc/commit/3868348cef550dc6d29cd857f33dd94c2872cc66) Merge pull request #30065 from garbear/vfs-metadata

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/8091c148...3868348c)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261028-3868348c-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261026-8091c148

**Homebrew Version:** `23.26.299`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-27 10:07:33 PDT`

**Commits:** 118

### All Commits

- [`615d9651`](https://github.com/xbmc/xbmc/commit/615d9651f728ff8029b51f516acde378ca5595be) [webOS] Reconfigure the renderer on video resolution changes
- [`a3dd470a`](https://github.com/xbmc/xbmc/commit/a3dd470aea3af5fc155330af977684408c1fc0be) [webOS] Fix swapped screen size for 720p GUI devices
- [`1bb55680`](https://github.com/xbmc/xbmc/commit/1bb5568042ae720d5460e0da79af8b255644097a) [guilib] Keep the group of the focused control focused
- [`ce1d1a94`](https://github.com/xbmc/xbmc/commit/ce1d1a94049aece74d0ae500a6457a8262e1899b) [guilib] Don't redraw a grouplist when scrolling is requested
- [`4a6c6f15`](https://github.com/xbmc/xbmc/commit/4a6c6f1541f13f18334cfda813a6ec4e69aad40e) [guilib] Mark controls dirty when a conditional animation is reset
- [`9677af75`](https://github.com/xbmc/xbmc/commit/9677af7572707cb649db2cd2f2774fb405e65f2e) [guilib] Don't redraw the whole window when a dialog is dirty
- [`e6086806`](https://github.com/xbmc/xbmc/commit/e60868060dced4ebeda174340e1a261f3455d9bf) [cmake] Avoid redundant dav1d rebuilds with depends
- [`cbd6dc4d`](https://github.com/xbmc/xbmc/commit/cbd6dc4d36cb168d82eaf46619ede9c5e4bc8090) [video][JSON-RPC] Announce play count and resume point changes of any file
- [`cefce810`](https://github.com/xbmc/xbmc/commit/cefce810e6ab7f94e8d02c81d9d2483b359b1df9) [Android] Restart once the previous instance has exited
- [`6515937f`](https://github.com/xbmc/xbmc/commit/6515937fcf01693f9307b3736b87db5f4c4a6908) windowing/gbm: stop holding every buffer the implementation will give
- [`363e8bf7`](https://github.com/xbmc/xbmc/commit/363e8bf7a64a76b8392d9c150517fa5c508d8815) [games] Read what a game is from its file
- [`1052226a`](https://github.com/xbmc/xbmc/commit/1052226a4b21eebb2bd7c53956114204c07ad835) [Windows] Bump Python to 3.14.9 / expat to 2.9.0
- [`6b5c477f`](https://github.com/xbmc/xbmc/commit/6b5c477f672ad0b21c351f3e6a1cc09777b8527b) Estuary: Add a Manual button to the game OSD
- [`a639646f`](https://github.com/xbmc/xbmc/commit/a639646f694fb06e6c360b374b6bdb17d7432674) [Games] Leave a turned-off set out of the game-start totals
- [`f20929ed`](https://github.com/xbmc/xbmc/commit/f20929edac862f2a9ba2dadf559b112074397ce1) [depends] Bump FriBidi to 1.0.17 and build at cmake time for Windows
- [`86380f08`](https://github.com/xbmc/xbmc/commit/86380f08b8f0a731925d510bc83ee197a9cc3428) [RetroPlayer] Give savestate thumbnails the game's aspect ratio
- [`bad2fd77`](https://github.com/xbmc/xbmc/commit/bad2fd77bfb9c7431c4e9067618de6f7e9ceb075) [Games] Clear a port's input receivers once its controller is gone
- [`8994a575`](https://github.com/xbmc/xbmc/commit/8994a5756289df13ebc122a1b6e03b3ae57b9072) Merge pull request #29942 from ksooo/files-announcements
- [`ea556248`](https://github.com/xbmc/xbmc/commit/ea5562489a7229915b201b2b49da221d52729461) [network] Signal WS-Discovery to stop with the other servers, join later
- [`1dbbb6a2`](https://github.com/xbmc/xbmc/commit/1dbbb6a2171843c8625659ddd7d8eeb235b28618) [RetroPlayer] Clamp GLES shader textures to the border when asked
- [`f8c5fb83`](https://github.com/xbmc/xbmc/commit/f8c5fb83573e21082872d2f6072a6a9b36e3c5c9) AEStreaminfo: Fix false positive detection of DTS-HD at mid playback of DTS-HD MA
- [`6a451e92`](https://github.com/xbmc/xbmc/commit/6a451e92eeff8201622493256446bd4ba3f80897) [PVR] Wake the manager thread when it is told to stop
- [`8152f61a`](https://github.com/xbmc/xbmc/commit/8152f61aa768dda2e43cf406d894bb33557df682) [PVR] Bound the EPG tag range delete from below
- [`a8f6d88d`](https://github.com/xbmc/xbmc/commit/a8f6d88d300e56e6817db6bab0f133ad37184a8b) [VideoInfoScanner] Test how movies and tv shows are scanned
- [`0314c0d9`](https://github.com/xbmc/xbmc/commit/0314c0d9b5d8e8ca3b554001564bd408a378fca3) [VideoInfoScanner] Don't stop a scan for one failed scraper search
- [`6dbe8fff`](https://github.com/xbmc/xbmc/commit/6dbe8fff407ca3299b45a4f3135a8d9e4bdf6632) [EpisodeUtils] Don't throw on a digit run too long for an episode
- [`1a428bdf`](https://github.com/xbmc/xbmc/commit/1a428bdf1ec117258d9e7049c2861ac88361b4eb) [VideoInfoScanner] Don't hash a new show's folder when its details fail
- [`d6e370fd`](https://github.com/xbmc/xbmc/commit/d6e370fd31680b3f6fe845868005fca1409d4fde) [VideoInfoScanner] Carry on with a show's episodes after a lookup fails
- [`e89df2dc`](https://github.com/xbmc/xbmc/commit/e89df2dcc69ed864869549f00d20f2a721be3ef4) [VideoDatabase] Don't leave the clean's transaction open
- [`43417ca7`](https://github.com/xbmc/xbmc/commit/43417ca7793c1526020cfa1d979bdbe8caae22f8) [VideoLibraryQueue] Keep a cancelled scan's queue slot until it ends
- [`5e49617e`](https://github.com/xbmc/xbmc/commit/5e49617e3d36a7ee4cd9295de2ac5bfd8013c926) [NfoFile] Take a video nfo's url only from the path's own scraper
- [`1bf25235`](https://github.com/xbmc/xbmc/commit/1bf25235612394085e0eab41195a770f3d289637) [VideoInfoScannerArt] Look for a tv show's actor thumbs in its folder
- [`7f3bdc86`](https://github.com/xbmc/xbmc/commit/7f3bdc86151eb1735fbfafbe5d09fe570dd0923a) [Util] Keep an unreachable custom subtitle folder disabled
- [`b18d0f9e`](https://github.com/xbmc/xbmc/commit/b18d0f9e0060eb32ecc2c173726b2f7448cac41e) [VideoInfoScanner] Ignore a bluray's backup index.bdmv on Windows
- [`b71fdeb1`](https://github.com/xbmc/xbmc/commit/b71fdeb1d75840738a12fa29a70beb22b5a965c4) [VideoInfoScanner] Don't hash a directory where a lookup failed
- [`e49c1722`](https://github.com/xbmc/xbmc/commit/e49c172278c2da520ff96440d7bbf043929754fb) [VideoInfoScanner] Carry on with a directory after an error with one item
- [`6703abdf`](https://github.com/xbmc/xbmc/commit/6703abdf60a595082e55a4a4f9ecf03775ce4d55) [VideoInfoScanner] Close the database again after adding a set
- [`0e6bc0e5`](https://github.com/xbmc/xbmc/commit/0e6bc0e55cecab5fde9a042518fbf0dbc85d4db0) [VideoTagLoaderFFmpeg] Don't throw on a track tag that isn't a number
- [`5a507acd`](https://github.com/xbmc/xbmc/commit/5a507acd6f3dd5e7195a1838226dbeb1f76af1a0) Merge pull request #30035 from ksooo/android-relaunch-while-exiting
- [`a6316201`](https://github.com/xbmc/xbmc/commit/a6316201bd4e64414474ae6005a86c7d578ce465) Merge pull request #29914 from sundermann/webos-fix-resolution-change
- [`6fd1ce48`](https://github.com/xbmc/xbmc/commit/6fd1ce48e41e4bcf63675712426a1b4448037e44) Merge pull request #30042 from sunlollyking/retroplayer-thumbnail-aspect
- [`e45bcdb9`](https://github.com/xbmc/xbmc/commit/e45bcdb9a4b82ad1311e1590b90c0678b87328e5) Merge pull request #30071 from sunlollyking/sets-startup-toast
- [`b3c745d2`](https://github.com/xbmc/xbmc/commit/b3c745d2217b934d0510ed20dcf9b1795bea8b7e) Merge pull request #30067 from sunlollyking/game-manuals-osd-master
- [`e5ae2c53`](https://github.com/xbmc/xbmc/commit/e5ae2c539717ceb45521d6608840a7af1d36fcc2) Merge pull request #30022 from garbear/fix-ffmpeg-ccache
- [`de08ecf4`](https://github.com/xbmc/xbmc/commit/de08ecf4f2d61163dd8b154c7bd9c824101c2dab) [cmake] Fix Visual Studio ccache builds
- [`a5c45f1d`](https://github.com/xbmc/xbmc/commit/a5c45f1db3e43e50137bc7e800226a8a81984f01) [cmake] Preserve dependency initialization with Visual Studio ccache
- [`52f5f480`](https://github.com/xbmc/xbmc/commit/52f5f4801624da29e0528d5361190476b2a3a357) Merge pull request #29983 from 78andyp/scanfixes
- [`f77d53c3`](https://github.com/xbmc/xbmc/commit/f77d53c30effc4a75dad3a81b00294bc61fc4c3d) [Video][Bluray] List the extras a disc's project names.
- [`2fb6ab62`](https://github.com/xbmc/xbmc/commit/2fb6ab62be4ef9d8875818bfab1df76b65d9d845) [Video][Bluray] Choose an extra's playlist from the disc's extras.
- [`dc5d38fe`](https://github.com/xbmc/xbmc/commit/dc5d38fef861d95e532ace04a9f4b1c8822e5674) [VideoInfoScanner] Move adding video extras into its own class.
- [`c2d44e25`](https://github.com/xbmc/xbmc/commit/c2d44e25acc7e93579a5e009b2bdea6f18211196) [VideoInfoScanner] Don't scan an extras folder for movies.
- [`d459ef2e`](https://github.com/xbmc/xbmc/commit/d459ef2e120af6ec0740b87d223c8b9d98936519) [VideoInfoScanner][Bluray] Add the extras a disc names to its movie.
- [`88a56329`](https://github.com/xbmc/xbmc/commit/88a5632966cc508d2cde850bcafbe77a278c74b1) [VideoInfoScanner][Bluray] Find the movie of a disc holding its versions.
- [`dbd10722`](https://github.com/xbmc/xbmc/commit/dbd107220455293a4fd246f258a885e53c3874f6) [VideoInfoScanner] Add a disc in an extras folder as one extra.
- [`d758ceb0`](https://github.com/xbmc/xbmc/commit/d758ceb08a39771f16e9310f62a61f2749fccccb) [VideoInfoScanner] Add the extras folders beside a movie's disc.
- [`89a834fa`](https://github.com/xbmc/xbmc/commit/89a834fafa75708e9bef67dc10d50721313568c8) [VideoInfoScanner] Make the folder hashes free video utilities.
- [`1686c2be`](https://github.com/xbmc/xbmc/commit/1686c2bedcb8ecfdc36a261e9dd98490380f81e6) [VideoInfoScanner] Notice a file added to the extras beside a disc.
- [`31297c9c`](https://github.com/xbmc/xbmc/commit/31297c9c276a906119567c9c965ee1410bf2db36) [VideoInfoScanner] Keep an extra's name and art when its folder is re-added.
- [`757c3792`](https://github.com/xbmc/xbmc/commit/757c379233466d2a678f031fdba086c55c30ec1c) [VideoInfoScanner] Leave a version in an extras folder a version.
- [`aab5945d`](https://github.com/xbmc/xbmc/commit/aab5945d550ee7cf2cbc404a8978bc2e1637ff37) [Video] Correct the help text of the ignore video extras setting.
- [`0aea9e07`](https://github.com/xbmc/xbmc/commit/0aea9e0739007d0aa3238b8e603b44e20bc9d711) [Video] Don't offer a movie's own version as its extra.
- [`37850548`](https://github.com/xbmc/xbmc/commit/3785054895af33631d01b20aa0c6ab1533807743) [Video] Don't crash adding the first extra of a movie.
- [`33f37559`](https://github.com/xbmc/xbmc/commit/33f375596a5fbd4c75957474f7c45cef0d351e92) [Video] Move choosing a bluray playlist to the video manager.
- [`1555909c`](https://github.com/xbmc/xbmc/commit/1555909c3317f8194d22d33873dba350cd04aa05) [Video][Bluray] Don't offer a disc's menu when choosing a playlist to store.
- [`a271c4ac`](https://github.com/xbmc/xbmc/commit/a271c4acbaff6bd51948b99b5c45fbfdec89eda0) [Video][Bluray] Choose an asset's type before locking the database.
- [`4151ef2f`](https://github.com/xbmc/xbmc/commit/4151ef2fa2c9e27e7b6dd99a44dc3ad5994a4f15) [Video] Use a movie's folder as the item folder when browsing.
- [`5edf1d2b`](https://github.com/xbmc/xbmc/commit/5edf1d2b9c19d73940a1a70b9d59ffea4c5f325c) [Video][Bluray] Add extras from a bluray in Manage extras.
- [`34a4f028`](https://github.com/xbmc/xbmc/commit/34a4f028c4e84a4615d241ff4fd4f766794ff147) [Video][Bluray] Save a playlist chosen for an extra against its movie.
- [`0492d1b6`](https://github.com/xbmc/xbmc/commit/0492d1b696b7122b9a660665e5a364f5d645a3de) [Video][Bluray] Play an extra's own playlist whatever the playback setting.
- [`ab012016`](https://github.com/xbmc/xbmc/commit/ab012016ab9a0ee39017dc1f18cfeb39c1b63e18) [Video] Don't offer Extras on an extra.
- [`797a3b4f`](https://github.com/xbmc/xbmc/commit/797a3b4f3ea62d5a108590776ea97cd7f04b224c) [Video] Browse only video sources for a version or an extra.
- [`46b76fb5`](https://github.com/xbmc/xbmc/commit/46b76fb5d0fc5394a230c768d40947687b2708f0) [Bluray] Read the playlists a disc's titles play.
- [`cdfbc276`](https://github.com/xbmc/xbmc/commit/cdfbc2768d90e8f401b13b892988b50a021c016c) [Video][Bluray] Offer the playlists a disc's titles play as its extras.
- [`4e52b496`](https://github.com/xbmc/xbmc/commit/4e52b496658b9cece8cca46462063a45667e71f5) [depends][m4] Disable system pipe2 on macOS
- [`094f4cab`](https://github.com/xbmc/xbmc/commit/094f4cab9ffe4833b4386799c233745ee8305a48) [depends][python3] Disable dup3 and pipe2 on macOS
- [`9f41d8f4`](https://github.com/xbmc/xbmc/commit/9f41d8f45daf6172c8b729f300e0735ae5f18354) Merge pull request #29935 from sunlollyking/games-file-identity
- [`91c81b84`](https://github.com/xbmc/xbmc/commit/91c81b84873e5603bd02de9a0db10a8f1d0f89f8) [url] Extract URL credential and resource redaction
- [`e130d13c`](https://github.com/xbmc/xbmc/commit/e130d13c317db5a4c4cf3e172112f3a52efd20c2) [uri] Add lossless URI representation
- [`462cfc87`](https://github.com/xbmc/xbmc/commit/462cfc873e2618d58a21b4e8167c8d5972d94798) [url] Integrate URI policy with Kodi URL compatibility
- [`2e3da70a`](https://github.com/xbmc/xbmc/commit/2e3da70ad667080f7ff7721de37f47a5e3df4b79) [utils] Make path helpers respect URI semantics
- [`e5e91874`](https://github.com/xbmc/xbmc/commit/e5e918742f7fd053f011727b7ee15185750dd7ae) [url] Remove nested credentials from explicit URI wrappers
- [`d036c0ad`](https://github.com/xbmc/xbmc/commit/d036c0adec44e7f9184f316e8cd5771209c5e75f) Merge pull request #30095 from kel-mo/rumble-unplug-crash
- [`b99d74c2`](https://github.com/xbmc/xbmc/commit/b99d74c2df4ba37caecadc0194796052a9cba596) Merge pull request #29971 from neo1973/fix-smartredraw-dirty-child
- [`b736c870`](https://github.com/xbmc/xbmc/commit/b736c8707709e699bac7ec30b59e86003b0f6018) Merge pull request #29972 from neo1973/fix-smartredraw-focus-groups
- [`f513db54`](https://github.com/xbmc/xbmc/commit/f513db54f9400e1bb6defb06e2873f420a4cf77e) Merge pull request #30105 from kel-mo/pvr-manager-stop-wake
- [`2c8e9a52`](https://github.com/xbmc/xbmc/commit/2c8e9a5245b8027515627a278625985c8f9a88ee) [Video] Delete only the version or extra chosen, not its movie.
- [`e58bfc39`](https://github.com/xbmc/xbmc/commit/e58bfc398dac29fd8d4f6291fe9b72972d928c1a) [Video] Offer Manage extras beside Manage versions.
- [`6080f90c`](https://github.com/xbmc/xbmc/commit/6080f90c50b8f274d90b39246e91e878f5a14e5f) [Video] Show an extra's movie art in its information.
- [`ad55d094`](https://github.com/xbmc/xbmc/commit/ad55d0944d5ab742663cd5d3641bf8f46be464a4) [Video] Import video extras as extras.
- [`8bbe99a4`](https://github.com/xbmc/xbmc/commit/8bbe99a444360b014b7f8f94f74ddfdadb450e89) [VideoInfoScanner][Bluray] Restore a bonus disc's extras from its nfo.
- [`a27b0afd`](https://github.com/xbmc/xbmc/commit/a27b0afda9463cf2322d67692a4e26f355a29842) [Video] Import the art of a movie's versions and extras.
- [`fcccec17`](https://github.com/xbmc/xbmc/commit/fcccec1704386e71673ee222fdfc2be5a1a3b381) [VideoInfoScanner] Restore a file extra from its nfo.
- [`6e35f24e`](https://github.com/xbmc/xbmc/commit/6e35f24ecb59bf9e1caa5656f20ab75f5834e30d) [Video] Export a movie's art and cast once, not with each asset.
- [`c90a671f`](https://github.com/xbmc/xbmc/commit/c90a671f027515f66bbe67fa2f428adc66ea9abf) [VideoInfoScanner] Don't carry art from one nfo entry to the next.
- [`0a58f45a`](https://github.com/xbmc/xbmc/commit/0a58f45ab748100b32265ef7ed7917cf0dafe1eb) [Video] Keep an extra's name only while an extra has it.
- [`8a4f9a4e`](https://github.com/xbmc/xbmc/commit/8a4f9a4ef5c1857cf65fee1f75899ac23ef22028) [Video] Don't import a movie as a version of another of its title.
- [`a698d91b`](https://github.com/xbmc/xbmc/commit/a698d91b59c95653341d815bb3f1dbedec8f1114) [Video] Write all of a disc's entries to its nfo when exporting.
- [`86c0e67f`](https://github.com/xbmc/xbmc/commit/86c0e67ffb7ad23be9ae182028e01f7849fa2cb9) [VideoInfoScanner][Bluray] Leave a stack part an nfo has no playlist for.
- [`a3dfd108`](https://github.com/xbmc/xbmc/commit/a3dfd108b3585f9a0889bbb48607a7e5af14add1) [VideoInfoScanner] Add a movie's extras when it is refreshed.
- [`0b7446bc`](https://github.com/xbmc/xbmc/commit/0b7446bc06adfa65b713dfef87d81af3a4f45477) [VideoInfoScanner] Add an extras folder only to the one movie beside it.
- [`df285034`](https://github.com/xbmc/xbmc/commit/df285034911faf61856642af9b668d711856dbd1) [VideoDatabase] Give an extra found by search its file to play.
- [`b938d97c`](https://github.com/xbmc/xbmc/commit/b938d97c8425c719582b880c2b15050684ae1d53) [Video] Don't refuse an extra of a kind its movie already has.
- [`6d383d2c`](https://github.com/xbmc/xbmc/commit/6d383d2c7a47de09926c1d5139a5ad39cf27173b) [VideoDatabase] Clean a version or extra on a disc outside the sources.
- [`dc2a3f04`](https://github.com/xbmc/xbmc/commit/dc2a3f0418c3a217d22b299994640c6f93de290c) [VideoInfoScanner] Move a test folder's time on a day, not an hour.
- [`5e052a73`](https://github.com/xbmc/xbmc/commit/5e052a73909d92d160958f0964b5227068e918b4) [VideoInfoScanner] Test adding a movie's extras in a scan.
- [`bc22475b`](https://github.com/xbmc/xbmc/commit/bc22475ba54606de854fafb3fd7744bc26ec8e22) [VideoInfoScanner] Notice a file added below an extras folder.
- [`b7d19575`](https://github.com/xbmc/xbmc/commit/b7d19575032332233dedfbee76df40dc57824e90) Merge pull request #30082 from kel-mo/network-services-stop-signal
- [`77e31e79`](https://github.com/xbmc/xbmc/commit/77e31e79c67dd782d860a9a935e32f0f9be99223) Merge pull request #30109 from ksooo/pvr-epg-delete-lower-bound
- [`1c438358`](https://github.com/xbmc/xbmc/commit/1c4383588262e67feb73b34b7167871ed0e7abc5) Merge pull request #30056 from sunlollyking/retroplayer-gles-border-clamp
- [`54d2c3de`](https://github.com/xbmc/xbmc/commit/54d2c3dee4c112d7e6dd82fcca3b2f65016d6b9e) Merge pull request #30061 from thexai/python-3.14.9
- [`bf1d0d6e`](https://github.com/xbmc/xbmc/commit/bf1d0d6ef39260933777b95fc056cb28c857685a) Merge pull request #30083 from thexai/fribidi
- [`b90c6eee`](https://github.com/xbmc/xbmc/commit/b90c6eee6c95b87419ec199d230ccddd0e60fe8c) [cmake][osx] Fix Xcode 27 builds
- [`0c51bd54`](https://github.com/xbmc/xbmc/commit/0c51bd5443b815465afb36869118384acb8f6205) Merge pull request #30066 from garbear/fix-vs-ccache
- [`b5f0b214`](https://github.com/xbmc/xbmc/commit/b5f0b2142affd261e30217cf1dcb77033d10c5f8) Merge pull request #29994 from popcornmix/gbm-buffers-held
- [`adb847d3`](https://github.com/xbmc/xbmc/commit/adb847d3f0b8d51f0e07b107decf5cd5d7eb515f) Merge pull request #29722 from 78andyp/extras
- [`b9f54afd`](https://github.com/xbmc/xbmc/commit/b9f54afdaa9108f068f61315533a1a8c62a00f90) Merge pull request #29967 from garbear/uri-foundation
- [`68a29dba`](https://github.com/xbmc/xbmc/commit/68a29dba9f24fce08089c9f1bb77684068d6940c) Merge pull request #30103 from thexai/fix-dts-detection
- [`8091c148`](https://github.com/xbmc/xbmc/commit/8091c14861babe82d7d6e80c4a677d90b74fedc0) Merge pull request #30027 from garbear/xcode-27

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/caf31556...8091c148)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261026-8091c148-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261024-caf31556

**Homebrew Version:** `23.26.297`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-25 08:20:26 PDT`

**Commits:** 26

### All Commits

- [`66c60bb6`](https://github.com/xbmc/xbmc/commit/66c60bb67e877c777781af3bee770b833c15cc60) [favourites] Keep a favourite's thumbnail when "Current thumb" or "No thumb" is chosen
- [`dbb35a8a`](https://github.com/xbmc/xbmc/commit/dbb35a8a3a224fdeaf607b8686dcac4b81bab9e4) [JSON-RPC][FileItemHandler] Give every cast member of a PVR item a role and an order
- [`5c6c6027`](https://github.com/xbmc/xbmc/commit/5c6c602798672b3e6536c4f4dc1d9480e3e6a268) [PVR][CGUIEPGGridContainer] Mouse wheel over the channels scrolls the channels
- [`c29f37db`](https://github.com/xbmc/xbmc/commit/c29f37db33bdccf0915330fd14ee935a055c8218) [favourites] Report no change when the chosen thumbnail is the one already set
- [`99559ede`](https://github.com/xbmc/xbmc/commit/99559ede20d28f182430e3d20d47440ff9e84772) [VideoPlayer] Give a picture's display size without masking it
- [`3f6e8bf4`](https://github.com/xbmc/xbmc/commit/3f6e8bf4ab9919b17d0d71341d730b8b533f5a92) [RetroPlayer] Game OSD dialogs fixes
- [`29b99146`](https://github.com/xbmc/xbmc/commit/29b991465a2e863bbb566c010186e213a163124c) [guiinfo] Lock the GUI while finding the current list item
- [`451a2755`](https://github.com/xbmc/xbmc/commit/451a27550e2a8ed931704f4d5348baff40acf874) [Games] Show achievement sets, missable achievements and Beaten progress
- [`213e9ab3`](https://github.com/xbmc/xbmc/commit/213e9ab351eaa108fb6b62757fc8f3739bff5974) Merge pull request #29761 from malard/fix-favourite-thumbnail-choice
- [`08cd8f42`](https://github.com/xbmc/xbmc/commit/08cd8f42d932b72a62d0d545c738d453166efd61) Merge pull request #29764 from malard/fix-jsonrpc-pvr-cast-role-order
- [`9aef335f`](https://github.com/xbmc/xbmc/commit/9aef335f13e487f185cddf3f20a66031155197d9) Merge pull request #29787 from malard/epg-grid-wheel-over-channels
- [`b8bc5e5c`](https://github.com/xbmc/xbmc/commit/b8bc5e5c8739d9e3ab0c4bba0b8a0bffd5b836ad) Merge pull request #29791 from malard/video-display-size-unmasked
- [`3c061e3b`](https://github.com/xbmc/xbmc/commit/3c061e3b2444bc021d6b814ac471b4aaf4383883) [favourites] Use the image choices' new namespace
- [`5da895ac`](https://github.com/xbmc/xbmc/commit/5da895ac9e2782ff4b6121218e59c3f9a81027b3) Merge pull request #30060 from sunlollyking/favourites-image-choice-namespace
- [`013fadb1`](https://github.com/xbmc/xbmc/commit/013fadb1fd35e208b30da6736292efba7de1bf08) [PVR] Channels OSD: Fix channel up/down after group switch w/o channel switch
- [`7e410789`](https://github.com/xbmc/xbmc/commit/7e41078935be3c84b7b8687ecc08e6fe33f955b3) [PVR] Guide window: Fix crash when add-ons query the selected item
- [`a5777ff5`](https://github.com/xbmc/xbmc/commit/a5777ff51cbad238709d83a585af7819cc21c676) Merge pull request #30010 from KOPRajs/retroplayer-estuary
- [`b54eb0f4`](https://github.com/xbmc/xbmc/commit/b54eb0f487c8f6ad37e8dbfc93347ffa82efb9e1) Merge pull request #30008 from sunlollyking/guiinfo-listitem-lock
- [`7cd7b057`](https://github.com/xbmc/xbmc/commit/7cd7b057611c0f81c7b38187b122d940e0d4f6c1) Merge pull request #29988 from sunlollyking/achievement-sets-upstream
- [`3f9e6b3e`](https://github.com/xbmc/xbmc/commit/3f9e6b3e0aa8cd99245103058095e656ab830ff5) Merge pull request #30064 from ksooo/pvr-epg-grid-model-race
- [`0658cd06`](https://github.com/xbmc/xbmc/commit/0658cd06e07d1b4b23c4155404c9006a4ccf0951) Merge pull request #30063 from ksooo/pvr-channelsosd-group-switch
- [`38cf4261`](https://github.com/xbmc/xbmc/commit/38cf4261cefe8ca0cd69c44519902fc170f112d7) [application] Let scripts shut down in parallel on exit
- [`d55f1903`](https://github.com/xbmc/xbmc/commit/d55f1903ddaccbf0ae883961d065c7e09232090c) [video] Stop choosing art when the art type list isn't confirmed
- [`930d5d29`](https://github.com/xbmc/xbmc/commit/930d5d29a0dc59dfabb6b6aee0b60c18c834b1ef) [profiles] Don't report stale credentials from the network login prompt
- [`7379efb9`](https://github.com/xbmc/xbmc/commit/7379efb96948a83a344715c9d18d9450796ca29c) Merge pull request #30058 from ksooo/parallel-script-shutdown
- [`caf31556`](https://github.com/xbmc/xbmc/commit/caf3155643d3aec7195ed2532eb48ebbf9076b91) Merge pull request #30041 from 78andyp/arthang

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/a097d697...caf31556)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261024-caf31556-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261023-a097d697

**Homebrew Version:** `23.26.296`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-23 09:12:03 PDT`

**Commits:** 81

### All Commits

- [`8200621b`](https://github.com/xbmc/xbmc/commit/8200621b3ad1003749c6066a8f0d8abd127dc80b) [Video][Music] Leave the All entries out of the library windows' item count
- [`532cf915`](https://github.com/xbmc/xbmc/commit/532cf915ebeecccc5f12c1084bbae3576d8b3a13) [cleanup] Look each service up once per function
- [`df2de23d`](https://github.com/xbmc/xbmc/commit/df2de23d54dc2899ebe15aefdbbe0c388db9c094) [cleanup][PVR] Use the PVR manager GetProvidersDirectory already holds
- [`8374ee8b`](https://github.com/xbmc/xbmc/commit/8374ee8b6a25229a35ddeb76a561caf1f2584d72) [PVR][JSON-RPC] Hand out PVR image paths as URLs the web server can serve
- [`d4835b37`](https://github.com/xbmc/xbmc/commit/d4835b3728d4128aa779cb69859610bc9b76b9c5) [Windows][RendererSoftware] Draw RGB sources in their own colours
- [`67760a13`](https://github.com/xbmc/xbmc/commit/67760a136f0f9c1d249fc75072f7f0e6f6b5f14a) [VideoPlayer] RGB with no range given is full range
- [`d8335091`](https://github.com/xbmc/xbmc/commit/d833509187727ec3125b7e707f281c521c1d14a7) [VideoPlayer][CDVDDemuxClient] Keep parsed stream properties when a stream is opened again
- [`b7b3db85`](https://github.com/xbmc/xbmc/commit/b7b3db8593c840205a74d57cc66ab9eeb516da8d) [VideoPlayer][CDVDDemuxClient] Take a changed aspect, and the profile of a stream that changed codec
- [`a856eaab`](https://github.com/xbmc/xbmc/commit/a856eaab57552d334301dcca47ab3540ee3b3a2a) [dialogs] Nest the image choice entries inside KODI::ART
- [`2a951304`](https://github.com/xbmc/xbmc/commit/2a95130444ab0988457efc945b740f9fc9c20626) [cleanup] Look a service up in the GUI info case that uses it, and the messenger at each send
- [`0db84fe4`](https://github.com/xbmc/xbmc/commit/0db84fe4703118742b3c5994132da887866052b0) [RetroPlayer] Only strip shader parameter pragmas that start a line
- [`3b8a340c`](https://github.com/xbmc/xbmc/commit/3b8a340c02f9a40b361211e6c072025febdc30eb) [Video] Use cached local art in file listings and revalidate it
- [`04038b7c`](https://github.com/xbmc/xbmc/commit/04038b7c704120b2affdce20db96d59fd6e45779) [cmake] Make cache publication non-fatal
- [`688fbc0c`](https://github.com/xbmc/xbmc/commit/688fbc0cb246c4e0355f20cb8c172d54cccddbb9) [TextureCache] Return the cached copy at the requested size on a miss
- [`9c442a82`](https://github.com/xbmc/xbmc/commit/9c442a8235a8f89e4d2cc7604d21698e10142908) RetroPlayer: Fix hang when a client asks for its framebuffer off-thread
- [`487a8fee`](https://github.com/xbmc/xbmc/commit/487a8fee0975d0ebc944ccd47689ece243e90eb3) cmake: build FFmpeg with libopus for wasm
- [`d157b14f`](https://github.com/xbmc/xbmc/commit/d157b14f13e824dedae4bb8e0fe1b85d00f1d787) [video] Keep an unset play count when archiving a video info tag
- [`6cb8fd86`](https://github.com/xbmc/xbmc/commit/6cb8fd86fb9b53517ad6f2d589aa56f7a9d18e84) cmake: make Opus optional across platforms and bump to 1.6.1
- [`880957c9`](https://github.com/xbmc/xbmc/commit/880957c918c720a9e4fd934ce647d93a5ca32981) [RetroPlayer] Don't leave a shader's GLSL profile in its source
- [`6dfbe602`](https://github.com/xbmc/xbmc/commit/6dfbe60209e8ac0300a941eae3f2be3123d29f73) Games: Fix the player's standing on RetroAchievements leaderboards
- [`b5bad5a3`](https://github.com/xbmc/xbmc/commit/b5bad5a329203b5551831daa367d6ebe3c417097) [AudioEngine] ActiveAE: Leave audio starting late to the player's clock
- [`701d1033`](https://github.com/xbmc/xbmc/commit/701d10330f0efa5db5e8c1f1fe95304780e66cb5) VideoPlayer: add CProcessInfoWasm
- [`f8e8eef1`](https://github.com/xbmc/xbmc/commit/f8e8eef1910710616d56c8a270de6f9a378a1eb4) VideoPlayer: add WebCodecs bitstream helpers
- [`8810a63e`](https://github.com/xbmc/xbmc/commit/8810a63e736e069c33d7ae9c6b9ee8d41de0db35) VideoPlayer: add a WebCodecs video decoder
- [`ba5c4e3d`](https://github.com/xbmc/xbmc/commit/ba5c4e3d11dc7256b034fe0fdb27169d09ed4af6) VideoPlayer: render WebCodecs frames as WebGL textures
- [`9f17a616`](https://github.com/xbmc/xbmc/commit/9f17a616b00043903178bfb2d05a50ac37d1401c) cmake: track Opus configuration in Windows FFmpeg rebuilds
- [`b0b7a659`](https://github.com/xbmc/xbmc/commit/b0b7a6590aae01905c8e57be3aadd00231ff2ce4) cmake: search the dependency prefix for FFmpeg packages
- [`98d14a0c`](https://github.com/xbmc/xbmc/commit/98d14a0cdcd9d765a34aa09ab51b6d7c2b189946) [cert] Update CA bundle to 2026-10-20
- [`608a522f`](https://github.com/xbmc/xbmc/commit/608a522fb385746b8c43e80836d2d9004ece6ce9) Revert "[depends] mariadb: declare static zstd plugin in libmariadb.pc"
- [`c657b904`](https://github.com/xbmc/xbmc/commit/c657b904c268eee82fe26a732edb5ba5c2ae94e2) [cmake] FindMariaDBClient: link zstd after a reused static libmariadb
- [`9d8f4200`](https://github.com/xbmc/xbmc/commit/9d8f420049f39df96647580a6e6b727386947245) Merge pull request #29800 from clementperon/upstream/09-webcodecs
- [`b1dfafb1`](https://github.com/xbmc/xbmc/commit/b1dfafb1f7a5e49a46bcefaf9729562c7b0d5edd) Merge pull request #29917 from olympia/video-thumbloader-cached-art
- [`3cba8efb`](https://github.com/xbmc/xbmc/commit/3cba8efb39c13213cdd1abc275a35a9dca797902) [media] Fix the build with libfmt 10
- [`cf3582c7`](https://github.com/xbmc/xbmc/commit/cf3582c7bfcc6ee6c4b219ecc24daee6e07a40d3) [FileItemList] Leave the sort order of an added sort method to the view
- [`453dfcd8`](https://github.com/xbmc/xbmc/commit/453dfcd8597931867408a22ed870405f0bac7cca) [VideoPlayer] Reopen a hidden subtitle stream when showing it again
- [`5c87d5e9`](https://github.com/xbmc/xbmc/commit/5c87d5e9f890906bd9ace8d7ea66c57eb3168b2c) Merge pull request #29834 from sunlollyking/media-type-format-as
- [`c93aa95d`](https://github.com/xbmc/xbmc/commit/c93aa95dc835a095d45f005d1820504c934e4da5) Merge pull request #30004 from 78andyp/webosfix
- [`93132b7f`](https://github.com/xbmc/xbmc/commit/93132b7f2195ad0a999b4e1ddc08ec18028c088e) [VideoDatabase] Import a movie set's art of every type the artwork level allows.
- [`3abf251f`](https://github.com/xbmc/xbmc/commit/3abf251fbfb3a30c9c707e74fe3e63174b871c2e) [TextureCache] Cache an image again where its row has outlived its file.
- [`cbfae508`](https://github.com/xbmc/xbmc/commit/cbfae5088fdaccabc533d642fcf9f7aeb48ee0b0) [TextureCache] Name an exported image by the type it is cached again as.
- [`8cd19e23`](https://github.com/xbmc/xbmc/commit/8cd19e23be8e48daf99d9468b1e19a1319bac3e7) [TextureCache] Export art that hasn't been cached yet.
- [`cafd4a6c`](https://github.com/xbmc/xbmc/commit/cafd4a6cf7931147a56a21b10bb140ed3efff865) [TextureCache] Add TextureCache tests for exporting and recaching art.
- [`d642d1d6`](https://github.com/xbmc/xbmc/commit/d642d1d654661639773102ec2cb44ec8df2b7964) [VideoThumbLoader] Don't make a thumb of a stack of disc playlists.
- [`e23f255c`](https://github.com/xbmc/xbmc/commit/e23f255c45c4acab0e215833da9aee35b54a95c6) [VideoDatabase] Cache art on export that a scan caches.
- [`dccc1e67`](https://github.com/xbmc/xbmc/commit/dccc1e6773b0c9387e48bb675b5adf0d7817e1af) Merge pull request #29976 from clementperon/upstream/13-libopus
- [`485b4e27`](https://github.com/xbmc/xbmc/commit/485b4e27cc860100d746dc31b3e75e9872c0ce76) Merge pull request #29973 from sunlollyking/retroplayer-client-thread-framebuffer
- [`db19b77f`](https://github.com/xbmc/xbmc/commit/db19b77f0a815dea61a3f3d2a56618d5d6e23571) Merge pull request #29905 from sunlollyking/retroplayer-shader-parameter-lines
- [`8e4cef14`](https://github.com/xbmc/xbmc/commit/8e4cef1436bf73042e0c6d67a1671589369f4b38) [guilib] Free list item artwork when a container's window is deinited
- [`87d0f972`](https://github.com/xbmc/xbmc/commit/87d0f9721626ca63e64fe30c4113489ffb8bdd7a) windowing/gbm: apply videoscreen.limitguisize without a restart
- [`8d805c2d`](https://github.com/xbmc/xbmc/commit/8d805c2de597e6cc190bdce3ceae2f419b3d677b) threads: free the std::thread object when a thread is stopped
- [`620fbbff`](https://github.com/xbmc/xbmc/commit/620fbbff9fa8c74b0aa81751f24644ba859f3f6b) Merge pull request #29978 from ksooo/videoinfotag-archive-playcount
- [`998331ed`](https://github.com/xbmc/xbmc/commit/998331ed5b7df91998db95789f81e2e2ac6650dd) Merge pull request #30007 from ksooo/videoplayer-reopen-hidden-subtitle
- [`142ba687`](https://github.com/xbmc/xbmc/commit/142ba68716c8ceb2e3c121ec3ca28f43d0f6f67e) Merge pull request #29991 from ksooo/activeae-late-start-clock
- [`06294e41`](https://github.com/xbmc/xbmc/commit/06294e41e9c0dc9dea70d2503f45ba25b154bee0) Merge pull request #30009 from ksooo/fileitemlist-sort-order
- [`d41eb00c`](https://github.com/xbmc/xbmc/commit/d41eb00c9116deb7b0e95a5cfa6c8bd3965cd0f1) Merge pull request #30000 from shaan-forks/fix-emudhra-ca-compromise
- [`a9ffc7ab`](https://github.com/xbmc/xbmc/commit/a9ffc7ab3e025471b2c1422d16d1f887f9ebd7a2) Merge pull request #29970 from olympia/texturecache-miss-load-cached
- [`88a43c0f`](https://github.com/xbmc/xbmc/commit/88a43c0fa3162ddcf239f570c3f64f1ff6609e1b) guilib: scale an image from the frame's own dimensions
- [`3aa6033f`](https://github.com/xbmc/xbmc/commit/3aa6033f99637ec74e22991533515043932728a0) guilib: tell the image decoder the size the caller will use
- [`3168a2f2`](https://github.com/xbmc/xbmc/commit/3168a2f24e46ef9e7332f4832b0ea462667d8d3b) TextureCacheJob: load an image only as large as the cache will keep
- [`434da3cd`](https://github.com/xbmc/xbmc/commit/434da3cdb7974dbc40d6796fd5f96c10f12a0c6e) Merge pull request #29895 from sunlollyking/retroplayer-shader-version-profile
- [`e18cac9a`](https://github.com/xbmc/xbmc/commit/e18cac9a61cc78ed6d57f8c594fc736769b0ff5a) [depends] Include GBM in Linux system GL libraries
- [`4705fd3e`](https://github.com/xbmc/xbmc/commit/4705fd3e35ec385c696f748036b67483c0951125) guilib: decode oversized JPEGs at a reduced size
- [`b505d452`](https://github.com/xbmc/xbmc/commit/b505d45266a2e5ec71c2b80b2ad17f11db637d59) [RetroPlayer] Leave the client's scissor test as it was after capture
- [`654662df`](https://github.com/xbmc/xbmc/commit/654662dfe9d5deea53e539a9cae9e6ab2f795025) Merge pull request #29765 from malard/fix-jsonrpc-pvr-image-urls
- [`212539a4`](https://github.com/xbmc/xbmc/commit/212539a46b1236ef2a452b672fe3b169cbfe7bc3) Merge pull request #29790 from malard/fix-demuxclient-keep-parsed-stream-props
- [`964b40db`](https://github.com/xbmc/xbmc/commit/964b40db6c1f757db211fb3bc1589ee03106f68f) Merge pull request #29779 from malard/software-renderer-rgb
- [`ab97a0d1`](https://github.com/xbmc/xbmc/commit/ab97a0d12eea6b875ba9665e9a93856bd7d0961b) Merge pull request #29762 from malard/nest-image-choice-namespace
- [`17b29f78`](https://github.com/xbmc/xbmc/commit/17b29f78b1db874611d0b5df672d9bb884649cf2) Merge pull request #29728 from malard/look-up-services-once
- [`4ef416ff`](https://github.com/xbmc/xbmc/commit/4ef416ffa6c0f7b206f21d1d52c2b7e975a7eba3) Merge pull request #29694 from malard/fix-videonav-all-entry-count
- [`f6253f17`](https://github.com/xbmc/xbmc/commit/f6253f17315edb835b10b71d83c1025dacdb5fd3) Merge pull request #29955 from garbear/cache-rename-fix
- [`8ba86889`](https://github.com/xbmc/xbmc/commit/8ba868899755e0644a8b7b36678d32e2f4393db3) [guilib] Keep processing multiimages with smart redraw
- [`677c28e0`](https://github.com/xbmc/xbmc/commit/677c28e0dbcb1a4af1651632347ec62bd5bb8394) Merge pull request #29992 from popcornmix/texturecache-decode-ceiling
- [`05ed311c`](https://github.com/xbmc/xbmc/commit/05ed311c764ff1fe81c5678d7b82a2dbb76da17d) Merge pull request #29995 from popcornmix/texturecache-jpeg-lowres
- [`30069420`](https://github.com/xbmc/xbmc/commit/300694203c8a30dac93ec1642482d9a0536aa672) Merge pull request #29996 from popcornmix/listprovider-free-art
- [`5bffa62e`](https://github.com/xbmc/xbmc/commit/5bffa62ea98ba055ff718cb427e6243b044f4d16) Merge pull request #29985 from sunlollyking/retroplayer-scissor-restore
- [`3b19c96b`](https://github.com/xbmc/xbmc/commit/3b19c96b464851b0e851fb4d53d77c6e61350318) Merge pull request #29723 from 78andyp/artfixes
- [`d2eef63e`](https://github.com/xbmc/xbmc/commit/d2eef63eaced1ae701a412f054fc70e76cab09cb) Merge pull request #30023 from garbear/fix-missing-gbm
- [`e1ca53d5`](https://github.com/xbmc/xbmc/commit/e1ca53d5861dbb3afcb58d652fc7af74e0bf2805) Merge pull request #29795 from popcornmix/threadleak
- [`4c377a8d`](https://github.com/xbmc/xbmc/commit/4c377a8db0d5eb8d6014dbe49a4254288c0b4be3) Merge pull request #29799 from popcornmix/guilimitlive
- [`3c155bc4`](https://github.com/xbmc/xbmc/commit/3c155bc4273877ab980c67948bd4604e24e38189) Merge pull request #29982 from sunlollyking/leaderboard-standings
- [`a097d697`](https://github.com/xbmc/xbmc/commit/a097d6978028aef8840b23695a57c606697f156a) Merge pull request #29965 from neo1973/fix-smartredraw-multiimage

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/47ee87ca...a097d697)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261023-a097d697-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261021-47ee87ca

**Homebrew Version:** `23.26.294`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-21 09:22:38 PDT`

**Commits:** 78

### All Commits

- [`250af933`](https://github.com/xbmc/xbmc/commit/250af933e19e6eaa6da36e07a4f2cba3e4a4bf70) [games][CGUIWindowGames] Remove a commented-out game info dialog and two bare todos
- [`85b13776`](https://github.com/xbmc/xbmc/commit/85b13776ee84b8e35efb6811bb20e553875e274b) [cmake] Isolate dependency downloads from shared cache writers
- [`6b2a6c68`](https://github.com/xbmc/xbmc/commit/6b2a6c68835e7ac43864bccc1acf4a0d0094908d) uwp: add libdovi dependency
- [`adc081f8`](https://github.com/xbmc/xbmc/commit/adc081f86f6c29bf09e5e8c1eeb30d700bc948ee) [test] Characterize Kodi URL and path semantics
- [`64e3ea88`](https://github.com/xbmc/xbmc/commit/64e3ea88d477f57b2c7016b4f1efa245e833c3f6) [utils] Add lossless URI reference parsing
- [`a01228ec`](https://github.com/xbmc/xbmc/commit/a01228ecd28eadc4a6d389e1c2b29854973b863f) [CMake] Don't disable optimizations for Mime.cpp on Clang
- [`fca12dca`](https://github.com/xbmc/xbmc/commit/fca12dca06ec305cc28cbafec90badf6fb8b6680) [RetroPlayer] Only read a savestate when a game is resumed from one
- [`ee93b2b3`](https://github.com/xbmc/xbmc/commit/ee93b2b3688d989c3a5aff6d8e17f2412cc48b53) [cmake] Support SOURCE_SUBDIR for dependency builds
- [`11458b74`](https://github.com/xbmc/xbmc/commit/11458b74ddc975229e805c86194d10906b4e1aa3) [tools/depends][target] Add Zstandard dependency
- [`e105eeb4`](https://github.com/xbmc/xbmc/commit/e105eeb4b4214b629a6fbd7a3f321f4b1eeadf8a) [cmake] Introduce Zstandard dependency discovery
- [`a6bcd5a2`](https://github.com/xbmc/xbmc/commit/a6bcd5a2bbe8a3dd7172446dad5a8824c6e749fe) [cmake] Enable Zstandard support in curl
- [`8d3d054e`](https://github.com/xbmc/xbmc/commit/8d3d054edaa449d6f0c5d65b57627db2b4e55274) [cmake] Build MariaDB with static Zstandard support
- [`6d9181e4`](https://github.com/xbmc/xbmc/commit/6d9181e4cba470730665a61223cf998a52b747f4) [games] Add more details to a game's info tag
- [`575bbd95`](https://github.com/xbmc/xbmc/commit/575bbd956e5f3e08b95c626f9e442fc832b0590a) [filesystem] CFile::LoadFile: return -1 when the file cannot be read
- [`72fda1d0`](https://github.com/xbmc/xbmc/commit/72fda1d0a5046e9e1fb501e9196783e723091e29) [filesystem] HTTPDirectory: read through CFile instead of CCurlFile
- [`e82f29c1`](https://github.com/xbmc/xbmc/commit/e82f29c1f6eb53a1936e37d135cf41e8ec65a8c0) [addons] Repository: read through CFile instead of CCurlFile
- [`cc647782`](https://github.com/xbmc/xbmc/commit/cc647782d9f58145b3f83dbf4499e3bdc8ac93d8) [CDateTime] Get the time zone bias for dates before 1970 on POSIX
- [`417dc3a1`](https://github.com/xbmc/xbmc/commit/417dc3a176baa20dcd80f41ba88c32ebe0b4f95a) [CMake] Add precompiled header support for non-Windows platforms
- [`a25aa714`](https://github.com/xbmc/xbmc/commit/a25aa714d57345df40f1ca51bc224eecaeb0c490) [CMake] Keep ccache effective with precompiled headers
- [`ca502c9e`](https://github.com/xbmc/xbmc/commit/ca502c9ef4bf6bf0cbe02aec6a02b84ff34c9c8c) [guilib] Keep processing windows while interim images are shown
- [`28d01a46`](https://github.com/xbmc/xbmc/commit/28d01a462069d601c1f95e09be6ee982bdd098dd) [VideoPlayer] DVDFactoryInputStream: resolve redirects through CFile
- [`26def6e5`](https://github.com/xbmc/xbmc/commit/26def6e58bc4839a466f5348ddff504ec20e2ea1) wasm/tizen: BSD sockets over the Tizen Sockets Extension
- [`a9056143`](https://github.com/xbmc/xbmc/commit/a90561435976343b1bae5756031bf6345d9b8ff8) wasm/filesystem: serve http(s) through XMLHttpRequest without sockets
- [`68459f1b`](https://github.com/xbmc/xbmc/commit/68459f1bc9e979cfdde0c6f1a6febb08b2ad8ea8) [GUILIB] CGUIImage: report the incoming image right away
- [`efab72aa`](https://github.com/xbmc/xbmc/commit/efab72aa70be286873daf3f90a62a3edf8be67a6) Merge pull request #29883 from sunlollyking/retroplayer-skip-empty-savestate
- [`70256bc9`](https://github.com/xbmc/xbmc/commit/70256bc9ac72cc3e6fe08cdcf4fb450ebcfdcbe4) [RetroPlayer] Remove the unreachable savestate game client warning
- [`7915e245`](https://github.com/xbmc/xbmc/commit/7915e245f54b1426db5a529235026c987c40468b) Merge pull request #29890 from sunlollyking/game-info-tag-details
- [`8f6c50bd`](https://github.com/xbmc/xbmc/commit/8f6c50bd005f5b96426db93f8861cb063b2ebb21) Merge pull request #29843 from garbear/concurrent-downloads
- [`a2f8f396`](https://github.com/xbmc/xbmc/commit/a2f8f396fa08a9e5b51c0d81a81c84b09d935674) [RetroPlayer] Leave scissor testing disabled after capture
- [`2dc6f964`](https://github.com/xbmc/xbmc/commit/2dc6f964bdc57b6fcfa22ad63956d721b065634e) xbox: add dolby vision low latency and transform plugin
- [`56f0e005`](https://github.com/xbmc/xbmc/commit/56f0e005fb457e3d37e5752acaf94126673a0a14) [MediaManager] Keep the optical drive off the GUI and application threads.
- [`b1d28895`](https://github.com/xbmc/xbmc/commit/b1d28895db6f590552b56d8ce95089291fe7f5d7) [MediaManager] Don't let a finished job describe a disc that was ejected.
- [`839cf04b`](https://github.com/xbmc/xbmc/commit/839cf04b471b0333c9c01ea46391d61680b82418) [MediaManager] Work the tray from a job, not the application thread.
- [`5ea85c61`](https://github.com/xbmc/xbmc/commit/5ea85c611cdfbb248b4bab2434e8c8d4f534f4cf) [Disc] Report whether a tray operation moved the drive.
- [`ea3ed638`](https://github.com/xbmc/xbmc/commit/ea3ed63884c991774bc7a0151b12dabbc31c6679) [MediaManager] Leave autorun to the disc detection thread except on Windows.
- [`a0f6e219`](https://github.com/xbmc/xbmc/commit/a0f6e219e758d62e2c11a94275da92f1ce455d6b) [MediaManager] Leave reading the disc to a job when the GUI polls.
- [`0d5945a5`](https://github.com/xbmc/xbmc/commit/0d5945a589b74590fc780f472ce9f21595df5ab7) [MediaManager] Forget the Blu-ray playlist status when a disc arrives.
- [`46d4cf21`](https://github.com/xbmc/xbmc/commit/46d4cf2171a7ef85ba22d8b501ba2025d7154550) [macOS/tvOS] build in Release config
- [`5260e44c`](https://github.com/xbmc/xbmc/commit/5260e44c169ada5eeda3d9fef0492b2cd7baa714) [iOS] build RelWithDebInfo, package debug symbols for AppStoreConnect
- [`b0dbf25c`](https://github.com/xbmc/xbmc/commit/b0dbf25c9b6c1538462f49ca8efe44221f537ed0) [buildsteps] pass `--disable-debug` for anything but Debug config
- [`562dd54c`](https://github.com/xbmc/xbmc/commit/562dd54c8b55f4f5246e8b30f9b47e879ccc5fa2) [darwin_embedded] remove unused dSYM copying from the packaging scripts
- [`32f47f70`](https://github.com/xbmc/xbmc/commit/32f47f70a0327aaee99665cbf80ad7d6cf49d090) [Games] Let a game client ask for fast-forward
- [`c085541b`](https://github.com/xbmc/xbmc/commit/c085541b1dadb32dd80040b1ab45d5d102d3e6d1) Merge pull request #29861 from cscd98/dolby-vision-xbox
- [`88ae1b47`](https://github.com/xbmc/xbmc/commit/88ae1b4791e57cd2711429872fb5e763cdf19eb4) Merge pull request #29372 from 78andyp/status
- [`262e3a86`](https://github.com/xbmc/xbmc/commit/262e3a86f2f44ec486a19532dd261d95257d856e) [Application] Keep the startup job event alive until Set() returns.
- [`eca4f20a`](https://github.com/xbmc/xbmc/commit/eca4f20a835516c85362c6a01f2a86f7c807d073) [Stacks] Classify stack parts as video so .iso parts don't start RetroPlayer.
- [`b3870943`](https://github.com/xbmc/xbmc/commit/b387094301b30f8580fcd92f1f590e664eab069e) Merge pull request #29758 from 78andyp/crash
- [`9d576155`](https://github.com/xbmc/xbmc/commit/9d576155045f89a365b2777b084f9b603d0ee933) Merge pull request #29929 from garbear/rp-scissor
- [`b6b56b67`](https://github.com/xbmc/xbmc/commit/b6b56b6779679dfb1da655015befd21514730c46) Merge pull request #28476 from garbear/enable-zstd-curl
- [`180aca76`](https://github.com/xbmc/xbmc/commit/180aca7664d605280474d960c880c11fe7132f91) Merge pull request #29570 from kambala-decapitator/apple-release
- [`1d3419b0`](https://github.com/xbmc/xbmc/commit/1d3419b08e9ba8ccf57f607528e96851c811222c) Merge pull request #29837 from garbear/lossless-uri
- [`ae78af5f`](https://github.com/xbmc/xbmc/commit/ae78af5f64d2acb79e4dc4e95dd230b5d04bb806) Merge pull request #29885 from sunlollyking/retroplayer-drop-unreachable-client-warning
- [`fe8292d1`](https://github.com/xbmc/xbmc/commit/fe8292d1019c801b2c8b8b709c34316f48cf50ab) Merge pull request #29893 from sunlollyking/game-fastforward
- [`e80aac24`](https://github.com/xbmc/xbmc/commit/e80aac246026eaa426dd1357fe8cb0e84cc291eb) Merge pull request #29946 from 78andyp/stackfix
- [`2238d34d`](https://github.com/xbmc/xbmc/commit/2238d34d2d6269fe01c490765444a102d5551c95) [test] Test the AUTOINCREMENT rebuild directly
- [`18bce6d2`](https://github.com/xbmc/xbmc/commit/18bce6d2c2c70415860794bc509fd5d316c5e55d) Merge pull request #29902 from neo1973/fix-smartredraw-interim-images
- [`f0534ad1`](https://github.com/xbmc/xbmc/commit/f0534ad16e65ffce53e3d797bd3487334fa818f8) Merge pull request #29960 from 78andyp/dbtestfix
- [`e4957913`](https://github.com/xbmc/xbmc/commit/e4957913df124447a7d379529e584171c51370e4) [cmake] FindCurl: pass resolved zstd to an installed curl config
- [`f2343296`](https://github.com/xbmc/xbmc/commit/f23432964fe34369cd998f36d94c00a09a319ac8) [cmake] FindCurl: restore CMAKE_MODULE_PATH after the curl config lookup
- [`d354fb7d`](https://github.com/xbmc/xbmc/commit/d354fb7dc556dec969dfc583cfdde31fc48e8053) Merge pull request #29961 from 78andyp/windowsfix
- [`0ca6ddb1`](https://github.com/xbmc/xbmc/commit/0ca6ddb1073b0537902b55891ced7503a6c4b91c) [Estuary] Avoid duplicate version names in asset folders (#29913)
- [`f034024a`](https://github.com/xbmc/xbmc/commit/f034024a267559b5dc49b35796420a01a8de5e27) wasm/filesystem: handle XHR credentials safely
- [`51be90c3`](https://github.com/xbmc/xbmc/commit/51be90c393f8c45dc1594cc7efe7fa1d65e3dc1b) Merge pull request #29557 from neo1973/pch-non-windows
- [`cdbfacb1`](https://github.com/xbmc/xbmc/commit/cdbfacb15acc9d6b7b7c24d13fe5f0c84d88154d) [AudioEngine] ActiveAE: Do not mute in-sync samples while measuring the sync error
- [`e384f2f8`](https://github.com/xbmc/xbmc/commit/e384f2f897c6c089f74641c2dbba953230648fa4) [depends] mariadb: declare static zstd plugin in libmariadb.pc
- [`7ca2fcdd`](https://github.com/xbmc/xbmc/commit/7ca2fcdde53b04ded54f6031db5035c8150569cf) Merge pull request #29896 from sunlollyking/tz-bias-before-1970
- [`8743c6cf`](https://github.com/xbmc/xbmc/commit/8743c6cf564198ef833f6ec5368c47a6a3f8561d) Merge pull request #29781 from malard/remove-games-window-dead-code
- [`b4a8b410`](https://github.com/xbmc/xbmc/commit/b4a8b410c2cc72c6e2d750633329ee230d1be87e) Merge pull request #29980 from 78andyp/webosfix
- [`0acda0b8`](https://github.com/xbmc/xbmc/commit/0acda0b8b7d34b7e3b284f68cce56456b15b93af) [posix][smb] percent encode the colons of an IPv6 host again
- [`c13d40b9`](https://github.com/xbmc/xbmc/commit/c13d40b95b0073717a1d825dcad6f6bea34cb547) [posix][smb] read errno before strerror() when reporting failures
- [`37a2ca24`](https://github.com/xbmc/xbmc/commit/37a2ca24bc212767319a6db29a49ee9d111c6cf6) [posix][smb] treat libsmbclient's offset EINVAL codes as EINVAL
- [`f0a88217`](https://github.com/xbmc/xbmc/commit/f0a882175f9e60b7bca0ef55302bc757a3b38f4a) [dialogs] CGUIDialogExtendedProgressBar: Open dialog asynchronously
- [`9f66e981`](https://github.com/xbmc/xbmc/commit/9f66e981b0d1228b33bf040f1d1cda7cd8657f14) [dialogs] Test that GetHandle() does not wait for the GUI thread
- [`899f4bc6`](https://github.com/xbmc/xbmc/commit/899f4bc644c584570839fa9195256149e58712a6) Merge pull request #29984 from ksooo/activeae-sync-no-mute
- [`1e3e298b`](https://github.com/xbmc/xbmc/commit/1e3e298b68cc6d99fbdc7e3114a81ae2e93f1f6e) Merge pull request #29817 from clementperon/upstream/08-filesystem-network
- [`24ebd0f2`](https://github.com/xbmc/xbmc/commit/24ebd0f2f7c48ca7a7b3f2a7a5c1816355f8b6dd) Merge pull request #29925 from MikeSiLVO/fix-getlabel-pending-image
- [`8fc88d5a`](https://github.com/xbmc/xbmc/commit/8fc88d5a9773de75b5a67a6ea38cdaaee90e5157) Merge pull request #29969 from 78andyp/ipv6
- [`47ee87ca`](https://github.com/xbmc/xbmc/commit/47ee87ca616578267a0d34c6759918807f605cc5) Merge pull request #29945 from 78andyp/crash2

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/ef8105c7...47ee87ca)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261021-47ee87ca-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261017-ef8105c7

**Homebrew Version:** `23.26.290`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-17 07:44:07 PDT`

**Commits:** 33

### All Commits

- [`243dbe71`](https://github.com/xbmc/xbmc/commit/243dbe712c8dcd245ce3a9ed91ad959b431f959e) [Windows] Enable ccache for Visual Studio builds
- [`61c7d72e`](https://github.com/xbmc/xbmc/commit/61c7d72e7b9c4bcea24c7175f67bfa2a675aaa82) utils: add CGLBufferArena for small shared vertex ranges
- [`235eb321`](https://github.com/xbmc/xbmc/commit/235eb321dcd67ff026b654c15b43c2b0ede0dc96) guilib/GUIFontTTFGLES: share text vertex storage through a buffer arena
- [`bda2d5ba`](https://github.com/xbmc/xbmc/commit/bda2d5ba218be570317b80f157188ac7f8e85b10) [games] Answer ListItem labels from a game's own details
- [`316c7b98`](https://github.com/xbmc/xbmc/commit/316c7b9865d4536001c4257095049c2bf5bf09b9) [games] Sort a game list by title, year and genre
- [`45b3bac4`](https://github.com/xbmc/xbmc/commit/45b3bac450659d911502c1a2f3e75111b40caaf4) guilib/GUIFontTTFGLES: shrink text vertices from 24 to 16 bytes
- [`aa4661a8`](https://github.com/xbmc/xbmc/commit/aa4661a8a2d66ae2e85e68f5986db208aa110f16) [Video][Database] Fix a clean listing an episode once for each folder of its show.
- [`53d4ca8c`](https://github.com/xbmc/xbmc/commit/53d4ca8c78fdbeb5a17d2863d80efcece670828d) [Video][Database] Keep movie art the new default version lacks.
- [`30be4789`](https://github.com/xbmc/xbmc/commit/30be4789b5892bfb179e78a416d40c80e2552e12) [VideoPlayer][Windows] Fix HQ scaler cache in stereo modes.
- [`21cb09df`](https://github.com/xbmc/xbmc/commit/21cb09dfea303c05625359f7bc9e38894ba6307c) [VideoPlayer][Windows] Fix right eye of Pixel Shaders output in split stereo modes.
- [`564a6417`](https://github.com/xbmc/xbmc/commit/564a6417b5cf201c6a92ca0086386e72248da13c) [GUI] Age dirty regions once per frame in stereo modes.
- [`4208561c`](https://github.com/xbmc/xbmc/commit/4208561ce51ada45e2c6490e4c3823ca0f85b58c) [depends] Update TagLib to 2.3.2
- [`7692b7c6`](https://github.com/xbmc/xbmc/commit/7692b7c653af7ad2c18020b3bac255398de6640e) [Video] Don't re-import movies already in the library on update.
- [`670ef0f0`](https://github.com/xbmc/xbmc/commit/670ef0f04f9682bd03b660e872cdd7ccdabe0bf8) [guilib] Allow textures to keep subpixel positions
- [`6fab3d57`](https://github.com/xbmc/xbmc/commit/6fab3d575aebeaa1821d1fbaf346f234b93b9864) [guilib] Keep subpixel textures fractional only while they move
- [`b6dfbb1f`](https://github.com/xbmc/xbmc/commit/b6dfbb1fac45cefd257debb5a3a747fd10b3d467) [guilib] Settle subpixel textures a moment after they stop
- [`9a1e3f8c`](https://github.com/xbmc/xbmc/commit/9a1e3f8c5f05d59639186b71cf1ce3db8d1df5f2) [Video][Bluray] Decouple context menu 'Choose Playlist' from automatically playing the choice. This allows selection separately to playback.
- [`ad13d6db`](https://github.com/xbmc/xbmc/commit/ad13d6db8192b0cf1c42191c105bcaefecf939d0) [UDF] Read ahead when reading a few blocks of an image
- [`5376187a`](https://github.com/xbmc/xbmc/commit/5376187af7814c6880e00711aae7852240b05f78) [UDF] Don't read each file's size when listing without file info
- [`c88b87b0`](https://github.com/xbmc/xbmc/commit/c88b87b01b98f3c6c382ed269dd625b710e1c53b) [DiscsUtils] Look for a bluray image's index in BDMV first
- [`664c98a4`](https://github.com/xbmc/xbmc/commit/664c98a47986902d7cb6f22d35fd9fc202a25479) Merge pull request #29835 from sunlollyking/game-listitem-labels
- [`1f09aebf`](https://github.com/xbmc/xbmc/commit/1f09aebfa7856f11d8e3c46209c4da6bc594f231) Merge pull request #29839 from garbear/update-taglib
- [`f31214e8`](https://github.com/xbmc/xbmc/commit/f31214e82e7b7e2f13193fed9737bef00cd11016) Merge pull request #29716 from clementperon/gles-font-vertex-arena
- [`ca2ccdc8`](https://github.com/xbmc/xbmc/commit/ca2ccdc855ba2b9024c95e0a03d17b2841ae8f4d) Merge pull request #29822 from garbear/windows-ccache
- [`efc26d71`](https://github.com/xbmc/xbmc/commit/efc26d719f8832d03e7694378ff82c5b7313a3e4) Merge pull request #29857 from 78andyp/delete2
- [`6581bb80`](https://github.com/xbmc/xbmc/commit/6581bb809145540fa0ceb78d56a1c2a8930f4f31) Merge pull request #29672 from 78andyp/missing
- [`4e681966`](https://github.com/xbmc/xbmc/commit/4e681966b251c6d561a496a66c355af81c59df49) Merge pull request #29410 from 78andyp/various
- [`fd041b7d`](https://github.com/xbmc/xbmc/commit/fd041b7de9ce12eefcb02544ab5a2759e9e9c370) Merge pull request #29859 from 78andyp/stereo
- [`48dec8fb`](https://github.com/xbmc/xbmc/commit/48dec8fb6957596357cf39bc08ef51b901721af6) Merge pull request #29742 from 78andyp/test
- [`c7c26084`](https://github.com/xbmc/xbmc/commit/c7c26084f84b258fb59bb51a84cd10a70256b26a) [Estuary] Fix video version icons and labels (#29832)
- [`85cd79a0`](https://github.com/xbmc/xbmc/commit/85cd79a00cfaff6212cf5265c91f92fddb9846a5) Merge pull request #29493 from kel-mo/gui-subpixel-textures
- [`fb170c24`](https://github.com/xbmc/xbmc/commit/fb170c2456abf471da6f4a630a10ec0edfbd5a30) [Windows] Report the selected ccache and its statistics after the build (#29881)
- [`ef8105c7`](https://github.com/xbmc/xbmc/commit/ef8105c71ca79843ec58b088bfb5ea25349ab510) Merge pull request #29894 from 78andyp/discperf

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/41a645ab...ef8105c7)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261017-ef8105c7-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261015-41a645ab

**Homebrew Version:** `23.26.288`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-15 09:02:47 PDT`

**Commits:** 89

### All Commits

- [`b34415bd`](https://github.com/xbmc/xbmc/commit/b34415bde03ff6be4519d365bde975bb50cb4a06) Use local .strm files as subtitle anchors
- [`a169167d`](https://github.com/xbmc/xbmc/commit/a169167d30b648db91c0744984be3d790c5e67c5) SMBWSDiscoveryListener: fix stack buffer overflow in UDP receive path
- [`ec06f163`](https://github.com/xbmc/xbmc/commit/ec06f1638551f93edd29ea07aef5522379626c26) cc_decoder: fix heap buffer overflow in cc_to_text
- [`9d1c26c2`](https://github.com/xbmc/xbmc/commit/9d1c26c23121f94887aa7c5b47d7a24a282bb2ae) [python] Release the GIL in xbmc.getInfoLabel() and getInfoImage()
- [`400cbba6`](https://github.com/xbmc/xbmc/commit/400cbba6f7b9c5fff81c863e5d3542f4220e8cb8) [skin] Guard skin setting registration and access with a lock
- [`c65b242d`](https://github.com/xbmc/xbmc/commit/c65b242d412fa388faf70ae07c2b643f4dbb92fd) [wayland] Fail video sync setup when the refresh rate is unknown
- [`b4db7800`](https://github.com/xbmc/xbmc/commit/b4db780014fc8b038f637a3aacdab1b8fbd63668) [wayland] Use the refresh rate of the presented event for video sync
- [`c168ae8b`](https://github.com/xbmc/xbmc/commit/c168ae8b1418d74b10498566674fbbc8d087bb74) [VideoPlayer] Don't reopen a stream if it is already selected
- [`aea60c33`](https://github.com/xbmc/xbmc/commit/aea60c33fce87f0fcd98bc8ce9ae82be6e7b822d) [games] Keep each game's saves and state in one folder
- [`9d1a3fb1`](https://github.com/xbmc/xbmc/commit/9d1a3fb14f9800ed3e19177ca32348515719d563) [games] Find a game's folder from any form of its path
- [`ce5a21ff`](https://github.com/xbmc/xbmc/commit/ce5a21ff746eb5d77457194fddb5a6600e46f467) [GUI] Play the selected cue sheet track when started from the files view
- [`955f6ee1`](https://github.com/xbmc/xbmc/commit/955f6ee1f33fbffdf351a87bf37834b43fc185ee) RetroPlayer: Advance the shader frame count at the playback speed
- [`ace0110e`](https://github.com/xbmc/xbmc/commit/ace0110e5cfbe86a3b4f5256b4a55314ee558de8) [games] Key a game's folder on its last two folders and file name
- [`f9a662af`](https://github.com/xbmc/xbmc/commit/f9a662afe9eb9d5abff5231e6a0699d9bce88108) [ActiveAE] Reset AC3/EAC3 encoder on flush when transcoding
- [`a282c288`](https://github.com/xbmc/xbmc/commit/a282c288d30f8ce30b70332abed3a9d3dd494bc6) [guilib] Protect m_vecTextures with m_section in CGUITextureManager
- [`c22e472f`](https://github.com/xbmc/xbmc/commit/c22e472fa18422aaeabbef690f6809870bae93ee) [video] Start the thumb loader after the items are filtered
- [`3f48799f`](https://github.com/xbmc/xbmc/commit/3f48799fb0c708ca4546871f77090856b42b1b7e) [guilib] Protect the list item layouts against concurrent SetInvalid()
- [`f66b6c42`](https://github.com/xbmc/xbmc/commit/f66b6c42342ffc3c25e7fe5f6b4c0dd8c07095e3) [filesystem] Lock the cache in CDirectoryCache::ClearFile()
- [`a5ff10c5`](https://github.com/xbmc/xbmc/commit/a5ff10c5db4cc020966d7bbc27f64efd128242e7) [pvr] Channel group thumbs: Skip channels without icon
- [`deadbd47`](https://github.com/xbmc/xbmc/commit/deadbd470285558e371c07220f4476ee39f33df5) [pvr] Channel group thumbs: Refresh when the tiled channel icons change
- [`5cfdea9a`](https://github.com/xbmc/xbmc/commit/5cfdea9ac7d5e4678cd7a9fd71570bad69022724) [music] Stop the thumb loader while the items are filtered
- [`66fa879c`](https://github.com/xbmc/xbmc/commit/66fa879ca70e80e313b919c9ec3d41d52d0e729e) [guilib] Keep processing windows while background images are loading
- [`3ebe1534`](https://github.com/xbmc/xbmc/commit/3ebe15341bc77dc0b8074a8e9b98156ecaf14626) [guilib] Process all dialogs when a dialog changes
- [`b0deb27f`](https://github.com/xbmc/xbmc/commit/b0deb27f586d8be82198ee3653181242e78415be) [skin] Notify windows when skin timers change
- [`bfe67cfb`](https://github.com/xbmc/xbmc/commit/bfe67cfba71f8c4ff110c3d1b932f90d5b7b8209) [guilib] Mark fade labels dirty when their labels change
- [`6f8e5925`](https://github.com/xbmc/xbmc/commit/6f8e592550ea100712da704bc113810c8a018e8d) [guilib] Keep retained list item layouts across container resets
- [`d16bbe69`](https://github.com/xbmc/xbmc/commit/d16bbe69f5e4661b4d03d9f8648678c97deca732) pictures: stop over-allocating the image rotation buffer
- [`f28581a6`](https://github.com/xbmc/xbmc/commit/f28581a6d42e6d26fcc85a5e499e4024e2ef01e9) [pictures] Keep picture details across restarts
- [`8d041a06`](https://github.com/xbmc/xbmc/commit/8d041a061a15c8e1212209a47d7c32335cfb5eb5) [games] Keep a game's folder and cheat choice when the library moves
- [`9a51b8dd`](https://github.com/xbmc/xbmc/commit/9a51b8dd76dd0e36961e42a7db752a964986d7b0) [Windows] Bump pycryptodome to 3.24.1
- [`266f5065`](https://github.com/xbmc/xbmc/commit/266f5065a76caa19184ad3fb21affb879115e705) windowing/gbm: apply the GUI size limit on 1080p displays too
- [`2a8e25c3`](https://github.com/xbmc/xbmc/commit/2a8e25c3f26f8a4c6b40e63cbcfe525c9da97805) [pvr] Channel group thumbs: Replace magic number for max tiles
- [`3dcee3b1`](https://github.com/xbmc/xbmc/commit/3dcee3b1eba8971dd441616b20684469a741c488) Merge pull request #29615 from thexai/pycryptodome-3.24.0
- [`e5d5ba7e`](https://github.com/xbmc/xbmc/commit/e5d5ba7eeea728f68ad4b16242450c9c4d64e6bd) Merge pull request #29689 from sunlollyking/games-per-game-folder
- [`cbf502d9`](https://github.com/xbmc/xbmc/commit/cbf502d998cc50d9fd7eb16bae962ca9e1b554ca) Merge pull request #29786 from Portisch/fix_main_menu_selection
- [`f881012b`](https://github.com/xbmc/xbmc/commit/f881012b10c547622d9c5a75d7255fbcf5f3c9a0) Merge pull request #29545 from TristanInSec/fix/wsdiscovery-recvfrom-oob
- [`5fff0621`](https://github.com/xbmc/xbmc/commit/5fff062126f050d9f1d8f71de46704fdf26636fd) Merge pull request #29546 from TristanInSec/fix/cc608-text-heap-overflow
- [`679620af`](https://github.com/xbmc/xbmc/commit/679620af9e29d13abb5d16f096bbece72f12f16b) Merge pull request #29692 from sorin-suciu/fix-files-view-cue-track-selection
- [`8fd95313`](https://github.com/xbmc/xbmc/commit/8fd95313199e39d68c6c01e11d5113da870bf21c) Merge pull request #29714 from VuzzyM/reset-encoder
- [`0a8f5abe`](https://github.com/xbmc/xbmc/commit/0a8f5abe2d0ca6afacb51eb89acb046dc04ae446) [games] Keep a game's folder when its Windows drive letter changes
- [`d825e2ce`](https://github.com/xbmc/xbmc/commit/d825e2ce780bba6be7bff7fd38dee25e33d95c51) Merge pull request #28077 from senendds/fix-strm-subtitles
- [`8cfc1476`](https://github.com/xbmc/xbmc/commit/8cfc1476996bb185373e4d6f4bdda67ae7fd361c) [Games] Name the file an emulator is missing when it can't load a game
- [`71d5d847`](https://github.com/xbmc/xbmc/commit/71d5d84769c4c531ac29f1121fd46dba2222dfef) Merge pull request #29639 from sunlollyking/retroplayer-shader-speed
- [`42c0ea8d`](https://github.com/xbmc/xbmc/commit/42c0ea8db6df87993af2802526b4d9dc7d248219) RetroPlayer: Count shader frames at the speed the game rewinds
- [`8f988431`](https://github.com/xbmc/xbmc/commit/8f988431ca75ee66689ccb1f8e4697eb8ef64aa8) Merge pull request #29548 from kel-mo/python-infolabel-release-gil
- [`0d8f0b17`](https://github.com/xbmc/xbmc/commit/0d8f0b174efb7b8a921a708b2b7073a6684f89a0) [guilib] Allow textures to be mipmapped
- [`53aef6f9`](https://github.com/xbmc/xbmc/commit/53aef6f98e3ea3c4037e2e8818edc29e0f087922) [cmake] Fix Windows LCMS2 definitions after rediscovery
- [`cf1f47ac`](https://github.com/xbmc/xbmc/commit/cf1f47ac15d70fbc6223a42d5fa8abe59ffe594a) Merge pull request #29796 from popcornmix/rotatebuffer
- [`37d3f24e`](https://github.com/xbmc/xbmc/commit/37d3f24ebc1c4e93c9c20604bc2c4a95f8454ffd) Merge pull request #29739 from ksooo/pvr-channel-group-thumbs
- [`13b52717`](https://github.com/xbmc/xbmc/commit/13b52717245dd41459bf3df0f7584ccbe2df902a) threads: make Join() with a max() timeout actually wait
- [`43edf43d`](https://github.com/xbmc/xbmc/commit/43edf43dc66fb3a18e85bab3a80ad0c020c66472) [Video][Player] Implement seek whilst paused.
- [`6d4e50ac`](https://github.com/xbmc/xbmc/commit/6d4e50ac3e9b99bbf4eaabf4b0664a3684bc0316) [Video][Player] Remove unused variable.
- [`02dc672f`](https://github.com/xbmc/xbmc/commit/02dc672f484f3cf82055953f2812027554e67129) [RenderManager] Fix pause -> rewind -> pause did not stop smoothly.
- [`c44272cd`](https://github.com/xbmc/xbmc/commit/c44272cd0e991e2d131da6f5b0337de74db39ea1) [Video][Player] Fix excessive seeks on rewind.
- [`74ee3ae1`](https://github.com/xbmc/xbmc/commit/74ee3ae14658787fc14b0e3eed0f22931873239e) [Video] Publish stream details once instead of rebuilding them in place.
- [`096e214f`](https://github.com/xbmc/xbmc/commit/096e214fe155450e311d92515cddef41e1f82225) Merge pull request #29818 from sunlollyking/pictures-details-cache
- [`1a7630c0`](https://github.com/xbmc/xbmc/commit/1a7630c092c1c786789e47ef5731d09b4de78b81) [Video] Fix missing movie information within sets (#29736)
- [`2f83a932`](https://github.com/xbmc/xbmc/commit/2f83a932f9b328e1f69958d07ad9a8e53f5e2971) [cleanup] Remove a header, two members and a property nothing uses (#29696)
- [`381ccc8d`](https://github.com/xbmc/xbmc/commit/381ccc8d62c4ce951a6e18bb41b8c1e6120bd1d2) [VideoDatabaseDirectory] Read the details level with the variant's fallback (#29697)
- [`8785725c`](https://github.com/xbmc/xbmc/commit/8785725c669eda8ede27926fd8378db61f1a8d62) [VideoPlayer][RDS] Accept language code 1, Albanian (#29698)
- [`0b312d14`](https://github.com/xbmc/xbmc/commit/0b312d14f6604b4a00a359b88a9bd24a457771f1) [Doxygen][CMusicDatabase] Describe the song and album parameters as they are (#29705)
- [`4673b0f6`](https://github.com/xbmc/xbmc/commit/4673b0f6ed929bfc7bf13f020ad6ecacd7699c94) [builtins][CleanLibrary] Clean the content named in any case (#29712)
- [`afe9b316`](https://github.com/xbmc/xbmc/commit/afe9b316af6ce48c89d3eded3b0613620bf6f7da) [language][CLangInfo] Take the region's long date format for a regional long date (#29718)
- [`492d01b0`](https://github.com/xbmc/xbmc/commit/492d01b042761bec828bbb31b1a3d79e34bc7e79) [UPnP][UPnPInternal] Keep every artist and genre of a song, and share the mapping's conversions (#29731)
- [`4aca3567`](https://github.com/xbmc/xbmc/commit/4aca3567f4fecba31a27b069dc078557512e4a16) [playlists] Add a smart playlist feed that deals its matches without repeats (#29713)
- [`1e5bc7aa`](https://github.com/xbmc/xbmc/commit/1e5bc7aaf32e1b5456b63c0e57442fa055206034) [media][ContentNames] Name the remaining content strings in library URLs, databases and UPnP (#29699)
- [`1d03a755`](https://github.com/xbmc/xbmc/commit/1d03a755617307fb69f5cb3a1dc0306a53a10b5b) [pictures][CPictureInfoTag] Replace SetInfo with SetResolution and SetDateTimeTaken (#29695)
- [`bd7f9f99`](https://github.com/xbmc/xbmc/commit/bd7f9f99d2d5e2a229058108a4893f35bab4a05e) [Video][VideoUtils] Set a show or season's episode counts in one place (#29701)
- [`25d6103d`](https://github.com/xbmc/xbmc/commit/25d6103d83eeb23c18c6c656959a56127acd7040) [application] Skin, volume and power handle their own setting callbacks (#29710)
- [`08fce0ca`](https://github.com/xbmc/xbmc/commit/08fce0ca8556e0260ffc34102678d5f2a43396ef) [utils] Name the default images a skin provides once (#29725)
- [`0a18f184`](https://github.com/xbmc/xbmc/commit/0a18f1848bce2f479b59e27597a740f65a689ad6) [Util] Find the playlists folder wherever the user keeps it (#29726)
- [`685dc56f`](https://github.com/xbmc/xbmc/commit/685dc56fdcaa97302e733abcae144350fa53cd1f) RetroPlayer: Stop the savestate capture test racing its worker thread (#29745)
- [`4088fb0e`](https://github.com/xbmc/xbmc/commit/4088fb0e914945f569aa87dc02364f510e1d8343) [dialogs] Name the numeric dialog's modes once, as DIALOGS::NUMERIC_MODE (#29727)
- [`4b207809`](https://github.com/xbmc/xbmc/commit/4b2078099e84324da486b2a03349a6ec75b4a2e5) [addons] Name the content a plugin provides in one table (#29711)
- [`590ecc01`](https://github.com/xbmc/xbmc/commit/590ecc017ec6d109969475cf00abec8ef9ab8a65) Merge pull request #29778 from neo1973/fix-smartredraw-background-images
- [`d95558df`](https://github.com/xbmc/xbmc/commit/d95558dfa3acf31d0fe0a65d3477160cee6fe27d) Merge pull request #29735 from neo1973/fix-gui-data-races
- [`03052882`](https://github.com/xbmc/xbmc/commit/030528827a9d524c9a29f14f52798758cc42d07d) Merge pull request #29603 from neo1973/wayland-presentation-refresh
- [`b373a04c`](https://github.com/xbmc/xbmc/commit/b373a04cebb506332d912395f887c5cf77d2cd33) Merge pull request #29518 from kel-mo/gui-mipmap-textures
- [`5d3030c3`](https://github.com/xbmc/xbmc/commit/5d3030c3f358de32895385001627a02c3ad42b35) Merge pull request #29516 from kel-mo/videoplayer-same-audiostream
- [`2160595a`](https://github.com/xbmc/xbmc/commit/2160595a170e9c514fe2c82a1bdc8f69f484fbf2) Merge pull request #29847 from sunlollyking/games-folder-windows-root
- [`07c2b2e1`](https://github.com/xbmc/xbmc/commit/07c2b2e11c02d0164d5055494a4dee9f04e38c47) Merge pull request #29792 from sunlollyking/game-load-failed-message
- [`f918831a`](https://github.com/xbmc/xbmc/commit/f918831ad61bd27197f4162fa6af90385d97ca18) Merge pull request #29848 from sunlollyking/retroplayer-shader-rewind-speed
- [`9e1c5fcd`](https://github.com/xbmc/xbmc/commit/9e1c5fcd0839f28fe824659d73166f4eb4d3ded5) Merge pull request #29852 from garbear/fix-lcms2
- [`86868508`](https://github.com/xbmc/xbmc/commit/868685089456b418f7e230bae5b58260727098d6) Merge pull request #28774 from 78andyp/paused
- [`d6a360cd`](https://github.com/xbmc/xbmc/commit/d6a360cd375d33535a2bd4973ce44451fe6555a4) Merge pull request #29798 from popcornmix/guilimit1080
- [`c8c6c098`](https://github.com/xbmc/xbmc/commit/c8c6c0982d6ca72fea7e91c39e7a1499bf8cda2f) Merge pull request #29853 from popcornmix/joinmax
- [`66dd635f`](https://github.com/xbmc/xbmc/commit/66dd635f802bb715a9c888621334e13d71be0fe5) [RetroPlayer] Fix macOS FBO capture state and test lifecycle
- [`47d81a48`](https://github.com/xbmc/xbmc/commit/47d81a48da4bce1effc53880e5df51a45a348622) Merge pull request #29860 from 78andyp/race
- [`41a645ab`](https://github.com/xbmc/xbmc/commit/41a645ab9e3deb8ae983ab1c3bed8cec1bd6096d) Merge pull request #29877 from garbear/fix-macos-test

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/11f50401...41a645ab)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261015-41a645ab-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261012-11f50401

**Homebrew Version:** `23.26.285`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-13 11:42:26 PDT`

**Commits:** 110

### All Commits

- [`0fd22480`](https://github.com/xbmc/xbmc/commit/0fd22480005614dc1ea0397742aa514cd83629d8) webOS: prefix gcc for LTO plugin
- [`363bb6d2`](https://github.com/xbmc/xbmc/commit/363bb6d208a1e36b093cd483fa6fbc772717d158) [GL] Give rotated controls their perspective back
- [`61c40b4a`](https://github.com/xbmc/xbmc/commit/61c40b4ac8669673fa7776804daeb790ae03baf1) [GUILIB] CGUIImage: report the requested image until one renders
- [`6845bbc3`](https://github.com/xbmc/xbmc/commit/6845bbc3e7fd127ae37706c13692832182ec7f25) [Video][Bluray] Remove orphaned all-episodes branch from GetOrShowPlaylistSelection.
- [`d378e8e7`](https://github.com/xbmc/xbmc/commit/d378e8e73e76cd1083850c57bc100eff69bbf066) [GUILIB] CGUILargeTextureManager: share decodes across nearby display sizes
- [`4a9d15d5`](https://github.com/xbmc/xbmc/commit/4a9d15d5d8fc97b210cb3d3b9aba11508141c8c8) [GUILIB] CGUITexture: draw another loaded size while the requested one loads
- [`6ac01f43`](https://github.com/xbmc/xbmc/commit/6ac01f43ef9fc912192edc19e16b75a2043bd67d) [RetroPlayer] Give shader passes their real texture size
- [`16bdfad7`](https://github.com/xbmc/xbmc/commit/16bdfad73b3fa83f5d860a0674b17e9339f961d8) [Bluray] Take one clip per play item of a multi-angle playlist.
- [`2841ff9e`](https://github.com/xbmc/xbmc/commit/2841ff9e17914c9266d8edf1484bab2bcfb6a3f2) [Bluray] Offer the longest candidate for a single special first.
- [`b1d75acc`](https://github.com/xbmc/xbmc/commit/b1d75acc2151214e19fccf132759b868a5454d72) [Bluray] Apply the minimum special length to a disc holding only specials.
- [`7ff12249`](https://github.com/xbmc/xbmc/commit/7ff12249d99206cae173d8a3a1285625a75eb818) [VideoInfoScanner] Keep a disc's movie when merging its main title fails.
- [`40f3d2e8`](https://github.com/xbmc/xbmc/commit/40f3d2e81ff2f23cb1b681c839e893d5b99b05c6) [VideoInfoScanner] Resolve an episode's bluray playlist as an episode.
- [`5771b85d`](https://github.com/xbmc/xbmc/commit/5771b85d651afba224d680849cc777ec11e5ab85) [Bluray] Don't take a seconds-long named segment as the single title.
- [`502a08c8`](https://github.com/xbmc/xbmc/commit/502a08c83994ea85e2fcf09981312e915d491b28) [Bluray] Keep an episode's stored duration when none is given.
- [`26e7835d`](https://github.com/xbmc/xbmc/commit/26e7835da9f80060ed2b9f6b95825b9f38047abb) [Video] Keep a folder stack's nfo and art inside its own folder
- [`16867be7`](https://github.com/xbmc/xbmc/commit/16867be75bb98333d74e8cc78efadca0a87b0c87) [Joysticks] Fix accelerometer losing its axes
- [`379a214f`](https://github.com/xbmc/xbmc/commit/379a214fe77a51c8a2e2da259e6bb27fa056d7df) Games: Stop rumble when a game's controller is detached
- [`cb30df01`](https://github.com/xbmc/xbmc/commit/cb30df015a37634d340a78265d3ecae0fb43ba22) [Windows][buildsteps] Keep built dependencies between builds, and seed liblzo2's configure checks
- [`aaf1fea8`](https://github.com/xbmc/xbmc/commit/aaf1fea84206c6c85902267564810bf76abea7ec) Games: Stop rumble when a game is paused
- [`90a69eb9`](https://github.com/xbmc/xbmc/commit/90a69eb9e573638c85ac027710191ca33d81c018) [Windows][buildsteps] Key the dependency cache by build configuration
- [`c618c502`](https://github.com/xbmc/xbmc/commit/c618c502b81df409a492ea54a7bf3b30b9003d9b) rendering/gles: own CGUITextureGLES::DrawQuad's drawer as a CRenderSystemGLES member instead of a static local
- [`5cf059fa`](https://github.com/xbmc/xbmc/commit/5cf059fa2804ca64c157b050d68555cf06c47f47) rendering/gles: upload GLES draws through real GPU buffers instead of client-side arrays
- [`beb76f4c`](https://github.com/xbmc/xbmc/commit/beb76f4cdb902217fdbdb6fea05a256d3adc1a38) cmake/wasm: drop -sFULL_ES3=1 now that GLES rendering no longer uses client-side arrays
- [`7c6ef84c`](https://github.com/xbmc/xbmc/commit/7c6ef84c549ce0e04b5c941b36a7be912b493dfc) pictures/gles: destroy CSlideShowPicGLES's GL buffers in Free() instead of relying only on the destructor
- [`2b85cce2`](https://github.com/xbmc/xbmc/commit/2b85cce22933e6e72887f36c6ace5de1ffc7daf4) utils/test: add unit tests for CGLBufferObject
- [`7b68240e`](https://github.com/xbmc/xbmc/commit/7b68240ea6ae697efabab9f8aa650366f0605018) LinuxRendererGLES: keep the buffers behind the clearing quads
- [`a61fbf29`](https://github.com/xbmc/xbmc/commit/a61fbf29f6deb69ddd1f967c5432e60edb5937e9) [VideoPlayerVideo] Skip late packets to the next keyframe when the decoder can't keep up.
- [`06e26a37`](https://github.com/xbmc/xbmc/commit/06e26a37fe10774ef7fb4bc13359ecd9f78531da) [VideoRenderers][Windows] Don't convert the same picture again on every refresh.
- [`66c46139`](https://github.com/xbmc/xbmc/commit/66c461390b7dd5ab04bb189425138e3bb1c031d9) [VideoRenderers][Windows] Convert at view size when downscaling with shaders.
- [`4524d544`](https://github.com/xbmc/xbmc/commit/4524d544deade8fc68e8028bd78303dddb75ae7c) [VideoRenderers] Use the configure result after a slow renderer configure.
- [`a6049882`](https://github.com/xbmc/xbmc/commit/a604988287eddf139d0a5ed3eddea0fad088e134) [VideoRenderers][Windows] Don't HQ scale the same picture again on every refresh.
- [`2a383940`](https://github.com/xbmc/xbmc/commit/2a383940716ce35ee18e301d10986be40ba4d51c) [Bluray] Notice a disc replaced at the same path.
- [`7dbc21f5`](https://github.com/xbmc/xbmc/commit/7dbc21f5f5702886bd86b8843b30f53adef8d2e4) [Bluray] Count only the playlists offered when logging a silent choice.
- [`0ace3fba`](https://github.com/xbmc/xbmc/commit/0ace3fbad36206d1c323f3e362c4a65c6d8ee17b) [Bluray] Treat a picture-in-picture copy of a playlist as a copy.
- [`a2ca18af`](https://github.com/xbmc/xbmc/commit/a2ca18afbd5ee5ce4de5b8c74ee0a1e50c671420) [Bluray] Prefer the Dolby Vision copy of a playlist.
- [`29341d47`](https://github.com/xbmc/xbmc/commit/29341d47403104e82490785b299fca31937a2d46) [Bluray] Record which disc a probe cached its name from.
- [`5cafbfca`](https://github.com/xbmc/xbmc/commit/5cafbfcae5219da935a84ef8867a3ae9a48a1473) Merge pull request #29608 from 78andyp/blurayfixes
- [`3ad030d9`](https://github.com/xbmc/xbmc/commit/3ad030d9b7aa326edb67cff2d7bd1caa1db78108) VAAPI: fix build with ffmpeg 7.0.3
- [`6acfac6f`](https://github.com/xbmc/xbmc/commit/6acfac6ffba80898db9d022ecaf69c905881e1e9) AEEncoderFFmpeg: fix build with ffmpeg 7.0.3
- [`3c316917`](https://github.com/xbmc/xbmc/commit/3c3169171165607a7637c7c5dbd876a637e2109a) InputStreamAddon: fix build with ffmpeg 7.0.3
- [`2bfb4bcf`](https://github.com/xbmc/xbmc/commit/2bfb4bcf0e75481fe82a9b005248dce0e5b2acb0) [Windows] Add option to render on the high-performance GPU.
- [`b0a30c69`](https://github.com/xbmc/xbmc/commit/b0a30c69c72a7a5abbee2baadfb83f73eabce8c4) Merge pull request #29719 from 78andyp/allepisodes
- [`35881862`](https://github.com/xbmc/xbmc/commit/3588186266bae749ff59e0bf15128541355de865) Merge pull request #27810 from cscd98/lto-prefix
- [`da16b2f0`](https://github.com/xbmc/xbmc/commit/da16b2f0077d61474bbf9955b42f9f41f82c59b5) Merge pull request #28558 from clementperon/gles-webgl2-client-arrays
- [`15edfb92`](https://github.com/xbmc/xbmc/commit/15edfb926868a9de3cd8e6df2315ab428a0a4b25) [GUILIB] CGUILargeTextureManager: reuse a loaded decode instead of rounding
- [`6b88075d`](https://github.com/xbmc/xbmc/commit/6b88075dde1e9d4467b8cab7eef8c194157e286b) [pictures] Don't stall a slideshow on a picture that won't load
- [`c4865d88`](https://github.com/xbmc/xbmc/commit/c4865d887ca8a95fa5f2f0b11286613aae01a1c6) [pictures] Don't change the display mode for a slideshow video
- [`d07932a5`](https://github.com/xbmc/xbmc/commit/d07932a5cef29aa92b286d6e416ae492c1f1f618) [addons] Show progress for background add-on installs
- [`5c2e3d2d`](https://github.com/xbmc/xbmc/commit/5c2e3d2d3627a2b1ea598488ecff503620376c27) Merge pull request #29519 from 78andyp/video
- [`e33ba5ae`](https://github.com/xbmc/xbmc/commit/e33ba5aeed5384cd63ef0b117bf2a6c80e54dd6d) [Video][CGUIWindowVideoBase] Let a video library path carry a filter, as a music library path does (#29654)
- [`08c80e49`](https://github.com/xbmc/xbmc/commit/08c80e49d1bb31a942b4a1d54a666860289c2e89) [i18n][CIso3166_1] Remove the English country names and the lookups nothing calls (#29633)
- [`d3630f5e`](https://github.com/xbmc/xbmc/commit/d3630f5ecd932e90e1e4d9c1f1dd54355888bfab) [AirTunes] Clear the previous track's cover when a track has no cover art (#29629)
- [`bda459fa`](https://github.com/xbmc/xbmc/commit/bda459fa15c0639d9f93a910b5bb7e8465aefe4e) [DatabaseUtils] Return a movie's filename column without the numbered column offset (#29628)
- [`7d48bf1e`](https://github.com/xbmc/xbmc/commit/7d48bf1e487f5b1b346311f8158c7faf6421bfeb) [cleanup] Remove three members nothing calls (#29618)
- [`d3ae06c4`](https://github.com/xbmc/xbmc/commit/d3ae06c4961ea56b5dc786df41129852c3c2a4c9) [music][CGUIWindowMusicNav] Open the box sets for the boxsets start folder (#29602)
- [`5d90391c`](https://github.com/xbmc/xbmc/commit/5d90391c21708c7bc0d7a2d2e31159b9dbb4ff79) [cleanup] Nest the named constant groups inside their area's namespace (#29598)
- [`2cd210f2`](https://github.com/xbmc/xbmc/commit/2cd210f2a37cfc67a096df7daaf0cb2fa3c289c7) Merge pull request #29693 from 78andyp/stacknfo
- [`5544ff63`](https://github.com/xbmc/xbmc/commit/5544ff63d1ebedb8142f22e72ca1d0b138dfdf67) [pictures] Show HDR video in a slideshow
- [`745c94d7`](https://github.com/xbmc/xbmc/commit/745c94d7be57af3ae18f76b3998d86343fd30aea) [VideoPlayer] Measure the content geometry of a file by sampling it (#29600)
- [`5f2cb9bc`](https://github.com/xbmc/xbmc/commit/5f2cb9bc7e008c4bfbeb506b2e926dcfc446afb1) [Video][CBlurayDirectory] Join the stream languages through one helper (#29729)
- [`5ac32066`](https://github.com/xbmc/xbmc/commit/5ac3206627baa61a68f8166c8b5ee270374d8bbb) [JSON-RPC][CTCPServer] Serve each connection on its own thread, and let no peer hold up the server (#29636)
- [`e48e05ec`](https://github.com/xbmc/xbmc/commit/e48e05ec874cbac6bbdb2de91e6d28d92fc7dcb0) [settings] Don't hold a setting's lock while its change callbacks run (#29011)
- [`bab56fad`](https://github.com/xbmc/xbmc/commit/bab56fad18a51cc0106b1afb8d0a280c9498a814) [pictures] Keep a video slide's thumbnail up until the video starts
- [`5958d6f8`](https://github.com/xbmc/xbmc/commit/5958d6f8524baf42acc8f62724343fa1c78f0d67) [pictures] Add a setting to show a picture's date and time on screen
- [`f929f6f9`](https://github.com/xbmc/xbmc/commit/f929f6f95b1c64a083606b096b8f120b2ea37689) [media] Name what a library item is with KODI::MEDIA::TYPE, not a string (#29707)
- [`320fc963`](https://github.com/xbmc/xbmc/commit/320fc9639248edaa0cd41406af87f8d07919a9b0) [pictures] Show a video's thumbnail in a running slideshow too
- [`d2313f95`](https://github.com/xbmc/xbmc/commit/d2313f95445db2e919d175d52b53931ec49012d8) [Video][Database] Fix a targeted library clean skipping disc rips.
- [`fd685a2b`](https://github.com/xbmc/xbmc/commit/fd685a2bcaa1574c06969d15d26de3a997bec6c5) [Video][VideoInfoScanner] Fix the clean after a scan missing video extras.
- [`dc1acc9d`](https://github.com/xbmc/xbmc/commit/dc1acc9db8f5560dcf7cfd382200dcdb0eac8aca) [Video] Fix a failed movie refresh leaving its versions and extras behind.
- [`a32c743e`](https://github.com/xbmc/xbmc/commit/a32c743eea13d1c7fcdc206cb42310bd19a5f75f) [Video][Database] Fix the announcement of versions and extras removed by a clean.
- [`e45c1579`](https://github.com/xbmc/xbmc/commit/e45c1579a4bb7668b5b3f0f2a1ffb643ff1fdde8) [Video][Database] Fix a default version without art leaving the movie with none.
- [`5456b11a`](https://github.com/xbmc/xbmc/commit/5456b11aaee56c64d2ba410a6020df4ae83acacb) [Video][Database] Fix a clean asking about versions and extras outside the sources.
- [`d8d5ef34`](https://github.com/xbmc/xbmc/commit/d8d5ef3473a631373a760175ee6ea1970d377369) [Video][Database] Fix a clean removing a movie whose default version is offline.
- [`c85ca0d6`](https://github.com/xbmc/xbmc/commit/c85ca0d64683d91dd986fb55ac3e805782e7ec94) [Video][Database] Add tests for the library clean.
- [`5ce6a028`](https://github.com/xbmc/xbmc/commit/5ce6a028f991a230f3522f374b8368203a4977a1) [Video][Database] Add tests for the clean of paths and played files.
- [`79d7cb4a`](https://github.com/xbmc/xbmc/commit/79d7cb4a0f4a4d9d26d338bb52967efd6fa73eac) [Video][Database] Fix GetSourcePath() swapping two settings of a parent source.
- [`db1c86a0`](https://github.com/xbmc/xbmc/commit/db1c86a0e0f5eb113a195a723627bb6b20e2aaa4) Merge pull request #29724 from sunlollyking/joystick-accelerometer-axes
- [`5c97b631`](https://github.com/xbmc/xbmc/commit/5c97b631cfc0d2741f5b18990fa6722ad2b338bd) Merge pull request #29579 from 78andyp/gpu
- [`0c89745d`](https://github.com/xbmc/xbmc/commit/0c89745df922e29d634bb93a2402843905bf1e51) Merge pull request #29793 from bkuhls/master-fix-ffmpeg-7.0
- [`99019b2b`](https://github.com/xbmc/xbmc/commit/99019b2bb2219fab2aa63787f58607bb092ccde4) Merge pull request #29732 from malard/buildsteps-win-cache
- [`02034d89`](https://github.com/xbmc/xbmc/commit/02034d89f3fe8668649043d2827c2e5880608667) [GUILIB] CGUILargeTextureManager: reuse a decode only at its exact size
- [`f414b1bb`](https://github.com/xbmc/xbmc/commit/f414b1bbce4b3be0e2416ec5319a03cb9c86ebbe) Merge pull request #29650 from ksooo/addon-install-progress
- [`154fe01d`](https://github.com/xbmc/xbmc/commit/154fe01dc091df4355551de8341df149cf455aaf) [pictures] Skip a video that won't play in a slideshow
- [`acb94725`](https://github.com/xbmc/xbmc/commit/acb947255af6a236a40ca164939d697d9b1e547b) guilib: keep CGUITexture quads in skin space between frames
- [`721d3ca6`](https://github.com/xbmc/xbmc/commit/721d3ca639c49e135a9b803d68a26a0c0dd9981e) rendering/gles: draw GUI textures from static vertex buffers
- [`fb69f7ae`](https://github.com/xbmc/xbmc/commit/fb69f7ae65eec0d19552d38a0eba4339c8f732bb) rendering/gles: draw CGUITexture::DrawQuad from a static unit quad
- [`8d075085`](https://github.com/xbmc/xbmc/commit/8d0750859772072f57f62f8e6d808e737beea37d) OverlayRendererGLES: draw bitmap overlays with DrawGUIQuad
- [`a49b99be`](https://github.com/xbmc/xbmc/commit/a49b99be5686044b3f5b7204dc7a5aba53a207d1) RetroPlayer: draw the GLES game quad with DrawGUIQuad
- [`f34df188`](https://github.com/xbmc/xbmc/commit/f34df1882ea2d3a821244ea47fe649de3aaa5d45) pictures/gles: draw the slideshow with DrawGUIQuad
- [`76ac6163`](https://github.com/xbmc/xbmc/commit/76ac6163b0993d4c4a53a3fcc5b9ffe438bbba6e) LinuxRendererGLES: draw the clear quad and black bars with DrawGUIQuad
- [`d4706119`](https://github.com/xbmc/xbmc/commit/d4706119516f9c98c6539ea5bf1edf7737402a10) LinuxRendererGLES: draw the video passes from the static unit quad
- [`bfa1047d`](https://github.com/xbmc/xbmc/commit/bfa1047dfdd21bfa113e8d0d1bdfa1558b11ec6b) RetroPlayer: draw the GLES renderers' game quad with DrawGUIQuad
- [`0122e10a`](https://github.com/xbmc/xbmc/commit/0122e10a54a6d000aa66b3e9798c19e167061c62) RendererDRMPRIMEGLES: draw from the static unit quad
- [`fad900ed`](https://github.com/xbmc/xbmc/commit/fad900edda827a2108b79d91184a5c2e3a731b21) RetroPlayer: upload GLES shader preset quads only when the size changes
- [`8063cdfe`](https://github.com/xbmc/xbmc/commit/8063cdfe1f6da9c3b6214a78609693378eeb3f0d) windowing/gbm: draw the GUI composite from the static unit quad
- [`e32e7c74`](https://github.com/xbmc/xbmc/commit/e32e7c7444fd24aa237f4465aa61ffa5aec8ae80) rendering/gles: keep GUI texture quads relative to the texture rectangle
- [`f98e903e`](https://github.com/xbmc/xbmc/commit/f98e903edfd526f09c5d1a64c5148f065cc2a014) rendering/gles: multiply the GUI projection and model-view on the CPU
- [`d80e2142`](https://github.com/xbmc/xbmc/commit/d80e21428951d89a690da492d02e0966d91bf7b3) rendering/gles: skip the texture matrix for CGUITexture quads
- [`a465181c`](https://github.com/xbmc/xbmc/commit/a465181c507f03eeed96f5fe7d8ed9bc174215a5) Merge pull request #29687 from clementperon/gles-static-gui-vertices
- [`ab402f1e`](https://github.com/xbmc/xbmc/commit/ab402f1eff20294421589ae341c598487e99f567) Merge pull request #29667 from 78andyp/delete2
- [`a07b2bba`](https://github.com/xbmc/xbmc/commit/a07b2bbabdb7a07f9de0d00728962378f5b902c2) Merge pull request #29730 from sunlollyking/rumble-stop-on-detach
- [`798cbc23`](https://github.com/xbmc/xbmc/commit/798cbc2315d2e02bbca682dd911c521ea94572a2) Merge pull request #29688 from MikeSiLVO/fix-image-decode-delay
- [`915379eb`](https://github.com/xbmc/xbmc/commit/915379ebe3457da08186c779d42dcf3e247b8af4) Merge pull request #29542 from sunlollyking/gl-rotate-perspective
- [`6bac2db5`](https://github.com/xbmc/xbmc/commit/6bac2db516b44e09e29fb7553c36e3b321b082d9) Merge pull request #29576 from sunlollyking/retroplayer-shader-pass-whole-pixels
- [`616fa78b`](https://github.com/xbmc/xbmc/commit/616fa78b03c7a07ac0e713b3e8c9d3a1a01e53b0) Merge pull request #29802 from sunlollyking/slideshow-broken-picture
- [`9275c5b7`](https://github.com/xbmc/xbmc/commit/9275c5b77d0334beb18f42cb89916c2a06245dd2) Merge pull request #29803 from sunlollyking/slideshow-video-display-mode
- [`b9e69078`](https://github.com/xbmc/xbmc/commit/b9e6907849b2b91635b364e5c63f165729acc4d9) Merge pull request #29808 from sunlollyking/slideshow-hdr-video
- [`8df12d4b`](https://github.com/xbmc/xbmc/commit/8df12d4b212196d2f03e9e44a9c96c57560de9c5) Merge pull request #29815 from sunlollyking/slideshow-date-taken
- [`fc73908b`](https://github.com/xbmc/xbmc/commit/fc73908b757d475e61565b4596face92fc9f030a) Merge pull request #29814 from sunlollyking/slideshow-video-thumbnail
- [`11f50401`](https://github.com/xbmc/xbmc/commit/11f5040156551bafcfda36ee1a3c0523c995ca7f) Merge pull request #29812 from sunlollyking/slideshow-skip-broken-video

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/494721df...11f50401)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261012-11f50401-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261011-494721df

**Homebrew Version:** `23.26.284`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-11 10:07:24 PDT`

**Commits:** 67

### All Commits

- [`a80745bb`](https://github.com/xbmc/xbmc/commit/a80745bbc8f7f0cf94de4ae1040a660a61c8bcba) [RetroPlayer] Fix GL shader preset fallback logic when RenderUpdate fails
- [`3a7a163d`](https://github.com/xbmc/xbmc/commit/3a7a163da50351b377db1dcf063ae9957cd1d024) [RetroPlayer] Clean up GL renderers' clearing
- [`941d589d`](https://github.com/xbmc/xbmc/commit/941d589dfdedd669adcf43ce506fd75d6ee40a2b) [RetroPlayer] Use limited black for clears
- [`d55ddaea`](https://github.com/xbmc/xbmc/commit/d55ddaeafda43383a55227d934c03a2282cd1975) [RetroPlayer] Wait for FBO capture fences before deleting their textures
- [`3f885ee2`](https://github.com/xbmc/xbmc/commit/3f885ee236a1d08f05c453b2c92c1040b0b3d9eb) [RetroPlayer] Grow the framebuffer for a frame larger than reported
- [`9c0dc205`](https://github.com/xbmc/xbmc/commit/9c0dc205c523ae9807ba7d8f6fb90b7b3f79e422) Break the CAgentController reference cycle on shutdown
- [`f86e1547`](https://github.com/xbmc/xbmc/commit/f86e1547809a0895dcae9470f6710fbada2ce8a3) [Video] Fixes a crash on the GUI thread in `CStreamDetails::GetPreferredAudioStreamIndex()` while a video library list is loading.
- [`aac75aa1`](https://github.com/xbmc/xbmc/commit/aac75aa1603269c36be270c501b8d9f4c3d1be24) [addons][pvr] Show PVR settings menu hooks in add-on settings dialog
- [`98904763`](https://github.com/xbmc/xbmc/commit/989047636c175be997932f1f8a85a6033dbd2c22) [addons] Make add-ons with settings actions but no settings configurable
- [`1ee73d0f`](https://github.com/xbmc/xbmc/commit/1ee73d0ff14d14c1888ee05edef221167762dfba) [pvr] Remove client specific settings entry from PVR settings
- [`689f0476`](https://github.com/xbmc/xbmc/commit/689f0476ecefa932d9ce965799c94bad84574982) [pvr] Scope channel OSD to provider and group
- [`aa67611c`](https://github.com/xbmc/xbmc/commit/aa67611c3bd64a89bff6e2184a61529611d36b89) SaveFileState: keep a disc image's state against the image
- [`8840d876`](https://github.com/xbmc/xbmc/commit/8840d87601f8300f87dec48be811b7c897802bf8) ActiveAE: log buffer state on large audio sync errors
- [`8e6f9050`](https://github.com/xbmc/xbmc/commit/8e6f90504e2b214b51707ac26a8e0d3c825179fc) audioengine: add a Web Audio worklet sink
- [`0b1bb8d0`](https://github.com/xbmc/xbmc/commit/0b1bb8d0d21f78406020a07f7107da01ecdd9799) windowing/wasm: fix double promotion in the refresh-rate check
- [`fda52e62`](https://github.com/xbmc/xbmc/commit/fda52e62ab8b08a689f15afa57bd940c748860c2) platform/wasm: rename CWasmAudioWorkletManager::Instance() to GetInstance()
- [`7fad4f8d`](https://github.com/xbmc/xbmc/commit/7fad4f8d9180c50547421535f5c137ae58767bbe) platform/wasm: wait for the browser pipeline when draining audio
- [`bdd42c69`](https://github.com/xbmc/xbmc/commit/bdd42c6930f27e829e8d23f0df808c99eca56062) [pvr] Add channel groups node to provider view
- [`0929e56b`](https://github.com/xbmc/xbmc/commit/0929e56b09c852df85669e5c421d2a75b84b2f4d) [application] Keep the frame move guard released after Stop() (#29569)
- [`fecf9c58`](https://github.com/xbmc/xbmc/commit/fecf9c58d4574f46856cfc669f84a7afe36dd69d) Update translation files
- [`15653f05`](https://github.com/xbmc/xbmc/commit/15653f05a7de7e46139b3a8306d2796a248c0781) platform/wasm: refresh the pipeline latency before the drain wait
- [`540a4ac4`](https://github.com/xbmc/xbmc/commit/540a4ac4cd6dc695e76c2907ed1ea29268641637) Merge pull request #29690 from weblate/weblate-kodi-add-ons-skins-skin-estuary
- [`9a33d95c`](https://github.com/xbmc/xbmc/commit/9a33d95c421971367f88d8de07d94b5db300b9f0) [language][CLanguageTag] Move CLanguageTag to xbmc/language (#29655)
- [`498725fe`](https://github.com/xbmc/xbmc/commit/498725fe6e6dbdda5374a86e03268d121e62f8c2) Merge pull request #29433 from ldzhjn/pvr-osd-provider-title
- [`256fe8a1`](https://github.com/xbmc/xbmc/commit/256fe8a175bbd2ea993e426869b5ca81c5f8ad50) [AudioEngine][CAEStreamParser] Confirm a DTS core frame before taking it as the stream (#29641)
- [`d07adc93`](https://github.com/xbmc/xbmc/commit/d07adc9336d2dcf1fbb0634594370ed3fc74de34) [buildsteps][depends] Keep built depends of other revisions in a workspace cache (#29611)
- [`a2de1274`](https://github.com/xbmc/xbmc/commit/a2de12747a94ca79e929914b4fc5269385c2a203) [VideoPlayer] Keep a hidden subtitle selected when its stream is closed (#29624)
- [`02f40fc0`](https://github.com/xbmc/xbmc/commit/02f40fc0c314b09e40c19349ef0b0961f385fe10) [Announcements][CAnnouncementManager] Call announcers without holding the announcer lock (#29515)
- [`14e94add`](https://github.com/xbmc/xbmc/commit/14e94addded41219a791971f0079d72f895a430b) [Video][CVideoDatabase] List a TV show director's shows when found by search (#29601)
- [`4d2e30b6`](https://github.com/xbmc/xbmc/commit/4d2e30b6bc663e6ee21e031c667e701e1f504abf) [dialogs] Name the image choice entries once (#29528)
- [`61f590c5`](https://github.com/xbmc/xbmc/commit/61f590c5d609f56703f28bcec397c1a225eb57a6) [JSON-RPC][AudioLibrary] Keep each album's tracks together when several are added to a playlist (#29656)
- [`4c97c8c2`](https://github.com/xbmc/xbmc/commit/4c97c8c2951b2b4d7064695c6592b5d922883ff7) [media] Name a section of Kodi with a type, not a string (#29621)
- [`e75e05e1`](https://github.com/xbmc/xbmc/commit/e75e05e1374a0786679d0ab4891a4a279a8b6304) [utils] Name the common art types once (#29625)
- [`296e91df`](https://github.com/xbmc/xbmc/commit/296e91df28b04bd1fe9f0aebf23e2e0b95c03ab1) Merge pull request #29649 from ksooo/pvr-settings-menuhooks-in-addon-settings
- [`36adc12c`](https://github.com/xbmc/xbmc/commit/36adc12c8e300e6a42cf232750700980c1dc03c5) Merge pull request #29432 from ldzhjn/pvr-provider-channel-groups
- [`46928e87`](https://github.com/xbmc/xbmc/commit/46928e87cfc0744391be0a3888fe761aa368e996) Merge pull request #29588 from sunlollyking/retroplayer-grow-hw-framebuffer
- [`7c769ae8`](https://github.com/xbmc/xbmc/commit/7c769ae882637a37b31aa51710bc1a95d039a613) Merge pull request #29553 from clementperon/upstream/07-audio
- [`48728880`](https://github.com/xbmc/xbmc/commit/48728880755ffcad4ed543d9fa46e61ef0ca7b4b) Merge pull request #29440 from 78andyp/race
- [`f36b45d8`](https://github.com/xbmc/xbmc/commit/f36b45d87061be5a181687e72403dc03e564319e) Merge pull request #29589 from popcornmix/discresume
- [`612d11b5`](https://github.com/xbmc/xbmc/commit/612d11b598100f550b78e10f9c9c66b6547573a0) Merge pull request #29607 from popcornmix/peripheral-shutdown-cycle
- [`eab05410`](https://github.com/xbmc/xbmc/commit/eab05410a50ce77646330e708e7e65623c50c95c) [Peripherals] Power off controllers on quit (#29686)
- [`73029888`](https://github.com/xbmc/xbmc/commit/730298886ecff81436bd7516d47d6e7fb81a3950) [UPnP][CUPnPPlayer] Apply the deadline set on a renderer action (#29155)
- [`0a9c932b`](https://github.com/xbmc/xbmc/commit/0a9c932b61ca5abfa7156510cb7a5759715dd642) [utils] Remove utility members that only the unit tests call (#29605)
- [`63f24baa`](https://github.com/xbmc/xbmc/commit/63f24baaeb932b5492dbd61fc92913d98cab3dff) [VideoPlayer][CDebugRenderer] Build the debug overlay's subtitle options with the main overlay's code (#29616)
- [`da968f69`](https://github.com/xbmc/xbmc/commit/da968f69fbfa91ad5e677bd949149842b506b252) [Database] Never hand a deleted library item's id to another item (#29622)
- [`507005ce`](https://github.com/xbmc/xbmc/commit/507005cec3ac5769cf83c7b15bae29f51852d475) [URIUtils] Decode a path's escapes without turning a '+' into a space (#29630)
- [`0dd455fa`](https://github.com/xbmc/xbmc/commit/0dd455faf83706c702756d35bc8eab24d140df94) [windowing][RESOLUTION_INFO] Give a declared aspect the pixel ratio that produces it (#29657)
- [`34d4e422`](https://github.com/xbmc/xbmc/commit/34d4e42203535312bbd40d6413473c4edb7eccec) [addons][CSkinInfo] Ignore a layout aspect that is not a positive ratio (#29658)
- [`376e3b71`](https://github.com/xbmc/xbmc/commit/376e3b71d194b892d5232d6072ff03d4b9bb93e5) [network][HTTPRequestHandlerUtils] Report the scheme a request arrived by, not always http (#29659)
- [`6761830e`](https://github.com/xbmc/xbmc/commit/6761830e72f4cd5c9f8a9b6dfb587f374c9fdbd6) [JSON-RPC][VideoLibrary] Apply a TV show's playcount and lastplayed to its episodes (#29660)
- [`be900708`](https://github.com/xbmc/xbmc/commit/be900708a1ef6828cdce26832bf63c68014694e0) [JSON-RPC][AudioLibrary] Report a failed artist query as an internal error, not a missing artist (#29661)
- [`13d27c4c`](https://github.com/xbmc/xbmc/commit/13d27c4c067786bdf9958f386942890b26ab494a) [LocalizeStrings] Remove the fallback to language folders named after the language (#29662)
- [`7cbb5041`](https://github.com/xbmc/xbmc/commit/7cbb5041d5cb754e514649c078225a2371c5abc6) [Video][Database] Remove the artist id GetMusicVideoAlbumsNav is never given (#29671)
- [`1e176c94`](https://github.com/xbmc/xbmc/commit/1e176c94b1c264d5faf8ef8a6effffa61d47b202) [VFS][VFSEntry] Read the preformatted-label flag from the property's value (#29676)
- [`3bd7db75`](https://github.com/xbmc/xbmc/commit/3bd7db755745d75eebc01ac5b42bd011ffc96af0) [utils][Digest] Match a digest type name regardless of case (#29678)
- [`1b0a9550`](https://github.com/xbmc/xbmc/commit/1b0a95503c244d1cbdfa31d39023e5e0dbff8c22) [input][CInputManager] Let every listed builtin run past the screensaver (#29679)
- [`4507628f`](https://github.com/xbmc/xbmc/commit/4507628f05624d58f3e62c5d10648480153904dd) [peripherals][CPeripherals] Skip a mapping setting without a key (#29680)
- [`fc421a09`](https://github.com/xbmc/xbmc/commit/fc421a094b06aa208a9e52dee5a49145a109265b) [Video][CVideoInfoTag] Restart the cast at an NFO actor marked clear="true" (#29681)
- [`fa8ea0b1`](https://github.com/xbmc/xbmc/commit/fa8ea0b14af0a853c9b22f7ec8b2f42304828d47) [windowing][X11] Take the GLES pbuffer fallback from --gl-interface (#29683)
- [`ff7678f6`](https://github.com/xbmc/xbmc/commit/ff7678f69a50f86e47376b3785df5352a4c82f3a) [dialogs] Own the colour picker's list and the progress bar's handles (#29700)
- [`6b390285`](https://github.com/xbmc/xbmc/commit/6b39028587d87154f4f375ec7511ecd26e8ae4cc) [guilib][test] Share the GUI tests' stub render system, window system and GUI (#29702)
- [`e624fb08`](https://github.com/xbmc/xbmc/commit/e624fb080c632c5f411f91e6ddf773c2320da04a) [utils][CLabelFormatter] Label a whole list in one place (#29703)
- [`f41d8066`](https://github.com/xbmc/xbmc/commit/f41d80660b036360d87de4647507c4d4c73029cf) [utils][LabelFormatter] Read a rating from a file name as a number (#29677)
- [`0939c0f8`](https://github.com/xbmc/xbmc/commit/0939c0f8244885540181cf47e7fdaee39fc337ad) [peripherals][CPeripherals] Read the order of a mapping setting (#29682)
- [`a7dd0c7d`](https://github.com/xbmc/xbmc/commit/a7dd0c7d247032776e90e6fc73337208d13b0c52) [settings][SettingLevel] Name the setting levels in the settings code (#29704)
- [`6f8320d5`](https://github.com/xbmc/xbmc/commit/6f8320d51f2b4de6a1c20997f87f46ad6247829a) Merge pull request #29567 from KOPRajs/retroplayer-gl-cleanup
- [`494721df`](https://github.com/xbmc/xbmc/commit/494721df6fde78d1188ae110b6688d2a8324ba44) [RetroPlayer][test] Bring the test renderers in line with the GL clearing cleanup (#29777)

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/60c2c516...494721df)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261011-494721df-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261008-60c2c516

**Homebrew Version:** `23.26.281`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-09 19:45:38 PDT`

**Commits:** 110

### All Commits

- [`c49438e9`](https://github.com/xbmc/xbmc/commit/c49438e9f81d1d6a1e5fa997f86eb7c94c12fe89) windowing/gbm: fix reentrant Unregister() UB in OnResetDisplay()
- [`d072578a`](https://github.com/xbmc/xbmc/commit/d072578ac7a0e71b66f0c00d2cbd3aeecc205721) [filesystem] Avoid replaying seeks at FileCache EOF
- [`19d3508c`](https://github.com/xbmc/xbmc/commit/19d3508c35a3c5d0d88b8345209c85186d1ea785) FFmpegImage: Read the EXIF orientation from the display matrix
- [`02b3e356`](https://github.com/xbmc/xbmc/commit/02b3e3560bcb845a8a0636db9fc80f76ea98a8aa) VideoPlayer: build the GLES renderers for wasm
- [`272811c3`](https://github.com/xbmc/xbmc/commit/272811c33b91c88e013eeee496152385bd4be991) windowing/wasm: add the WebGL 2 windowing backend
- [`c9d4746f`](https://github.com/xbmc/xbmc/commit/c9d4746f3e37725f0ff694e13122c6e50134b174) windowing/wasm: sync the reference clock to the display
- [`225fa79f`](https://github.com/xbmc/xbmc/commit/225fa79f001fad0b36468dd2590708cfe76a8aa7) windowing/wasm: keep the screen awake with a wake lock
- [`27d1e568`](https://github.com/xbmc/xbmc/commit/27d1e568f7dffdcd3dd1b4ea078bc9ae1af2045e) wasm: persist the user profile to IndexedDB
- [`4b03f9df`](https://github.com/xbmc/xbmc/commit/4b03f9df45ad7c6c1bde6ff9310cd81fcd1151c9) windowing/wasm: paste from the browser clipboard
- [`877c82ac`](https://github.com/xbmc/xbmc/commit/877c82ac5b391308a3d2f575a178d542f9e89afe) windowing/wasm: support the browser's native keyboard
- [`f29e0537`](https://github.com/xbmc/xbmc/commit/f29e053739b1f7e5c0b8a75bed913f8ba98287cb) tools/wasm: route cross-origin requests through the dev proxy
- [`99f224f1`](https://github.com/xbmc/xbmc/commit/99f224f194f39b45cfed4822030c7e4822bbbee4) windowing/wasm: translate mouse wheel input
- [`105e0a9e`](https://github.com/xbmc/xbmc/commit/105e0a9ec2b977f38114258ee5c5426ee826174f) [filesystem] Add tests for replay seek at EOF
- [`23b298b1`](https://github.com/xbmc/xbmc/commit/23b298b1c0ee496c6d3cc35660bc6d63000783e1) changed: let a resource add-on say what it publishes rather than what is allowed
- [`7dcf13cc`](https://github.com/xbmc/xbmc/commit/7dcf13cc540c83ecbc72cf6f7f5b434e5b418b93) [video] Add "Refresh all content" to the video source context menu
- [`65b551ed`](https://github.com/xbmc/xbmc/commit/65b551eddb17241b2c587602a78411b8d37af215) [video] Don't save the default icon as art when refreshing
- [`33dbdf30`](https://github.com/xbmc/xbmc/commit/33dbdf3053ecdb72c5c5414d87f649ba0a4b71c2) [video] Refresh a bluray movie from its disc
- [`c0700490`](https://github.com/xbmc/xbmc/commit/c07004904252143abb94fb6a8bc83c1d99f20637) [video] Keep a disc's watched state when a refresh finds one playlist
- [`38f56084`](https://github.com/xbmc/xbmc/commit/38f5608455c4ea456279ca46b342584b42a4e72b) [video] Re-read the stream details of the versions kept by a refresh
- [`59503f8f`](https://github.com/xbmc/xbmc/commit/59503f8fb0d7feb34e559ffc21bc254eb1691114) windowing/wasm: give the reference clock the measured refresh rate
- [`5ed979a1`](https://github.com/xbmc/xbmc/commit/5ed979a1cbd2320fd7fb438b99c42df3d4656d65) [RetroPlayer] Restore the audio delay after a pause
- [`b97434d1`](https://github.com/xbmc/xbmc/commit/b97434d1e8418005c8f66dfcd658484ffe01356b) [RetroPlayer] Give every shader pass the preset's parameters
- [`b307a426`](https://github.com/xbmc/xbmc/commit/b307a4264cfd663233e4839b43d81c0ce6b71a0f) Games: Add RetroAchievements hardcore mode, hidden until approved
- [`5e2fb3d5`](https://github.com/xbmc/xbmc/commit/5e2fb3d5cfb84d48786e2eb015a98250503c3a39) [Windows] Bump Python to 3.14.8 / OpenSSL to 3.5.9 / expat to 2.8.5
- [`1a13e491`](https://github.com/xbmc/xbmc/commit/1a13e491f844ae92b199093153e918e0223a1e95) [input] Play the GUI sound for a controller's actions too
- [`b519ee30`](https://github.com/xbmc/xbmc/commit/b519ee30144a20cb191e90d4d38f8c212b9a1554) windowing/wasm: follow refresh-rate changes in the reference clock
- [`182dff13`](https://github.com/xbmc/xbmc/commit/182dff13fb85bd85cf5b0189fbe8f4c21f46b28f) [RetroPlayer] Remove leftover regex includes from the shader presets
- [`99bb9d91`](https://github.com/xbmc/xbmc/commit/99bb9d910f602daf294670eee877a4b2e4f12601) [RetroPlayer] Only show achievement indicators over the game
- [`37499d4a`](https://github.com/xbmc/xbmc/commit/37499d4ac513e8103040167f13090ea20e00f37d) VideoPlayer: detect a 3D file name from the file, not the library URL
- [`218b0c0d`](https://github.com/xbmc/xbmc/commit/218b0c0d7a8314e1f26269f981c242d0dc7600ac) changed: report an RDS country as a CTerritory
- [`b4b4b97c`](https://github.com/xbmc/xbmc/commit/b4b4b97cbb2cee7427524800178ec92c3e541cdc) MediaSettings: keep the default stereo invert across a restart
- [`e1d9aef9`](https://github.com/xbmc/xbmc/commit/e1d9aef96cb4bc468e2b5772198ae7ab1f2ca86d) fixed: resolve no resource path through a parent segment, and build with GCC
- [`fe7c69a2`](https://github.com/xbmc/xbmc/commit/fe7c69a29e0ea3c2013daa1c2eff4eeb19841a6b) fixed: tell a UPnP renderer to stop once, and close even when it does not answer
- [`c6c63772`](https://github.com/xbmc/xbmc/commit/c6c63772e611eb07986f2474fa3d2035bbad0394) [Estuary] Add colour icons to media flags
- [`be3cc854`](https://github.com/xbmc/xbmc/commit/be3cc8543be4cd915b7e167ac0d71df607eb1045) Merge pull request #29568 from Hitcher/colourise_media_flags
- [`e3f7fdfe`](https://github.com/xbmc/xbmc/commit/e3f7fdfec44c698fb76322749c2d184560918ccf) Merge pull request #29290 from malard/fix-upnp-player-repeated-stop
- [`ef9eb6b4`](https://github.com/xbmc/xbmc/commit/ef9eb6b40faef1f5e1733be06e836eaae61d4418) Merge pull request #29574 from thexai/python-openssl-expat
- [`77e7e482`](https://github.com/xbmc/xbmc/commit/77e7e4821c1ed3cebfdc3e7b40a8db4d17e51248) fixed: compile the content bar detector where ptrdiff_t is 32 bits
- [`bcacd8ff`](https://github.com/xbmc/xbmc/commit/bcacd8ffb86d67d61314c37c2b99c4bf35e07776) [Windows] Fix rare crash related to audio initialization with incomplete format
- [`7e3d87bf`](https://github.com/xbmc/xbmc/commit/7e3d87bf0ff7c8acaa7a7eda24df0538e57f48ce) Merge pull request #29441 from smp79/28915-follow-up
- [`c5bd04f5`](https://github.com/xbmc/xbmc/commit/c5bd04f5ec3bf4e0c3fa974ce89c54ced2887987) Merge pull request #29609 from malard/fix-content-bar-32bit
- [`857262ad`](https://github.com/xbmc/xbmc/commit/857262add6c413050472303d3824deb5ba619d33) [Video][Database] Fix stale path entries surviving a library clean.
- [`5e899dc9`](https://github.com/xbmc/xbmc/commit/5e899dc9aecd1c420bf881abe56bd3331397af1c) [Video][Database] Fix a library clean keeping the dead sub paths of a live source.
- [`45b1f26c`](https://github.com/xbmc/xbmc/commit/45b1f26cce17215adf5825788634cea88e50a605) [Video][Database] Fix a library clean leaving the path entry of a removed disc or archive behind.
- [`0d2c65e2`](https://github.com/xbmc/xbmc/commit/0d2c65e2a7dad602d01d68c5cfb494ad1c100ba4) [Video][VideoInfoScanner] Fix incorrect logging of 'missing' directories that have been collapsed by stacking.
- [`e33bd68d`](https://github.com/xbmc/xbmc/commit/e33bd68db541800778084f37dea560a06b1e1b00) [Video][Database] Remove files that have gone.
- [`b3b63b66`](https://github.com/xbmc/xbmc/commit/b3b63b66e05cb2d9886c4b4c28e5c55a4d6c6885) [Video][Database] Remove redundant deletes from EraseAllForPath.
- [`46bc86d3`](https://github.com/xbmc/xbmc/commit/46bc86d3de37f6965c90c6a852e47ea077e2a0d4) [Video] Remove unused CSetInfoTag::Copy()
- [`36d2b859`](https://github.com/xbmc/xbmc/commit/36d2b859321cc198e2ab5912e6344c300cd50dc2) [Video] Add <sorttitle> to SetInfoTag and read it from set.nfo
- [`a715dc5b`](https://github.com/xbmc/xbmc/commit/a715dc5b78b075ce9f3ed898cf350d16be67d825) [Video][Database] Store the movie set sort title
- [`5684f76a`](https://github.com/xbmc/xbmc/commit/5684f76afab429287efd89512f2fe439265e7335) [Video] Allow movie sets to be sorted by sort title
- [`d5e2a5ad`](https://github.com/xbmc/xbmc/commit/d5e2a5ad0d4abf072d847d85a87ab8e880dc00bc) [JSON-RPC] Add sorttitle to movie set details
- [`09855bfd`](https://github.com/xbmc/xbmc/commit/09855bfd76fdf3505420d2d4bd267ae49fc9ba43) [Windows] SMB: don't reconnect when a path doesn't exist.
- [`b5fc9a1f`](https://github.com/xbmc/xbmc/commit/b5fc9a1fdd5a6fd646ddf3c1943fd96c18bc5ee4) [Windows] SMB: don't reconnect for a file in a missing folder.
- [`e7c9e83c`](https://github.com/xbmc/xbmc/commit/e7c9e83c86052f446de3025c3e3c59d5d6b43de8) [Windows] SMB: use the existing session on a credential conflict.
- [`7e87e475`](https://github.com/xbmc/xbmc/commit/7e87e4754e3b18ebde138b3d4f63c888f0a426f6) [Windows] WS-Discovery: lock server list access.
- [`45912708`](https://github.com/xbmc/xbmc/commit/45912708dcc2c2c96d39f138edd42ab3fb0cd569) [Windows] WS-Discovery: don't resolve server names over multicast.
- [`36e1a887`](https://github.com/xbmc/xbmc/commit/36e1a8875e637bc88eb9ef255b36cae8a7611172) [Windows] WS-Discovery: track servers by endpoint.
- [`725f02b1`](https://github.com/xbmc/xbmc/commit/725f02b1c410d80dcc5c782a27effda08abd7458) [Windows] WS-Discovery: use the computer name the server announces.
- [`9396996f`](https://github.com/xbmc/xbmc/commit/9396996f85258772de6860d4e96647c9be334571) [Windows] WS-Discovery: resolve server names in parallel and cache them.
- [`70d092ef`](https://github.com/xbmc/xbmc/commit/70d092efdff690398f8636fc00fae03e29762b23) [Windows] SMB: list servers with the same name by IP.
- [`de4e353c`](https://github.com/xbmc/xbmc/commit/de4e353c22bcfd9efd3c2504a37dbf446b05a0da) [Windows] WS-Discovery: log name lookup time.
- [`994aecad`](https://github.com/xbmc/xbmc/commit/994aecadc7d7c5dd3f1248ba31309fc87fdef8e6) [passwordManager] Look up credentials by host name in any case.
- [`dffbeb86`](https://github.com/xbmc/xbmc/commit/dffbeb865ee2e686e0dd70e3ba75ce41f2308f02) [windowing] Allow cropped content to match whitelist modes
- [`6907645f`](https://github.com/xbmc/xbmc/commit/6907645f3f71df338c99c94f2ac98a52d64497cb) [Video][Database] Fix movie search results matched by original title.
- [`1204b5bc`](https://github.com/xbmc/xbmc/commit/1204b5bc486c6efd7cd60ddba1e0770b1d22dedb) Merge pull request #29496 from olympia/videodb/search-show-original-title
- [`048936cc`](https://github.com/xbmc/xbmc/commit/048936ccb387e5224731b0b242cf95d7bb6c504b) Merge pull request #28953 from 78andyp/sets
- [`391fb9d4`](https://github.com/xbmc/xbmc/commit/391fb9d406954a67530b63e01f8574f150a40465) Merge pull request #29454 from 78andyp/smb
- [`d3a80ccd`](https://github.com/xbmc/xbmc/commit/d3a80ccde220ca7e220d4f5d21c96f70e8379a7f) Merge pull request #29411 from 78andyp/delete
- [`8b50843a`](https://github.com/xbmc/xbmc/commit/8b50843a840d4121b4863fb1e35a92db7403fd41) [Video][Bluray] Improve handling of heuristic v. project differences.
- [`4c8954df`](https://github.com/xbmc/xbmc/commit/4c8954dfd0bb5df1da77b8d98af489f78c8b10cb) [Video][Bluray] Add advanced setting to disable authoring project parsing.
- [`8141618d`](https://github.com/xbmc/xbmc/commit/8141618db7fd21ab2ee8ba60a2ef81bcc699c7fe) [Video][Bluray] Don't reject a playlist whose extension data is invalid.
- [`3ca52af4`](https://github.com/xbmc/xbmc/commit/3ca52af4ea71f43e14b0f3aabb56eadcf6889c49) [PVR][RDS] Address review of the RDS country lookup
- [`421b0542`](https://github.com/xbmc/xbmc/commit/421b0542979e4a6cc227f436f2cb519a4ed1e8f8) Merge pull request #29455 from 78andyp/parse
- [`6ce46324`](https://github.com/xbmc/xbmc/commit/6ce46324b9df0bfe993e4e1b28e1327820615a25) Merge pull request #29577 from thexai/fix-audio-crash
- [`c8c7d26d`](https://github.com/xbmc/xbmc/commit/c8c7d26df32c7a02cccb850e4082f4573d6038f4) Merge pull request #29584 from popcornmix/stereopath
- [`c25d7246`](https://github.com/xbmc/xbmc/commit/c25d72466b3cea5988578ae557321beeb8874ca5) Merge pull request #29586 from popcornmix/stereoinvert
- [`446f818c`](https://github.com/xbmc/xbmc/commit/446f818c6ae25232c2dd9a5b8d5f598339a523f5) [RetroPlayer] Keep the shader frame count in medium precision on GLES
- [`6c040bd6`](https://github.com/xbmc/xbmc/commit/6c040bd6713f7f37c6b7a65ca11e31408e0be03c) [VideoPlayer] Audio ID3: Update the displayed artist with each tag
- [`f6f3162c`](https://github.com/xbmc/xbmc/commit/f6f3162c4428d755c394e5c6dc602320d241ed3d) [VideoPlayer] Audio ID3: Show attached pictures as thumb
- [`ca711de8`](https://github.com/xbmc/xbmc/commit/ca711de86e1d5fb97a1fde7d6f94546bca3234f0) Merge pull request #29565 from malard/rds-country-territory
- [`6f72492c`](https://github.com/xbmc/xbmc/commit/6f72492c71654d9652a66a28d6fcf21b6ba65a7f) Merge pull request #29512 from malard/resource-addons-publish
- [`b2b55564`](https://github.com/xbmc/xbmc/commit/b2b5556480daec3a7a40838a4e3253171fb4b68b) Merge pull request #29448 from kel-mo/ffmpegimage-displaymatrix
- [`8952e9e8`](https://github.com/xbmc/xbmc/commit/8952e9e8897c4d4809cb035cf83abf3e06cf03f1) Merge pull request #29497 from chewitt/whitelist-crop-tolerance
- [`7d76d07d`](https://github.com/xbmc/xbmc/commit/7d76d07da647b46716f1707ad03098be24079d7f) Merge pull request #29562 from sunlollyking/retroplayer-shader-pass-parameters
- [`969a7a25`](https://github.com/xbmc/xbmc/commit/969a7a2539342e45effbdc28a6586e84d0011ec0) Merge pull request #29452 from garbear/fix-smb-seek
- [`31e3167b`](https://github.com/xbmc/xbmc/commit/31e3167bb0339c3ad8a1ede72662fb3b883c5c45) Merge pull request #29575 from sunlollyking/game-indicators-over-game
- [`ac7a9792`](https://github.com/xbmc/xbmc/commit/ac7a979233a711c749fce915e25d362dac91ed5e) Merge pull request #29559 from sunlollyking/retroplayer-audio-resume-delay
- [`2cf5e3e0`](https://github.com/xbmc/xbmc/commit/2cf5e3e05bd1642782e2d6f540f333eb793d4470) Merge pull request #29504 from sunlollyking/controller-navigation-sounds
- [`14a6bd18`](https://github.com/xbmc/xbmc/commit/14a6bd1854307e0736b3568b2e6a50304c78ad30) Merge pull request #29467 from sunlollyking/hardcore-upstream
- [`bbecced0`](https://github.com/xbmc/xbmc/commit/bbecced088f85b0a1e679f3827efa9d703ae5406) Merge pull request #29648 from ksooo/audio-id3-fixes
- [`49459725`](https://github.com/xbmc/xbmc/commit/49459725a5834304952dfcd36743090c765848cf) Merge pull request #29259 from clementperon/upstream/06-windowing
- [`58b66c7e`](https://github.com/xbmc/xbmc/commit/58b66c7ee7600d5761ef0e56ec8881e8c264ae55) [depends][python] build a statically linkable CPython for wasm
- [`ad18aaef`](https://github.com/xbmc/xbmc/commit/ad18aaefa9dc58f26126a41366196b7438fa9a02) [wasm] run the Python interpreter from a statically linked CPython
- [`0b336247`](https://github.com/xbmc/xbmc/commit/0b33624753a6afc3b1c432235c6d77001036c519) [wasm] re-glob the Python stdlib when the depends change
- [`640d8279`](https://github.com/xbmc/xbmc/commit/640d827976fd0b1009fe90162d58ed6055553588) Merge pull request #29169 from clementperon/upstream/wasm-python
- [`014071ee`](https://github.com/xbmc/xbmc/commit/014071ee44affd8370e904cee48a919c0d17138c) Merge pull request #29471 from 78andyp/library
- [`86c38b02`](https://github.com/xbmc/xbmc/commit/86c38b0294a8ed840681489e5bfa622cd363faec) [VideoPlayer][CBaseRenderer] Read the 4:3 stretch setting once in SetViewMode (#29644)
- [`30e80b94`](https://github.com/xbmc/xbmc/commit/30e80b9441cd9df023b1fd84a1b9b9186b9f6548) [GUIWindowFullScreen] Draw the picture through one function (#29643)
- [`e178c1d5`](https://github.com/xbmc/xbmc/commit/e178c1d5c0145454c3acc45d24694ae7d3dffba2) [PVR][CPVRChannel] Let a channel keep its own logo when the airing programme has artwork (#29634)
- [`f89ea8eb`](https://github.com/xbmc/xbmc/commit/f89ea8eb34b9bc51b090c54b6a632f506dbf193f) [JSON-RPC] Register the methods before anything can call them (#29623)
- [`76efd7ec`](https://github.com/xbmc/xbmc/commit/76efd7eccd095c813ed74031d3fb70ce55baa0bc) [JSON-RPC] Don't open a PVR item through Player.Open before PVR has started (#29627)
- [`133d6e3e`](https://github.com/xbmc/xbmc/commit/133d6e3eb129f27f528151810a448310d242d9ee) [playlists][CPlayListPLS] Name a playlist without a name entry after its file (#29642)
- [`198575f6`](https://github.com/xbmc/xbmc/commit/198575f69fb3331244ea95e33036edd9308a6e99) [media] Remove the media type names nothing asks for (#29631)
- [`20606fe1`](https://github.com/xbmc/xbmc/commit/20606fe176bdc463a14a89c3da7a4c59d0fd9899) [Database] Keep the art table code the video and music databases share in CDatabase (#29635)
- [`1a2e269d`](https://github.com/xbmc/xbmc/commit/1a2e269d2ad236e2d14c6d7b6146c93dde411a09) [Video] Name the videodb:// node paths once (#29599)
- [`db76a0b8`](https://github.com/xbmc/xbmc/commit/db76a0b832c0f4d3a146ad348b64382bc222e3df) [addons] Name the addons:// node paths once (#29637)
- [`c1a0f9cb`](https://github.com/xbmc/xbmc/commit/c1a0f9cb5daf0ebb7c8d0416c52043b477d53fac) [Music] Name the musicdb:// node paths once (#29619)
- [`2f561616`](https://github.com/xbmc/xbmc/commit/2f561616a77fc5c7f1715094409a064b0acb2336) [FileItemList] Name a list's content once (#29620)
- [`60c2c516`](https://github.com/xbmc/xbmc/commit/60c2c516981b531e44d99c6009867d3458faf22d) [FileItem] Name the list item property keys shared between files (#29626)

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/d1cecd8a...60c2c516)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261008-60c2c516-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261004-d1cecd8a

**Homebrew Version:** `23.26.277`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-05 07:31:22 PDT`

**Commits:** 66

### All Commits

- [`f2dd5a1a`](https://github.com/xbmc/xbmc/commit/f2dd5a1ae4bb4b7edab8f5fae3c04dbc7f2b3350) [RetroPlayer] Batch GUI capture submission before reuse
- [`2e86af64`](https://github.com/xbmc/xbmc/commit/2e86af64949db8a2e021fd62393a1fb461441765) [Video][Database] Clear the hashes of shows that lose episodes.
- [`8ad91ceb`](https://github.com/xbmc/xbmc/commit/8ad91cebe1d09ec8eff239da06bf4323119dda75) [VideoInfoScanner] Use the scanned folder for a show's local art.
- [`0d39166e`](https://github.com/xbmc/xbmc/commit/0d39166e2bea5a03c3c7844b932f423a0242719e) [Video][Database] Remove links to show folders that have gone.
- [`f8889cf7`](https://github.com/xbmc/xbmc/commit/f8889cf7dc5a4f16a780290cd0fb8538daf44e99) [Android] Skip app icons with no intrinsic size
- [`7c3b818b`](https://github.com/xbmc/xbmc/commit/7c3b818b9dcd9574191e287477623931e568cd43) [Video] Name the NFO and art of episodes in an archive after the archive.
- [`2b910fec`](https://github.com/xbmc/xbmc/commit/2b910fec303225ef5c24e7e561047c4418cbf37f) [guilib] FFmpegImage: let av_frame_get_buffer align the temp stride
- [`13a04851`](https://github.com/xbmc/xbmc/commit/13a04851af596f6a81fbc3113c96b19c8e0ff748) fixed: honour the directory parameter of a video library clean
- [`0e1b93e6`](https://github.com/xbmc/xbmc/commit/0e1b93e66f4ed5c43242d0b2efeb6f339ae992b4) [guilib] Fix CGUIImage::SetFileName ignoring useCache
- [`29dba37b`](https://github.com/xbmc/xbmc/commit/29dba37b8b6e1d1bc16459053d48d9aa04c844e7) [WinEventsWin32] Improved handling of display changes.
- [`d9ab26f0`](https://github.com/xbmc/xbmc/commit/d9ab26f056ab5082d155731d9a0f430cf876c8ed) [PlayListPlayer] Don't read the current item of a cleared playlist
- [`4b704add`](https://github.com/xbmc/xbmc/commit/4b704addab6aba013b671c1e17ae71edc596d0c2) [music] Album: initialise year when loading legacy <year> tag
- [`e3f067bd`](https://github.com/xbmc/xbmc/commit/e3f067bd0b8deccc47a7b6252108ec1c6776d6f9) [test] TestVideoPlayer: avoid 2 s renderer wait per test
- [`8202c4ea`](https://github.com/xbmc/xbmc/commit/8202c4eaa782db21906b926db653e145fb1f72f8) added: the content geometry core
- [`3babf317`](https://github.com/xbmc/xbmc/commit/3babf3172b4c69deb2532a9d6d5c1c3a273db269) added: CTerritory, a place a language is used in
- [`a7b9d334`](https://github.com/xbmc/xbmc/commit/a7b9d334599c96db5d88727f81555a29304bf200) changed: open a Blu-ray title without a player
- [`7399f8b4`](https://github.com/xbmc/xbmc/commit/7399f8b47c97d45ef750b0e2ca9b385c4b939e63) [RetroPlayer] Fix FBO renderer synchronization
- [`08364e60`](https://github.com/xbmc/xbmc/commit/08364e607acef5bd0b803b71cc129cc6da187c9e) [RetroPlayer] Clear game window
- [`140cde43`](https://github.com/xbmc/xbmc/commit/140cde43073dddec80da7fc99818301b1a9428cc) [games] Drop an error that can no longer be shown
- [`dd385d97`](https://github.com/xbmc/xbmc/commit/dd385d9703bd49fb02e4e0ecf3e8db421b1dff36) changed: name the view states once
- [`19c05470`](https://github.com/xbmc/xbmc/commit/19c05470122da3d8b8575d0faacad753d48ca8e5) changed: drop two includes Application.cpp does not use
- [`c6246d44`](https://github.com/xbmc/xbmc/commit/c6246d440d76e3d5dfc59b09299c75f2681ee905) fixed: translate a legacy library path by its longest matching prefix
- [`c52a1276`](https://github.com/xbmc/xbmc/commit/c52a12765672045ff63d1ba7cec34d55115dbdfa) changed: the volume component handles the volume actions
- [`0c33dd10`](https://github.com/xbmc/xbmc/commit/0c33dd108d7145ddb3e32618bbf755fdf8307383) changed: the player component handles the playback and video display actions
- [`fce05935`](https://github.com/xbmc/xbmc/commit/fce059356b0f0f6d19b0b2c108c1f8179c23e8df) Dev-kit: Share the check for an instance's API version
- [`4db9eb20`](https://github.com/xbmc/xbmc/commit/4db9eb204b1167576cd3a7934ff298acb68a36af) [games] Pass a game client its libretro core's name
- [`83838f85`](https://github.com/xbmc/xbmc/commit/83838f850b89dedba9eabf6ceccd1d74656df19d) Merge pull request #29494 from kel-mo/guiimage-usecache
- [`940ab0f8`](https://github.com/xbmc/xbmc/commit/940ab0f84df3e64eac4f089a7fa783b34755efc3) Merge pull request #29534 from malard/volume-actions-in-component
- [`d8a8363f`](https://github.com/xbmc/xbmc/commit/d8a8363f255605544281ae721fc615d0e5968d17) Merge pull request #29513 from malard/bluray-open-without-player
- [`9a84a73d`](https://github.com/xbmc/xbmc/commit/9a84a73d48e4eb673451dee926cc3020d6b019c1) Merge pull request #29514 from malard/add-territory
- [`1517ce1e`](https://github.com/xbmc/xbmc/commit/1517ce1e7f992e786bb68a5de7fb0dc91976a210) Merge pull request #29509 from neo1973/fix-testvideoplayer-slow-teardown
- [`14946b61`](https://github.com/xbmc/xbmc/commit/14946b61d8d5dec70e73c2477a3694210c4b7ece) Merge pull request #29502 from sunlollyking/playlist-play-after-clear
- [`d34e66e5`](https://github.com/xbmc/xbmc/commit/d34e66e5c70eed1530fd8a3d26a1873dcbc8125a) Merge pull request #29511 from malard/add-content-geometry-core
- [`0a67f17d`](https://github.com/xbmc/xbmc/commit/0a67f17d5dc30c938edbac6be11abde615508df2) Merge pull request #29506 from neo1973/fix-album-year-uninit
- [`7fa2ccda`](https://github.com/xbmc/xbmc/commit/7fa2ccdaa963bdfb07b76c2d5a8710a95d3b6050) Merge pull request #29530 from malard/drop-unused-application-includes
- [`0f5792ea`](https://github.com/xbmc/xbmc/commit/0f5792ea9a82b667dabed7cd7d79c0280cc8b149) Merge pull request #29456 from M0Rf30/android-appicon-zero-size
- [`4c149d23`](https://github.com/xbmc/xbmc/commit/4c149d23af0076d68bbf28ef35c05c18d8395316) Merge pull request #29483 from malard/fix-cleanlibrary-directory
- [`ee9fb61d`](https://github.com/xbmc/xbmc/commit/ee9fb61da142e4f70ae0749ccfe4646bb3caf7b6) fixed: keep a C standard from CFLAGS out of the depends CPPFLAGS
- [`048c1c42`](https://github.com/xbmc/xbmc/commit/048c1c42ac2952ddf1f3d8e064bb3d860df2de0c) [Video] Export the scraped runtime to nfo rather than the stream duration.
- [`e456f6aa`](https://github.com/xbmc/xbmc/commit/e456f6aacb009b0ad192d8471a808957671df2ec) [Video] Don't export a tv show's cast as the cast of each of its episodes.
- [`f622b89a`](https://github.com/xbmc/xbmc/commit/f622b89abd7b4aa9d143d012f3c6ba1dfa283b0d) [Video] Export the video stream language to nfo.
- [`25bfb445`](https://github.com/xbmc/xbmc/commit/25bfb445facbc5182592c29d10a9a26f65046ac3) [Video] Keep the case of the hdr detail read from nfo.
- [`e6fb2e62`](https://github.com/xbmc/xbmc/commit/e6fb2e6294871c7b3b011884735749fb8cc2f0c1) [Video] Export and import the total time of an episode bookmark.
- [`b74eeea0`](https://github.com/xbmc/xbmc/commit/b74eeea02edd7be643b5776e4bd0d4c7aaab36ed) [Video] Don't escape a plain text episode guide read from nfo.
- [`79ad9462`](https://github.com/xbmc/xbmc/commit/79ad946211b55b8dbb15f4c63f4a5e895f6d2d38) [Video] Keep the streamdetails of a movie converted into a version or extra.
- [`85b57a64`](https://github.com/xbmc/xbmc/commit/85b57a640ec8632cf9e2a05a8d1ed48afc8e0e4e) Merge pull request #29449 from KOPRajs/retroplayer-gl-v3
- [`64520f48`](https://github.com/xbmc/xbmc/commit/64520f488e2454084ea09c2f5c24c66e992fb5db) Merge pull request #29475 from 78andyp/nfoart
- [`e51caaaa`](https://github.com/xbmc/xbmc/commit/e51caaaac328bed84aa79bd3671436cba0dbec06) Merge pull request #29525 from sunlollyking/remove-unreachable-gl-message
- [`337a467c`](https://github.com/xbmc/xbmc/commit/337a467c4ab9b3d5df317ea277be36a7859154f4) Merge pull request #29480 from neo1973/fix-ffmpegimage-stride
- [`c94ca95c`](https://github.com/xbmc/xbmc/commit/c94ca95c20ce273cc76bda6e2ab9cadaa8504b20) Merge pull request #29450 from 78andyp/cleanshows
- [`e46bd9cc`](https://github.com/xbmc/xbmc/commit/e46bd9cc6cafa0073f386a974e0aa43546a4d531) Merge pull request #29539 from sunlollyking/game-libretro-core-name
- [`33cf0eb4`](https://github.com/xbmc/xbmc/commit/33cf0eb4ab39fe5531b6eb0d6f297ae1cb29cb7b) fixed: clear the scraped time of the artist being refreshed (#29533)
- [`ef190cdc`](https://github.com/xbmc/xbmc/commit/ef190cdce25529e35784edb0566643c074f9884f) fixed: trim the genres a music tag keeps when asked to (#29531)
- [`eebf7908`](https://github.com/xbmc/xbmc/commit/eebf79082ba44045bb9cc3b42cfd41c9b0122aa8) changed: name the placeholder entry paths once (#29527)
- [`f3156d1f`](https://github.com/xbmc/xbmc/commit/f3156d1f5373a7a897b3505619e72654313e65ae) fixed: establish the subtitle position from playback start, not the first line (#29150)
- [`c14999cd`](https://github.com/xbmc/xbmc/commit/c14999cd75604bbf314bcb23687de169b910571f) changed: name the library:// node paths once (#29526)
- [`c082c55f`](https://github.com/xbmc/xbmc/commit/c082c55fefed64709c528a83142c9a9f34b39a76) fixed: tell one renderer action's reply from another's (#29219)
- [`3b5010b5`](https://github.com/xbmc/xbmc/commit/3b5010b53818bf5142602c6f7bb1ae72c6494bee) added: the result of sampling one file for content geometry (#29564)
- [`9d554b9e`](https://github.com/xbmc/xbmc/commit/9d554b9ef2d7006889ac23a879469c85b2d974cb) Merge pull request #29479 from 78andyp/exportimport
- [`5d356178`](https://github.com/xbmc/xbmc/commit/5d3561780f5d1cfc285f81366670236e794c6ab3) Merge pull request #29458 from 78andyp/rdp
- [`ca28c949`](https://github.com/xbmc/xbmc/commit/ca28c9492c3993dd4164495951f4ac904a51aba2) added: content bar detection and live geometry selection
- [`590cff67`](https://github.com/xbmc/xbmc/commit/590cff6765b5c5efd7b1bd9c7d037571eaa13f5e) fixed: keep a sample above the declared depth inside the histogram
- [`72f4be96`](https://github.com/xbmc/xbmc/commit/72f4be96e2b5e2b4d82346f7a8e4ed35f1fd0a35) Merge pull request #29532 from malard/fix-legacy-path-longest-prefix
- [`19a54021`](https://github.com/xbmc/xbmc/commit/19a540213ada28502f40697e6036e8c69ed14097) Merge pull request #29535 from malard/player-actions-in-component
- [`5ef5185c`](https://github.com/xbmc/xbmc/commit/5ef5185c365f3a9198128f22212d1e2b8bdaa3b5) Merge pull request #29529 from malard/name-view-states
- [`d1cecd8a`](https://github.com/xbmc/xbmc/commit/d1cecd8ab59d8e6c67bcfd2eaa25312184733339) Merge pull request #29563 from malard/geometry-bar-detector

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/0056082c...d1cecd8a)

Official Nightly Source: https://mirrors.kodi.tv/nightlies/webos/master/org.xbmc.kodi_20261004-d1cecd8a-master_arm.ipk

---
## Kodi 23.0-ALPHA1 — 20261002-0056082c

**Homebrew Version:** `23.26.275`

**Official webOS Package Version:** `22.90.701`

**Feed Updated:** `2026-10-04 02:59:41 PDT`

**Commits:** 51

### All Commits

- [`c070f068`](https://github.com/xbmc/xbmc/commit/c070f068a472df7c5320833a761b4e4bd73b266f) [Android] Add option to use the native on-screen keyboard
- [`65783e65`](https://github.com/xbmc/xbmc/commit/65783e65656e19598d87cbeaf567ad20ed964c7c) Android: Relinquish Splash focus before launching Main
- [`5419f176`](https://github.com/xbmc/xbmc/commit/5419f1767cde723bc840705d6cba4f83ee0ff99f) [Docs] Add revisions for v23
- [`fc9b1a94`](https://github.com/xbmc/xbmc/commit/fc9b1a9480463c98a1ab39f4c702612972f0d675) tests: Give each test process its own masterprofile
- [`046b68bb`](https://github.com/xbmc/xbmc/commit/046b68bb0c0006808931af50c307ba4376498912) Fix dependency library path for MSVC
- [`eae0ae12`](https://github.com/xbmc/xbmc/commit/eae0ae12f1b4396f3b64207301e8e8c956b200ce) Suppress C4146 and C4996 for Windows Store dependencies
- [`b38684f5`](https://github.com/xbmc/xbmc/commit/b38684f539229c1617f0d162d542c9828ea633c4) [guilib] Keep a panel's selected item when its row length changes
- [`2a958573`](https://github.com/xbmc/xbmc/commit/2a9585730c22d79dd071b82ee11ad177c4023b99) RetroPlayer: Refuse to open a game while another is opening
- [`e8001117`](https://github.com/xbmc/xbmc/commit/e8001117fc7f828302f2a744a64d31d984893478) fixed: job manager stalls when a callback blocks
- [`4d62f19a`](https://github.com/xbmc/xbmc/commit/4d62f19a41cde712133d77ecc5e8df4a8b178a2d) changed: the scanning job names its own type
- [`0a04fe75`](https://github.com/xbmc/xbmc/commit/0a04fe7579225f4a0e8dfa4c0f09f54d7cb3ba81) fixed: a music database upgrade queried songview after dropping it
- [`97949c2c`](https://github.com/xbmc/xbmc/commit/97949c2c7fc4e023454f7a54774ec99f8f3def34) fixed: report a music database commit that succeeded without a GUI
- [`9ae2249c`](https://github.com/xbmc/xbmc/commit/9ae2249c540eb42262613afe930b03c2a8a88d0b) fixed: a downloaded subtitle in no known language is saved without an empty suffix
- [`23cf5689`](https://github.com/xbmc/xbmc/commit/23cf5689b12ef55f3863e3b31dc461b2f1aecd66) added: a vocabulary of the aspect ratios Kodi recognises
- [`3f13fc3b`](https://github.com/xbmc/xbmc/commit/3f13fc3b7d66cfb9efa0d36f6986a6f6bc74641f) added: frame reduction and sampling for content geometry
- [`151559a9`](https://github.com/xbmc/xbmc/commit/151559a9f0c84d94a90f36a7ffc4de44601b5abf) fixed: a movie, episode or music video is found by its director's name
- [`8efb963f`](https://github.com/xbmc/xbmc/commit/8efb963fb6ab6d6b6d27af77f93b52eeb021c974) changed: treat an empty playlists path as no playlists folder
- [`3196cab5`](https://github.com/xbmc/xbmc/commit/3196cab53972033d04d7ea3c15897374fa95d5a7) changed: open and decode a file's video through one reusable session
- [`94732fbf`](https://github.com/xbmc/xbmc/commit/94732fbf10b3b49bbb0925635af077a714a7f463) Merge pull request #29468 from sunlollyking/docs-v23-revisions
- [`31338108`](https://github.com/xbmc/xbmc/commit/31338108558afc9feb0b400094d957f1e571ff46) Merge pull request #28580 from DevFalko/feature/android-native-keyboard
- [`9ce9ddc1`](https://github.com/xbmc/xbmc/commit/9ce9ddc11b514bf2cad2033439c6d9f8aa6564e1) changed: move LangInfo to xbmc/language
- [`2bb03cb0`](https://github.com/xbmc/xbmc/commit/2bb03cb057bef45c894df3468cf7d2aefb2fb24f) Merge pull request #29481 from malard/move-langinfo-to-language
- [`52245df1`](https://github.com/xbmc/xbmc/commit/52245df1c714d5cb054363138ab60c6037f49ae8) [guilib] Keep a game in the game window when it opens there
- [`8613ae4e`](https://github.com/xbmc/xbmc/commit/8613ae4e4ade1324345a62a52b813c18554de24b) RetroPlayer: Report a closed game as stopped, not ended
- [`b2ff98e5`](https://github.com/xbmc/xbmc/commit/b2ff98e5c85bcb9c2650d38e3963e3dfec6b8a69) RetroPlayer: Close the leaderboards without a flash
- [`1a74787f`](https://github.com/xbmc/xbmc/commit/1a74787fb0e7e500c82d985cd83bb758da19c448) fixed: reject an aspect ratio that has no key of its own
- [`ab688011`](https://github.com/xbmc/xbmc/commit/ab688011b372aff0bc9b45e446b0f858b676af32) changed: find a running video scan by the scanning job's own type
- [`e563e07c`](https://github.com/xbmc/xbmc/commit/e563e07c02913f68636c5725d5d11f8ff34ffd5d) RetroPlayer: Close the leaderboards when a game has none
- [`b67e00ff`](https://github.com/xbmc/xbmc/commit/b67e00ff526f441f7b9e961d8fc1f7691dee460e) Merge pull request #29486 from malard/fix-subtitle-empty-language-suffix
- [`91f909c1`](https://github.com/xbmc/xbmc/commit/91f909c1ade282bb47d41f26b169260274cc7aff) Merge pull request #29487 from malard/add-frame-reduction-and-sampling
- [`963d9256`](https://github.com/xbmc/xbmc/commit/963d92564c432260bfcf45bea7e78a54309b49cc) fixed: reject an aspect ratio whose key would not fit an int
- [`e8d78f99`](https://github.com/xbmc/xbmc/commit/e8d78f99a17324bc5c154b3dd99438363bd0bcf2) Merge pull request #29485 from malard/fix-music-upgrade-songview
- [`20ae57cf`](https://github.com/xbmc/xbmc/commit/20ae57cf2e8cf95274a75512102c9d7a5db06fb5) [JSON-RPC] Change version to 14.0.0 for v23 development
- [`c5211db4`](https://github.com/xbmc/xbmc/commit/c5211db48d0ec782cee82f190695c38acaf7cd82) Merge pull request #29507 from malard/jsonrpc-version-14.0.0
- [`91569911`](https://github.com/xbmc/xbmc/commit/91569911bed49b70a2157389e30bac4385e2b8b2) Merge pull request #29474 from garbear/msvc-libpath
- [`e99bb6a9`](https://github.com/xbmc/xbmc/commit/e99bb6a9192c26a8575fb2d16a7247bf49f8fb04) Merge pull request #29469 from popcornmix/isolate-masterprofile-in-tests
- [`e05562de`](https://github.com/xbmc/xbmc/commit/e05562debb790e479077e3756ec5ca661d20f689) RetroPlayer: Keep a DMA buffer mapped until its last reader is done
- [`2dfad7d9`](https://github.com/xbmc/xbmc/commit/2dfad7d95f9afea7171a85c9e8e6bd6efdef13b0) RetroPlayer: Ask about a savestate's game client before opening the game
- [`b6d1f0a4`](https://github.com/xbmc/xbmc/commit/b6d1f0a4018a54d4b9ea4989735235b6abe5c0ca) Merge pull request #29489 from malard/fix-video-director-filter
- [`0b613b92`](https://github.com/xbmc/xbmc/commit/0b613b92c7028b43e7ec0436f884946a90b0f32e) Merge pull request #29490 from malard/empty-playlists-path-is-no-folder
- [`6afcb3db`](https://github.com/xbmc/xbmc/commit/6afcb3dbdaf0f7bf20135c0aa9e309f4993fcb13) Merge pull request #29491 from malard/extract-video-decode-session
- [`bba3bc71`](https://github.com/xbmc/xbmc/commit/bba3bc71d4ee0dc142b3c64f6f9c74610e820fa1) Merge pull request #29488 from malard/scanning-job-names-its-type
- [`4ae481df`](https://github.com/xbmc/xbmc/commit/4ae481df2ea1fcde97d647843cf5542840aa3cda) Merge pull request #29482 from malard/fix-music-commit-without-gui
- [`5a07c067`](https://github.com/xbmc/xbmc/commit/5a07c0676a9a1b2fe2fa717ef37d7c28b229941f) Merge pull request #29484 from malard/add-aspect-ratio-vocabulary
- [`15789003`](https://github.com/xbmc/xbmc/commit/157890037cc8b34de526b289fbb78905a5647ebd) Merge pull request #28944 from malard/fix-28894-jobmanager-worker-accounting
- [`c1045311`](https://github.com/xbmc/xbmc/commit/c1045311ce94ec71663b2f377df7110e9de0702e) Merge pull request #29477 from sunlollyking/retroplayer-open-reentry
- [`308762f3`](https://github.com/xbmc/xbmc/commit/308762f37fcbb7b2283836285ff9c91f07bd96c7) Merge pull request #29500 from sunlollyking/retroplayer-dma-map-refcount
- [`1442a51b`](https://github.com/xbmc/xbmc/commit/1442a51b81deaf86ccdfccb7f7245c75e567062b) Merge pull request #29503 from sunlollyking/retroplayer-report-stop
- [`4fb5f56d`](https://github.com/xbmc/xbmc/commit/4fb5f56d5c299c5fde32f7d70b0cc0230f5545e4) Merge pull request #29476 from sunlollyking/panel-keep-selection
- [`beb53ac8`](https://github.com/xbmc/xbmc/commit/beb53ac84b09702e9f3fea4b9ff2e2b430fbc5fe) Merge pull request #29443 from garbear/android-splash
- [`0056082c`](https://github.com/xbmc/xbmc/commit/0056082cce2ce72b67e593beffdc0daa8950eca4) Merge pull request #29505 from sunlollyking/leaderboards-close-without-flash

[Full Kodi GitHub comparison](https://github.com/xbmc/xbmc/compare/f889ea2dd127a4910216c0c2b6e249435e06b9fa...0056082cce2ce72b67e593beffdc0daa8950eca4)
