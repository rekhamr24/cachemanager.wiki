using System;
using System.Runtime.Caching;

namespace TestCaching
{
    public class CacheManager 
    {
        public const int CacheTime = 60;
        private const string KeyString = "[CacheManager][{0}][{1}]";
        private static readonly MemoryCache Cache = MemoryCache.Default;

        public static void SetItem(string type, object item, string itemName, int cacheTime)
        {
            var policy = new CacheItemPolicy {AbsoluteExpiration = DateTimeOffset.Now.AddMinutes(cacheTime)};

            var key = string.Format(KeyString, itemName, type);
            Cache.Set(key, item, policy);
        }

        public static void SetItem(string type, object item, string itemName)
        {
            SetItem(type, item, itemName, CacheTime);
        }

        public static object GetItem(string type, string itemName)
        {
            var key = string.Format(KeyString, itemName, type);
            return Cache.Get(key);
        }

        public static bool Contains(string type, string itemName)
        {
            var key = string.Format(KeyString, itemName, type);
            return Cache.Contains(key);
        }

    }
}
