# Project Suggestions

These projects are intentionally open-ended.  They are intended as an
opportunity for you to showcase your mastery of the learning goals:

* Parallel algorithmic reasoning.

* Parallel cost models.

* Judging the suitability of the language/tool for the problem at
  hand.

* Applied data-parallel programming.

This means that you are free to diverge from the project descriptions
below, or come up with your own ideas, as long as they provide a
context in which you can demonstrate the course contents.

You are *not* judged on whether e.g. Futhark or ISPC or whatever
language you choose happens to be a good fit or run particularly fast
for whatever problem you end up picking, but you *are* judged on how
you evaluate its suitability.

## Porting PBBS benchmarks

The [Problem Based Benchmark
Suite](https://cmuparlay.github.io/pbbsbench/) is a collection of
benchmark programs written in parallel C++. We are interested in
porting them to a high-level parallel language (e.g. Futhark). Some of
the benchmarks are relatively trivial; others are more difficult. It
might be a good idea for a project to combine a trivial benchmark with
a more complex one. The [list of benchmarks is
here](https://cmuparlay.github.io/pbbsbench/benchmarks/index.html).
The ones listed as *Basic Building Blocks* are all pretty
straightforward. Look at the others and pick whatever looks
interesting (but talk to us first - some, e.g. rayCast, involve no
interesting parallelism, and so are not a good DPP project).
Particularly interesting to Troels are the ones related to
computational geometry:

* [delaunayRefine](https://cmuparlay.github.io/pbbsbench/benchmarks/delaunayRefine.html)

<!-- 

## Batched Rank-k Search

For those that have not chosen this problem in the PMPH course, you are welcome to solve [the rank-k search problem](material/rank-search-k/Project-RankSearch-k.pdf).

-->

## Automatic differentiation of Minpack-2

[Minpack-2](material/group-project/Mpack-2/Minpack-2.pdf) is a collection
of problems that require computation of derivatives. The
implementation language is Fortran, and each problem implementation
has options for computing the primal (original program), or/and the
associated Jacobian (or even Hessian).

This task refers to porting one (or several) of the Minpack-2
benchmarks to Futhark: you need to translate only "the primal" (i.e.,
the original function that requires differentiation), and then you may
use Futhark's support for automatic differentiation to compute the
dense Jacobian/Hessians.

Many of the Minpack-2 primals result in sparse Jacobians or Hessians
(i.e., the second-order derivative); hence the last step is to
visualize/characterize the sparsity of the differentiated code. [Here
is a paper that shows the sparsity of a several applications from
Minpack-2](material/group-project/Mpack-2/Efficient_Computation_of_Gradients_and_Jacobians_b.pdf)

A "project outside the scope" with the same goal, but which did not
reach the visualization goal is available
[here](https://futhark-lang.org/student-projects/peter-msc-project.pdf);
perhaps you will find it useful at least for the Minpack-2 related
information (inside).

[Here is a link to the MinPack-2 benchmark.](https://ftp.mcs.anl.gov/pub/MINPACK-2/) 

Bonus: if time permits, you may try to optimize the computation, e.g.,
by packing in a safe way several unit vectors into a denser
representation that contains several one entries.

## Flattening the irregular parallelism of an "almost-tail recursive" algorithm

As the title says, this project theme refers to focusing on flattening irregular parallelism of an "almost-tail recursive" algorithm, i.e., in which the divide-and-conquer recursive call can only be followed by applying an associative operator (such as concatenation) to the partial results obtained from it. Our interaction with the AI has revealed a number of such algorithms, see [these quickly assembled notes](material/group-project/flattening/possible-divconq-applications.md). You are welcome to pick one from the list, or find your own favorite one (but not QuickSort or QuickHull). You are also welcome to use AI to derive the sequential pseudocode of the chosen algorithm (but not for flattening purposes).

You will then document and implement several versions of it:

1. One that is aimed at being closest to the high-level algorithm specification (nicest expression), e.g., a nested implementation in Haskel using lists of lists that highlights the "almost-tail-recursive" divide0-and-conquer structure. 

2. Others that are obtained by flattening irregular parallelism, and may benefit from "reason-as-a-human" optimizations.

Remember to:

- reason about the parallel complexity of each implementation, 

- cleanly explain how it was derived, 

- reason about constant-time optimizations and the tradeoff space and

- to demonstrate and discuss the performance of your implementations (outside of the Haskel one, which is very slow). If you can find an efficient parallel (or at least sequential) baseline, than you can compare with that. Otherwise, if no such baseline is usable without too much effort, maybe write a sequential C version in the most efficient way that you can. (You may also use AI in building an efficient baseline.)

## Halide (this project involves some CUDA)

Halide ([paper](https://dl.acm.org/doi/10.1145/2491956.2462176); [github](https://github.com/halide/Halide)) 
is a (famous) domain-specific language (DSL) for expressing and
efficiently executing image-processing pipelines, where the main
optimization is stencil fusion. Halide has popularized the idea
of separating the implementation into (1) a clean/simple 
(functional/data-flow) specification which is accessible to domain
experts and (2) an optimization recipe that is either specified by
the compiler expert or is inferred through extensive autotuning.

This project requires two main tasks: First, you will install and
evaluate several Halide optimization recipes on several benchmarks,
such as for example (1) the blur filter presented in the paper,
(2) overlapped tiling applied to fuse the same 2D stencil of 
radius 1, and (3) maybe overlapped tiling + sliding window within
tiles to fuse the same 3D stencil of radius 1.  
Second, you will try to write some specialized CUDA code that
matches Halide performance on some of these benchmarks.  
 
Your project should contain: 

- a summary of the Halide paper that presents (1) the optimizations space organized on three axes---amount of exploited parallelism, locality, redundant computation---and (2) several of the code transformations (optimization recipes) that navigate this space.

- a characterization of the chosen benchmarks, i.e., how does the tradeoff between redundant computation, parallelism and locality manifests for each of them?

- a systematic evaluation of performance that demonstrates the extent to which each specialization (implementation) utilizes the hardware and compares the performance across different optimization recipes of the same stencil program; this refers both to Halide programs and your CUDA implementation. You should probably use a normalized memory throughput (GB/sec) to measure performance (or the roofline model).

- a presentation of the CUDA code that implements each of the chosen examples/benchmarks, which includes the rationale of how this specialization was obtained and where does it fit in the optimization space.  It is fine for readability to use C-like pseudocode in which you annotate with comments which loops form the grid, which loops form the CUDA block of threads, which loops are sequential, which buffers are allocated in shared memory and which are in global memory (for GPU).

## Data-parallel graph colouring

One way to efficiently compute sparse Jacobians is to determine sets of
structurally orthogonal rows or columns. In lecture 9, we saw that this can be
done by distance-2 colouring of a bipartite graph. Unfortunately, the [most
efficient graph colouring algorithm we currently have In
Futhark](https://github.com/diku-dk/autodiff/blob/ec6663b28d0c962e826e992ddf067a5384b834c2/lib/github.com/diku-dk/autodiff/partial_d2_coloring.fut)
is entirely sequential. This project is about implementing a hopefully more
efficient parallel alternative. While the intended goal of this algorithm is in
the context of AD, this project itself does not involve any AD.

Neither Cosmin nor Troels are experts in graph colouring, so you will have to do
some research on your own. Here are some resources:

* [NVIDIA blog post about graph colouring on GPU.](https://developer.nvidia.com/blog/graph-coloring-more-parallelism-for-incomplete-lu-factorization/)

* [A paper about OpenMP implementations of graph colouring.](https://onlinelibrary.wiley.com/doi/abs/10.1002/1096-9128%28200010%2912%3A12%3C1131%3A%3AAID-CPE528%3E3.0.CO%3B2-2)

* [ColPack](https://cscapes.cs.purdue.edu/coloringpage/), a collection of graph
  colouring routines specifically intended for AD - likely a good source of
  problems, but the algorithms may not be suitable.

## Principled automatic differentiation

This project concerns taking existing Futhark implementations of AD problems,
such as [the ones from
GradBench](https://github.com/gradbench/gradbench/tree/main/tools/futhark),
which make use of hand-written `jvp`/`vjp` and manually constructed seed
vectors, and replace this ad-hoc code with some of the systematic machinery
discussed in lecture 9. This will likely involve augmenting or replacing some of
the machinery, as it has not been [used in
anger](https://en.wiktionary.org/wiki/in_anger#English) before. You should also
attempt to use vector AD, and explain when and why it does not result in
performance improvements.

## Monoidal aggregation of CSV files

Martin Elsman is currently working on [monoidal aggregation of JSON
objects](https://github.com/diku-dk/monoidal/blob/main/lib/github.com/diku-dk/monoidal/json_ex.fut)
in the [github.com/diku-dk/monoidal](https://github.com/diku-dk/monoidal)
library. There the main challenge is handling nested objects. This project is
about performing aggregation over CSV files. For example, we might want to take
the average of all values from column 3. Here the challenge is identifying which
column is number 3, as this cannot be determined until we know which column is
first, which is not known until we see a preceding linebreak or the beginning of
the input.

The project is not about handling every quirk of CSV. For example, it may be
fine to not support quoted fields. The project is about defining a small
combinator library for expressing CSV aggregation, and solving the ambiguity
problem for column offsets.

## Connected Components

Greiner [1] compared several data-parallel algorithms for finding
connected components in a graph, implemented in NESL: Shiloach-Vishkin,
Awerbuch-Shiloach, a randomised contraction algorithm, and a hybrid.
This project is about implementing these algorithms in Futhark and
replicating the study on a modern GPU, to see whether the conclusions
still hold.  It would be interesting to benchmark the implementations
on graphs with different structure, e.g. random graphs versus graphs
with large diameter.  You are also welcome to consider other
connectivity algorithms, such as the linear-work algorithm by Shun,
Dhulipala and Blelloch [2], if they can be implemented in Futhark;
figuring out whether they can is part of the project.

[1] John Greiner. 1994. A Comparison of Data-Parallel Algorithms for
Connected Components. In Proceedings of the 6th ACM Symposium on
Parallel Algorithms and Architectures (SPAA '94), 16–25.
https://www.cs.cmu.edu/afs/cs.cmu.edu/project/scandal/public/papers/concomp-spaa94.html

[2] Julian Shun, Laxman Dhulipala, and Guy Blelloch. 2014. A Simple
and Practical Linear-Work Parallel Algorithm for Connectivity. In
Proceedings of the 26th ACM Symposium on Parallelism in Algorithms and
Architectures (SPAA '14), 143–153.
https://doi.org/10.1145/2612669.2612692

## Parallel Tree Contraction Library

Parallel tree contraction [1] is a general technique for computing on
trees in parallel, by repeatedly removing leaves (RAKE) and shortening
chains (COMPRESS) until only the root is left.  Many tree problems can
be solved this way, as long as the partially applied operations can be
represented as data and composed.  Examples include evaluating
arithmetic expressions, computing the height of every vertex, finding
the maximum value among each vertex's ancestors, maximum independent
set on trees, and as a building block in graph algorithms such as
biconnectivity.

This project is about making a Futhark library for parallel tree
contraction, parameterised over such a class of functions, e.g.
something like:

```futhark
module type unary_class = {
  type v
  type f  -- data representation of v -> v
  val compose : f -> f -> f
  val apply : f -> v -> v
  ...
}
```

The library should be demonstrated on a few of these applications and
benchmarked.

[1] Margaret Reid-Miller, Gary L. Miller, and Francesmary
Modugno. List Ranking and Parallel Tree Contraction. In John Reif,
editor, Synthesis of Parallel Algorithms, pp. 115–194, Morgan
Kaufmann, 1993. https://www.cs.cmu.edu/~glmiller/Publications/Papers/ReMiMo93.pdf

## Data-Parallel Operations on Syntax Trees

Matching parentheses can be done in parallel by computing nesting
depths with a scan and then using previous smaller or equal element
to find each closing parenthesis's match (see [this blog
post](https://liljedue.dk/blog/parallel-parentheses-matching/)).
Similar techniques can be used to implement operations on abstract
syntax trees in parallel, working on a flat representation of the
tree, e.g. for a small language like:

```futhark
type vname = i64  -- name of a variable
type e = i64      -- index of a subexpression

type exp =
    #num i64
  | #var vname
  | #add e e
  | #mul e e
  | #let vname e e  -- let x = e1 in e2
```

where a program is an array `[n]exp`.  This project is about
implementing a few operations on such syntax trees in Futhark.
Examples are:

* Name resolution: matching each use of a variable with the nearest
  enclosing binder of the same name, e.g. using previous smaller
  element, detecting unbound variables, and possibly converting the
  program to de Bruijn indices.

* Pretty printing: producing the formatted program as a string, e.g.
  building on [this blog
  post](https://futhark-lang.org/blog/2026-06-18-data-parallel-pretty-printing.html).

* Type inference: if the language is extended with more types, e.g.
  booleans or functions, constraints can be generated for every node
  in parallel and solved using a parallel
  [union-find](https://github.com/diku-dk/containers/blob/main/lib/github.com/diku-dk/containers/set/unionfind.fut).
  Note that the time complexities stated in the union-find
  documentation may not be correct.

* An operation of your own choice, e.g. constant folding or evaluating
  the program.

You should evaluate the performance of your implementations against
simple sequential implementations.
