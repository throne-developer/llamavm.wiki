

EBNF符号说明
--------

|符号|说明|
|-|-|
|->|推导|
|{ }|0个或多个|
|[ ]|0个或1个|
|\||满足其中1个|
|小写名|非终结符|
|大写名、常量|终结符|


Lua EBNF关系图
-----------

|chunk ->||语句块|
|-|-|-|
||{ statement [`;`] }|包含多条语句，语句间可以用```分号```分隔|
 

|statement ->||单条语句|
|-|-|-|
||var_or_func [ assignment ]|多变量赋值或调用函数|
||if_stat|if语句|
||while_stat|while语句|
||for_stat|for语句|
||local_stat|局部变量定义|
||func_stat|函数定义|
||return_stat|返回值|
||break_stat|break语句|
||continue_stat|continue语句|
||do_stat|do end语句|
     
|var_or_func ->||变量或调用函数|
|-|-|-|
||NAME { suffix }|名称加多个后缀|

|suffix ->||后缀|
|-|-|-|
||`(` func_call `)`|函数调用|
||`[` expr `]`|取table成员|
||`.` STRING|取table成员|

|assignment ->||变量赋值或调用函数|
|-|-|-|
||var_or_func  { `,` var_or_func  } `=` explist |多变量赋值|

|explist ->||表达式列表|
|-|-|-|
||expr { `,` expr }|多个表达式|
    
|expr ->||表达式|
|-|-|-|
||binop_expr { logicop binop_expr }|多个二元表达式和and/or运算符|

|logicop ->||逻辑操作符|
|-|-|-|
||AND|and|
||OR|or|

|binop_expr ->||二元表达式|
|-|-|-|
||unary_expr { binop unary_expr }|多个一元表达式和二元运算符|

|binop ->||二元运算符|
|-|-|-|
||`==`  `~=`  `>`  `<`  `>=`  `<=`|比较|
||`..`|字符串拼接|
||`+`  `-`|加减|
||`*`  `/`|乘除|

|unary_expr ->||一元表达式|
|-|-|-|
|| { unary_op } simple_exp|多个一元操作符|

|unary_op ->||一元操作符|
|-|-|-|
||NOT|取反|
||`-`|负号|
    
|simple_exp ->||简单表达式|
|-|-|-|
||NUMBER|数值|
||STRING|常量字符串|
||NIL|nil|
||var_or_func |变量或函数调用|
||`(` expr `)`|括号|
||table_construct|table构造|

|table_construct ->||table构造|
|-|-|-|
||`{` table_part [ `;` table_part ] `}`|数组和hash两部分|

|table_part ->||数组或hash部分|
|-|-|-|
||field_list \| hash_fields||

|field_list -> ||数组部分|
|-|-|-|
||expr { `,` expr }|表达式列表|

|hash_fields -> ||哈希部分|
|-|-|-|
|| hash_field { `,` hash_field } |哈希key-value|

|hash_field -> ||哈希key-value|
|-|-|-|
|| STRING `=` expr |字符串key|
|| `[` expr `]=` expr|索引key|

|func_call ->||函数调用|
|-|-|-|
|| `(` explist `)` ||

|explist ->||表达式列表（可为空）|
|-|-|-|
|| explist1 ||

|if_stat ->||if语句块|
|-|-|-|
|| cond THEN block { ELSEIF ifstat } [ ELSE block ] END||

|while_stat ->||while语句块|
|-|-|-|
|| WHILE cond DO block END ||

|for_stat ->||for语句块|
|-|-|-|
|| FOR NAME `=` expr `,` expr [ `,` expr ] DO block END ||

|cond ->||条件表达式|
|-|-|-|
|| expr ||

|block ->||语句块|
|-|-|-|
|| chunk ||

|local_stat ->||局部变量定义|
|-|-|-|
|| LOCAL namelist [ `=` explist1 ] |多变量赋值|

|namelist ->||变量列表|
|-|-|-|
|| STRING { `,` STRING } ||

|func_stat ->||函数定义|
|-|-|-|
|| FUNCTION [ NAME ] body ||

|body ->||函数体|
|-|-|-|
|| `(` parlist `)` chunk END |参数列表和函数体|

|parlist ->||参数列表|
|-|-|-|
|| { STRING [ `,` ] } ||

|return_stat ->||返回值|
|-|-|-|
|| RETURN explist ||

|break_stat ->||停止循环|
|-|-|-|
|| BREAK ||

|continue_stat ->||结束本次循环|
|-|-|-|
|| CONTINUE ||

|do_stat ->||块语句|
|-|-|-|
|| DO block END ||

示例1：
```lua
aaa, bbb = (-1 + 2) * 3, f(1, "aa")
```
解析步骤：

*chunk -> statement ->  var_or_func*
```lua
var_or_func -> aaa, bbb = (-1 + 2) * 3, f(1, "aa")
```

*var_or_func -> varlist [ `=` explist1]*
```lua
varlist -> aaa, bbb
explist1 -> = (-1 + 2) * 3, f(1, "aa")
```

*explist1 -> expr { `,` expr }*
```lua
expr -> (-1 + 2) * 3
expr -> f(1, "aa")
```

*-- expr 1
expr -> binop_expr { logicop binop_expr }*
```lua
binop_expr -> (-1 + 2) * 3
```

*binop_expr -> unary_expr { binop unary_expr }*
```lua
unary_expr -> (-1 + 2)
binop -> *
unary_expr -> 3
```

*unary_expr -> simple_exp*
```lua
simple_exp -> (-1 + 2)
simple_exp -> 3
```

*simple_exp -> NUMBER*
```lua
NUMBER -> 3
```

*simple_exp -> `(` expr `)`*
```lua
expr -> -1 + 2  -- 回到expr解析
```

*-- expr2
expr -> binop_expr { logicop binop_expr }*
```lua
binop_expr -> f(1, "aa")
```

*binop_expr -> unary_expr { binop unary_expr }*
```lua
unary_expr -> f(1, "aa")
```

*unary_expr -> simple_exp*
```lua
simple_exp -> f(1, "aa")
```

*simple_exp -> var_or_func* 
```lua
var_or_func -> f(1, "aa")
```

*var_or_func -> var func_call*
```lua
var -> f
func_call -> (1, "aa")
```

*var -> NAME*
```lua
NAME -> f
```

*func_call -> `(` explist `)`*
```lua
explist -> 1, "aa"
```

*explist -> explist1*
```lua
explist1 -> 1, "aa" -- 回到explist1解析
```


示例2：
```lua
function sum(n)
  local sumval = 0
  for i=1,n do
    sumval = sumval + i
  end
  return sumval
end
```

解析步骤：

*chunk -> statement -> func_stat*
```lua
func_stat -> function sum(n) ...
```

*func_stat -> FUNCTION [ NAME ] body*
```lua
FUNCTION -> function
NAME -> sum
body -> (n) ...
```

*body -> `(` parlist `)` chunk END*
```lua
parlist -> n
chunk -> local sumval = 0 ...
END -> end
```

*parlist -> { STRING [ `,` ] }*
```lua
STRING -> n
```

*chunk -> { statement [`;`] }*
```lua
statement -> local sumval = 0 ...
```

*statement -> local_stat
local_stat -> LOCAL namelist [ `=` explist1 ]*
```lua
LOCAL -> local
namelist -> sumval
explist1 -> 0  -- 参考explist1解析
```

*namelist -> STRING { `,` STRING }*
```lua
STRING -> sumval
```

*statement -> for_stat*
```lua
for_stat -> for i=1,n do ...
```

*for_stat -> FOR NAME `=` expr `,` expr [ `,` expr ] DO block END*
```lua
FOR -> for
NAME -> i
expr -> 1
expr -> n
DO -> do
block -> sumval = sumval + i ...
END -> end
```

*-- for语句块
block -> chunk
chunk -> { statement [`;`] }*
```lua
statement -> sumval = sumval + i ...
```

*statement -> var_or_func
var_or_func -> varlist [ `=` explist1]*
```lua
varlist -> sumval
explist1 -> sumval + i  -- 参考explist1
-- 结束for
```

*statement -> return_stat*
```lua
return_stat -> return sumval
```

*return_stat -> RETURN explist*
```lua
RETURN -> return 
explist -> sumval  -- 参考explist
```


    
