# Tile Layer MVP

This experiment implements a tile layer in the Agon Light's VDP. It builds on the [Enhanced Screen Modes](https://github.com/julianregel/agonnotes/wiki/Enhanced-Screen-Modes) work.

## The need for a tile mode

The 8bit computer and console systems of the 1980s generated their graphics in one of two ways: Per-pixel addressing using a frame buffer, or character-based graphics using tiles. While per-pixel addressing is the most flexible option, it is memory hungry and is typically very demanding on the CPU (since it has to update every pixel). In contrast, character-based systems were less flexible but could change an entire tile by simply setting a different byte in memory.

The Agon Light comprises of two subsystems: the CPU system, based on the eZ80, and the VDP system, based on the ESP32. Communication between the two systems is via a serial interface. While both subsystems are much faster than the 8bit systems of the 1980s, it still faces some of the same constraints: The serial link is not fast enough to allow the CPU to push graphics data by directly manipulating video memory.

This experiment creates a tile layer function within the VDP code running on the ESP32, effectively bypassing the serial link bandwidth limitation.

## Agon Light Graphics

The Agon Light VDP uses a frame buffer to draw the screen. Multiple modes are supported, but for this experiment, a 320x240 resolution in 16 colours at 60Hz with double buffering was chosen. This gives a higher resolution than other 8bit systems and square pixels. Future plans are to increase the colour count to support all 64 colours, but this may need extra work to get it working with the limited RAM available to the ESP32.

## Influences

The Nintendo Entertainment System (NES) and Sega Master System (SMS) are two examples of 8bit systems that support tile based graphics. These systems were chosen as the "benchmark" against which the Agon Light's tile implementation was compared. 

| Specification | NES | SMS | Agon Light | Notes |
|---|---|---|---|---|
| Tile Size | 8x8 | 8x8 | 8x8 |
| Resolution | 256x240 | 256x240 | 320x240 |
| Colour Palette | 56 | 64 | 64
| Colours per Tile | 3 + Transparent | 15 + Transparent | 16 + Transparent
| Tile Layers | 1 | 1 | 1 |

As the above illustrates, all three systems adopt a tile size of 8x8 pixels. The Agon Light runs at a higher resolution and provides a bigger colour palette and supports more colours per tile than the NES. The SMS palette is identical to the Agon Light (6bits) and can use up to 15 colours per tile. However, these can be chosen from one of two 16 colour tables. All three systems support a single tile layer.

More recently, the Spectrum Next computer enhances the original ZX Spectrum's "ULA" graphics with the addition of Layer 2 (bitmap) and Layer 3 (tilemap) options. These are largely independent from the regular display but can be displayed over or under the traditional Spectrum graphics.

## Tile Layer

The Tile Layer is implemented as a function within the VDP that, when called, parses the pattern name table and draws each tile into the frame buffer as an 8x8 bitmap. To do this, the VDP stores a 40x30 byte array ("layer"). The value of each array element is the "Tile Id", pointing to one of 256 different tiles. Tiles with an ID of 255 are treated as transparent and not drawn.

The format of each 8x8 pixel tile is the same as that provided by the FabGL library: RGBA8888. This is not ideal as it takes four bytes for every pixel(!). 

In order to draw the tile layer, the VDP draws up to 1200 8x8 bitmaps per frame. 

### Tile Layer Properties

The Tile Layer itself has a number of parameters that can be configured:

- Start X Position
- Start Y Position
- X Offset
- Y Offset

The Start X and Y Position parameters specify the column and row to start drawing from. If the end of the array is reached, it wraps to the beginning. The X and Y Offset parameters shifts the starting position by 1-7 pixels, facilitating per-pixel positioning of the tile layer. 

For example, the process of scrolling the screen from left to right requires incrementing the Start X Position and then setting the X Offset to 7. On the next redraw call, the X Offset is decremented to 6 and the screen is drawn. This repeats until X Offset is zero, at which point Start X Position is incremented and the process repeats.


## Border Control

The side effect of the layer scrolling as described above is that the far left column of tiles jumps when a tile suddenly disappears when scrolled off screen in order to make room for the new column. To counter this, a border function has been implemented that draws an 8 pixel high/wide border around the screen.

The implementation of the border means that although there are 40 horizontal tiles by 30 vertical tiles, at least one complete column and row will remain unseen. This can then be updated by the programmer with the upcoming column or row.


## VDU Commands

If the above VDP functions can be thought of as being functionality implemented within a PPU or VDP graphics chip, then an interface to the chip is required. This is achieved by adding new parameters to the VDU command that provides the following features:

| VDU Command | Description |
|---|---|
| VDU 23,0,194,0 | Initialise/Reset Tile Layer
| VDU 23,0,194,1 | Set Layer Properties
| VDU 23,0,194,2 | Set Tile Properties
| VDU 23,0,194,3 | Draw Layer
| VDU 23,0,196,0 | Set Border Colour
| VDU 23,0,196,1 | Draw Border

VDU 23,0 is used for CRTC control on the BBC Micro (and sets the 6845 CRTC registers) and performs a similar function ("System Commands") on the Agon Light. The new VDU extensions can be seen as setting registers within the VDP.

This can be setup in BBC BASIC using the following commands:

```
REM Initialise Layer
VDU 23,0,194,0,0
REM Set border colour to red
VDU 23,0,196,0,255,0,0
REM Set Layer to default X,Y positions with no offsets
VDU 23,0,194,1,0,0,0,0,0
REM Update pattern table with tile id 1 at screen pixel position 160x120
VDU 23,0,194,2,160,120,1,0
REM Draw the tile layer
VDU 23,0,194,3,0
REM Draw the border
VDU 23,0,196,1
```

## Future Plans

* Support for 64 colour graphics modes
* Support for RGBA2222 instead of RGBA8888
* Other features that the observant may be able to deduce from what's already written here... :-)
