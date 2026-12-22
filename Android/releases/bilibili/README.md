# 瑞雪 Android B 站联运适配 4.0.33-rc.1

本预发行版将 B 站联运 SDK 更新至 5.9.10，支付宝 SDK 更新至 15.8.40，继续沿用瑞雪基础 SDK 4.0.32。已通过适配器与样例包构建及本地回归。项目方请重新生成 B 站测试包，验收隐私、登录、沙盒支付回调和实名防沉迷。

## Gradle 引用

在工程现有的 Maven 仓库配置中增加以下仓库，保留瑞雪 Maven 凭据、Google Maven 与 Maven Central 等现有配置。本仓库只解析这一版 B 站适配器。

    maven {
        url = uri("https://raw.githubusercontent.com/ruixueyun/SDKDemo/android-bilibili-v4.0.33-rc.1/Android/releases/bilibili/maven")
        content {
            includeVersion("com.ruixue", "rxsdk_bilibili", "4.0.33-rc.1")
        }
    }

仅在 B 站测试变体中更新现有适配器依赖。以下示例用于独立 B 站测试模块。

    implementation("com.ruixue:rxsdk_bilibili:4.0.33-rc.1")

工程已有旧的 B 站适配器、GSC 5.9.2 或支付宝 15.8.11 的 AAR 直接引用时，请在该测试变体移除旧引用。按工程现有流程构建并在运行依赖树确认 GSC 5.9.10、支付宝 15.8.40。

## 制品核对

Release 附件提供瑞雪适配器 AAR、POM 与 SHA256SUMS.txt。厂商 SDK 通过项目原有的依赖仓库解析。恢复旧版时，把 B 站适配器版本改回升级前使用的版本并重新生成测试 APK。