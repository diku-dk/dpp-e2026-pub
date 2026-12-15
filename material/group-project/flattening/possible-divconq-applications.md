# Algorithms that are "Almost Tail Recursive"

## 1. Parallel Visvalingam-Whyatt Line Simplification

This cartographic algorithm simplifies a polyline by progressively removing the points that contribute least to its shape.

The Irregular Divide & Conquer: The algorithm calculates the effective area of triangles formed by every three consecutive points. The vertex with the minimum area is dropped, which changes the triangle areas of its neighbors. This naturally splits the line into irregular sub-segments that can be simplified independently once major anchor points are established.

The Flattening Target: Because the polyline splits at unpredictable indices based on geometric shapes, sub-segments have highly asymmetric lengths. Flattening aggregates all active sub-segments into a single vector, using a segment descriptor map to calculate local vertex triangles across all split regions in parallel without stalling for uneven thread lengths.

function SimplifyLineDivConquer(Points, ThresholdArea):
    N = Length(Points)

    // Base Case: A segment with 2 or fewer points cannot be simplified further
    if N <= 2:
        return Points

    // Step 1: Calculate Effective Triangle Areas
    Areas = ComputeTriAreas(Points) 

    // Step 2: Identify Anchor Points
    IsAnchor = [False] * N
    for i from 1 to N - 2:
        if Areas[i] > Areas[i-1] and Areas[i] > Areas[i+1] and Areas[i] >= ThresholdArea:
            IsAnchor[i] = True

    // Base Case Fallback: If no interior points exceed the threshold,
    // only the absolute endpoints remain.
    if CountTrue(IsAnchor) == 0:
        return [ Points, Points[Last] ]

    // Step 3: Generate Sub-line Segment IDs (Left-Closed, Right-Open)
    // We run an Inclusive Prefix Sum over the IsAnchor array.
    // This assigns a unique segment ID to every point.
    // Example: If IsAnchor is [F, F, T, F, F, T, F]
    // SegmentIDs becomes      [0, 0, 1, 1, 1, 2, 2]
    // Notice how the anchor at index 2 marks the exact START of Segment 1.
    SegmentIDs = InclusiveScanPlus(ParallelMap(IsAnchor, flag -> flag ? 1 : 0))
    NumSubLines = SegmentIDs[Last] + 1

    // Step 4: Extract the Irregular Sub-Lines (The Divide Phase)
    // Slicing the single flat Points vector into multiple independent sub-arrays.
    SubLinesList = []
    for id from 0 to NumSubLines - 1:
        SubMask = ParallelMap(SegmentIDs, segID -> segID == id)
        SubLinesList.append(ParallelPack(Points, SubMask))

    // Step 5: Recursive Call
    // Simplify all M+1 irregular sub-lines simultaneously. 
    // In a flattened compiler, this loops over a single unified flat vector.
    SimplifiedSubLines = []
    for SubLine in SubLinesList:
        SimplifiedSubLines.append(SimplifyLineDivConquer(SubLine, ThresholdArea))

    // Step 6: Pure Concatenation (The Conquer Phase)
    // Because Segment 0 stopped right before Anchor 1, and Segment 1 started 
    // exactly at Anchor 1, there are zero duplicate points at any boundary interface.
    // The merge step is a completely blind, unconditional parallel concatenation.
    return ParallelConcatMulti(SimplifiedSubLines)


=============================

## 2. Triangulation of Monotone Polygons

In computer graphics, complex polygons are broken down into simple "y-monotone" pieces, which are then split into triangles using a divide-and-conquer strategy.

The Irregular Divide & Conquer: A monotone polygon is split into two halves by a diagonal chord. The algorithm recursively triangulates the left and right sub-polygons.

The Irregularity: Polygons have arbitrary shapes. One chord might split a polygon perfectly in half (N/2), while another might slice off a tiny triangle of size 3, leaving a massive, complex sub-polygon of size N-1 on the other side.

The Flattening Target: The vertices of all active sub-polygons are kept in a single flat array. A segment descriptor maps the boundaries of each irregular polygon. Finding the visible vertices to place the next diagonal is computed across all segments simultaneously using segmented scans.Would you like to see the divide-and-conquer pseudocode for one of these, such as the Closest Pair of Points median-strip filter?

function TriangulateMonotone(Vertices):
    // Vertices: A clockwise/counter-clockwise ordered array of the polygon's points
    N = Length(Vertices)

    // Base Case: A polygon with 3 vertices is already a single triangle
    if N == 3:
        return [ Triangle(Vertices[0], Vertices[1], Vertices[2]) ]
        
    // Base Case Fallback: Invalid polygon fragment
    if N < 3:
        return []

    // Step 1: Find a Valid Splitting Diagonal (The Divide Phase)
    // Find two non-adjacent vertices (u, v) that can be connected by a line 
    // entirely inside the polygon. For monotone polygons, this is typically 
    // a vertex that violates monotonicity (a split/merge vertex) connected 
    // to a visible helper vertex.
    (IdxU, IdxV) = FindInternalDiagonal(Vertices)

    // Step 2: Split into Two Irregular Sub-Polygons
    // The diagonal splits the vertex array into two overlapping loops.
    // Because IdxU and IdxV are geometrically dynamic, SubPolygon1 and 
    // SubPolygon2 will have wildly unpredictable and uneven lengths.
    
    // SubPolygon 1: Path from IdxU to IdxV
    Sub1 = ExtractSubRange(Vertices, IdxU, IdxV) 
    
    // SubPolygon 2: Path from IdxV wrapping around to IdxU
    Sub2 = ExtractSubRangeWrap(Vertices, IdxV, IdxU)

    // Step 3: Recursive Call
    // Both sub-polygons are valid monotone polygons and can be solved in parallel.
    // In a flattened compiler, these two distinct branches are packed into a single 
    // flat vector and executed simultaneously in the next clock cycle.
    Triangles1 = TriangulateMonotone(Sub1)
    Triangles2 = TriangulateMonotone(Sub2)

    // Step 4: Combine Results (The Conquer Phase)
    // Simply concatenate the lists of generated triangles.
    // This is a purely flat parallel append operation.
    AllTriangles = ParallelConcat(Triangles1, Triangles2)

    return AllTriangles

=============================

## 3. Collision Detection via Bounding Volume Hierarchies (BVH)

When simulating physics (e.g., video games or molecular dynamics), a BVH organizes objects into a tree of bounding boxes to quickly find which objects are colliding.

The Irregular Divide & Conquer: To find collisions between two trees, you check if their root boxes overlap. If they do, you split the problem into four subproblems: checking the left/right children of the first tree against the left/right children of the second tree.

The Irregularity: Most boxes do not overlap. If two objects are far apart, that recursive branch dies instantly (size 0). If they are overlapping in a highly detailed area, the branch explodes into thousands of deep, asymmetric sub-checks.

The Flattening Target: The compiler maintains a flat array of active "Collision Pairs" (Box A vs Box B). At each step, a data-parallel check filters out pairs that do not overlap. The surviving pairs are expanded into their children and repacked into a flat vector. Segment descriptors track which bounding boxes belong to which active collision query.

function ComputeCollisions(NodePairs):
    // NodePairs: An array of tuples (NodeA, NodeB) representing bounding boxes to check.
    // In a flattened compiler, this starts as a single pair [(RootA, RootB)].
    
    if Length(NodePairs) == 0:
        return []

    // Step 1: Broad Phase Filter (Data-Parallel Overlap Check)
    // Simultaneously check if the bounding boxes in each pair overlap.
    OverlapsMask = ParallelMap(NodePairs, pair -> BoxesOverlap(pair.NodeA.Box, pair.NodeB.Box))
    
    // Squeeze out all non-overlapping pairs instantly.
    ActivePairs = ParallelPack(NodePairs, OverlapsMask)

    // Step 2: Separate Leaves from Internal Nodes
    // We categorize the overlapping pairs into three groups to decide how to split them.
    LeafPairs     = ParallelFilter(ActivePairs, pair -> IsLeaf(pair.NodeA) and IsLeaf(pair.NodeB))
    InternalPairs = ParallelFilter(ActivePairs, pair -> not (IsLeaf(pair.NodeA) and IsLeaf(pair.NodeB)))

    // Step 3: Base Case - Narrow Phase Collision (Leaf vs Leaf)
    // For pairs where both nodes are leaves, check actual geometry (triangles/points).
    ActualCollisions = ParallelFilter(LeafPairs, pair -> PrimitiveIntersect(pair.NodeA.Obj, pair.NodeB.Obj))

    // Step 4: The Divide Phase - Dynamic Task Expansion
    // For internal node pairs, we break them down into child pairs. 
    // This creates an irregular number of sub-tasks depending on node types.
    NextGenPairs = []
    for pair in InternalPairs:
        if not IsLeaf(pair.NodeA) and not IsLeaf(pair.NodeB):
            // Both are internal: Generate 4 cross-checks between children
            NextGenPairs.append( (pair.NodeA.Left,  pair.NodeB.Left)  )
            NextGenPairs.append( (pair.NodeA.Left,  pair.NodeB.Right) )
            NextGenPairs.append( (pair.NodeA.Right, pair.NodeB.Left)  )
            NextGenPairs.append( (pair.NodeA.Right, pair.NodeB.Right) )
        elif IsLeaf(pair.NodeA):
            // NodeA is a leaf: Split NodeB into 2 child checks
            NextGenPairs.append( (pair.NodeA, pair.NodeB.Left)  )
            NextGenPairs.append( (pair.NodeA, pair.NodeB.Right) )
        else:
            // NodeB is a leaf: Split NodeA into 2 child checks
            NextGenPairs.append( (pair.NodeA.Left,  pair.NodeB) )
            NextGenPairs.append( (pair.NodeA.Right, pair.NodeB) )

    // Step 5: Recursive Call
    // Process all generated child tasks simultaneously in the next layer.
    // Because of step 1, the size of NextGenPairs shrinks and expands unpredictably.
    SubCollisions = ComputeCollisions(NextGenPairs)

    // Step 6: Combine Results (The Conquer Phase)
    // Concatenate the local leaf collisions found at this level with deeper hits.
    return ParallelConcat(ActualCollisions, SubCollisions)


===============================

## 4. Huffman Coding Tree Generation (Parallel Monien Algorithm)

Huffman coding builds a binary tree based on character frequencies to compress data, where frequent characters get short paths and rare characters get long paths.

The Irregular Divide & Conquer: While traditionally solved greedily using a priority queue, it can be written as a parallel divide-and-conquer algorithm by partitioning the sorted frequencies into independent subsets, building sub-trees, and merging them based on total weight boundaries.

The Irregularity: Because text character frequencies are highly skewed (e.g., 'E' is incredibly common, 'Z' is rare), the resulting trees are heavily unbalanced and asymmetric. Sub-trees have wildly varying depths and sizes.

The Flattening Target: The sub-trees being merged at any given level are stored in a flat array. The compiler uses segmented reduction to compute sub-tree weights and a segmented parallel prefix-scan to determine the irregular structural offsets required to link parent and child nodes without stalling on deeply nested branches.

function BuildHuffmanTree(LeafNodes):
    // LeafNodes: A flat array of nodes sorted by frequency weight.
    N = Length(LeafNodes)

    // Base Case 1: No nodes left to process
    if N == 0:
        return []

    // Base Case 2: A single node is already a completed tree component
    if N == 1:
        return [ LeafNodes[0] ]

    // Step 1: Calculate the Splitting Pivot (The Divide Phase)
    // Find a dynamic splitting point based on cumulative frequencies.
    // We aim to partition the nodes into independent weight-balanced zones.
    PivotIdx = FindWeightBalancedPivot(LeafNodes)

    // Step 2: Irregular Subproblem Partitioning
    // Divide the sorted nodes into a Left and Right subset at the pivot.
    // Because frequency skews prevent clean division, the sizes of the 
    // Left and Right partitions will be highly irregular.
    LeftSubset  = LeafNodes[0 ... PivotIdx]
    RightSubset = LeafNodes[PivotIdx + 1 ... N - 1]

    // Step 3: Local Node Reduction (Combining local elements)
    // Create new internal parent nodes for elements near the splitting boundary 
    // that must be combined at the current tree level.
    ReducedLeft, CombinedParents = CombineLowestFrequencies(LeftSubset, RightSubset)

    // Step 4: Recursive Call
    // Recursively process both irregular subproblems simultaneously.
    // In a flattened architecture, these unbalanced branches are packed into a single 
    // 1D vector and processed in parallel.
    LeftSubTree  = BuildHuffmanTree(ReducedLeft)
    RightSubTree = BuildHuffmanTree(CombinedParents)

    // Step 5: Pure Concatenation (The Conquer Phase)
    // The structural tree hierarchy was already resolved on the way down 
    // by creating the parent nodes. The return step is a simple, 
    // unconditional parallel concatenation of the discovered sub-tree components.
    return ParallelConcat(LeftSubTree, RightSubTree)

===========================

## 5. Most Significant Digit (MSD) Radix Sort

Unlike Least Significant Digit Radix Sort (which is strictly iterative), MSD Radix Sort is inherently a divide-and-conquer algorithm designed for variable-length items (like strings) or integers.

The Irregular Split: The sequence is split into buckets based on the most significant digit/character. Elements are thrown into bins (e.g., all strings starting with 'A' go to bucket 0, strings starting with 'B' to bucket 1). Because real data has highly skewed distributions, one bucket might receive 90% of the elements, while others receive 0%.

The Pure Concatenation: Each irregular bucket is recursively sorted on the next digit. Once the recursive calls return, the buckets are already in sorted order. You simply concatenate them back together.

Flattening Target: Blelloch’s flattening tracks all active buckets simultaneously across a single global vector. It uses segmented counting and parallel prefix scans to partition the entire vector into irregular segments in a single operation, sorting all buckets across all recursion depths in place.

function MSDRadixSort(Elements, DigitPosition):
    // Base Case: If the array is empty, or we have sorted past the final digit 
    if Length(Elements) <= 1 or DigitPosition < 0:
        return Elements

    // Step 1: Multi-way Bucket Partitioning (The Divide Phase)
    // Extract the digit/character at the current position for every element.
    // Radix = number of possible values (e.g., 10 for numbers, 256 for bytes).
    R = GetRadixSize()
    
    // Group elements into R distinct buckets based on their current digit.
    // Because data is irregular, some buckets will be massive, others empty.
    Buckets = PartitionIntoBuckets(Elements, DigitPosition, R)

    // Step 2: Recursive Call on Irregular Buckets
    // Recursively sort each bucket on the NEXT most significant digit position.
    // In a flattened compiler, all these uneven buckets are flattened into 
    // a single 1D vector and processed simultaneously.
    SortedBuckets = []
    for Bucket in Buckets:
        SortedBuckets.append(MSDRadixSort(Bucket, DigitPosition - 1))

    // Step 3: Pure Concatenation (The Conquer Phase)
    // Since the buckets are partitioned by digit order (Bucket 0 < Bucket 1 < ...),
    // we simply concatenate them. No data-merging or stitching calculations required.
    return ParallelConcat(SortedBuckets)

Choose MSD (Blelloch style): When sorting variable-length keys (strings/text), sparse keys with heavy prefix duplication, or when global memory bandwidth is the primary hardware bottleneck.

==============

## 6. Parallel Pattern Matching in Trees (Bottom-Up Wildcard Matching)

This algorithm searches a heavily branched, irregular tree structure for occurrences of a specific sub-tree pattern that contains wildcards.

The Irregular Split: A node checks if it matches the root of the pattern. If it does, it splits the query into independent matching tasks for its child nodes. Because trees are arbitrarily shaped, one node might have 15 children (high branch factor), while another is a leaf (size 0).

The Pure Concatenation: The recursive step returns flat lists of successful pattern-match identifiers found deeper in the sub-trees. The conquer step just appends these lists together.

Flattening Target: The compiler keeps all active node-pattern evaluation pairs in a 1D vector. An array of segment lengths tracks how many children each matching node is bursting into. A flat parallel scatter re-packs these new target pairs into memory, bypassing the uneven shape of the underlying tree.

function BottomUpMatch(ActiveNodes, PatternNode):
    // ActiveNodes: A flat array of target tree nodes currently being evaluated.
    // PatternNode: The current node in the structural pattern we are matching against.
    
    // Base Case 1: No active paths left to evaluate
    if Length(ActiveNodes) == 0:
        return []

    // Base Case 2: We have successfully climbed to the root of the pattern!
    // Every node that survived to this point is a confirmed full pattern match.
    if IsPatternRoot(PatternNode):
        return [ (node.ID, PatternNode.ID) for node in ActiveNodes ]

    // Step 1: Identify Parent Targets (Climbing the Tree)
    // For every active node, look up its structural parent in the target tree.
    // In Blelloch's flattening, this is a fast parallel vector permutation lookup.
    ParentNodes = ParallelMap(ActiveNodes, node -> GetParentNode(node))

    // Step 2: Structural Verification (The Divide Phase)
    // Verify if the parent node's type matches the current PatternNode's parent type.
    // If the pattern parent is a WILDCARD, it automatically matches any node type.
    PatternParent = GetParent(PatternNode)
    
    MatchMask = ParallelMap(ParentNodes, pNode -> 
        PatternParent.IsWildcard or (pNode.Type == PatternParent.Type)
    )

    // Step 3: Irregular Split & Filter
    // Squeeze out all paths that failed the structural match.
    // Because trees are highly irregular, entire branches die here (size 0),
    // while bushy, highly repetitive structures survive in large numbers.
    SurvivingParents = ParallelPack(ParentNodes, MatchMask)

    // Step 4: Recursive Call
    // Advance to the next level of the pattern structure.
    // In a flattened compiler, this maps to a single parallel execution step 
    // over one flat array containing all surviving parent tracks bundled together.
    MatchedSubTrees = BottomUpMatch(SurvivingParents, PatternParent)

    // Step 5: Pure Concatenation (The Conquer Phase)
    // No complex tree merging is needed. The successful match identifiers discovered
    // by the recursive depth are simply appended together.
    return ParallelConcat([], MatchedSubTrees)


================

## 7. Point-in-Polygon Location (Ray-Casting Divide-and-Conquer)

When processing millions of points at once (e.g., checking map coordinates against complex country borders), a parallel divide-and-conquer ray-caster can be used.

The Irregular Split: A bounding box splits a complex polygon into an irregular set of smaller sub-polygons. Points are filtered and partitioned into the sub-regions they geographically overlap with. The distribution of points per polygon slice is completely unpredictable.

The Pure Concatenation: The algorithm recurses on each sub-polygon with its corresponding point set to identify exact intersection boundaries. When a leaf sub-polygon confirms a "hit" (point inside), it returns that point. The results from all independent branches are merely concatenated to form the final list of verified inside points.

Flattening Target: Instead of assigning one thread to a point (which causes massive branch divergence if some points fall into highly detailed geographic edges), flattening packs all surviving (Point, Sub-Polygon) pairs into a single flat vector. It filters out dead branches globally and uses a segment descriptor to bound local edge checks.

function RayCastLocate(Points, Polygons, BoundingBox):
    // Base Case 1: No points left to locate in this spatial zone
    if Length(Points) == 0:
        return []

    // Base Case 2: Only 1 simple polygon remains in this zone
    // Run a flat data-parallel ray-cast test to see which points are inside
    if Length(Polygons) == 1:
        TargetPoly = Polygons[0]
        HitsMask = ParallelMap(Points, pt -> RayCastSinglePoly(pt, TargetPoly))
        InsidePoints = ParallelPack(Points, HitsMask)
        return [ (pt, TargetPoly.ID) for pt in InsidePoints ]

    // Step 1: Split the Spatial Zone (The Divide Phase)
    // Divide the current bounding box cleanly into Left and Right sub-boxes
    (LeftBox, RightBox) = SplitBoundingBox(BoundingBox)

    // Step 2: Irregular Geometric Partitioning
    // Clip the polygons and filter the points into the Left and Right spatial zones.
    // Polygons crossing the split line are duplicated into both zones.
    // This creates highly asymmetric, irregular problem sizes.
    LeftPolys  = ParallelFilter(Polygons, poly -> IntersectsBox(poly, LeftBox))
    RightPolys = ParallelFilter(Polygons, poly -> IntersectsBox(poly, RightBox))

    LeftPointsMask  = ParallelMap(Points, pt -> IsInsideBox(pt, LeftBox))
    RightPointsMask = ParallelMap(Points, pt -> IsInsideBox(pt, RightBox))

    LeftPoints  = ParallelPack(Points, LeftPointsMask)
    RightPoints = ParallelPack(Points, RightPointsMask)

    // Step 3: Recursive Call
    // Solve both highly unbalanced spatial subproblems simultaneously.
    // In a flattened architecture, these run as a unified segmented vector step.
    LeftHits  = RayCastLocate(LeftPoints, LeftPolys, LeftBox)
    RightHits = RayCastLocate(RightPoints, RightPolys, RightBox)

    // Step 4: Pure Concatenation (The Conquer Phase)
    // Because spatial zones are mutually exclusive, points cannot belong to 
    // more than one polygon. The results are unconditionally appended together.
    return ParallelConcat(LeftHits, RightHits)

=================

## 8. Closest Pair of Points via Delaunay Triangulation Split

An alternative, highly irregular way to find the closest pair of points or evaluate local point clusters involves recursively dropping edges that fail a local empty-circle property.

The Irregular Split: The algorithm identifies a dynamic geometric divider (a Voronoi-based separating boundary). Points are split into Left and Right sets based on this erratic boundary. Unlike a straight median line, this boundary snakes unevenly through the point cloud, assigning a completely unpredictable number of points to each side.

The Pure Concatenation: The minimum distance values or localized pairs discovered inside each irregular geometric cluster are returned. Because the boundary guarantees no cross-over points can be closer than the local sets, the final step is a simple, unconditional parallel concatenation of the discovered pairs.

Flattening Target: The snaking boundary is evaluated across all points using a data-parallel geometric map. A parallel pack separates the points into their respective irregular segments based on a boolean mask, completely avoiding complex merge logic during the return.

function DelaunayClosestPair(Points):
    N = Length(Points)

    // Base Case: 3 or fewer points are solved instantly via brute force
    if N <= 3:
        return BruteForceClosestPair(Points)

    // Step 1: Compute an Irregular Geometric Voronoi/Delaunay Boundary
    // Calculate a separating path through the points based on localized density.
    // This is not a straight line; it bends around point clusters.
    BoundaryPath = ComputeGeometricBoundary(Points)

    // Step 2: Irregular Split (The Divide Phase)
    // Points are classified as either Left or Right of this snaking boundary.
    // Because the boundary adapts to geometry, LeftPoints and RightPoints 
    // will have wildly irregular and asymmetric sizes.
    LeftMask  = ParallelMap(Points, pt -> IsLeftOfBoundary(pt, BoundaryPath))
    RightMask = ParallelMap(Points, pt -> not IsLeftOfBoundary(pt, BoundaryPath))

    LeftPoints  = ParallelPack(Points, LeftMask)
    RightPoints = ParallelPack(Points, RightMask)

    // Step 3: Recursive Call
    // Recursively find the closest pairs in both irregular subsets simultaneously.
    // In a flattened compiler, these unbalanced branches are packed into a single 
    // 1D vector and processed in parallel.
    LeftResult  = DelaunayClosestPair(LeftPoints)
    RightResult = DelaunayClosestPair(RightPoints)

    // Step 4: Pure Concatenation (The Conquer Phase)
    // Because the Delaunay boundary structurally guarantees no cross-border 
    // points are closer than the local minimums, no merge-checking is needed.
    // The conquer step is a simple, unconditional parallel concatenation.
    AllDiscoveredPairs = ParallelConcat(LeftResult, RightResult)

    return AllDiscoveredPairs

## 9. Suffix Array Construction (Parallel Skew / DC3 Algorithm)

## 10. Run-Length Encoding (RLE) Compression via Divide-and-Conquer

## 11. Polygon Triangulation via Ear Clipping (Parallel Version)

## 12. Closest Pair of Points via Range-Tree Slicing

## 13-14 Quadtree, Octree Construction

Spatial partitioning algorithms group multi-dimensional points into bounding volumes based on local density.

The Irregular Divide & Conquer: A 2D space is split into 4 quadrants (or 3d space into 8 octants). The points are partitioned into these sub-boxes. Crucially, points are rarely distributed evenly: one quadrant might contain millions of points (dense cluster), while the other three are completely empty.

The Flattening Target: The recursion deepens only for the dense clusters, making the recursion tree highly unbalanced. Flattening collects all points across all active bounding boxes into a single flat vector. A segment descriptor tracks which points belong to which box. Multi-leaf allocation and point redistribution are handled using parallel prefix scans and packing masks across the entire vector in a single hardware step.

====================================
====================================
====================================

# Algorithms that are not initially, but can be made "Almost Tail Recursive" by algorithmic refinement

## 15. Graph Connected Components (Greiner's / Blelloch's Algorithm)

Finding connected components in an arbitrary, irregular graph often relies on a parallel divide-and-conquer approach using contraction.

The Irregular Divide & Conquer: Vertices randomly choose neighbors to hook onto, contracting the graph into a smaller set of super-vertices. This creates a highly irregular step where some super-vertices swallow massive sub-graphs (giant components), while others stay tiny or isolated.

The Flattening Target: The algorithm processes the active edges and vertices at each contraction level as a flattened sequence. Independent components form irregular segments. Pruning dead edges and relabeling vertices are executed simultaneously using segmented parallel data filters.

PSEUDOCODE (this is not almost-tail recursive):

function ConnectedComponents(Vertices, Edges):
    // Base Case: If there are no edges left, every vertex is its own component
    if Edges is empty:
        return [ (v, v) for v in Vertices ] // Maps each vertex to itself

    // Step 1: Random Choice (The "Coin Flip")
    // Assign a random boolean value (Head/Tail) to each vertex
    CoinFlips = AssignRandomCoins(Vertices)

    // Step 2: Identify Hooking Edges
    // Find directed edges from a "Tail" vertex to a "Head" vertex.
    // These edges are picked to contract the graph.
    HookingEdges = Filter(Edges, e -> CoinFlips[e.u] == TAIL and CoinFlips[e.v] == HEAD)

    // Step 3: Determine Super-Vertices (Representative Mapping)
    // Create a mapping where Hooked Tails point to their new Head parents.
    // Unhooked vertices simply point to themselves.
    ParentMap = CreateInitialMapping(Vertices)
    for edge(u, v) in HookingEdges:
        ParentMap[u] = v  // u is contracted into v

    // Step 4: Multi-way Contraction (The "Divide" phase)
    // Relabel all edges so they point to the new super-vertices.
    // This creates highly irregular, implicitly independent sub-problems.
    NewEdges = []
    for edge(u, v) in Edges:
        NewU = ParentMap[u]
        NewV = ParentMap[v]
        
        // Remove self-loops (edges that now start and end at the same super-vertex)
        if NewU != NewV:
            NewEdges.append(edge(NewU, NewV))

    // Collect the unique super-vertices remaining for the next recursive depth
    NewVertices = Unique(Values(ParentMap))

    // Step 5: Recursive Call
    // Solve the problem on the newly contracted, smaller graph.
    // In a flattened compiler, this recursive call happens over a single 
    // segmented vector containing all remaining active components.
    SubComponentMap = ConnectedComponents(NewVertices, NewEdges)

    // Step 6: Rollback / Propagation (The "Conquer" phase)
    // Update the original vertices with the final component labels 
    // resolved by the recursive step.
    FinalComponentMap = []
    for v in Vertices:
        SuperVertex = ParentMap[v]
        FinalLabel = SubComponentMap[SuperVertex]
        FinalComponentMap.append((v, FinalLabel))

    return FinalComponentMap

----------------------

Almost Tail Recursive Pseudocode:

Uses ParentMapToArray to do a blind concatenation; requires a Parallel Pointer Jumping stabilization as a post-processing step.


function ConnectedComponentsPureConcat(Vertices, Edges):
    // Base Case: If there are no edges left, every vertex is its own component
    if Length(Edges) == 0:
        return [ (v, v) for v in Vertices ] // Returns a flat array of (Vertex, ComponentLabel)

    // Step 1: Random Choice (The "Coin Flip" Partition)
    CoinFlips = AssignRandomCoins(Vertices)

    // Step 2: Identify Hooking Edges
    // Filter directed edges from a "Tail" vertex to a "Head" vertex.
    HookingEdges = ParallelFilter(Edges, e -> CoinFlips[e.u] == TAIL and CoinFlips[e.v] == HEAD)

    // Step 3: Determine Super-Vertices (Immediate Local Renaming)
    // Create an initial parent map on the way down. 
    // Hooked Tails point to their Head parents; unhooked vertices point to themselves.
    ParentMap = CreateInitialMapping(Vertices)
    parallel_for edge(u, v) in HookingEdges:
        ParentMap[u] = v

    // Step 4: Multi-way Contraction (The Divide Phase)
    // Relabel all edges so they point directly to the new super-vertices.
    // Self-loops (edges inside the same super-vertex) are filtered out globally.
    // This splits the graph into highly irregular, completely independent sub-graphs.
    MappedEdges = ParallelMap(Edges, e -> edge(ParentMap[e.u], ParentMap[e.v]))
    NewEdges    = ParallelFilter(MappedEdges, e -> e.u != e.v)

    // Collect the unique remaining active super-vertices for the next step
    NewVertices = ParallelUnique(Values(ParentMap))

    // Step 5: Recursive Call
    // Solve the problem on the newly contracted, smaller graph components.
    // In a flattened architecture, all active sub-graphs are evaluated in a single 
    // unified 1D vector pass on the next hardware cycle.
    SubComponentMap = ConnectedComponentsPureConcat(NewVertices, NewEdges)

    // Step 6: Pure Concatenation (The Conquer Phase)
    // Because the vertices were already structurally relabeled and mapped to their
    // super-parents on the way down, the resolved mappings from the recursive step 
    // do not need to be cross-referenced or updated on the way up. 
    // The lists are blindly appended together into the final flat results vector.
    return ParallelConcat(ParentMapToArray(ParentMap), SubComponentMap)
    -- ^ The last concatenation step can be made tail recursive by adding
    --     another base case: if Length(Vertices) == 0 then return edges
    --   With this, the first arg to concatenation is obtained by a rec call:
    --     ConnectedComponentsPureConcat([], ParentMapToArray(ParentMap))

===============================

## 16. Closest Pair of Points (Shamos-Hoey Algorithm)

This classic computational geometry algorithm finds the two closest points in a 2D plane in \(O(N \log N)\) time.

The Irregular Divide & Conquer: The point set is split by a vertical median line into a Left half and a Right half. The algorithm recursively finds the closest pair distance (δ) in both halves. In the "conquer" phase, it must check points near the median strip because the actual closest pair might straddle the line.

The Irregularity: The number of points that fall into the vertical median strip (± δ) is entirely dependent on the geometric distribution of the points. One recursive branch might have zero points in its strip, while another might have thousands of points tightly bunched up.

The Flattening Target: Instead of handling the median strip filtering sequentially for each subtree, the flattening transformation aggregates all points across all sub-allocations into a single vector. A flag array isolates the active strips, and a segmented filter/pack extracts the irregular subsets of points in the strip simultaneously to run the cross-boundary checks.

function ClosestPair(PointsSortedByX, PointsSortedByY):
    N = Length(PointsSortedByX)

    // Base Case: 3 or fewer points can be solved instantly via brute force
    if N <= 3:
        return BruteForceClosestPair(PointsSortedByX)

    // Step 1: Divide Point Sets (Balanced Splitting)
    MidIdx = N / 2
    MedianX = PointsSortedByX[MidIdx].X

    // Divide both X and Y sorted arrays into Left and Right halves
    LeftX  = PointsSortedByX[0 ... MidIdx-1]
    RightX = PointsSortedByX[MidIdx ... N-1]

    // Filter Y-sorted points using a parallel boolean mask
    LeftY  = ParallelFilter(PointsSortedByY, pt -> pt.X < MedianX)
    RightY = ParallelFilter(PointsSortedByY, pt -> pt.X >= MedianX)

    // Step 2: Recursive Calls (Run simultaneously)
    // Find the minimum distances (Delta) in both halves
    DeltaLeft  = ClosestPair(LeftX, LeftY)
    DeltaRight = ClosestPair(RightX, RightY)
    
    // Global Delta is the minimum of both halves
    Delta = Minimum(DeltaLeft, DeltaRight)

    // Step 3: Identify the Irregular Median Strip (The Conquer Phase)
    // Extract points whose X-coordinate is within Delta of the Median Line.
    // Because point density varies geometrically, the length of this strip 
    // is highly irregular across different subproblems.
    InStripMask = ParallelMap(PointsSortedByY, pt -> Abs(pt.X - MedianX) < Delta)
    StripY = ParallelPack(PointsSortedByY, InStripMask)

    // Step 4: Check Cross-Boundary Points
    // For each point in the strip, we only need to check it against the 
    // next 7 points in the Y-sorted StripY array (a geometric proof guarantee).
    StripDelta = Delta
    NumStripPoints = Length(StripY)

    parallel_for i from 0 to NumStripPoints - 1:
        // Check up to 7 subsequent neighbors in parallel
        MaxNeighbors = Minimum(i + 7, NumStripPoints - 1)
        for j from i + 1 to MaxNeighbors:
            Dist = Distance(StripY[i], StripY[j])
            if Dist < StripDelta:
                StripDelta = Dist // Local reduction/atomic min target

    return Minimum(Delta, StripDelta)

--------------

Almost Tail Recursive Pseudocode:

Almost tail recursive with "Well-Separated Pair Decomposition (WSPD) approach"; we need to generalize the "concat operator", i.e., should work with any associative operator, including `min`

function ClosestPairPureConcat(Points):
    N = Length(Points)
    if N <= 3: return BruteForceClosestPair(Points)

    // 1. Divide Phase: Instead of an arbitrary line, calculate a 
    // "Well-Separated" spatial boundary where the empty space 
    // between Cluster A and Cluster B is GUARANTEED to be larger 
    // than the internal diameters of Cluster A or Cluster B.
    (ClusterA, ClusterB, CrossBoundaryPairs) = WellSeparatedSplit(Points)

    // 2. Pre-Recursive Cross Check:
    // We check the cross-boundary pairs UP FRONT on the way down, 
    // because the spatial separation guarantee bounds the search instantly.
    CrossDelta = BruteForceClosestPair(CrossBoundaryPairs)

    // 3. Recursive Calls:
    // Solve the independent, highly irregular clusters simultaneously.
    DeltaA = ClosestPairPureConcat(ClusterA)
    DeltaB = ClosestPairPureConcat(ClusterB)

    // 4. Pure Concatenation (The Conquer Phase):
    // Because cross-border checks were handled before recursing, 
    // the final step is a completely blind parallel reduction/concatenation.
    return Minimum(CrossDelta, Minimum(DeltaA, DeltaB))
