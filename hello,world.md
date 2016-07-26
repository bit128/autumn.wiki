我们假设你了解MVC模式，/app/controllers/目录是放置Autumn控制器的地方。我们创建一个HelloController.php的文件，代码如下：

`namespace app\controllers;`<br>
`use core\Controller;`<br>

`class HelloController extends Controller`<br>
`{`<br>
	`public function actionSay()`<br>
	`{`<br>
		`echo 'hello,world';`<br>
	`}`<br>
`}`<br>

我们构建了一个叫做Hello的控制器，并且写了一个say的action，这样我们就能在浏览器上访问：localhost/index.php/hello/say。不出意外的话，页面会输出：hello,world!

用户的控制器都需要继承core\Controller这个控制器基础类。core/Controller基础类负责执行action、提供参数解析等工作。

一般在index.php入口文件名后面，第一个参数就是控制器名称，第二个参数就是action方法名称。后面的参数需要成对出现，并且会被Autumn解析成为$_GET请求参数。我们通过一个例子来看看：

`namespace app\controllers;`<br>
`use core\Controller;`<br>

`class HelloController extends Controller`<br>
`{`<br>
	`public function actionSay()`<br>
	`{`<br>
		`$name = \core\Request::inst()->getQuery('name');`<br>
		`echo 'hello: ' . $name;`<br>
	`}`<br>
`}`<br>

通过访问：localhost/index.php/hello/say/user/bobo这个url后，页面会输出：hongbo。这个就解释了上面所提到的url参数的问题。Autumn默认的url路由是这样的：域名/index.php/控制器名/方法名/参数1/值1/参数2/值2。需要注意的是参数键值要成对出现。对应的，获取post请求参数使用getPost()，获取全部参数使用getParam()。