
# 2024-06-21

更新了ClinVar数据库，之前是基于染色体-位置-参考碱基-替换碱基匹配的，但是它有一个字段MC描述该突变的功能后果，之前匹配synMall是632828条记录，功能后果非空的有632103条，功能后果为同义突变的有610717条。
使用

```python
import pandas as pd
df = pd.read_csv('ClinVar.txt', sep='\t')
f = df[df['MC'].notna()]
f = f[df['MC'].str.contains('synonymous_variant')]
f.to_csv('ClinVar.txt', sep='\t', index=False)
```

过滤。