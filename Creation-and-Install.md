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






