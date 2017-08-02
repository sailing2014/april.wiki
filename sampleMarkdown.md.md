# GitLab Markdwon Sample

*请注意，此常用 Markdown 格式示例中，除包括标准 Markdown 格式外，还包括 GitLab 扩展格式。*  
*更多格式请参考：[GitLab Markdown Format](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md)。*

## Table of Contents

* [标题 - Headers](#标题-headers)
* [列表 - Lists](#列表-lists)
* [链接 - Links](#链接-links)
    * URL
    * GitLab 内部引用
        * 引用特定用户
        * 引用特定组
        * 引用全部团队
        * 引用某一个问题（Issue）
        * 引用某次提交（Commit）
        * 比较两次提交
        * 引用内部文件
* [图片 - Images](#图片-images)
* [换行 - Line Breaks](#换行-line-breaks)
* [强调 - Emphasis](#加重-emphasis): 加粗，斜体，废弃
* [分隔横轴 - Horizontal Rule](#分隔横轴-horizontal-rule)
* [代码段 - Code and Syntax Highlighting](#代码段-code-and-syntax-highlighting)
* [表格 - Tables](#表格-tables)

---

## 标题 - Headers

* 格式

    ```
    # H1
    ## H2
    ### H3
    #### H4
    ##### H5
    ###### H6
    ```

  * 展现

        # H1
        ## H2
        ### H3
        #### H4
        ##### H5
        ###### H6

* 其他表现格式

    ```
    H1
    ======
    H2
    ------
    ```
  
  * 展现

        H1
        ======
        H2
        ------

---

## 列表 - Lists

*   使用以下格式表示项目

    ```
    1. 数字列表1
    1. 数字列表2
    1. 数字列表3
    
    * 普通列表1
    - 普通列表2
    + 普通列表3
    ```

    * 展现
        * 数字列表
            1. 数字列表1
            1. 数字列表2
            1. 数字列表3
        * 普通列表        
            * 普通列表1
            - 普通列表2
            + 普通列表3

---

## 链接 - Links

* URL
    * 直接引用链接
        
        ```
        baidu主页：http://www.baidu.com/
        ```
        
        * 展现
        
            baidu主页：http://www.baidu.com/
            
    * 文字引用链接
    
        ```
        baidu主页：[baidu](https://www.baidu.com/)
        ```

        * 展现
        
             baidu主页：[baidu](https://www.baidu.com/)

* 引用特定用户: `@user_name`
    
    ```
    @xxname
    ```
    
    * 展现
    
        @xxname
        
* 引用特定组: `@group_name`
    
    ```
    @playground
    ```
    
    * 展现
    
        @playground
        
* 引用全部团队: `@all` - @all
* 引用某一个问题（Issue）: `#1` - #1
* 引用某次提交（Commit）: `b15bd9ae` - b15bd9ae
* 比较两次提交: `77ca6c90...1c6c0b7c` - 77ca6c90...1c6c0b7c
* 引用内部文件

    ```
    [Git Tutorial](git/README.md)
    ```
    
    * 展现
    
        [Git Tutorial](git/README.md)

---

## 图片 - Images

* 格式：`![名称，描述 or 空](图片URL或文件路径)`
    
    ```
    ![GitLab Logo](https://dev.clever-rock.com/gitlab/help/markdown/img/logo.png)
    ```
    
    * 展现
    
        ![GitLab Logo](https://dev.clever-rock.com/gitlab/help/markdown/img/logo.png)
---

## 换行 - Line Breaks

* 一段文字中需要换行的时候，**加上空行**即可。

    ```
    第一行
    
    第二行
    ```
    
    * 展现
    
        第一行  
        第二行
        
* 或则在行尾加上**两个空格**。

    ```
    第一行⌴⌴
    第二行
    ```
    
    * 展现
    
        第一行  
        第二行

---

## 强调 - Emphasis

* 加粗格式  
  文字前后加上 __**__ 或则 **__**

    ```
    **加粗1**
    __加粗2__
    ```
  
    * 展现
  
        **加粗1**  
        __加粗2__

* 斜体格式  
  文字前后加上 __*__ 或则 **_**
  
    ```
    *斜体1*
    _斜体2_
    ```
  
    * 展现
  
        *斜体1*  
        _斜体2_

* 废弃格式  
  文字前后加上 **~~**
  
    ```
    ~~废弃~~
    ```

    * 展现
    
        ~~废弃~~
        
* 以上3中格式可以嵌套使用

    ```
    **加粗~~_斜体废弃_~~**
    ```

    * 展现
    
        **加粗~~_斜体废弃_~~**

---

## 分隔横轴 - Horizontal Rule

* 连续的3个：**横杆**，或则**星号**，或则**下划线**

    ```
    ---
    
    ***
    
    ___
    ```

    * 展现
    
        ---
        ***
        ___

---

## 代码段 - Code and Syntax Highlighting

* 单行内，在代码或命令的前后使用 **`** 标记。

    ```
    使用 `git clone` 命令构建本地代码库。
    ```
    
    * 展现
    
        使用 `git clone` 命令构建本地代码库。

* 多行，则在代码段前后，用 **```** 标记。同时可以支持各种程序语言的语法高亮显示。

    ```
        ```
        $lang = '没有标明程序语言！';
        echo $lang;
        ```
    
        ```javascript
        var s = "JavaScript syntax highlighting";
        alert(s);
        ```
        
        ```python
        def function():
            #indenting works just fine in the fenced code block
            s = "Python syntax highlighting"
            print s
        ```
    ```
    
    * 展现

        ```
        $lang = '没有标明程序语言！';
        echo $lang;
        ```
    
        ```javascript
        var s = "JavaScript syntax highlighting";
        alert(s);
        ```
        
        ```python
        def function():
            #indenting works just fine in the fenced code block
            s = "Python syntax highlighting"
            print s
        ```

---

## 表格 - Tables

* 格式

    ```
    标题 1 | 标题 2 | 靠左对其 | 靠右对其 | 居中对其
    ------ | ------ |:-------- | --------:|:--------:
    元素   | 元素   | 元素     | 元素     | 元素
    元素   | 元素   | 元素     | 元素     | 元素
    ```
    
    * 展现

    标题 1 | 标题 2 | 靠左对其 | 靠右对其 | 居中对其
    ------ | ------ |:-------- | --------:|:--------:
    元素   | 元素   | 元素     | 元素     | 元素
    元素   | 元素   | 元素     | 元素     | 元素
