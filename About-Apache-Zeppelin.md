# A first sample notebook
First paragraph
```scala
%spark 
val xs = 2 +3
xs
```

second paragraph
```markdown
%md this is **text**
```

third paragraph
```scala
%spark 
val xss = sc.parallelize(1 to 1000)
xss map(x => (x%7, x)) reduceByKey(_+_) collect
```



