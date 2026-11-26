# imgproxy for TOS

imgproxy resizes and converts image files through an HTTP API. Install the package for your NAS architecture on TOS 7 with Docker Engine.

1. In Docker Manager, locate the host folder mounted at `/images`. Put an image named `example.jpg` there. Give UID `999` permission to traverse the folder and read the file.
2. Check the endpoint from a trusted network.

   ```sh
   curl --fail http://NAS_IP:19170/health
   curl --fail 'http://NAS_IP:19170/insecure/rs:fit:320:240/plain/local:///example.jpg@png' -o preview.png
   ```

3. Replace `example.jpg` with the image path relative to the mounted folder. Use the upstream URL syntax for processing options and escaped paths.

The API can return transformed copies of readable files in the mounted directory to clients that can reach it. Use a dedicated directory and restrict access to the port. Remote source URLs and telemetry exports are disabled in this package. Before uninstalling, back up the host image folder and review the data options in TOS.

## TOS 使用说明

imgproxy 通过 HTTP API 缩放和转换图片。在装有 Docker Engine 的 TOS 7 上选择对应 NAS 架构的安装包。

1. 在 Docker 管理器中找到容器 `/images` 对应的宿主目录。放入 `example.jpg`，并允许 UID `999` 进入目录及读取文件。
2. 在可信网络内访问 `http://NAS_IP:19170/health` 检查服务，再用上方命令生成缩略图。
3. 文件路径相对于挂载目录。图片处理选项及路径转义见上游说明。

可以访问 API 的客户端可按路径请求目录中可读图片的转换版本。请使用专用图片目录并限制端口访问。此安装包默认禁用远程图片来源和遥测导出。卸载前请备份宿主目录并核对 TOS 的数据选项。

[Upstream / 上游项目](https://github.com/imgproxy/imgproxy) · [Local files / 本地图片](https://docs.imgproxy.net/4.0.x/image_sources/local_files) · [Apache-2.0](https://github.com/imgproxy/imgproxy/blob/v4.0.25/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
