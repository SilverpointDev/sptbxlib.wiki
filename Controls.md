### TSpTBXDock
#### Unit
SpTBXItem

#### Hierarchy
TTBDock - TSpTBXDock

#### Description
TSpTBXDock extends TTBDock with support for custom painting events and item alignment, it adds the following properties and events:

#### Published
- OnCanResize (Sender: TObject; var NewWidth, NewHeight: Integer; var Resize: Boolean);  
  Occurs when an attempt is made to resize the control.
- OnDrawBackground(Sender: TObject; ACanvas: TCanvas; ARect: TRect; const PaintStage: TSpTBXPaintStage; var PaintDefault: Boolean);  
  Occurs when the control needs to be painted, the PaintStage indicates the current stage in the drawing process. DefaultDraw indicates whether the control should continue with the default painting after the event handler exits. Set DefaultDraw to false to prevent the drawing of the control after the event handler exits. If DefaultDraw remains set to true, the control continues with the default painting process.  
  [More info on custom painting events](FAQ#how-to-custom-paint-a-control-or-toolbar-item)

### TSpTBXMultiDock
**Unit**: SpTBXDkPanels

**Hierarchy**: TTBDock - TSpTBXCustomMultiDock - TSpTBXMultiDock

**Description**: TSpTBXMultiDock extends TTBDock with client aligning support, it adds the following properties and events:

**Published**:
- property AutoSplitterVisibility: Boolean;  
  Use this property to automatically hide the adjacent splitter when the MultiDock is empty.
- property Position: TSpTBXDockPosition;  
  TSpTBXDockPosition = (dpxLeft, dpxTop, dpxRight, dpxBottom, dpxClient);  
  Determines where the MultiDock is located on the form, it can be client aligned.

### TSpTBXToolbar
**Unit**: SpTBXItem

**Hierarchy**: TTBCustomToolbar - TSpTBXToolbar

**Description**: TSpTBXToolbar extends TTBCustomToolbar with support for unicode hints for items, custom painting events, custom item sizing, anchored and right aligned items, it adds the following properties and events:

**Public**:
- function IsCustomizing: Boolean;  
  Returns true if the toolbar is being customized.
- function IsItemMoving: Boolean;  
  Returns true if a toolbar item is being moved with the mouse (e.g. TabDragReorder on the TabSet toolbar).
- function IsVertical: Boolean;  
  Returns true if the toolbar has a vertical orientation.
- property MaxSize: Integer;  
  Determines the maximum height the toolbar can have.

**Published**:
- property ChevronVertical: Boolean;  
  Determines the chevron popup layout.
- property Customizable: Boolean;  
  Determines whether the toolbar is customizable or not.
- property DisplayMode: TSpTBXToolbarDisplayMode;  
  TSpTBXToolbarDisplayMode = (tbdmSelectiveCaption, tbdmImageOnly, tbdmImageAboveCaption);  
  Determines whether the item's image is to be displayed.
- OnDrawBackground(Sender: TObject; ACanvas: TCanvas; ARect: TRect; const PaintStage: TSpTBXPaintStage; var PaintDefault: Boolean);  
  Occurs when the control needs to be painted, the PaintStage indicates the current stage in the drawing process. DefaultDraw indicates whether the control should continue with the default painting after the event handler exits. Set DefaultDraw to false to prevent the drawing of the control after the event handler exits. If DefaultDraw remains set to true, the control continues with the default painting process.
  [More info on custom painting events](FAQ#how-to-custom-paint-a-control-or-toolbar-item)
- OnItemNotification (Sender: TObject; Ancestor: TTBCustomItem; Relayed: Boolean; Action: TTBItemChangedAction; Index: Integer; Item: TTBCustomItem);  
  Occurs when an item on the toolbar is added, deleted, renamed, updated or changed. Action can be one of the following values (tbicInserted, tbicDeleting, tbicSubitemsChanged, tbicSubitemsBeginUpdate, tbicSubitemsEndUpdate, tbicInvalidate, tbicInvalidateAndResize, tbicRecreateItemViewers, tbicNameChanged, tbicSubMenuImagesChanged).

### TSpTBXToolWindow
**Unit**: SpTBXItem

**Hierarchy**: TTBCustomDockableWindow - TSpTBXCustomToolWindow - TSpTBXToolWindow

**Description**: TSpTBXToolWindow extends TTBToolWindow with unicode support and skinning.  
TSpTBXToolWindow inherits many properties, methods, and events from TTBToolWindow; see its help topic for details on the properties, methods, and events not listed here.

### TSpTBXDockablePanel
**Unit**: SpTBXDkPanels

**Hierarchy**: TSpTBXCustomToolWindow - TSpTBXCustomDockablePanel - TSpTBXDockablePanel

**Description**: TSpTBXDockablePanel is a fully customizable DockablePanel component with toolbar items support, you can add TB2K items. It supports unicode, custom painting events and has skin type selection, it can render skins and WinXP themes (without using a manifest).

To add/edit/delete items just double-click the component in the form designer to invoke the Item Editor. In addition to TB2K and SpTBXLib built-in items, regular controls may also be placed. Simply drop them on the component the same way you would on any other control.

