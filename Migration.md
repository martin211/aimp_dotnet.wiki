| File           | Interface                 | Methotd     | New implementation |
| -------------- |---------------------------| ------------| ------------------ |
| apiActions.h   | IAIMPAction               |             | |
|                | IAIMPActionEvent          | OnExecute   | - |
|                | IAIMPServiceActionManager | GetByID     | - |
|                |                           | MakeHotkey  |-|
| apiAlbumArt.h  | IAIMPExtensionAlbumArtCatalog|     GetIcon        | |
|                |           |GetName | - |
|                |  |Show | - |
|                | IAIMPExtensionAlbumArtCatalog2 | Show2 |  |
|                |  |Get| - |
|                |  |GetCategory| - |
|                | IAIMPExtensionAlbumArtProvider2 |Get2| - |
|                | IAIMPServiceAlbumArt|Get| AimpAlbumArtManager.GetImage |
|                | |Get2| AimpAlbumArtManager.GetImage |
|                | |Cancel| AimpAlbumArtManager.Cancel|
|                | IAIMPServiceAlbumArtCache |Flush| |
|                | |Flush2| |
|                | |FlushAll| |
|apiCore.h       |IAIMPCore|CreateObject|Not supported|
|                | |GetPath|IAimpCore.GetPath|
|                | |RegisterExtension||
|                | |RegisterService||
|                | |UnregisterExtension||
|                | AIMPServiceAttrObjects |RegisterExtension||
|                | IAIMPServiceConfig |FlushCache||
|                | IAIMPServiceShutdown |Restart||
|                | |Shutdown||
|                | IAIMPServiceVersionInfo |FormatInfo||
|                | |GetBuildDate| |
|                | |GetBuildState| |
|                | |GetBuildNumber| |
|                | |GetVersionID| |
| apiDecoders.h  | IAIMPAudioDecoder |GetFileInfo| |
|                | |GetStreamInfo| |
|                | |IsSeekable| |
|                | |GetAvailableData| |
|                | |GetSize| |
|                | |GetPosition| |
|                | |SetPosition| |
|                | |Read| |
|                | IAIMPExtensionAudioDecoder |CreateDecoder| |
|                | IAIMPExtensionAudioDecoderOld |CreateDecoder| |
|                | IAIMPServiceAudioDecoders |CreateDecoderForStream| |
|                | |CreateDecoderForFileURI| |
| apiFileManager.h | IAIMPFileInfo |Assign| |
|                | |Clone| |
|                | IAIMPVirtualFile |CreateStream| |
|                | |GetFileInfo| |
|                | |IsExists| |
|                | |IsInSameStream| |
|                | |Synchronize| |
|                | IAIMPExtensionFileExpander |Expand| |
|                | IAIMPExtensionFileFormat |GetDescription| |
|                | |GetExtList| |
|                | |GetFlags| |
|                | IAIMPExtensionFileInfoProvider |GetFileInfo| |
|                | IAIMPExtensionFileInfoProviderEx |GetFileInfo| |
|                | IAIMPServiceFileManager | | |
|                | IAIMPServiceFileFormats |GetFormats| |
|                | |IsSupported| |
|                | IAIMPServiceFileInfo |GetFileInfoFromFileURI| |
|                | |GetFileInfoFromStream| |
|                | |GetVirtualFile| |
|                | IAIMPServiceFileInfoFormatter |Format| |
|                | IAIMPServiceFileInfoFormatterUtils |ShowMacrosLegend| |
|                | IAIMPServiceFileStreaming |CreateStreamForFile| |
|                | |CreateStreamForFileURI| |
|                | IAIMPServiceFileURI |Build| |
|                | |Parse| |
|                | |ChangeFileExt| |
|                | |ExtractFileExt| |
|                | |ExtractFileName| |
|                | |ExtractFileParentDirName| |
|                | |ExtractFileParentName| |
|                | |ExtractFilePath| |
|                | |IsURL| |