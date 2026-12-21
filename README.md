# MosaicApp

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

一个 C# 控制台示例，演示如何给图片的指定区域打马赛克，以及如何按图片尺寸调整文字水印。输入可以是纯 Base64 或带前缀的图片 Data URL，输出统一为 JPEG Data URL。

## 运行内置示例

建议在 Windows 上使用 .NET Core 3.1 SDK 和运行时。图像处理依赖 System.Drawing.Common，水印使用微软雅黑。项目目标框架已停止支持，建议在隔离环境中运行。

```sh
dotnet run --project MosaicApp.csproj
```

仓库中有两个项目文件，请显式指定上面的文件。程序读取 [Application.cs](./Application.cs) 内置的图片，依次打印 `Mosaic:` 和 `Mark:`，每个标题后都有一行以 `data:image/jpeg;base64,` 开头的结果。两次处理使用同一张原图，默认不会写入文件。

## 换成自己的图片

在 `Application.RunAsync` 内用下面的代码替换原有示例，运行前把 `input.jpg` 放到当前工作目录。示例先给左上角 100 × 100 像素打码，再给处理结果加水印。请使用宽高都至少为 100 像素的图片。

```csharp
var input = Convert.ToBase64String(System.IO.File.ReadAllBytes("input.jpg"));
var mosaic = await _imageProcessingService.MosaicProcessAsync(new MosaicProcessParam
{
    Base64 = input,
    StartPoint = "0,0",
    EndPoint = "100,100"
});
var marked = await _imageProcessingService.MarkProcessAsync(new MarkProcessParam
{
    Base64 = mosaic,
    Mark = "@demo"
});
System.IO.File.WriteAllBytes("result.jpg", Convert.FromBase64String(marked.Split(',')[1]));
```

运行后查看当前目录的 `result.jpg`。同名文件会被覆盖。请使用测试图片，避免公开包含私人照片的 Base64 输出。

## 参数与实现

- 坐标格式为 `"x,y"`，原点在左上角。请保持起点非负、终点在起点右下方，并在图片范围内取值。
- 马赛克按 10 × 10 像素分块取平均色。选区尺寸不是 10 的倍数时，最后一个色块可能超出选区。
- 水印绘制在右下方，字号随图片宽高调整。长文本在窄图上可能被裁切。

[Program.cs](./Program.cs) 通过 Autofac 注册服务，[ImageProcessingService.cs](./ImageProcessing/ImageProcessingService.cs) 包含算法与编解码实现。欢迎提交边界处理改进，建议附上测试图尺寸、坐标和预期输出。

## 开源协议

本项目代码采用 [MIT 许可证](./LICENSE)。
