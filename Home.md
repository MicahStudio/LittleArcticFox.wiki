Welcome to the LittleArcticFox wiki!

1. 创建一个Asp.net Core Web项目，命名为xxxxx.Host，并删除其中的Controlls文件夹，该项目作为WebApi项目的启动，以下简称Host项目。
1. 创建一个.NetCore的类库，明明为xxxxx.Application，一下简称Application项目。
1. 在Application项目中安装NuGet中的LittleArcticFox.Core。
1. 在Application中的AppService中继承AppService抽象类，并实现您的方法。
1. 注意，在方法上需要标注[HttpPost],[HttpGet]等请求方式，参数若使用对象则需要在形参类型前加[FormBody]标识。


~~~csharp
/// <summary>
/// 
/// </summary>
public class AppSimple :  AppService, IAppSimple
{
    /// <summary>
    /// 测试用的方法
    /// </summary>
    /// <returns>一个字符串</returns>
    [HttpGet]
    public Task<string> GetString([FromBody] IdInput<int> input)
    {
        return Task.FromResult("Hello Little Actic Fox.");
    }
}
~~~