[TOC]

# 1. Using R

### 1.1 帮助

* `?_foo_`
* `example("_foo_")`




### 1.2 Workspace

* `getwd()`			Get working directory
* `setwd()`
  * `ls()`			列出当前空间中的对象
  * `rm(_objectlist_)`删除object list



### 1.3 输入与输出

#### 1.3.1 输入

`source("_myscript.R_")`

#### 1.3.2 文本输出

`sink()`	仅向屏幕端返回结果，覆盖

`sink("_myoutput_", append=TRUE, split=TRUE)`

#### 1.3.3 图形输出

`pdf("_filename.pdf_")`

`jpeg("_filename.jpg_")`

`dev.off()`			关闭当前 graphics device

`graphics.off()`		关闭所有 graphics devices	[_(R Manual)_](http://stat.ethz.ch/R-manual/R-devel/library/grDevices/html/dev.html)



### 1.4 R包

`install.packages("ggplot2")`		安装R包

`library(_ggplot2_)`				载入R包



### 1.5 Batch Mode

`R CMD BATCH _options myinfile.R myoutfile.Rout_`		Linux或OSX系统下





# 2. 创建数据集

### 2.1 数据结构

只能包含一种数据类型

#### 2.1.1 向量 vector

​	一维数组		_c(1, 2, 3_)

#### 2.1.2 矩阵 matrix

​	二维数组

​	`matrix(1:20,nrow=5,ncol=4,byrow=FALSE,dimnames=list(c("R1", "R2"),c("C1", "C2")))`

​	默认 byrow=FALSE

#### 2.1.3 数组 array

​	维度可以大于2

​	`array(1:24, c(2, 3, 4), dimnames=list(dim1, dim2, dim3))`



可以混合不同模式的数据

#### 2.1.4 数据框 frame

​	`data.frame(col1, col2, col3, ..., row.names=col1)`

​	row.names选项指定case identifier (observation ID)

​	

​	选取特定变量，标识路经

* **$**			 `table$col1`


* **attach()**		添加数据框到R的搜索路径中（及时detach是良好的编程习惯）
  * **with()**	`with(table, {a <<- summary(xyz)})` 

    ​		赋值仅在函数括号内生效，所以需要使用特殊赋值符 <<-

#### 2.1.5 因子 factor

​	指categorical变量

```R
  status <- c("Poor", "Improved", "Excellent", "Poor")
  status <- factor(status, order=TRUE)

# 默认按字母升序关联，1=Excellent, 2=Improved, 3=Poor
```

```R
  status <- factor(status, order=TRUE, levels=c("Poor", "Improved", "Excellent"))

# 升序关联，1=Poor, 2=Improved, 3=Excellent
```

#### 2.1.6 列表 list

* 是一些 objects 和 components 的有序集合

  `mylist <- list(name1=object1, name2=object2, ...)`


* 可以用指代component的数字**或**名称来访问

  `mylist[[2]]` = `mylist[[name2]]`




### 2.2 数据输入 

#### 2.2.1 键盘输入

```R
mydata <- data.frame(age=numeric(0), gender=character(0), weight=numeric(0))
fix(mydata)
```

#### 2.2.2 文本文件导入

```r
grades <- read.table ("studentgrades.csv", header=TRUE, sep=",", row.names="STUDENTID")
```

#### 2.2.3 访问数据库

```R
library(RODBC)
myconn <- odbcConnect("mydsn", uid="Yihui", pwd="mypassword")
mytable1 <- sqlFetch(myconn, table1)
mytable2 <- sqlQuery(myconn, "select * from table2")
close(myconn)
```



# 3. 数据管理

### 3.1 创建新变量

```r
mydata <- data.frame(x1 = c(2, 2, 6, 4),
                     x2 = c(3, 4, 2, 8))

mydata <- transform(mydata,
                    sumx = x1 + x2,
                    meanx = (x1 + x2) / 2)
```

### 3.2 变量的重编码

```r
leadership <- within(leadership, {
  					 agecat <- NA
  					 agecat [age > 75]				<- "Elder"
  					 agecat [age >= 55 & age <= 75] <- "Middle Aged"
  					 agecat [age < 55]				<- "Young"
})
```

* _with( )_ 不允许修改 data frame.

### 3.3 缺省值

* **NA**		缺省值，Not Available (不可比较，无法使用比较运算符如 ＝＝)
  * **is.na()**	检测缺省值是否存在


  * **na.mv=TRUE**运算前移除缺省值
  * **na.omit(tablename)**移除含义缺省值的记录

* **NaN**	非数值，Not a Number (例如，被 0 除的结果)

* **Null**	表示未定义

### 3.4 日期值

* 读入日期：`as.Date(x, "input_format")`
* 输出日期：`format(x, format="output_format")`
* 默认的输入格式是 _yyyy-mm-dd_
* **Sys.Date()** 返回当天日期
* **date()** 返回当前日期和时间
* 时间起点为 1970.01.01


### 3.5 排序

* **order()**		返回应当如何排序


* **rank()**		返回每个元素在序列中的位置

[Understanding Order](http://stackoverflow.com/questions/2315601/understanding-the-order-function)

### 3.6 数据集合并

#### 3.6.1 Inner Join

```r
total <- merge(dataframeA, dataframeB, by=c("ID", "Country"))
```

#### 3.6.2 Append

```r
total <- rbind(dataframeA, dataframeB)
```

#### 3.6.3 Subset

* **筛选列**

```r
myvars <- c("q1", "q2", "q3")
newdata <- olddata[myvars]
```

```r
myvars <- paste("q", 1:3, sep="")
newdata <- olddata[myvars]
```

```r
newdata <- olddata[, c(1:3)]
```

```r
myvars <- names(olddata) %in% c("q2", "q3")
newdata <- olddata[!myvars]
```

```r
newdata <- olddata[c(-2, -3)]
```

```r
olddata$q2 <- olddata$q3 <- NULL
```

* **筛选行**

```r
newdata <- olddata[which(q3 == "M" & q4 > 30)]
```

* **表**

```r
newdata <- subset(olddata, gender=="M" | age > 30, select=gender:q4)
```















