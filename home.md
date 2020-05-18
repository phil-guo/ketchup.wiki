# Welcome to the ketchup wiki!

ketchup 是一个微服务框架，grpc提供服务远程调用，采用consul作为注册中心，采用哈希，轮询，随机作为负载均衡算法。使用redis作为分布式缓存，rabbitmq 作为消息中间件。

## 如何运行起来
### Program中：

        `public static void Main(string[] args)
        {
            CreateHostBuilder(args).Build().Run();
        }`
        `public static IHostBuilder CreateHostBuilder(string[] args)
        {
            return Host.CreateDefaultBuilder(args)
                .UseServiceProviderFactory(new AutofacServiceProviderFactory())
                .ConfigureAppConfiguration((hostingContext, config) =>
                {
                    config.SetBasePath(Directory.GetCurrentDirectory());
                    //if (hostingContext.HostingEnvironment.IsDevelopment())
                    config.AddJsonFile("config/server.json", true, true);
                    //if (hostingContext.HostingEnvironment.IsProduction())
                    //    config.AddJsonFile($"config/server.{hostingContext.HostingEnvironment.EnvironmentName}.json",
                    //        true);

                }).ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder
                        .ConfigureKestrel(options =>
                        {
                            var config = AppConfig.ServerOptions;
                            options.Listen(new IPEndPoint(IPAddress.Parse(config.Ip), config.Port),
                                listenOptions => { listenOptions.Protocols = HttpProtocols.Http2; });
                        })
                        .UseStartup<Startup>();
                });
        }`