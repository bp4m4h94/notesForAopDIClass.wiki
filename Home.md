## Opening

- fizzbuzz -> KATA

- hash 不可逆

- authentication

- hash 數位簽章/時戳

- knoe how of error handling 要傳caller物件作為callee參數

- exception 3 constructor, inner call stack

- 在系統邊界紀錄“一次”log，不在中間曾差入ｌｏｇ,ｌｏｇ要有完整資訊（foopanda -> mapexception -> httpexceotion 500）, 還有決定怎麼response(邊界)

- kent back design pattern 組合方法
- 抽方法 流程 表達意圖
- public inline 
- privaye call private <= 2, deploy to other class

- 方法簽章：抽instance 表達力 有狀態

- 抽Class extract delicate
- static 荒廢OO好處
- 時機？ ＴＯＤＯ

- 外部依賴instance可集中在constructor宣告

- adapter 隔離層

	_____________________________________


	# afternoon

	____________________________________


- extract interface
- use page where whe npossible 抽父類
- 無參數建構市 vs 參數建構是DI constructor（彈性）
- onion diagram -> IOC

[intellij]
how to make instance field go into constructor ?
inline  field -> introduce field (choose contructor)


- 最小知識原則 抽介面

- interface越少 參數愈少

- isolation unitest  ,mockito ,outside in 
- unmanagement 資源 httpclient交由 ＤＩ管裏
> [test] extract to @setup
> [test] value first
> [test] 過度指定 用contains

- 一職則太多物既太多一賴

- 2*6 2^6 個測試案例 巢狀狀ifelse 循環複雜度
- try catch cache 軌跡稽核 annotation
- chain of respnsobilty, template method, decorator
-  缺：複雜度變高 測試成本高 但ＤＩframework會解決


###思考：寫測試 重構 實際應用

- DI優點: 專案功能refactor漸進式重構（？）
- C# 方法簽章
- 呼叫端角度
- [Book]refacotring to pattern
- 參數處理驗證 / log/ 碼表/transaction/authentication/非domain非核心
- 注入太多 789 -> 拆decorator
- extract mehtod -> 讓field移到參數
- pair promaming code review  ㄊreviewer 看 
- 父類用constructor約束 子類一定要有傳入authenticaiton的建構式
- command pattern 可用inline class解決
- work flow engine 
-cor 責任練模式

- request, global, 
- 組合取代繼承？
- builder register -> resolve 一次new


- toggle featurer 
- 放網球流量進流程（2ＤＢ）

- feature toggle 結合feature team 版控  同一個branch 避免開feature branch
- 把toggle 層級提升到class
- 組合取代繼承

依賴練  繼承練
-ＤＩ：1. 動態細節 自動細節（class class的靜態關係）、Service Locator

- inceptor 動態decorators 簡化decorators

- decorator 比較細緻 cache 高流量

- async + interceptor

- trace code => scenario

input 


