# Stack Farm 实验室指南

[阅读指南 PDF](latex/stackfarm-guidebook.pdf)

指南介绍新成员的账号准备、Git 常用命令，以及如何通过 Issue 和 Pull Request 参与小组项目。

## 本地编译

安装包含中文支持的 TeX Live，在项目根目录执行以下命令。模板使用 Arial 字体。

~~~sh
cd latex
lualatex -halt-on-error main.tex
lualatex -halt-on-error main.tex
~~~

第二次编译会更新目录和交叉引用。检查 main.pdf 后，将其复制为 stackfarm-guidebook.pdf，随源码一起提交。
