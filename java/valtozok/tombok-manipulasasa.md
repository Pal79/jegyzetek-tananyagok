## Tömbök manipulásása

> Példában láthatjuk a System osztály arraycopy osztálymetódusának használatát, amely egy tömb (meghatározott) elemeit egy másik tömbbe másolja. Figyelni kell arra, hogy csak létező tömbbe tudunk másolni és a céltömbnek megfelelő hosszúságúnak kell lennie.

```
public static void arraycopy(
	Object source, // Melyik tömbből másolunk
	int srcIndex,// Honnan (index) másolunk
	Object dest,// Melyik tömbbe másolunk
	int destIndex, // Hová (index) másolunk
	int length // Mennyi elemet másolunk
)
```

> Érdemes megismerni a java.util.Arrays osztályt is, hogy a tömbökkel műveleteket végezhessünk könnyedén.

| [java menü](../java.md) | [README](../../README.md) |
