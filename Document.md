
## 成员变量

| 成员变量 | 类型 | 说明 |
| ------ | ------ | ------ |
| username | str | 用户的学号 |
| password | str | 用户的校园门户密码 |
| name | str | 用户的姓名（在登录后自动获取） |
| type | str | 用户的类型（在登录后自动获取） |
| s | object | requests库的Session()对象，可在保留cookies的基础上自定义自己的方法 |

***

## 状态类方法

### User.\_\_init\_\_()

#### 概述

User对象初始化方法，在创建对象时自动调用，可传入用户名和密码（或稍后设置）。

#### 参数

| 参数名称 | 类型 | 是否必填 | 默认值 | 说明 |
| ------ | ------ | ------ | ------ | ------ |
| username | str | 否 | 无 | 用户的学号 |
| password | str | 否 | 无 | 用户的校园门户密码 |

#### 返回值

无

#### 示例

    u = dutsso.User(username="12345678", password="000000")

    或

    u = dutsso.User()

    u.username = "12345678"

    u.password = "000000"


### User.login()

#### 概述

用户登录的方法。请在使用其他方法前调用此方法，以取得登录状态。

#### 参数

| 参数名称 | 类型 | 是否必填 | 默认值 | 说明 |
| ------ | ------ | ------ | ------ | ------ |
| try_cookies | Bool | 否 | True | 是否尝试从cookies文件中恢复登录状态 |
| auto_save | Bool | 否 | True | 是否在登录成功后保存cookies信息到文件中，以方便下次登录 |
| show_info | Bool | 否 | True | 是否显示dutsso类内的print输出 |

#### 返回值

True代表登录成功，False代表登录失败。

#### 示例

    back = u.login(try_cookies=True, auto_save=True, show_info=True)


### User.isactive()

#### 概述

检测登录状态的方法。在获取信息前进行登录状态的判断可以避免因cookies过期导致程序出错。

#### 参数

无

#### 返回值

True代表处于SSO系统的登录状态，False代表登录状态失效。

#### 示例

    if u.isactive():
        # ...

### User.logout()

#### 概述

退出登录的方法，可清除当前cookies。

#### 参数

| 参数名称 | 类型 | 是否必填 | 默认值 | 说明 |
| ------ | ------ | ------ | ------ | ------ |
| clear_save | Bool | 否 | False | 是否清除保存cookies的文件 |
| path | str | 否 | ./ | cookies文件的路径 |

#### 返回值

无

#### 示例

    u.logout()

***

## 获取信息类方法

### User.get_all_info()

#### 概述

获取个人更多信息的方法。

#### 参数

无

#### 返回值

返回格式：字典

| 参数名称 | 类型 | 说明 |
| ------ | ------ | ------ |
| name | str | 姓名 |
| type | str | 账号类别 |
| depart | str | 学部（院） |
| sex | str | 性别 |
| home | str | 籍贯 |
| mobile | str | 手机号 |
| email | str | 邮箱 |

#### 示例

    info = u.get_all_info()
    name = info['name']
    # ...

### User.get_card()

#### 概述

获取校园卡信息的方法。

#### 参数

无

#### 返回值

返回格式：字典

| 参数名称 | 类型 | 说明 |
| ------ | ------ | ------ |
| money | str | 校园卡余额 |
| last_time | str | 最近一次交易日期 |

#### 示例

    card = u.get_card()
    money = card['money']
    # ...


### User.get_network()

#### 概述

获取校园网使用信息的方法。返回Json格式的校园网使用信息，包括余额和本月流量。

#### 参数

无

#### 返回值

返回类型：字典

| 参数名称 | 类型 | 说明 |
| ------ | ------ | ------ |
| fee | str | 校园网余额 |
| used | str | 本月已用流量（MB） |

#### 示例

    network = u.network()
    fee = network['fee']
    # ...

### User.get_email()

#### 概述

获取校园邮箱信息的方法。返回Json格式的校园邮箱信息，包括主账号地址和未读邮件数。

#### 参数

无

#### 返回值

返回格式：字典

| 参数名称 | 类型 | 说明 |
| ------ | ------ | ------ |
| email | str | 校园邮箱主账号 |
| unread | str | 未读邮箱数 |

#### 示例

    info = u.email()
    unread = info['unread']
    # ...

### User.get_score_yjs()

#### 概述

获取研究生成绩的方法。

#### 参数

无

#### 返回值

返回格式：字典数组

| 参数名称 | 类型 | 说明 |
| ------ | ------ | ------ |
| c_name | str | 课程名称 |
| c_value | str | 分数 |
| c_score | str | 学分 |
| compulsory | bool | 是否为必修课 |

#### 示例

    scores = u.get_score_yjs()
    for i in scores:
        print(i['c_name'] + " " + i['c_value'])

### User.get_library()

#### 概述

获取图书馆借书信息的方法。

#### 参数

无

#### 返回值

返回类型：字典

| 参数名称 | 类型 | 说明 |
| ------ | ------ | ------ |
| times | str | 借书总次数 |
| break | str | 违约次数 |
| money | str | 欠费金额 |
| email | str | 图书馆绑定邮箱 |
| phone | str | 图书馆绑定手机号 |

#### 示例

    lib_list = u.get_library()
    times = lib_dict['times']
    # ...

### User.get_course()

获取研究生本学期所有课程的方法，返回字典数组。

### User.get_course_not_choosed(other_classes=False)

获取研究生本学期所有未选课程的方法，返回字典数组。other_classes表示是否显示已选课程的其他班次，默认为False。例如，用户已选择周五的中特，当other_classes为True时，则返回结果包括中特的其他班次；当该变量为False或不填时，则不显示中特的其他班级。

### User.get_course_choosed()

获取研究生本学期已选课程的方法，返回字典数组。

### User.choose_course(course_tr, method="choose")

研究生选课（退课）方法，返回True或False。method代表操作模式，choose代表选课，cancel代表退课，默认为choose。course_tr即为get_course, get_course_choosed, get_course_not_choosed返回结果（字典数组）中的某一个元素（代表一门课）。

***

## Cookies类方法

### User.cookies_get()

手动获取当前cookies的方法。

### User.cookies_save(cookies_dict=None, path="./")

手动保存当前cookies字典到文件中的方法。

### User.cookies_set(cookies_dict)

手动从字典中设置新cookies的方法。

### User.cookies_restore(path='./')

手动从文件中恢复cookies值给当前用户的方法。
***
