### 功能：

基础的统计数据

### 算法样例：  

```
papa=pd.read_csv(input_r, sep='\t', index_col=False, names=range(8), dtype ={3: float}
print papa.columns
grouped=papa.groupby([2])
def ctr_stastics(group):
	mean_val = group[3].mean()
	sum_val = group[3].sum()
	length = len(group[3])
	return "^A".join([str(length), str(mean_val), str(sum_val)])
	
rst = grouped.apply(ctr_stastics)

s_v = rst.sort_values(axis=0, ascending=False)
dic_s = s_v.to_dict()
dic_s = sorted(dic_s.items(), key=lambda d: float(d[1].split("^A")[0]), reverse=True)
fout = open(out_file, "w")

for k, v in dic_s:
fout.write("^A".join([str(k), str(v)]) + "\n")
```