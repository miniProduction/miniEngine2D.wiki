
# **总体要求：**
类封装，尽量高内聚，低耦合

MiniEngine miniEngine;
# **功能：**
MiniEngine.init();
## **显示：**
### **整体：**
描述： 全屏显示、窗口化、高性能

MiniColor 

MiniEngine.setWindowType(int type) enum{FULLSCREEN,WINDOW}  //设置显示模式 全屏还是窗口化

MiniEngine.showWindow();

MiniEngine.addRenderSprite(cosnt MiniSprite&);

MiniEngine.removeRenderSprite(const MiniSprite&);

void MiniEngine.setRefreshRate(int); //设置刷新率

int MiniEngine.getRefreshRate();

MiniEngine.render();// 图像渲染函数

MiniEngine.update(); //逻辑帧更新函数

MiniEngine.clearScreen(); //清屏函数

MiniEngine.drawImage(const MiniImage&,int x,int y,double rotateAng,double scaleX,double scaleY);

MiniEngine.drawLine(int x0,int y0,int x1,int y1,const MiniColor&);

MiniEngine.drawRect(int x0,int y0,int width,int height,cosnt MiniColor&); //从左上角开始计算坐标值

MiniEngine.drawCircle(int x,int y,int r,const MiniColor&);

MiniEngine.putScreen(); //将当前帧缓冲提交显示

### **物体渲染：**
MiniSprite //所有渲染物体的基函数(包括UI）

virtual void MiniSprite.render();

virtual void MiniSprite.update();

描述：动画系统、画家算法
### **ui：**
描述：

提供一个抽象：可以更换UI风格，最好可以使用点阵转换成图像显示

文本框

MiniLabel <= MiniSprite

void MiniLabel.setText(const & string);//设置要显示的内容

string& MiniLabel.getText();//获取文本框内容

按钮

MiniButton <= MiniSprite

void (\*MiniButton::click) (void) //按钮被单击时所调用的函数指针

输入框

MiniEditBox <= MiniSprite

void MiniEditBox.setText(const & string);//设置要显示的内容

string& MiniEditBox.getText();//获取文本框内容


统计图：折线统计图（用来统计miniTown中各种资源的变化）
## **键盘鼠标控制：**
描述：与UI绑定

MiniEngine.setMousePic(const char\* path,MOUSETYPE TYPE);enum MOUSETYPE{NORMAL,CLICK}

MiniEngine.mouseEventHandle();

MiniEngine.bindKeyToFunc(const char key,void\*)

## **音效：**
描述：要支持多音效同时播放，可能需要多线程

MiniEngine.setBackgroundMusic(const MiniSound&)

MiniEngine.setBackgroundVolume(int volume) //0~100

MiniEngine.playSound(const MiniSound&,int volume) //立即播放音效

MiniEngine.setSoundVolume(int volume) //最终的音效声音大小是全局的音效volume/100\*所播放的音效的volume

## **资源管理IO：**
描述：

读取图片、声音、txt资源

写入、读取存档

MiniImage

MiniSound

MiniSound\* MiniEngine.loadSound(const char\* path);

MiniImage\* MiniEngine.loadBMPImage(const char\* path);

MiniEngine.saveArchive
## **日志：**
MiniEngine.log() //只输出所输入的字符串  
MiniEngine.logDetail() //输出带调试信息和所输入的字符串

MiniEngine.setIsShowLog(bool) //是否显示log

MiniEngine.exportLogToFile(const char\* path)

## **AI：**
描述：

事件驱动、有优先级列表

A\*寻路算法
## **地图生成器/编辑器：**
描述：

地图中 山、水、树林生成算法

