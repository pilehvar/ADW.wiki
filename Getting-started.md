#### If you have not yet set up the resources, please go to the [setting up the resources](https://github.com/pilehvar/ADW/wiki/Setting-up-the-resources) page and follow the instructions.
---

Create a new instance of the ADW class:

```java
		ADW pipeLine = new ADW();
```

Assume the following two lexical items:

```java
		String text1 = "a mill that is powered by the wind";
		String text2 = "windmill.n.1";
```

where text1 is a lexical item of surface type:

```java
		LexicalItemType srcTextType = LexicalItemType.SURFACE;
```

and text2 is a word sense

```java
		LexicalItemType trgTextType = LexicalItemType.WORD_SENSE;
```

and that we would like the textual items (in text1) to be disambiguated by the alignment-based disambiguation:

```java
		DisambiguationMethod disMethod = DisambiguationMethod.ALIGNMENT_BASED;
```

and use the Weighted Overlap measure for comparing semantic signatures:

```java
		SimilarityMeasure measure = SimilarityMeasure.WEIGHTED_OVERLAP;
```

Calculate the similarity of the two lexical items:
```java
		double score = pipeLine.getFastSimilarity(
				text1, text2,
				disMethod, 
				measure,
				srcTextType, trgTextType);

		
		System.out.println(score);

```

So, all in one piece:

```java
	public static void main(String args[])
	{
		ADW pipeLine = new ADW();

		//the two lexical items to be compared
		String text1 = "a mill that is powered by the wind";	
		String text2 = "windmill.n.1";
		
		//types of the two lexical items
		LexicalItemType srcTextType = LexicalItemType.SURFACE;	
		LexicalItemType trgTextType = LexicalItemType.WORD_SENSE;

		//if lexical items has to be disambiguated
		DisambiguationMethod disMethod = DisambiguationMethod.ALIGNMENT_BASED;		
		//measure for comparing semantic signatures
		SimilarityMeasure measure = SimilarityMeasure.WEIGHTED_OVERLAP;	
		
		double score = pipeLine.getFastSimilarity(
				text1, text2,
				disMethod, 
				measure,
				srcTextType, trgTextType); 
		
		System.out.println(score);
		
	}

```