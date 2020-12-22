会议纪要-2020.12.22

1.梳理CASE01 计算器组成部分UI、功能、事件；UI：包括那些组件（草图），用什么JDK图形组件来实现；功能：要实现那些功能，列出来，背后实现的大概逻辑；事件：有那些监听事件；
2.调研过程需要总结，及时上传到GITHUB；
3.刷题，每日打卡；

1.简易计算器UI界面   包括：
1)文本域：用于输出每次操作得结果，比如点击数字按钮显示需要运算的数字，点击操作符按钮显示运算的操作，输出运算结果。
2)网格布局：按行列排列所有的组件，包含0-9（运算数），+-*/=（运算符），以及CE（退格），C（清除所有）。
3)边框布局：将文本域放在边框布局的NORTH，将网格布局放在边框布局的CENTER。

参考卷Ⅰ中第12章：Swing用户界面组件 
1)文本域(JtextField) JPanel panel = new JPanel(); JTextField textField = new JTextField("Default input",20); panel.add(textField);
2)网格布局对象的构造器中，需要指定行数和列数：panel.setLayout(new GridLayout(4,4))
添加组件，从第一行的第一列开始，然后是第一行的第二列，依次类推： panel.add(new JButton("1")); panel.add(new JButton("2"));
3)边框布局 frame.add(component,BorderLayout.SOUTH) 先放置边缘组件，剩余的可用空间由中间组件占据。