在Autumn项目根目录下可以找到index.php文件，源码如下：

`define('ROOT', dirname(__FILE__));`<br>
`require_once(ROOT . '/config/main.php');`<br>
`require_once(ROOT . '/core/Autumn.php');`<br>
`core\Autumn::app($config)->run();`<br>

Autumn是单一入口的框架，入口文件基本上不需要改动。源码很简单，主要定义了全局变量ROOT，以及定位配置文件和初始化框架工作。