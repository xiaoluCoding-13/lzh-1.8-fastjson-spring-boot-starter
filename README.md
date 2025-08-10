# lzh-1.8-fastjson-spring-boot-starter

该项目旨在为使用 FastJSON 的 Spring Boot 应用程序提供便捷的自动配置支持，特别针对一些特殊数据类型的序列化与反序列化进行了定制化处理。

## 功能特性

- **自定义反序列化器**：支持 `LocalTime` 和 `YearMonth` 类型的反序列化。
- **自定义序列化器**：支持将 `BigDecimal` 转换为字符串进行序列化，以及 `YearMonth` 类型的序列化。

## 模块结构

- `deserializer`：包含用于反序列化 `LocalTime` 和 `YearMonth` 的实现类。
- `serializer`：包含用于序列化 `BigDecimal` 和 `YearMonth` 的实现类。

## 使用方法

1. 将本项目作为依赖添加到您的 Spring Boot 项目中。
2. 根据需要使用 FastJSON 进行对象的序列化与反序列化操作，本项目会自动配置相关类型处理器。

## 依赖要求

- FastJSON
- Spring Boot

## 许可证

本项目遵循 MIT 许可证。详情请查看项目根目录下的 LICENSE 文件。

## 贡献指南

如果您有兴趣为本项目做出贡献，请确保遵循项目的代码风格和提交规范。有关详细信息，请联系项目维护人员。

## 联系方式

如有任何问题或建议，请通过 Gitee 私信或项目讨论区进行交流。

---

感谢您使用 `lzh-1.8-fastjson-spring-boot-starter`，希望它能为您的开发工作带来便利！