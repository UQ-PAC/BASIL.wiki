
## [Overall Structure](Home.md#what-is-basil)

```d
digraph OverallStructure {

	/* Styles */
	node [shape=box];

	/* Relations */
	subgraph s1 {
		rank = "same";
		Source -> Binary;
		Binary -> ".relf" [xlabel = "readelf"];
		Binary -> ".adt" [label = "bap"];
	}

	".adt" -> IR;
	".relf" -> IR;
	
	subgraph cluster_basil {
		style = "dotted";
		color = "red";
		margin = "20";
		newrank = true; rank = "same";
		label = "BASIL";
		IR -> Analyses;
		Analyses:n -> Analyses:n;
		Analyses -> Boogie;
	}

	Boogie -> "SMT Solver";
}
```