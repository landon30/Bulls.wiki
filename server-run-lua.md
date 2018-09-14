### lua
* lua/luajit
* lua5.1.4

### 依赖的库
* jnlua
* jnlua5.1.dll/libjnlua5.1.jnilib/libjnlua5.1.so
* lua5.1.dll/liblua5.1.dylib/liblua5.1.so
* cjson.dll/cjson.so/cjson-osx.so

### 源代码/路径
* LuaState
	+ System.loadLibrary("jnlua5.1");
	+ path:java.library.path
		- windows:包括PATH
		- linux:包括LD_LIBRARY_PATH
		- mac:包括DYLD_LIBRARY_PATH
* 依赖
	+ windows：depend.exe
	+ mac:otool -L
	+ linux:ldd
	+ 依赖的lua库也需要去os的路径去查找

* lua的binary如何获取?
	+ lua#site download binary/compile

* cjson
	+ lua#vm去查找
	+ 也需要去os的路径去查找
* 路径总结
	+ jnlua/lua/cjson放到一起，放到os的那几个path


### build
* jnlua
	* source
	+ windows-makefile/mingw64/gc/lua
	+ linux-make/gcc/jni.h(jvm)/lua
	+ mac同linux
* cjson（lua-cjson）
	+ source
	+ windows:lua5.1.dll/lua51.dll/gcc/make
	+ linux/mac:make/lua-include/
* lua
	+ 直接binary
* 用源代码编译jnlua和cjson的时候需要lua-include/LUA_INC_DIR
	+ mac#brew
	+ linux#yum


### 环境变量修改对eclipse不可见
* windows:如果修改了环境变量，必须要重启eclipse
* mac：如果修改了环境变量，console可以立即看到，GUI看不到

### mac/linux/windows run simple lua
* SimpleLuaCallTest#mac
	+ export DYLD_LIBRARY_PATH
	+ cjson的例子要改成so
* 而是mac#run的时候只需要liblua5.1.dylib/cjson.so/libjnlua5.1.jnilib
	+ 已测试通过

	
### 总结
* windows/mac/linux#runlua不必必须安装lua环境,只须有有相关的lua库即可
	+ 当然装上lua环境更好,因为可以直接在native#run#lua
* 其他很多lua问题都可以参考wiki#lua相关，之前写了不少篇
* 统一按照linux目录格式部署
	- "luaScriptPath":"/data/home/user00/xx/achilles/backend/serverBattle"
	- "luaThirdLibPath":"/data/home/user00/xx/usr/lib"
	- "luaConfigPath":"/data/home/user00/xx/achilles/backend/serverBattle"


#### mac搭建例子
* cd /svn/achilles
* svn up
* sudo mkdir -p /data/home/user00/xx/achilles/backend/
* cd /data/home/user00/xx/achilles/backend
* sudo ln -s /svn/achilles/serverBattle/ serverBattle
* cd /data/home/user00/xx/
* sudo cp /usr/local/lib/*.* . 这个会将软链的实际指向文件拷贝过来
* sudo rm -rf liblua.5.1.5.dylib 删除多余软链文件
* sudo rm -rf liblua.5.1.dylib 删除多余软链文件
* vim /etc/profile 将/data/home/user00/xx/usr/lib加入DYLD_LIBRARY_PATH
* source /etc/profile

~~~
$ cd /data/home/user00/xx/usr/lib
$ ls
cjson.so		libjnlua5.1.jnilib	liblua5.1.dylib
~~~