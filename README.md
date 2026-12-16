# GNN-Study
# Images as graphs-centralized state pattern 
To build this synchronized hover effect in vanilla JavaScript, you use a centralized state pattern (or event delegation with shared data-* attributes). Instead of having the three visuals talk to each other directly, they all listen to one central hoveredId variable.

Here is the complete, working architecture and code you can use to connect an Image Pixel Grid, an Adjacency Matrix, and a Graph (SVG).

1. The Core Architecture
Unique IDs: Every pixel/node gets a consistent string ID (e.g., "0-0", "2-3").

HTML data-* Attributes: Tag every element across all three views with data-id="2-3" (or data-row="2-3" / data-col="2-3" for the matrix).

Single Update Function: When the user hovers over any element in any view, pass its ID to a single highlight(id) function that toggles CSS classes across the entire page.
