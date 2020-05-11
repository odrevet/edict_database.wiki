# expression.db

* Display Japanese reading and translations where the japanese reading contains "テスト"

```sql 
SELECT kanji, reading, glosses, pos, lang
FROM expression e 
JOIN sense s ON e.id = s.id_expression 
WHERE reading LIKE "%テスト%";
```

* List available languages

```sql
SELECT DISTINCT lang FROM sense;
```

* Count japanese expressions

```sql
SELECT COUNT(id) FROM expression;
```

* Count Japanese expressions with French translation

```sql
SELECT COUNT (DISTINCT id_expression) FROM sense WHERE lang="fre";
```

* Count Japanese expression untranslated in French.

```sql
SELECT (
           (SELECT COUNT(id) FROM expression) -
           (SELECT COUNT (DISTINCT id_expression) FROM sense WHERE lang="fre")
       );
```

# kanji.db

* Radicals, on and kun readings and english meanings for a given kanji

```sql 
SELECT kanji.*, 
GROUP_CONCAT(DISTINCT kanji_radical.id_radical) as radicals, 
GROUP_CONCAT(DISTINCT on_yomi.reading) AS on_reading, 
GROUP_CONCAT(DISTINCT kun_yomi.reading) AS kun_reading, 
GROUP_CONCAT(DISTINCT meaning.meaning) AS meanings 
FROM kanji 
LEFT JOIN kanji_radical ON kanji.id = kanji_radical.id_kanji 
LEFT JOIN on_yomi ON kanji.id = on_yomi.id_kanji 
LEFT JOIN kun_yomi ON kun_yomi.id_kanji = kanji.id 
LEFT JOIN meaning ON meaning.id_kanji = kanji.id 
WHERE kanji.id="多" AND meaning.lang="eng";
```

* List all radicals 

radical is a view of the kanji table, so we can have as many info on radicals as kanji. 

For example, we can order by stroke

```sql 
SELECT * FROM radical ORDER BY stroke;
```
* Get radical from kanji 

For example, get radicals for the 思 kanji 

```sql
SELECT radical.* 
FROM radical 
JOIN kanji_radical ON kanji_radical.id_radical = radical.id 
WHERE kanji_radical.id_kanji="思";
```

* Get Kanji from radicals

For example, get all Kanji where radicals are 二 and 女

For more radicals, intersect with as many wished radicals. 

```sql
SELECT id 
FROM kanji 
WHERE id IN(SELECT id_kanji FROM kanji_radical WHERE id_radical = "二" INTERSECT 
            SELECT id_kanji FROM kanji_radical WHERE id_radical = "女"
);
```
