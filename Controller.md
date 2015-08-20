### 使用模型
``` php
$user_model = new UserModel();
```

### 给视图传值

``` php
$this->setVar('x', 1);

$list = array("user" => array("name" => "eachcan", "age" => 123);
$this->setVars($list);
```

### 获取上一步传的值
``` php
$this->getVar('x');
```

### 强制使用命令行
``` php
$this->requireCli();
```

### 强制使用网页访问
``` php
$this->requireUrl();
```

### 指定使用视图文件
默认情况下，访问 `user/login` 会自动加载 `app/view/user/login.phtml`， 但你可以指定另一个位置。
``` php
$this->setView('user/login2');
```

### 从控制器输出，禁止 Render
``` php
$this->disableRender();
```

### 使用指定 Render
``` php
$this->setRender('html');
```

### 获取用户输入
``` php
// 没有帮你做任何处理，直接用就行了
$id = $_GET['id'];
```

### 使用 Session
和正常的PHP程序没有区别
``` php
session_start();
if (!$_GET['user_id'] || $_GET['user_id'] != $_SESSION['user_id']) {
    $this->setVar('is_login', false);
}
```