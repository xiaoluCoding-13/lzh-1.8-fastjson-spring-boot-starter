# lzh-1.8-fastjson-spring-boot-starter

This project aims to provide convenient auto-configuration support for Spring Boot applications using FastJSON, with customized processing specially targeting the serialization and deserialization of certain data types.

## Features

- **Custom Deserializer**: Supports deserialization of `LocalTime` and `YearMonth` types.
- **Custom Serializer**: Supports serialization of `BigDecimal` by converting it to a string, as well as serialization of the `YearMonth` type.

## Module Structure

- `deserializer`: Contains implementation classes for deserializing `LocalTime` and `YearMonth`.
- `serializer`: Contains implementation classes for serializing `BigDecimal` and `YearMonth`.

## Usage

1. Add this project as a dependency to your Spring Boot project.
2. Use FastJSON for object serialization and deserialization as needed; this project will automatically configure the relevant type handlers.

## Dependency Requirements

- FastJSON
- Spring Boot

## License

This project is licensed under the MIT License. For details, please refer to the LICENSE file in the project root directory.

## Contribution Guidelines

If you are interested in contributing to this project, please ensure you follow the project's coding style and submission guidelines. For further information, please contact the project maintainer.

## Contact

For any questions or suggestions, please communicate via Gitee message or the project discussion area.

---

Thank you for using `lzh-1.8-fastjson-spring-boot-starter`, and we hope it brings convenience to your development work!