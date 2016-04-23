
# JavaScript DOM编程艺术（第2版）
### http://domscripting.com/   (作者开设的JS探讨网站)
Safari和Chrome采用同一个开源Web浏览器引擎_WebKit_，Firefox采用_Gecko_开源引擎。
###第二章
1. 字符串
   * 如果字符串包含"",就把整个字符串放入'';如果包含'',则把整个字符串放进""<br/>
    ```javascript
      var mood = "happy";
      var mood = 'happy';
    ```
   * 或者可以用\进行转义<br/>
   ```javascrpit
      var mood = "don't ask";
      var mood = 'don\'t ask;
      var height = "an 5'10\"tall";
   ```
2. 数值
   * JS 支持正、负浮点数<br/>
   ```javascript
      var num = -2.33333333;
   ```
3. 布尔值
   * 例：sleeping/not sleeping<br/>
   ```javascript
      var sleeping = true;
      //或者使用yes/no，0/1
   ```
4. 数组
   * 声明数组
    ```javascript
      var xx = Array("A","B","C",...);
      //或者
      var xx = ["A","B","C",...];
   ```
   * 声明未知数量的数组
   ```javascript
      var xx = Array();
      //填充数组
      xx[index] = element;
   ```
   * 字符串、数值、布尔值可以混写<br/>
   ```javascript
      var xx = Array("A",666，false);
   ```
5. 对象
   * 声明对象<br/>
   ```javascript
      var yy = Object();
      yy.name = "John";
      yy.year = 14;
      yy.att = false;
      //声明方法1
      var yy = {name:"John",year:14,att: false};
      //声明方法2
   ```
6. 逻辑操作符
   * &&且
   * ||或
   * ！非 //取反
7. 循环
   *  while  //与if相似 ，不满足条件无法执行
   ```javascript
      var count = 1;
      while (count < 10） {
         alert(count);
         count++;
      }
   ```
   * do..while  //至少执行一次
   ```javascript
       var count = 1;
       do {
         alert(count);
         count++;
       } while (count < 1);
   ```
   * for (**_循环读取数组，i从0开始_**)
   ```javascrpit
      var xx = Array("A","B","C",...);
      for (var i = 0 ; i < xx.length; count++){
           alert(xx[i]);
      }
   ```



    
    