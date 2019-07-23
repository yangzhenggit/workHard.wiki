Welcome to the workHard wiki!
### 1,new的实现原理是什么？
       1. 创建一个空对象，构造函数中的this指向这个空对象
       2. 这个新对象被执行原型连接
       3. 执行构造函数方法，属性和方法被添加到this引用的对象中
       4. 如果构造函数中没有返回其他对象，那么返回this，既创建的这个新对象，否则，返回构造函数中返回的对象
### 1,this的指向
       1. 全局环境中的this
          浏览器环境：无论是否在严格模式下，在全局执行环境中（在任何函数体外部），this都指向全局对象window
          node环境：无论是否在严格模式下，在全局执行环境中（在任何函数体外部），this都是空对象{}
       2. 是否new绑定
          如果是new绑定，冰洁构造函数中没有返回function或者是object，那么this指向这个新对象
         function Super(age) {
	     this.age = age;
         }
         var instance = new Super('26')
         console.log(instance.age) --26