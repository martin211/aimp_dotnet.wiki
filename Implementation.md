| File           | Interface                    | Methotd     | New implementation |
| -------------- |----------------------------- | ------------| ------------------ |
| apiActions.h   | IAIMPAction                  |             | |
|                | IAIMPActionEvent             | OnExecute   | - |
|                | IAIMPServiceActionManager    | GetByID     | - |
|                |                              | MakeHotkey  |-|
| apiAlbumArt.h  | IAIMPExtensionAlbumArtCatalog| GetIcon     | IAimpExtensionAlbumArtCatalog.GetIcon |
|                |                              | GetName     | IAimpExtensionAlbumArtCatalog.GetName |
|                |                              | Show        | IAimpExtensionAlbumArtCatalog.Show |
|                | IAIMPExtensionAlbumArtCatalog2  | Show2      | IAimpExtensionAlbumArtCatalog.Show |
|                | IAIMPExtensionAlbumArtProvider  | Get        | IAimpExtensionAlbumArtProvider.Get |
|                |                                 | GetCategory| IAimpExtensionAlbumArtProvider.GetCategory |
|                | IAIMPExtensionAlbumArtProvider2 | Get2       | IAimpExtensionAlbumArtProvider.Get |
|                | IAIMPServiceAlbumArt            | Get        | AimpAlbumArtManager.GetImage |
|                |                                 | Get2       | AimpAlbumArtManager.GetImage |
|                |                                 | Cancel     | AimpAlbumArtManager.Cancel   |
|                | IAIMPServiceAlbumArtCache       | Flush      | |
|                |                                 | Flush2     | |
|                |                                 | FlushAll   | |
|apiCore.h       | IAIMPCore                       | CreateObject | Not supported|
|                |                                 | GetPath      | IAimpCore.GetPath|
|                |                                 | RegisterExtension | IAimpCore.RegisterExtension |
|                |                                 | RegisterService   | |
|                |                                 | UnregisterExtension | IAimpCore.UnregisterExtension |
|                | IAIMPServiceAttrObjects         | CreateObject        | |
|                | IAIMPServiceConfig              | FlushCache          | |
|                | IAIMPServiceShutdown            | Restart||
|                |                                 | Shutdown||
|                | IAIMPServiceVersionInfo         | FormatInfo||
|                |                                 | GetBuildDate| |
|                |                                 | GetBuildState| |
|                |                                 | GetBuildNumber| |
|                |                                 | GetVersionID| |
| apiDecoders.h  | IAIMPAudioDecoder               | GetFileInfo| |
|                |                                 | GetStreamInfo| |
|                |                                 | IsSeekable| |
|                |                                 | GetAvailableData| |
|                |                                 | GetSize| |
|                |                                 | GetPosition| |
|                |                                 | SetPosition| |
|                |                                 | Read| |
|                | IAIMPExtensionAudioDecoder      | CreateDecoder| |
|                | IAIMPExtensionAudioDecoderOld   | CreateDecoder| |
|                | IAIMPServiceAudioDecoders       | CreateDecoderForStream| |
|                |                                 | CreateDecoderForFileURI| |
| apiFileManager.h | IAIMPFileInfo                 | Assign| |
|                  |                               | Clone| |
|                  | IAIMPVirtualFile              | CreateStream| |
|                  |                               | GetFileInfo| |
|                  |                               | IsExists| |
|                  |                               | IsInSameStream| |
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
| apiInternet.h  | IAIMPHTTPClientEvents2 | OnAcceptHeaders | |
|                | IAIMPServiceConnectionSettings |  | |
|                | IAIMPServiceHTTPClient | Get | |
|                |                        | Post | |
|                |                        | Cancel | |
|                | IAIMPServiceHTTPClient2 | Post | |
|                |                         | Cancel| |
| apiMenu.h      | IAIMPMenuItem           | DeleteChildren | |
|                | IAIMPServiceMenuManager | GetBuiltIn | IAimpMenuManager.GetBuiltIn |
|                |                         | GetByID    | IAimpMenuManager.GetById    |
| apiMessages.h  | IAIMPMessageHook        | CoreMessage | |
|                | IAIMPServiceMessageDispatcher | Send | |
|                |                               | Register| |
|                |                               | Hook| |
|                |                               | Unhook| |
| apiMUI.h       | IAIMPServiceMUI | GetName     | IAimpMUIManager.GetName |
|                |                 | GetValue    | IAimpMUIManager.GetValue |
|                |                 | GetValuePart | IAimpMUIManager.GetValuePart |
| apiObjects.h   | | | NOT SUPPORTED |
| apiOptions.h   | IAIMPOptionsDialogFrame | | IAimpOptionsDialogFrame |
|                | IAIMPOptionsDialogFrameKeyboardHelper | | IAimpOptionsDialogFrame |
|                | IAIMPServiceOptionsDialog | | IAimpServiceOptionsDialog |
| apiPlayer.h    | IAIMPEqualizerPreset | GetName |  |
|                | | SetName | |
|                | | GetBandValue | |
|                | | SetBandValue | |
|                | IAIMPPlaybackQueueItem   | SetBandValue | |
|                | IAIMPExtensionPlayerHook | OnCheckURL| IAimpExtensionPlayerHook.OnCheckURL |
