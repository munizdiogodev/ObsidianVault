só deixando um gancho de como filtro e seleciono depois:

```python
df1 = df.filter(

(col("gols_mandante")>2)
&
(col("gols_visitante")<1)

)

df1.select("time_mandante","gols_mandante","time_visitante","gols_visitante").display()
```