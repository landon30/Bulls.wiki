### mac#runlua
* mac#java.library.path默认输出
	+ System.out.println(System.getProperty("java.library.path"));

~~~
/Users/xx/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:.
~~~
* mac#DYLD_LIBRARY_PATH默认无
* vim /etc/profile

~~~
export DYLD_LIBRARY_PATH=/usr/local/lib
~~~
* 再次输出mac#java.library.path,发现其中包括了DYLD_LIBRARY_PATH，所以我们可以将jnlua/lua/cjson都放到这个目录即可，即/usr/local/lib
* 注意:  
  1.mac和windows和linux有点不同  
  2.windows(path)/linux(LD_LIBRARY_PATH)均有值  
  3.windows和linux中的java.library.path都包括path/ld_library_path  
  4.System.loadLibrary都会去java.library.path中搜索jni,但是如果jni依赖库，则需要去path或者ld_library_path或者dyld_library_path中找  
  5.所以通常建议二者路径合一，然后将jnlib和dependency lib都放在这个统一的路径下
* 关于mac#eclipse环境变量修改不生效,即读取不到
  + Mac OSX, the environment variables defined in .bashrc or .bash_profile are only exported to terminal environments.A bundled GUI app like Eclipse does not see them.
  + 尝试用命令下编写测试用例，再命令下编译通过如下
* test_code(命令行下)
 
~~~
import com.naef.jnlua.LuaState;

public class MacJavaLibraryPath{
    public static void main(String...args)
    { 
        System.out.println(System.getProperty("java.library.path"));
        simpleLuaTest();
    }

    public static void simpleLuaTest(){
       LuaState luaState = new LuaState();
        try {
            luaState.load("function add(a, b) return a + b end", "simple");

            // Evaluate the chunk, thus defining the function
            luaState.call(0, 0); // No arguments, no returns

            // Prepare a function call
            luaState.getGlobal("add"); // Push the function on the stack
            luaState.pushInteger(1); // Push argument #1
            luaState.pushInteger(2); // Push argument #2

            // Call
            luaState.call(2, 1); // 2 arguments, 1 return

            // Get and print result
            int result = luaState.toInteger(1);
            luaState.pop(1); // Pop result
            System.out.println("According to Lua, 1 + 2 = " + result);
        } finally {
            luaState.close();
        }
    }
}
~~~
* 启动脚本测试(命令行下)
  + javac -cp .:jnlua-0.9.6.jar MacJavaLibraryPath.java 
  + java -cp .:jnlua-0.9.6.jar MacJavaLibraryPath
  + 注意-cp路径中的.表示当前目录，不加的话会报错:错误: 找不到或无法加载主类MacJavaLibraryPath
* 测试输出:According to Lua, 1 + 2 = 3，即正确输出
* /usr/local/lib
  + 此目录放了jnlua的jni库
  + 依赖的lua库，注意是用brew安装的lua

~~~
xxdeair16:code_test xx$ ls -l /usr/local/lib
total 144
-rwxr-xr-x  1 xx  admin  58060  4 28 13:08 libjnlua5.1.jnilib
lrwxr-xr-x  1 xx  admin     48  4 28 14:26 liblua.5.1.5.dylib -> ../Cellar/lua@5.1/5.1.5_4/lib/liblua.5.1.5.dylib
lrwxr-xr-x  1 xx  admin     46  4 28 14:26 liblua.5.1.dylib -> ../Cellar/lua@5.1/5.1.5_4/lib/liblua.5.1.dylib
lrwxr-xr-x  1 xx  admin     45  4 28 14:26 liblua5.1.dylib -> ../Cellar/lua@5.1/5.1.5_4/lib/liblua5.1.dylib
drwxr-xr-x  4 xx  admin    136  4 28 14:26 pkgconfig
~~~
* 总结1：
	+ mac运行下要先安装lua环境，brew即可(5.1.4/5.1.5)
	+ mac#编译jnlua
	+ brew的lua库在/usr/local/lib下，将编译出来的jnlua库也放到该目录
	+ 在/etc/profile中export DYLD_LIBRARY_PATH为/usr/local/lib
	+ 当设置了DYLD_LIBRARY_PATH后，java.library.path中则会自动包括该目录
* 总结2:
   + 想在ide下运行lua相关，因为上面提到mac比较蛋疼，环境变量对于gui不能及时生效
   + 解决方案是在eclipse中vm arguments:
   		- -Djava.library.path=/usr/local/lib -Ddyld_library_path=/usr/local/lib


#### mac#cjson#build
* https://www.kyne.com.au/~mark/software/lua-cjson.php下载lua-cjson
  + lua-cjson-2.1.0
* 解压,修改Makefile
	+ 修改LUA_INCLUDE_DIR =   /landon/tools/green/lua-5.1.5_MacOS109_lib/include
	+ lua-5.1.5_MacOS109_lib是lua的库，可自行去下载(brew安装的为binary，没有源代码)
	+ 打开Mafile中#MacOSX中CJSON_LDFLAGS
* make && make install
	+ compile and build
	+ /usr/local/lib生成一个lua目录，将最底层目录的cjson.so拷贝到/usr/local/lib下（ld_library_path）
* 测试cjson
	+ 编译一个test.lua
	+ lua test.lua
	+ 成功decode，说明编译出来的cjson ok

~~~
local cjson = require "cjson"
local sampleJson = [[{"age":"23","testArray":{"array":[8,9,11,14,25]},"Himi":"himigame.com"}]];
--解析json字符串
local data = cjson.decode(sampleJson);
--打印json字符串中的age字段
print(data["age"]);
--打印数组中的第一个值(lua默认是从0开始计数)
print(data["testArray"]["array"][1]); 
~~~