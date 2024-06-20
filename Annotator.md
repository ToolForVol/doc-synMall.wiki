# 调用命令

进入Annotator/

```bash
# 注释单个类型
python main.py --genome hg38 --input user_input/input.txt --jobname other --annotation other
# 注释多个类型
python main.py --genome hg38 --input user_input/input.txt --jobname trainset --annotation allele cons silico
# 注释所有类型
python main.py --genome hg38 --input user_input/input.txt --jobname trainset --annotation all


# 展示注释菜单
python main.py --menu
```

- genome：输入文件的基因组版本
- input：输入文件
- output：输出文件名
- annotation：
	- all：代表注释所有数据集
	- allele：代表等位基因注释
	- silico：代表预测工具注释
	- cons：代表保守性分数注释
	- disease：代表疾病数据库注释
	- epigenetics：代表表观遗传学信息注释
	- denovo：代表新生突变注释
- menu：输出所有注释信息后退出

### 2.1 输入

- 具有 **#CHROM 、POS、 REF、 ALT** 列的制表符分隔文件即可。
- 注意染色体列没有 `chr` 前缀

### 2.2 输出

- 输出会基于jobname和时间戳生成一个文件夹，注释结果放在文件夹中