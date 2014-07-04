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
		DisambiguationMethod disMethod = DisambiguationMethod.MIRROR;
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

		//this has a problem , it should be 1.0
		String text1 = "windmill";	
		String text2 = "windmill.n.1";
		
		//0: text pair, 1:pos-tagged lemmas pair, 2: sense pair
		LexicalItemType srcTextType = LexicalItemType.SURFACE;	
		LexicalItemType trgTextType = LexicalItemType.WORD_SENSE;

		//if disambiguation by pair-specific alignment is intended
		DisambiguationMethod disMethod = DisambiguationMethod.MIRROR;		
		//measure for comparing resulting vectors
		SimilarityMeasure measure = SimilarityMeasure.WEIGHTED_OVERLAP;	
		
		double score = pipeLine.getFastSimilarity(
				text1, text2,
				disMethod, 
				measure,
				srcTextType, trgTextType); 
		
		System.out.println(score);
		
	}

```