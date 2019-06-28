## Dealing with duplicate classes found by the maven enforcer

This example will describe how to use eclipse.

1) Import [this maven project](https://github.com/fiji/learnathon-2019/tree/master/dependency_clash) into eclipse
2) Navigate to the folder containing the "pom.xml" file, and run `mvn`
3) Observe that you get the error below "No Duplicate Classes Allowed"
4) Open the pom.xml in eclipse
5) Open the "Dependency Hierarchy" tab.

#### Duplicate classes error
```
No Duplicate Classes Allowed!
- For duplicate transitive dependencies, add dependency exclusions.
- For duplications between direct dependencies, resolve or add
  ignored classes to this rule's configuration.

  Found in:
    regexp:regexp:jar:1.3:runtime
    xalan:xalan:jar:2.7.1:runtime
  Duplicate classes:
    org/apache/regexp/ReaderCharacterIterator.class
    org/apache/regexp/REDebugCompiler.class
    org/apache/regexp/REDemo.class
    org/apache/regexp/RETest.class
    org/apache/regexp/REUtil.class
    org/apache/regexp/RESyntaxException.class
    org/apache/regexp/REDemo$1.class
    org/apache/regexp/RECompiler$RERange.class
    org/apache/regexp/StreamCharacterIterator.class
    org/apache/regexp/RECompiler.class
    org/apache/regexp/StringCharacterIterator.class
    org/apache/regexp/CharacterIterator.class
    org/apache/regexp/recompile.class
    org/apache/regexp/CharacterArrayCharacterIterator.class
    org/apache/regexp/REProgram.class
    org/apache/regexp/RE.class

```