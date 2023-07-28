# Tile Layer

This experiment implements a tile layer in the Agon Light's VDP. It builds on the [Enhanced Screen Modes](https://github.com/julianregel/agonnotes/wiki/Enhanced-Screen-Modes) work documented elsewhere.

## Background: The need for a tile layer

The 8bit computer and console systems of the 1980s generated their graphics in one of two ways: Per-pixel addressing using a frame buffer, or character-based (tile) graphics, processed at display time, typically using a line buffer. While per-pixel addressing is the most flexible option allowing the value of any individual pixel on screen to be set, it is memory hungry and is typically very demanding on the CPU. In contrast, character-based systems were less flexible but could change an entire tile by simply setting a different byte in memory.

As a result of the CPU and memory savings that character-based systems afforded, it became very common for early systems to support this approach to graphics. In doing so, it also facilitated many of the 2D game genres common of the era: platform games, shoot 'em ups, etc. Regardless of the actual technical implementation, the ability to describe the screen in terms of characters tiles is therefore useful for many type of games and applications.

## Influences

The Nintendo Entertainment System (NES) and Sega Master System (SMS) are two examples of 8bit systems that support tile based graphics. These systems were chosen as the "benchmark" against which the Agon Light's tile implementation was compared. Both systems were able to generate impressive graphics (for the time) and so the aim was to create a system that would at least match those capabilities. This has not been achieved (yet!), but remains a work-in-progress.

| Specification | NES | SMS | Agon Light |
|---|:-:|:-:|:-:|
| Tile Size | 8x8 | 8x8 | 8x8 |
| Resolution | 256x240 (PAL) | 256x224 (PAL) | 320x240 |
| Total Colours | 56 | 64 | 64
| Colour Palettes for Tiles | 4 x 4 colours | 2 x 16 colours | 1 x 16 colours
| Colours per Tile | 3 + Transparent | 15 + Transparent | 16 + Transparent
| Number of Tile Layers | 1 | 1 | 1 |
| Number of Addressable Tiles | 256 | 512 | 256
| Tile Flip X/Y | No | Yes | No

As the above illustrates, all three systems adopt a tile size of 8x8 pixels. The Agon Light runs at a higher resolution and provides a bigger colour palette and supports more colours per tile than the NES. The SMS colours are identical to the Agon Light and can use up to 15 colours per tile. However, these can be chosen from one of two 16 colour palettes. All three systems support a single tile layer. The SMS can address more tiles and supports flipping a tile by X or Y.

Another influence was the graphics approach taken by the Atari Lynx, and later expanded by the 3DO console. From a software perspective, these systems had the concept of sprites (called cels in the 3DO), but from a hardware perspective, instead of drawing sprites to a line buffer at display time, the Lynx would work through this list of these objects and paint them into a frame buffer. The 3DO extended this approach further by supporting a background layer that could be rapidly drawn to the frame buffer before the cel (sprites) are drawn on top. While more CPU and memory intensive, it was not subject to constraints such as a maximum number of sprites per scanline.

More recently, the Spectrum Next computer enhances the original ZX Spectrum's "ULA" graphics with the addition of "Layer 2" (bitmap) and "Layer 3" (tilemap) options. These are largely independent from the regular display but can be displayed over or under the traditional Spectrum graphics.

## Agon Light Graphics

The Agon Light comprises of two subsystems: the CPU system, based on the eZ80, and the VDP system, based on the ESP32. Communication between the two systems is via a serial interface. While both subsystems are much faster than the 8bit systems of the 1980s, it still faces some of the same constraints: The serial link is not fast enough to allow the CPU to push graphics data by directly manipulating video memory, nor can it directly address it.

This experiment creates a tile layer function within the VDP code running on the ESP32, which is controlled using a small set of commands from the eZ80, effectively bypassing the serial link bandwidth limitation.

The Agon Light VDP uses a frame buffer to draw the screen. Multiple modes are supported, but for this experiment, a 320x240 resolution in 16 colours at 60Hz with double buffering was chosen. This gives a square pixel display in a higher resolution than traditional 8bit systems. Future plans are to increase the colour count to support all 64 colours, but this may need extra work to get it working with the limited RAM available to the ESP32.

## Tile Layer

The [Tile Layer](https://www.youtube.com/watch?v=f0zfG4VSkyI) is implemented as a function within the VDP that, when called, parses a pattern name table and draws each tile into the frame buffer as an 8x8 bitmap. To do this, the VDP stores a 40x30 byte array ("layer"). The value of each array element is the "Tile Id", pointing to one of 256 different tiles. Tiles with an ID of 255 are treated as transparent and not drawn.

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

The side effect of the layer scrolling as described above is that the far left column of tiles jumps when a tile reaches offset position 0 and is replaced by the next tile at offset position 7. To counter this, a border function has been implemented that draws an 8 pixel high/wide border around the screen.

The implementation of the border means that although there are 40 horizontal tiles by 30 vertical tiles, at least one complete column and row will remain unseen. This can then be updated by the programmer with the upcoming column or row.

## Execution

Unlike the original 8bit systems that supported tile maps, the layer display is not a "fire-and-forget" operation on the Agon Light. It must be triggered by the programmer as part of the main loop. For example:

- Clear buffer
- Set background colour (optional)
- Draw tile layer
- Draw other graphics, sprites, text etc.
- Draw the border
- Swap frame buffers 

This overhead does bring with it some flexibility: Although the above loop would draw sprites and text on top of the layer, it is also possible to display the layer on top of existing graphics and text, simply by changing the order in which the drawing commands are executed. From this perspective, the tile layer is just a single, full-screen graphical artefact that can be called when required.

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

This can be setup in BBC BASIC using the following commands (the code to upload the bitmaps for the tiles, and the population of the entire tile array is not shown for brevity):

```
REM Initialise Layer
VDU 23,0,194,0,0
REM Set border colour to red
VDU 23,0,196,0,255,0,0
REM Set Layer to default X,Y positions with no offsets
VDU 23,0,194,1,0,0,0,0,0
REM Update pattern table with tile id 1 at screen pixel position 160x120
VDU 23,0,194,2,0,160,120,1,0
REM Draw the tile layer
VDU 23,0,194,3,0
REM Draw the border
VDU 23,0,196,1
```

As this implementation uses the VDU system, it is not limited to BASIC programs and can be called by other languages on the eZ80.

## Future Plans

This is only a first step in the tile layer experiment. Future additions include:

* Support for 64 colour graphics modes
* Support for RGBA2222 instead of RGBA8888
* Other features that the observant may be able to deduce from what's already written here... :-)

None of this work is guaranteed to be adopted into the official Quark VDP code, but provides an insight into what might be possible on the Agon Light.
