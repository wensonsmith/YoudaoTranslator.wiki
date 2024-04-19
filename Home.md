## 一、下载安装Workflow

由于 Mac 默认[安全策略](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac)， runtime 中附带的 txiki 在首次使用 workflow 时有可能无法正常启动。
 
需要找到实际 workflow 的安装目录（右键 workflow 并点击 Open in Finder），然后打开 runtime 文件夹，按住 `ctrl` 点击 `txiki`，打开成功后直接关掉终端即可。
后续就可以正常使用啦 🎉🎉🎉

如果遇到无法验证开发者的问题

![image.png](https://s2.loli.net/2022/02/09/8mCBaFP6IhWJK5O.png)

需要打开 系统设置-安全， 在安全里允许 txiki 运行即可。

![image.png](https://s2.loli.net/2022/02/09/GVucXoHpBzvlg8I.png)



## 二、获取 Key 与 Secret

[使用有道翻译点此](https://github.com/wensonsmith/YoudaoTranslator/wiki/%E8%8E%B7%E5%8F%96%E6%9C%89%E9%81%93%E7%BF%BB%E8%AF%91-Key-%E4%B8%8E-Secret)

[使用百度翻译点此](https://github.com/wensonsmith/YoudaoTranslator/wiki/%E8%8E%B7%E5%8F%96%E7%99%BE%E5%BA%A6%E7%BF%BB%E8%AF%91-Key-%E4%B8%8E-Secret)（不推荐使用！这个我适配完就蚌埠住了，百度翻译返回的结果太少了 = =# ）

## 三、配置 Workflow

### 1. 配置环境变量

注意事项

- key 对应的是应用ID（AppId）

- secret 对应的是应用密钥（Secret）

- platform 必填，值为 Youdao 或 Baidu


![image.png](https://s2.loli.net/2022/01/03/sHdpVe4YMWBThxi.png)


![image.png](https://s2.loli.net/2022/01/03/nlMBCx4RH81Ytq5.png)




### 2. 配置快捷建

![image.png](https://s2.loli.net/2022/01/03/Cv9xr7IRJhfnekp.png)

推荐设置为 双击 `Alt`

![image.png](https://s2.loli.net/2022/01/03/A53NgK9LZUE7enr.png)


## 四、常见问题

### 1. 提示无效的 ID

请检查是否正确配置了环境变量的 key 与 secret

### 2. 网络错误

请检查是否被防火墙给禁止访问网络，亦或是受到科学上网软件的干扰

### 3. 无法启动

请先右键 Workflow - Open in finder , 然后双击 runtime 中的 txiki 文件，让其运行一次 #

### 4. 双击无法获取选中文本

请在系统设置找到 Security & Privacy - Accessibility 中检查 Alfred 是否已勾选

![](https://user-images.githubusercontent.com/6301454/69488486-bf972300-0ea4-11ea-84d2-d023a1e0920a.png)

同时检查快捷键的设置是否正确

![](https://github.com/wensonsmith/YoudaoTranslator/assets/20558822/973f7786-0bee-4b22-a4a2-e2f0af676446)
