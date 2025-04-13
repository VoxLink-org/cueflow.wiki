## 在Mac OS，CueFlow 监听系统声音。

> 参考 https://github.com/ExistentialAudio/BlackHole/wiki/Multi-Output-Device

> 由于Mac OS的系统限制，在Mac OS 上共享其他APP发出的声音比较麻烦。目前业内通用做法即通过BlackHole实现监听

## 原理简述：

BlackHole + 多路输出设备实现免麦克风监听

BlackHole 的作用：  BlackHole 就像一根虚拟的音频电缆，它能将任何应用程序的音频输出“复制”一份，并传递给其他应用程序。简单来说，它创建了一个虚拟的音频通道，可以在应用程序之间传递音频。

多路输出设备的作用：  Mac 系统的多路输出设备允许你同时将音频发送到多个输出设备。在本例中，我们将音频同时发送到你的扬声器和 BlackHole。

Cueflow ： Cueflow 会直接接受默认的系统输入。由于 BlackHole 复制了系统音频并且被设置为默认系统输入，Cueflow 就能监听到这些声音，而无需使用麦克风。

## 流程总结：

系统音频 -> 多路输出设备（同时输出到扬声器和 BlackHole） -> BlackHole -> Cueflow 



## 准备：

- 安装 `BlackHole 16ch`： 从 https://existential.audio/blackhole/ 下载并安装。 推荐直接 `brew install blackhole-16ch`

## 步骤：

1. 创建多路输出设备：

打开“音频 MIDI 设置”（启动台 -> 其他）。
点“+” -> “创建多路输出设备”。 

![image](https://github.com/user-attachments/assets/fd287f74-4c3a-4e54-8b05-c23a7ef15519)


勾选你的扬声器（内置扬声器/耳机）然后勾选“BlackHole 16ch”。 顺序不重要！

“主设备”设置为你的扬声器/耳机。 

![image](https://github.com/user-attachments/assets/651c0d41-0a41-45e4-993a-9d8f67464c8e)


重命名为“网课监听”（可选）。 

![image](https://github.com/user-attachments/assets/ee98dce0-4f8b-40df-8bef-70c21d7cde82)


2. 设置系统输出：

右键“网课监听”（或你重命名的多路输出设备），选择系统输出

![image](https://github.com/user-attachments/assets/45d990f0-132a-4edb-8877-f0efedddb5a2)


3. 设置系统输入：

右键“blackhole 16ch”，选择系统输入。让系统默认从 blackhole 获取声音输入。

![image](https://github.com/user-attachments/assets/4e1c57ee-592d-406f-8ca2-70ac8b7b8e37)


## 测试：

在Cueflow勾选blackhole 16ch，播放网课声音，Cueflow 应该可以监听到。
重要提示：

如果没声音，重启相关应用。
确保 BlackHole 安装正确。
检查“音频 MIDI 设置”中的音量。
搞定！ 现在你可以安静地监听网课声音了。

