# 定义一个自己的服务
### 定义自己的proto文件，声明自己的服务接口
     syntax = "proto3";
     package grpc.domain;
     service RpcTest{
	  rpc SayHello(HelloRequest) returns (HelloReponse);	
     }
     message HelloReponse{
	  string Result = 1;
	  int32 Code = 2;
	  string Msg = 3;
     }

     message HelloRequest {
	  string name = 1;
	  int32 Age = 2;
     }
### nuget安装Grpc.Tools grpc工具，在声明该项目为grpc服务
     <ItemGroup>
        <Protobuf Include="Protos\*.proto" GrpcServices="Server" />
     </ItemGroup>
### 实现定义的服务
    public class HelloService : RpcTest.RpcTestBase
    {
        public override Task<HelloReponse> SayHello(HelloRequest request, ServerCallContext context)
        {
            return Task.FromResult(new HelloReponse()
            {
                Code = 1,
                Msg = "hello simple",
                Result = JsonConvert.SerializeObject(request)
            });
        }
    }
### 注册服务
在模块中重写MapGrpcService方法

      public override void MapGrpcService(IEndpointRouteBuilder endpointRoute)
      {
         endpointRoute.MapGrpcService<HelloService>();
      }
