# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an NFL play visualization project built for DSC106. It provides an interactive, frame-by-frame visualization of quarterback passing plays, analyzing how defensive coverage affects QB decision-making time. The visualization displays player positions, ball trajectory, and supplementary game data on a scaled football field using D3.js.

## Data Architecture

The project processes NFL tracking data through a multi-stage pipeline:

1. **Raw Data Sources** (`train/` directory):
   - `input_2023_w*.csv` - Player tracking data before the pass is thrown (frame-by-frame positions)
   - `output_2023_w*.csv` - Player tracking data after the pass is thrown
   - `supplementary_data.csv` - Game metadata (scores, coverage types, formations, EPA, etc.)

2. **Data Extraction** (Python scripts):
   - `extract_play_data.py` - Extracts a single play's data and saves to `play_data.json`
   - `extract_multiple_plays.py` - Extracts 50 random plays to `plays/` directory and generates `plays_manifest.json`
   - `list_available_plays.py` - Lists all available plays from the input data

3. **Processed Data Structure**:
   - Each play JSON contains:
     - `players` - Input frame data (before throw): position (x, y), speed (s), acceleration (a), direction (dir), orientation (o)
     - `output_players` - Output frame data (after throw): position only (x, y)
     - `ball_throw_x/y` - Throw point (typically QB position at throw_frame)
     - `ball_land_x/y` - Landing point
     - `throw_frame` - Frame number when pass is thrown (last input frame)
     - `supplementary` - Game context and analytics

## Key Concepts

### Frame System
- **Input frames** (1 to max_frame): Player positions before the pass is thrown
- **Throw frame** (max_frame): The moment the QB releases the ball (boundary between input/output)
- **Output frames** (1+): Player positions after the pass is thrown
- **Total frames** = max_frame + max_output_frame
- Frame rate: 10 fps (each frame = 0.1 seconds)

### Field Coordinates
- X-axis: 0-120 yards (0-10 is left endzone, 10-110 is playing field, 110-120 is right endzone)
- Y-axis: 0-53.3 yards (field width)
- `play_direction`: "left" or "right" (offensive direction)
- `absolute_yardline`: Absolute field position (0-120 scale)

### Player Data
- Players exist in both input and output data can continue moving after the throw
- Players only in input data freeze at their last position after throw_frame
- Players only in output data appear with orange circles and dashed trails
- Defense: Red (#FF6B6B), Offense: Teal (#4ECDC4), Output-only: Orange (#FFA500)

## Running the Visualization

**Open the visualization:**
```bash
# No build step needed - just open in browser
start index.html
```

Or use a local server (recommended):
```bash
# Python 3
python -m http.server 8000

# Then open: http://localhost:8000
```

**Extract new play data:**
```bash
# Extract a single play (requires editing game_id/play_id in script)
python extract_play_data.py

# Extract 50 random plays
python extract_multiple_plays.py

# List available plays
python list_available_plays.py
```

## Code Structure

### visualization.js
Main visualization logic organized by function groups:

1. **Initialization** (lines 50-125):
   - `initializePlayVisualization(data)` - Sets up new play, calculates total frames
   - `loadInitialPlay()` - Loads random play from manifest on page load

2. **Field Rendering** (lines 127-639):
   - `initializeVisualization()` - Creates SVG, scales, and element groups
   - `drawField()` - Draws field lines, endzones (with team colors), first down marker
   - `drawFieldAnnotations()` - Adds line of scrimmage, team names, down & distance

3. **UI Panels** (lines 641-796):
   - `populateScoreboard()` - Top scoreboard with team scores and game clock
   - `populateSupplementaryPanel()` - Right panel with play details and advanced stats
   - `updatePlayDescription()` - Bottom description bar

4. **Animation** (lines 798-1362):
   - `calculateBallPosition(frame)` - Linear interpolation for ball trajectory
   - `updateVisualization()` - Draws players, ball, trails for current frame
   - `drawCoverageAnnotation()` - Shows coverage type with arrows (frame 1 only)
   - `playAnimation()` - Controls frame-by-frame playback
   - Event listeners for controls (play/pause, reset, checkboxes, slider)

### index.html
- D3.js v7 loaded from CDN
- Controls: Play/Pause, Reset, Randomize, frame slider, visibility toggles
- Layout: Scoreboard (top) → Visualization + Info Panel (middle) → Legend (bottom)

### styles.css
- Responsive layout with flexbox
- Team color backgrounds applied via JavaScript
- Scoreboard styled as modern sports display
- Field visualization fills available space with proper aspect ratio

## Common Tasks

**Add a new play to visualization:**
1. Ensure play data exists in `train/input_2023_w*.csv` and supplementary CSV
2. Run `python extract_multiple_plays.py` to regenerate plays (or modify script for specific play)
3. The manifest will update automatically and new play can be randomized

**Modify field appearance:**
- Field colors: Update `drawField()` in visualization.js:175-383
- Team colors: Update `teamColors` object in visualization.js:14-48
- Field lines/markers: Modify SVG drawing code in `drawField()`

**Change animation speed:**
- Adjust interval in `playAnimation()` (visualization.js:1334) - currently 200ms per frame

**Add new player tracking metrics:**
1. Ensure data exists in input/output CSV
2. Update `extract_play_data.py` to include new fields in frame data
3. Modify `updateVisualization()` to render new metrics
4. Add to supplementary panel if needed in `populateSupplementaryPanel()`

**Customize supplementary data display:**
- Edit `populateSupplementaryPanel()` in visualization.js:698-789
- Data structure defined in `extract_play_data.py`:112-148

## Important Notes

- The throw happens at the **last input frame** (throw_frame = max_frame), marking the boundary between input and output data
- Ball trajectory is a simple linear interpolation from throw point to landing point
- Coverage arrows only display on frame 1 to show initial defensive alignment
- Players can exist in both input and output - they continue moving after the throw
- The "Randomize Play" button loads from the plays_manifest.json file
