## Írjuk fel a SELECT általános alakját!

```
SELECT mezőnév, function(), function(), ...
	FROM tabla1
		INNER JOIN tabla2
		...
		ON tabla1.mezo1 = tabla2.mezo2
		...
	WHERE feltétel
	[AND criteria for row selection]
	[OR criteria for row selection]

GROUP BY mezőnév
	HAVING feltétel a csoportosításra
	
	ORDER BY mezőnév
```

| [Alapok Menü](adatbaziskezeles-alapok.md) | [Sql Menü](../sql.md) |
