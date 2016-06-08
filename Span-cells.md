This tutorial explains how to merge cells in a table itself (not in a header).

We'll take [quick start](https://github.com/Qualtagh/JBroTable/wiki/Quick-start) source as the starting point and change its data:

```java
data.setValue( 0, "FIRST_NAME", "John" );
data.setValue( 0, "LAST_NAME", "Doe" );
data.setValue( 1, "FIRST_NAME", "Jane" );
data.setValue( 1, "LAST_NAME", "Doe" );
data.setValue( 2, "FIRST_NAME", "Anony" );
data.setValue( 2, "LAST_NAME", "Mouse" );
data.setValue( 3, "FIRST_NAME", "William" );
data.setValue( 3, "LAST_NAME", "Perry" );
data.setValue( 4, "FIRST_NAME", "Morgan" );
data.setValue( 4, "LAST_NAME", "McQueen" );
data.setValue( 5, "FIRST_NAME", "Katie" );
data.setValue( 5, "LAST_NAME", "McQueen" );
data.setValue( 6, "FIRST_NAME", "Albert" );
data.setValue( 6, "LAST_NAME", "Newmann" );
data.setValue( 7, "FIRST_NAME", "John" );
data.setValue( 7, "LAST_NAME", "Goode" );
data.setValue( 8, "FIRST_NAME", "Vanessa" );
data.setValue( 8, "LAST_NAME", "Key" );
data.setValue( 9, "FIRST_NAME", "Robert" );
data.setValue( 9, "LAST_NAME", "Peterson" );
```

We would also need a row sorter (it's a standard Swing row sorter):

```java
table.setAutoCreateRowSorter( true );
```

A picture we get:

![New model result](https://github.com/Qualtagh/JBroTable/raw/master/github/tutorials/span-cells0.png)

[JRubik](http://sourceforge.net/projects/rubik/) library (it's listed in the [[Alternatives]] section) lets to manually merge cells at the view level. Another approach was chosen for JBroTable: cells merging rules are set at the model level. And view determines at rendering stage if cells need to be merged according to these rules. These rules may seem weird and hard to customize at first glance but it's much easier to solve tasks like row sorting or columns rearrangement using this approach.

