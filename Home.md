#                                           浏览器的history对象
* ## history对象是什么？
#### 是一个记录了当前页签的浏览历史的对象（length，state，scrollRestoration） --> 理解为history有一个记录文档存放了这个页签中的浏览记录
1. **length**:可以获取你在这个页签中访问的不同url的数量
2. **state**：由自己定义的描述当亲页面状态的对象，可以通过pushState和replaceState方法的第一个参数设置
3. **scrollRestoration**： ？
> * 如果访问了同样的url那么他们会是统一history对象吗？-->  history是属于某个浏览器页签的属性，而不是某个url的，因此一定不是同一个后history
* 如果刷新页面会向页签的记录文档中添加url吗(访问了相同的url)？  --> 不会，但是如果你使用pushState不同的push相同的url，history是烩记录的
* 

* ## history方法的使用
#### 情景一：你希望给你的某一个按钮添加点击事件，一旦点击跳回到上一个页面（模仿点击浏览器上回退或者前进按钮的事件）
```
<input
          type="button"
          value="后退"
          onClick={()=>{
            history.back()   //history.go(-1)
          }}
        />

        <input
          type="button"
          value="刷新页面"
          onClick={()=>{
            history.go(0)  
          }}
        />

         <input
          type="button"
          value="前进"
          onClick={()=>{
            history.forward()  //history.go(1)
          }}
        />
```

#### 情景二：我希望我当前的url能改变帮我存一个id，但是仅仅url改变页面内容不变，并且也不要刷新
---->   **使用history.pushState方法(reason)**   
1. 这个方法只修改url，内容仍然是原来页面的内容，也不会执行刷新 -->  页面什么都不变只是改了url
2. 这个方法一调用，url立刻改变 ---> 不需要类似于redirect这种跳转方法
3. 虽然页面内容没变，但是回向当前页签的history记录表中添加这个新的url  --->  hostory记录表中：[oldUrl,newUrl]，方法一执行history.length + 1
4. 这个方法不会检测新的url有没有资源  --->  如同认为新的和旧的url都用的统一资源




