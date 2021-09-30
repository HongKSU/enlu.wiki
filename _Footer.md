* Do companies do better or worse __after the import--induced layoffs__?
 - H_0: Improve as they take an action (eliminate the inefficiency).
 - H_1: Decline because layoffs are just beginning of the downfall.

* Event study: t-3/t+3 years around impact year (impact year).

  - make 7 dummies
  - Suppose event year is __2004__

|    | Year  |     2000 |2001 |2002 |2003 |2004 |2005 |2006 |2007 |2008 |
|---:|-------|---------:|----:|----:|----:|----:|----:|----:|----:|----:|
| -3 |t1     | 0        | 1   |  0  |  0  |   0 |   0 |   0 |   0 |   0 |
| -2 |t2     |  0       | 0   |  1  |  0  |   0 |   0 |   0 |   0 |   0 |
|-1  |t3     | 0        | 0   |  0  |  1 |   0 |   0 |   0 |   0 |   0 |
|0   |t4     | 0        | 0   |  0  |  0  |   1 |   0 |   0 |   0 |   0 |
|1   |t5     | 0        | 0   |  0  |  0  |   0 |   1 |   0 |   0 |   0 | 
|2   |t6     | 0        | 0   |  0  |  0  |   0 |   0 |   1 |   0 |   0 | 
|3   |t7     | 0        | 0   |  0  |  0  |   0 |   0 |   0 |   1 |   0 |


```stata
foreach n in 1/7{
 t`n'=1 if year ==eventyear -n+4 
```

TO do
1. Taa file ---clean company name
2. make sure only 1 obs for each company and save 
3. compustat->clearn company neame
4.    - make sure 1 obs for each company-year
5. Inflation adjustment
6. Save , merge

- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> supported
- [x] list syntax required (any unordered or ordered list supported)
- [x] this is a complete item
- [ ] this is an incomplete item