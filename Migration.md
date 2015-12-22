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
