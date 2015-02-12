视图其实也就是我们输出的内容。或者是控制我们输出内容的方法。

配置文件里需要配置保存视频的目录，以及扩展名：
``` php
$config['view']['dir'] = APP_PATH . '/view';
$config['view']['ext'] = '.phtml';
```

那么，框架默认寻找当前控制器方法需要的视图文件即是： `$config['view']['dir'] . '/controller/action' . $config['view']['ext'];

在默认的视图文件中，你没办法使用类似于 smarty 之类的模板引擎，只能直接书写PHP。例如：

**Controller**
``` php
$this->setVar('user', array('name' => 'Eachcan'));
```

**View**
``` php
<?php echo '<h1>' . $user['name'] . '</h1>'; ?>
```

**浏览器结果**
``` html
<h1>Eachcan</h1>
```

没有技巧可言。

## 我想加入一个模板引擎怎么办？

跟我来！

* 实现一个自己的 Render，比如： SmartyRender

``` php
class SmartyRender extends Renderer {
	public function render($_____________________view, $data) {
		$smarty = new Smarty();
		$smarty->template_dir = AtomCode::$config['view']['dir'];
		$smarty->compile_dir  = AtomCode::$config['view']['cache_dir']; // 别忘记加一项目哦
		foreach ($data as $k => $v) {
			$smarty->assign($k, $v);
		}

		$smarty->display($_____________________view . AtomCode::$config['view']['ext']);
	}
}
```

保存到注册过的自动加载目录里，命名为： SmartyRender.php

* 在控制器中指定

1 可以实现一个基类，初始化的时候指定
2 可以写一个构造函数，在里面指定
3 可以在用的时候指定
4 你把框架源代码里的自动判断的 html 渲染改为 smarty 即可

``` php
$this->setRender('smarty');
```

* 好了