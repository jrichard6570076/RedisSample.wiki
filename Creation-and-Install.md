Welcome to the RedisSample wiki!

Start Visual Studio and Create a web api Solution

Create a Class Library Call RedisService

Add Nuget Package

![](https://github.com/jrichard6570076/RedisSample/blob/main/Picture/Nuget.png)

Install Redis Stack locally

docker run -d --name redis-stack -p 6379:6379 -p 8001:8001 redis/redis-stack:latest

On RedisService add class

```
using StackExchange.Redis;
using System;
using System.Text.Json;
namespace RedisService.Cache
{
    public class CacheService : ICacheService
    {
        private IDatabase _db;
        public CacheService()
        {
            ConfigureRedis();
        }
        private void ConfigureRedis()
        {
            var ConMulti = ConnectionMultiplexer.Connect("localhost");
            _db = ConMulti.GetDatabase();
        }
        public T GetData<T>(string key)
        {
            var value = _db.StringGet(key);
            if (!string.IsNullOrEmpty(value))
            {
                return JsonSerializer.Deserialize<T>(value);
            }
            return default;
        }
        public bool SetData<T>(string key, T value, DateTimeOffset expirationTime)
        {
            TimeSpan expiryTime = expirationTime.DateTime.Subtract(DateTime.Now);
            var isSet = _db.StringSet(key, JsonSerializer.Serialize<T>(value), expiryTime);
            return isSet;
        }
        public object RemoveData(string key)
        {
            bool _isKeyExist = _db.KeyExists(key);
            if (_isKeyExist == true)
            {
                return _db.KeyDelete(key);
            }
            return false;
        }
    }
}
```


then create the interface
```
public interface ICacheService
{
    T GetData<T>(string key);
    object RemoveData(string key);
    bool SetData<T>(string key, T value, DateTimeOffset expirationTime);
}
```

```
On RedisSapmle Project add this ligne on Programm.cs

```
// Add Dependency for cache service
builder.Services.AddScoped<ICacheService, CacheService>();
````
Create the RedisController
```
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using RedisService.Cache;

namespace RedisSample.Controllers
{
   
    [Route("api/[controller]")]
    [ApiController]
    public class RedisController : ControllerBase
    {
        private readonly ILogger<RedisController> _logger;
        private readonly ICacheService _cacheService;
        public RedisController(ILogger<RedisController> logger,ICacheService cacheService) { 
            _logger = logger;
            _cacheService = cacheService;
        }

        [HttpGet(Name = "AddKey")]
        public bool AddKey(string Key,string Data)
        {
           
            var expirationTime = DateTimeOffset.Now.AddMinutes(5.0);
            return _cacheService.SetData<string>(Key,Data, expirationTime);
        }

        [HttpGet(Name = "AddKey")]
        public string GetKey(string Key)
        {
            return _cacheService.GetData<string>(Key);
        }

        [HttpGet(Name = "AddKey")]
        public bool RemoveKey(string Key)
        {
            return _cacheService.RemoveData(Key);
        }
    }
}
```

Add a Xunit Test Project then Add a project référence to the RedisService project

```
using System;
using Xunit;
using RedisService.Cache;
using StackExchange.Redis;
using System.Text.Json;

namespace RedisSampleTest
{
    public class CacheServiceTests
    {
        [Fact]
        public void SetAndGetAndRemoveData_Success()
        {
            // Arrange
            var cacheService = new CacheService();
            var key = "testKey";
            var testData = "MyData";

            // Act
            var setResult = cacheService.SetData(key, testData, DateTimeOffset.Now.AddMinutes(1));
            var getResult = cacheService.GetData<string>(key);
            var removeResult = cacheService.RemoveData(key);

            // Assert
            Assert.True(setResult);
            Assert.NotNull(getResult);
            Assert.Equal(testData, getResult);
            Assert.True(removeResult);
        }

        [Fact]
        public void GetData_NonexistentKey_ReturnsDefault()
        {
            // Arrange
            var cacheService = new CacheService();
            var key = "nonexistentKey";

            // Act
            var getResult = cacheService.GetData<string>(key);

            // Assert
            Assert.Equal(default(string), getResult);
        }
    }
}
```




