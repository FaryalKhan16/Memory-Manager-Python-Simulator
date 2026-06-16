# Memory Manager Simulator 

A Python-based memory management simulator with a GUI that demonstrates various memory allocation strategies and page replacement algorithms.

## Features:

. Memory Block Visualization - Interactive GUI showing memory blocks

. 4 Allocation Strategies:

First Fit

Best Fit

Worst Fit

. 2 Page Replacement Algorithms:

FIFO (First-In-First-Out)

LRU (Least Recently Used)

. Color-Coded Display:

Green = Free blocks

Red = Allocated blocks

. User-Friendly Interface - Tkinter-based GUI

. Real-Time Updates - Visual feedback on allocation/deallocation

## Tech Stack:

. Python 3.x

. Tkinter (GUI Framework)

. Object-Oriented Design

## How to Use:

### Run the application:

    python main.py

### Allocate Memory:

. Enter Process name (e.g., P1, P2)

. Enter Size in KB (e.g., 4, 6, 8)

. Click an allocation strategy:

#### First Fit: 
Allocates the first suitable block

#### Best Fit: 
Allocates the smallest suitable block

#### Worst Fit: 
Allocates the largest suitable block

#### FIFO: 
Page replacement using FIFO

#### LRU: 
Page replacement using LRU

### Deallocate Memory:

. Enter Process name

. Click the Deallocate button

## Memory Configuration:

Default configuration: 128 KB total memory with 2 KB block size

. Total blocks: 64

. Each block = 2 KB

## Algorithm Details:

### First Fit:
Scans memory from the start and allocates the first block large enough for the process.

### Best Fit:
Scans entire memory and allocates the smallest block that can accommodate the process.

### Worst Fit:
Scans entire memory and allocates the largest available block.

### FIFO (First-In-First-Out):
When memory is full, removes the oldest process (first allocated) to make room for a new process.

### LRU (Least Recently Used):
When memory is full, removes the process that hasn't been used for the longest time.

## GUI Controls:

### Button	Function:

. First Fit =	Allocate using First Fit

. Best Fit	= Allocate using Best Fit

. Worst Fit	= Allocate using Worst Fit

. FIFO	= Page replacement using FIFO

. LRU =	Page replacement using LRU

. Deallocate	= Free memory of selected process

## Colour Legend:

🟢 Green = Free memory block

🔴 Red = Allocated memory block (shows process name)

## Requirements:

. Python 3.6 or higher

. Tkinter (usually included with Python)
