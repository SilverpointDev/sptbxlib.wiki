### How to use anchored items
The item should be placed on a TSpTBXToolbar with Stretched setted to True, and ShrinkMode setted to tbsmNone.  
Just set the item's Anchored property to true, you can use the CustomWidth and CustomHeight properties to set the initial size value.

###  How to right align an item
The item should be placed on a TSpTBXToolbar with Stretched setted to True, and ShrinkMode setted to tbsmNone.  
Just add a TSpTBXRightAlignSpacerItem above the item.  
![](https://silverpointdev.github.io/sptbxlib/images/rightaligneditem.png)

### How to anchor a control inside a toolbar
The control should be placed on a TSpTBXToolbar with Stretched setted to True, and ShrinkMode setted to tbsmNone.  
Drop a control on the toolbar and set the control's Align property to alClient or set the Anchors property to include akRight.

### How to custom paint a control or toolbar item
You can custom paint toolbar items and controls using the following events:
- OnDrawItem/OnDrawBackground: to custom paint the item background
- OnDrawCaption: to custom paint the item caption
- OnDrawImage: to custom paint the item image icon
- OnDrawHint: to custom paint the item hint

All these events have 2 important parameters: PaintStage and PaintDefault.  
PaintStage indicates the current stage in the drawing process.  
DefaultDraw indicates whether the control should continue with the default painting after the event handler exits.   
Set DefaultDraw to false to prevent the drawing of the control after the event handler exits. If DefaultDraw remains set to true, the control continues with the default painting process.

Example:
```delphi
procedure TForm1.SpTBXItem1DrawItem(Sender: TObject; ACanvas: TCanvas;
  ARect: TRect; ItemInfo: TSpTBXMenuItemInfo;
  const PaintStage: TSpTBXPaintStage; var PaintDefault: Boolean);
begin
  if PaintStage = pstPrePaint then begin
    // Override the default painting, we are going to take care
    // of all the painting here
    PaintDefault := False;
    // Paint the item in red
    ACanvas.Brush.Color := clRed;
    ACanvas.Rectangle(ARect);
  end;
end; 
```