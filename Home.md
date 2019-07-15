1.为什么更改spring框架？
答：spring发展到现在非常成功，java项目使用非常广泛。但是已经非常臃肿，已经不是当初号称轻量级的java框架。在现在流行的自动化流水线部署，时间花销大部分由于jar包过大。打开项目包，发现项目依赖的开源jar包往往超过50。在这些jar包中，可以发现仅仅json处理的jar组件就好几个：fastjson、android-json、spring-boot-starter-json、GSON、jackjson、JSON、json-lib, 单单jackson就有org.codehaus.jackson和com.fasterxml.jackson, 这里面有历史代码遗留问题，也有组件过多编码混乱的问题。
