Followings are diagrams that I wrote to complement my memory. Right now almost all diagrams are about Firefox OS(gonk).

## overview
* Architecture
  * [Architecture overview (Firefox OS v1.1)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/_overview/Firefox_OS_architecture_diagram_FirefoxOS_1_1.pdf?raw=true)
* Application internal
  * [Application internal overview (Firefox OS v1.1)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/_overview/applicaton_internal_overview_FirefoxOS_1_1.pdf?raw=true)
* Platform software module structure
  * [Platform software module structure (Firefox OS v1.1)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/_overview/software_module_structure_Firefox_OS_1_1.pdf?raw=true)
* Android (for comparison)
  * [Platform software module structure (Android ICS)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/_overview/software_module_structure_Android_ICS.pdf?raw=true)

## gfx
* gfx/layers/LayerComposite
  * [ClientTiledThebesLayer (Firefox OS v1.4 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_ClientTiledThebesLayer_FirefoxOS_1_4.pdf?raw=true)
  * [SimpleClientTiledThebesLayer (Firefox OS v1.4 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_SimpleClientTiledThebesLayer_FirefoxOS_1_4.pdf?raw=true)
  * [ClientThebesLayer (Firefox OS v1.4 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_ClientThebesLayer_FirefoxOS_1_4.pdf?raw=true)
  * [ClientThebesLayer (Firefox OS v1.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_ClientThebesLayer_FirefoxOS_1_2.pdf?raw=true)
* gfx/layers
  * [PCompositor(Firefox OS v1.4 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_PCompositor_FirefoxOS_1_4.pdf?raw=true)
  * [AsyncCompositionManager (Firefox OS v1.4 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_AsyncCompositionManager_FirefoxOS_1_4.pdf?raw=true)
  * [AsyncPanZoomController (Firefox OS v1.4 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_AsyncPanZoomController_FirefoxOS_1_4.pdf?raw=true)
  * [CompositingRenderTargetOGL (Firefox OS v1.4 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_CompositingRenderTargetOGL_1_4.pdf?raw=true)
  * [D3D9SurfaceImage　(Firefox 38 windows)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_D3D9SurfaceImage.pdf?raw=true)
* gfx/layers/ipc
  * [ImageBridge (Firefox OS v2.1 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_ImageBridge_FirefoxOS_2_1.pdf?raw=true)
  * [ImageBridge (Firefox OS v1.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/gfx/gfx_ImageBridge_FirefoxOS_1_2.pdf?raw=true)

## widget
* widget
  * [ScreenProxy (Firefox OS v2.2 gonk KK)](https://github.com/sotaroikeda/firefox-diagrams/raw/master/widget/widget_ScreenProxy_FirefoxOS_2_2.pdf)
* gonk/HwcComposer2D
  * [HwcComposer2D (Firefox OS v1.4 gonk JB)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/widget/widget_HwcComposer2D_FirefoxOS_1_4.pdf?raw=true)

## media
* dom/media/
  * [MediaDecoderStateMachine (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_MediaDecoderStateMachine_FirefoxOS_2_2.pdf?raw=true)
  * [MediaDecoderStateMachine's state (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_MediaDecoderStateMachine_state_FirefoxOS_2_2.pdf?raw=true)
  * [MediaDecoder's state (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_MediaDecoder_state_FirefoxOS_2_2.pdf?raw=true)
  * [MediaManager (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_MediaManager_FirefoxOS_2_2.pdf)
  * [AudioSink (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_AudioSink_FirefoxOS_2_2.pdf?raw=true)
  * [HTMLMediaElement::MozCaptureStream() (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_HTMLMediaElement_MozCaptureStream_FirefoxOS_2_2.pdf?raw=true)
* dom/media/mediasource
  * [MediaSource (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_MediaSource_FirefoxOS_2_2.pdf?raw=true)
* dom/media/fmp4
  * [MP4Decoder (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_fmp4_MP4Reader_FirefoxOS_2_2.pdf?raw=true)
  * [WMFDecoderModule (Firefox 39)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_fmp4_WMFDecoderModule_Firefox_39.pdf?raw=true)
  * [EMEDecoderModule (Firefox 38)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_fmp4_EMEDecoderModule_Firefox_38.pdf?raw=true)
* dom/media/eme
  * [CDMProxy (Firefox 38)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_CDMProxy_Firefox_38.pdf?raw=true)
* dom/media/gmp
  * [GMPDecryptorParent (Firefox 38)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_GMPDecryptorParent_Firefox_38.pdf?raw=true)
* dom/media/omx
  * [AudioOffloadPlayer (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/raw/master/media/dom_media_omx_AudioOffloadPlayer_FirefoxOS_2_2.pdf)
* dom/media/wmf
  * [WMFReader (Firefox 38 windows)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/dom_media_wmf_WMFReader_Firefox_38.pdf?raw=true)
* content/media/omx (obsolete)
  * [nsMediaOmxDecoder (Firefox OS v1.1 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_omx_nsMediaOmxDecoder_FirefoxOS_1_1.pdf?raw=true)
  * [nsMediaOmxDecoder (Firefox OS v1.01 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_omx_nsMediaOmxDecoder_FirefoxOS_1_01.pdf?raw=true)
  * [OmxMediaResourceManager (Firefox OS v1.1 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_omx_OmxMediaResourceManager_FirefoxOS_1_1.pdf?raw=true)
* content/media (obsolete)
  * [nsBuiltinDecoder's state (Firefox OS v1.01 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_nsBuiltinDecoder_state_FirefoxOS_1_01.pdf?raw=true)
  * [nsBuiltinDecoder's state (Firefox OS v1.1 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_nsBuiltinDecoder_state_FirefoxOS_1_1.pdf?raw=true)
  * [nsBuiltinDecoderStateMachine's state (Firefox OS v1.01 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_nsBuiltinDecoderStateMachine_state_FirefoxOS_1_01.pdf?raw=true)
  * [nsBuiltinDecoderStateMachine's state (Firefox OS v1.1 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_nsBuiltinDecoderStateMachine_state_FirefoxOS_1_1.pdf?raw=true)
  * [ChannelMediaResource (Firefox OS v1.01 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_ChannelMediaResource_FirefoxOS_1_01.pdf?raw=true)
  * [nsAudioStream (Firefox OS v1.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_nsAudioStream_FirefoxOS_1_2.pdf?raw=true)
  * [nsAudioStream (Firefox OS v1.01 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/media/content_media_nsAudioStream_FirefoxOS_1_01.pdf?raw=true)

## dom
* canvas 2d
  * [CanvasRenderingContext2D (Firefox OS v2.2 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/dom/dom_canvas_CanvasRenderingContext2D_FirefoxOS_2_2.pdf?raw=true)
  * [CanvasRenderingContext2D (Firefox OS v2.1 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/dom/dom_canvas_CanvasRenderingContext2D_FirefoxOS_2_1.pdf?raw=true)
* camera
  * [camera (Firefox OS v2.1 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/dom/dom_camera_FirefoxOS_2_1.pdf?raw=true)
  * [camera (Firefox OS v1.1 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/dom/dom_camera_FirefoxOS_1_1.pdf?raw=true)
  * [camera (Firefox OS v1.01 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/dom/dom_camera_FirefoxOS_1_01.pdf?raw=true)
  * [DOMCameraPreview (Firefox OS v1.01 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/dom/dom_camera_DOMCameraPreview_FirefoxOS_1_01.pdf?raw=true)
  * [DOMCameraPreview (Firefox OS v1.00 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/dom/dom_camera_DOMCameraPreview_FirefoxOS_1_00.pdf?raw=true)
* audiochannel
  * [AudioChannelService (Firefox OS v1.01 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/dom/dom_audiochannel_AudioChannelService_FirefoxOS_1_01.pdf?raw=true)
* screen
  * [screen (Firefox OS v1.01 gonk)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/dom/dom_screen_FirefoxOS_1_01.pdf?raw=true)

## ipc
* [PBackground (Firefox OS v2.2)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/ipc/ipc_PBackground_FirefoxOS_2_2.pdf?raw=true)

## mfbt
* [WeakPtr (Firefox OS v1.2)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/mfbt/WeakPtr_FirefoxOS_1_2.pdf?raw=truee)

## others
* [ANativeWindow diagrams (b2g and android)](https://github.com/sotaroikeda/firefox-diagrams/blob/master/_etc/b2g%20and%20android%20ANativeWindow's%20diagrams.pdf?raw=true)
* [Android Diagrams](https://github.com/sotaroikeda/android-diagrams/wiki/Android-Diagrams)