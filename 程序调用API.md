伏羲是借助WPF制作界面，提高程序和人的交互能力，所以内部仍然是调用了大量的程序API，为了方便打印日志和进度，伏羲提供了标准的交互解析指令。

## 数据结构

```sh
command,data
```

其中command是指令，目前仅支持：l、p、r三个字段。

## 案例

进度条：
```
p:1
```

日志：
```
l: 服务已经启动
```

结果：
```
r:1
```

## 接口代码

```cs
public class ProcessMap
    {
        public int ProcessId { get; set; }
        public string Name { get; set; }
        public string Command { get; set; }
        public string App { get; set; } = "cmd.exe";
        public string WorkDir { get; set; } = ".";
        public Process CurrentProcess { get; set; }
    }
```
其中，`ProcessId`是进程编号，`Name`是进程名，`Command`是执行参数，`App`是可执行文件，`WorkDir`是当前运行目录，`CurrentProcess`是当前运行进程。

```cs
public interface IProcessService
    {
        public void Start(ProcessMap map);
        public void Kill();
        public bool Status();
        public void SetHandler(DataReceivedEventHandler handler);
    }
```

其中，`Start`用来启动调用进程，需要传递参数`ProcessMap`，`Kill`是杀死进程的方法，`Status`是当前进程运行状态，`SetHandler`是回调函数，用来实时输出相应结果。

## 调用方法

```
/// <summary>
    /// Index.xaml 的交互逻辑
    /// </summary>
    public partial class Index : Window
    {
        private ILoggerService service = new LoggerService();
        private IProcessService process = new ProcessService();

        public Index()
        {
            InitializeComponent();

            
            service.SetScreen(rtbLogScreen);
            service.Info("功能已启动！");

            process.SetHandler(Response);
        }
        public void Response(object sender, DataReceivedEventArgs e)
        {
            service.Info(e.Data);
        }
        private void btnQuery_Click(object sender, RoutedEventArgs e)
        {
            var pm = new ProcessMap();
            pm.App = "cmd.exe";
            pm.Command = "tracert lucoder.com";
            process.Start(pm);
        }

        private void btnCancle_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                process.Kill();
                while (!process.Status())
                {
                    service.Info("Wait for process!");
                    Thread.Sleep(300);
                }
                service.Info("Process has been killed!");
            }
            catch (Exception ex)
            {
                service.Error(ex.Message);
            }
        }
    }
```

