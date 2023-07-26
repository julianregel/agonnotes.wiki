# Tile Layer MVP

This experiment implements a tile mode in the Agon Light's VDP. It builds on the Enhanced Screen Modes work.

## The need for a tile mode

The 8bit computer and console systems of the 1980s generated their graphics in one of two ways: Per-pixel addressing using a frame buffer, or character-based graphics using tiles.

The Agon Light comprises of two subsystems: the CPU system, based on the eZ80, and the VDP system, based on the ESP32. Communication between the two systems is via a serial interface. This is not fast enough to allow the CPU to push graphics data by directly manipulating video memory.

## Influences

The Nintendo Entertainment System (NES) and Sega Master System (SMS) are two examples of 8bit systems that support tile based graphics.

| Specification | NES | SMS | Agon Light | Notes |
|---|---|---|---|---|
| Resolution | 256x240 | 256x240 | 320x240 |
| Tile Size | 8x8 | 8x8 | 8x8 |
| Colour Palette | 56 | 64 | 64
| Colours per Tile | 3 + Transparent | 15 + Transparent | 16 + Transparent

## Agon Light Graphics

The Agon Light VDP uses a frame buffer to draw the screen. Multiple modes are supported, but for this experiment, a 320x240 resolution in 16 colours at 60Hz with double buffering was chosen. This gives a higher resolution than other 8bit systems and square pixels. Future plans are to increase the colour count to support all 64 colours, but this may need extra work to get it working with the limited RAM available to the ESP32.


## Tile Layer

The Tile Layer is implemented as a function within the VDP that, when called, parses the pattern table and draws each tile into the frame buffer. To do this, the VDP stores a 40x30 byte array ("layer"). The value of each array element is the "Tile Id", pointing to one of 256 different tiles.

The format of each 8x8 pixel tile is the same as that provided by the FabGL library: RGBA8888. This is not ideal as it takes four bytes for every pixel(!). 

The Tile Layer itself has a number of parameters that can be configured:

- Start X Position
- Start Y Position
- X Offset
- Y Offset

The Start X and Y Position parameters specify the column and row to start drawing from. The X and Y Offset parameters shifts the starting position by 1-7 pixels.  


## Border Control