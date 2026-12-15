## 说明
本网页是一个**轻量级**导随记录网站。  
支持图片插入、自定义表情包、特殊符号显示以及统计数据等功能。

数据存储**全部基于本地Excel表格（以及部分文件夹）**，网页提供了方便写入新记录的副本检索、方便查看的记录列表与一些统计功能。  
简单来说，网页只负责写入和查看。

表格内除了存入的导随数据，还有副本列表职业列表等资料库、副本名和职业名对应绰号等内容。详情见[duties](https://github.com/zyzl32823-hub/ffxivmentor/wiki/%E6%95%B0%E6%8D%AE%E6%96%87%E4%BB%B6%E5%A4%B9#dutiesxlsx)

表格内所有副本数据全部来自于最终幻想14灰机wiki，部分数据与部分灵感来源于泥潭我唯二能搜到的导随表格  
https://bbs.nga.cn/read.php?tid=32676432  
https://bbs.nga.cn/read.php?tid=29412047  
作者以前也是用的这些表格，奈何无法获得版本最新的更新，也完全不懂如何搓出Excel函数，于是萌生了【只用表格存储关键数据】【检索统计等等由代码完成】的想法，于是本项目诞生了。

## 使用
### 壹
下载[基础数据库文件](https://drive.google.com/file/d/1Hw6lvLx8J-mpkcr2vTScyymup4zGiD5g/view?usp=drive_link)。  
[备用链接](https://wwbwt.lanzoup.com/itdXH4jr0tlg) 密码：ff14   
解压文件，将文件夹放在合适的路径。最好放在好管理的地方。  
文件夹内文件作用详见[数据文件夹](https://github.com/zyzl32823-hub/ffxivmentor/wiki/%E6%95%B0%E6%8D%AE%E6%96%87%E4%BB%B6%E5%A4%B9)。  

### 贰
进入网页。  
第一次使用需要在数据管理与连接里手动选择数据文件夹。网页会在缓存记住这个路径。  
如果你清除了浏览器的缓存或迁移了文件夹，就需要再选一遍。嫌麻烦的话，尽量不要乱改本地数据库的路径或名称。  

网页提供了新增记录、查看记录、编辑记录以及数据统计等功能，详情见[网站功能](https://github.com/zyzl32823-hub/ffxivmentor/wiki/%E7%BD%91%E7%AB%99%E5%8A%9F%E8%83%BD)。  

懒得看的可以参见每个页面的晕字省流汇总。  

### 叁
本网页支持的特殊功能：  

支持导入其他表格文件进本表格，如[RouletteRecorder](https://ngabbs.com/read.php?tid=34277964)产生的data.csv。详情见[导入导随记录](https://github.com/zyzl32823-hub/ffxivmentor/wiki/%E5%AF%BC%E5%85%A5%E5%AF%BC%E9%9A%8F%E8%AE%B0%E5%BD%95)。  

尝试支持持续读取RouletteRecorder data.csv以实现自动导入记录。功能测试中。详见[自动上传（测试）](https://github.com/zyzl32823-hub/ffxivmentor/wiki/%E6%95%B0%E6%8D%AE%E7%AE%A1%E7%90%86%E4%B8%8E%E8%BF%9E%E6%8E%A5#%E8%87%AA%E5%8A%A8%E4%B8%8A%E4%BC%A0%E6%B5%8B%E8%AF%95)。  


## 常见问题
* 不小心漏记了一把怎么把新记录插进去？  
[可以看看这个功能。](https://github.com/zyzl32823-hub/ffxivmentor/wiki/%E6%96%B0%E5%A2%9E%E5%AF%BC%E9%9A%8F%E8%AE%B0%E5%BD%95#%E6%8F%92%E5%85%A5%E5%AF%BC%E9%9A%8F%E8%AE%B0%E5%BD%95)

* 记录总数没变，但查看的时候莫名其妙少了很多记录：  
点击筛选按钮中的清除筛选。筛选会自动屏蔽空记录。  

* 保存失败：An operation that depends on state cached in an interface object was made but the state had changed since it was read from disk.  
大概率是打开了数据库内Excel主表格没关闭。  

# 免责（？）申明
本项目代码99.9%由免费版gpt写成，作者本人的代码技术十分甚至九分烂。内置备份功能，注意勤备份。  
初衷是仅供自己和亲友使用，不知道还会不会有其他人用，请轻喷。
