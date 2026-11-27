# ToolBlock 与 Job 脚本

## GroupRun 和结果生命周期

ToolBlock 高级脚本的 `GroupRun` 返回 `true` 时走默认运行流程，返回 `false` 时由脚本负责组织子工具。由脚本接管时，通过同版本脚本模板提供的运行入口按依赖执行子工具，并传递 `message` 和 `result`。每帧先把所有输出置为约定的空值或失败标志，再为成功结果写入坐标与图形。否则，分割空结果、识码失败或子工具提前退出会把上一帧结果留在输出端。

输入图像通常从 `Inputs` 中按名称读取，子工具从 `Tools` 中按内部名称获取。连续用“正常图 → 无目标图 → 正常图”执行三次，逐帧核对输出和显示记录。自定义图形按记录中对应图像的坐标空间添加。

## Job 采集回调

区分由 Job 图像源提供本地图像和主程序直接给工具填入图像。要确认当前配置是否经过采集回调，在 `PreAcquisition`、`PostAcquisition` 和工具运行处记录时间、回调名与线程 ID，用实际 Job 的单次运行和连续运行各验证一遍。通过控制端管理启停，在支持的生命周期位置修改图像源或参数，避免在采集回调里同步等待当前 Job 自己结束。

## 每次运行保存 X/Y 到 CSV

由调用方明确决定失败时是否落盘，保存有效点时使用固定小数点格式。下面的函数可放到脚本或宿主类库。其锁约束同一进程内调用此函数的线程。调用方传入已存在目录中的文件路径，多进程写同一路径时需统一写入端。

```csharp
private static readonly object CsvLock = new object();

private static void AppendPoint(string path, double x, double y)
{
    lock (CsvLock)
    {
        using (var stream = new System.IO.FileStream(
            path, System.IO.FileMode.Append, System.IO.FileAccess.Write,
            System.IO.FileShare.Read))
        using (var writer = new System.IO.StreamWriter(
            stream, new System.Text.UTF8Encoding(false)))
        {
            if (stream.Length == 0)
                writer.WriteLine("X,Y");

            writer.WriteLine(string.Format(
                System.Globalization.CultureInfo.InvariantCulture,
                "{0:R},{1:R}", x, y));
        }
    }
}
```

检查重复运行是否只写一次表头，切换 Windows 区域设置后仍能正确分两列。若磁盘写入计入设备节拍，单独测量保存耗时。
