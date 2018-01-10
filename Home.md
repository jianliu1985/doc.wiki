## intellij 问题记录

### 1. 工程文件超大，导致导入解析失败，如找不到import引入文件
other settings --> Defaults settings --> Build --> Build Tools --> Maven -->importing  配置页面，调整 vm options for importer 堆大小： 1g 调整为 4g

