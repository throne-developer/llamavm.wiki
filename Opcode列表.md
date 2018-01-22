功能描述说明
----
|-|说明|
|-|-|
|push(obj)|压入对象到运行栈|
|pop(n)|弹出n个对象，默认弹出1个|
|Global|全局对象列表|
|Const|常量列表|
|arg|参数值，argN表示第N个参数值|
|top|栈顶元素|
|stack|运行栈|
|backN|从栈顶开始第N个元素，栈顶为back1，等同于top|
|pc|当前执行指令位置|
|firstResult|第一个返回值的栈位置|
|base|函数调用基址|

Opcode列表
--------

|序号|opcode|参数|功能|
|-|-|-|-|
|1|OP_PUSH_NIL|nil数量|push(```arg```个nil)|
|2|OP_POP|弹出数量|pop(```arg```)|
|3|OP_SET_GLOBAL|常量索引|Global[```Const[arg]```]=top;  pop|
|4|OP_GET_GLOBAL|常量索引|push(Global[```Const[arg]```])|
|5|OP_PUSH_CONSTANT|常量索引|push(```Const[arg]```)|
|6|OP_PUSH_LOCAL|局部变量索引|push(stack[```base+arg```])|
|7|OP_SET_LOCAL|局部变量索引|stack[```base+arg```]=top; pop|
|8|OP_NOT||top = !top|
|9|OP_MINUS||top = -top|
|10|OP_EQ||back2=```compare```(back1,back2); pop|
|11|OP_NE||同上|
|12|OP_GT||同上|
|13|OP_LT||同上|
|14|OP_GE||同上|
|15|OP_LE||同上|
|16|OP_CONCAT||back2=```concat```(back1,back2); pop|
|17|OP_ADD||back2=```calc```(back1,back2); pop|
|18|OP_SUB||同上|
|19|OP_MUL||同上|
|20|OP_DIV||同上|
|21|OP_ON_TRUE_JMP|跳转偏移|if (top) { ```pc+=arg```} else { pop }|
|22|OP_ON_FALSE_JMP|跳转偏移|if (```!```top) { ```pc+=arg```} else { pop }|
|23|OP_IF_FALSE_JMP|跳转偏移|if (```!```top) { ```pc+=arg```};  pop|
|24|OP_JMP|跳转偏移|pc+=```arg```|
|25|OP_CALL|返回值数---参数个数|call(```arg1, arg2```)|
|26|OP_RETURN|函数体活跃的局部变量总数|firstResult=```base+arg```; ```停止执行当前proto```|
|27|OP_TAILCALL|函数体活跃的局部变量总数---参数个数|call(```arg2, MULTI_RETURN```); firstResult=```base+arg1```; ```停止执行当前proto```|
|28|OP_SET_ARRAY|字段数量|table=stack[```top-arg```]; setTable(```value1, value2, ...```)|
|29|OP_SET_HASH|字段数量|table=stack[```top-2*arg```]; setTable(```key1, value1, key2, value2, ...```);|
|30|OP_NEW_TABLE|数组长度---哈希长度|push(```new_table```(```arg1, arg2```))|
|31|OP_SET_TABLE|table-key和value间隔的堆栈数|value=```back1```; key=```back(2+arg)```; table=```back(3+arg)```; table.set(key, value); pop(```1```);|
|32|OP_SET_TABLE_AND_POP||value=```back1```; key=```back2```; table=```back3```; table.set(key, value); pop(```3```); |
|33|OP_TABLE_DOT_GET|常量索引|push(```Const[arg]```); ```然后同下```|
|34|OP_TABLE_INDEXED_GET||key=```back1```; table=```back2```; back2=```table.get(key)```; pop|
|35|OP_FOR_INIT|跳转偏移|step=```back1```; limit=```back2```; counter=```back3```; if (```counter 不满足 limit```) { pc+=```arg```; pop(```3```)} |
|36|OP_FOR_LOOP|跳转偏移|step=```back1```; limit=```back2```; counter=```back3```; counter```+=step```; if (```counter 满足 limit```) { pc+=```arg```;} else { pop(3); }|
|37|END_CODE||pop(```top-base```); firstResult=```base```; ```停止执行当前proto```|