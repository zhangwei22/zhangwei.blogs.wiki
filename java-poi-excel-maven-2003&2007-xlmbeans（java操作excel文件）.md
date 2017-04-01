### 先来看一篇博客：
[http://blog.csdn.net/kaixuanfeng2012/article/details/17755019](http://blog.csdn.net/kaixuanfeng2012/article/details/17755019)

### 博客大体说的很清楚，但是对于maven项目，它没有说明具体细节
#### 1.maven依赖，在pom文件加这个
`<dependency>
			<groupId>org.apache.poi</groupId>
			<artifactId>poi-ooxml</artifactId>
			<version>3.9</version>
		</dependency>`
##### 注意这个依赖xmlbeans，网上说windows下是不用引的，linux要引这个jar包
`<dependency>
			<groupId>org.apache.xmlbeans</groupId>
			<artifactId>xmlbeans</artifactId>
			<version>2.6.0</version>
		</dependency>`

#### 2.注意，poi-ooxml引了就行了，不用再引poi或者其它的poi依赖包，poi-ooxml自动会引

#### 3.自己犯的错，开始引了一个低版本的xlmbeans 2.3.0，然后它引到了本地的lib，项目一直报错，说少xlmbeans依赖
#### 解决，把xlmbeans2.3.0.jar删除就好了

