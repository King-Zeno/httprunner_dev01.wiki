# httprunner介绍
## HttpRunner 2.X
HttpRunner 是一款面向 HTTP(S) 协议的通用测试框架，只需编写维护一份 YAML/JSON 脚本，即可实现自动化测试、性能测试、线上监控、持续集成等多种测试需求。
设计理念

充分复用优秀的开源项目，不追求重复造轮子，而是将强大的轮子组装成战车
遵循 约定大于配置 的准则，在框架功能中融入自动化测试最佳工程实践
追求投入产出比，一份投入即可实现多种测试需求
从 2.0 版本开始，HttpRunner 采用了分层机制，同时，强调如下几点核心概念：

测试用例（testcase）应该是完整且独立的，每条测试用例应该是都可以独立运行的
测试用例是测试步骤（teststep）的 有序 集合，每一个测试步骤对应一个 API 的请求描述
测试用例集（testsuite）是测试用例的 无序 集合，集合中的测试用例应该都是相互独立，不存在先后依赖关系的；如果确实存在先后依赖关系，那就需要在测试用例中完成依赖的处理
2.X 版本的亮点功能在于用例的分层机制，重复的接口请求可以写到单独API层，用例去调用API，层级结构非常清晰，每个层级做好自己的事情。

## HttpRunner 搭建与使用
### 一.安装httprunner环境

`pip install httprunner==2.5.7`


### 二.查看 httprunner框架是否安装成功

`hrun -V`

### 三.运行服务

```
hrun "文件路径"
```
### 四.目录结构

```
$ tree tests
tests
├── api 接口
│   ├── management_PC
│   ├── mini-program_customer
│   └── mini-program_project
├── debugtalk.py
├── testcases 用例
│   ├── 8077test_flow.yml
│   ├── arrange_data.yml
│   └── ......
└── testsuites 组件
    ├── simulate_data1.yml
    └── ......
```
### 五.新建一个项目：

 在 HttpRunner 中实现了一个脚手架工具，可以快速创建项目的目录结构。该想法来源于 Django 的 django-admin.py startproject project_name。
使用方式也与 Django 类似，只需要通过 --startproject 指定新项目的名称即可。
```
 $ hrun --startproject demo
Start to create new project: demo
CWD: /Users/debugtalk/MyProjects/examples

created folder: demo
created folder: demo/api
created folder: demo/testcases
created folder: demo/testsuites
created folder: demo/reports
created file: demo/debugtalk.py
created file: demo/.env
```

接口测试逻辑就是将一个个接口按照测试用例的设计进行串联，检查每个接口的request和response值是否符合要求。
HTTPRUNNER只是一个将这些实现的一种框架。