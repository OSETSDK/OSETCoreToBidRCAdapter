# OSETCoreToBidRCAdapter

在 Podfile 中将 OSET Specs 放在公共源之前，选择与项目 SDK 对应的一个适配器。

```ruby
source 'https://github.com/OSETSDK/Specs.git'
source 'https://cdn.cocoapods.org/'

target 'YourApp' do
  pod 'OSETCoreToBidRCAdapter', '7.0.3.3'
end
```

首次接入运行 `pod install --repo-update`。从旧版升级时，更新版本声明并运行 `pod update OSETCoreToBidRCAdapter`。

7.0.3.3 在初始化前和隐私配置更新时同步个性化广告开关。使用服务端隐私配置时，最终状态仍由服务端决定。
