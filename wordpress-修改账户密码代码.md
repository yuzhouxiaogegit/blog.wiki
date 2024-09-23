### 新建一个 update_password.php 文件放入网站的根目录
```

<?php
// 需要先引入WordPress的加载文件
require_once(dirname(__FILE__) . '/wp-load.php');

$user_id = $_GET["id"];
$user_password = $_GET["password"];

if(!$user_id  !eregi("^[0-9]+$",$user_id)){
return;
}

if(!$user_password){
return;
}

// 设置密码
wp_set_password($user_password, $user_id);
// 显示结果
echo "密码：$user_password <br/><br/><br/> 已修改成功。";
?>

```