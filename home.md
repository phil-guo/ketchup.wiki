# Welcome to the ketchup wiki!

ketchup 是一个微服务框架，grpc提供服务远程调用，采用consul作为注册中心，采用哈希，轮询，随机作为负载均衡算法。使用redis作为分布式缓存，rabbitmq 作为消息中间件。

## 如何运行起来
### Program中：
        public static IHostBuilder CreateHostBuilder(string[] args)
        {
            return Host.CreateDefaultBuilder(args)
                .UseServiceProviderFactory(new AutofacServiceProviderFactory())
                .ConfigureAppConfiguration((hostingContext, config) =>
                {
                    config.SetBasePath(Directory.GetCurrentDirectory());                    
                    config.AddJsonFile("config/server.json", true, true); 
                }).ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder
                        .ConfigureKestrel(options =>
                        {
                            var config = AppConfig.ServerOptions;
                            //使用http2协议
                            options.Listen(new IPEndPoint(IPAddress.Parse(config.Ip), config.Port),
                                listenOptions => { listenOptions.Protocols = HttpProtocols.Http2; });
                        })
                        .UseStartup<Startup>();
                });
        }
### Startup中：
        1.配置config
        public Startup(IConfiguration configuration)
        {
            AppConfig.Configuration = (IConfigurationRoot)configuration;
        }
        2.添加grpc服务
        public void ConfigureServices(IServiceCollection services)
        {
            // Add things to the service collection.
            services.AddGrpc();
        }
        3.添加autofa 注册服务
        public void ConfigureContainer(ContainerBuilder builder)
        {
            // Add things to the Autofac ContainerBuilder.
            builder.AddCoreService().RegisterModules();
        }
        4.配置中间件
        public void Configure(IApplicationBuilder app)
        {
            // Set up the application for development.
            ServiceLocator.Current = app.ApplicationServices.GetAutofacRoot();
            app.UseRouting();
            app.UseKetchupServer();
        }