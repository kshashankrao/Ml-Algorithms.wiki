# Algorithm

1. The first detected white pixel -> x1,y1.
2. Traverse along row until black pixel is found -> y2
3. Traverse along col until black pixel is found -> x2 
4. Set the traversed white pixels as visited to prevent being processed again.

# Future Work
1. The current method detects multiple rectangles in one blob, therefore logic to club all the overlapping rectangle should be derived.
2. Improving the speed.
