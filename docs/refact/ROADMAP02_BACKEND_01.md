# UReport2 技术栈升级改造方案

## 项目背景
UReport2 是一款高性能的架构在 Spring 之上的纯 Java 报表引擎，通过迭代单元格可以实现任意复杂的中国式报表。本项目计划对其进行二次开发，但首先需要统一技术栈，避免因维护旧框架代码产生技术债务。

## 创建改造基线

本次后端改造工程编号：be20251203 .该编号计入ai上下文

### 后端（Java）
- **Java 版本**: 1.7（通过 maven-compiler-plugin 配置）
- **Spring 框架**: 4.3.11.RELEASE（spring-web, spring-jdbc）
- **构建工具**: Maven 3.x
- **核心依赖**:
  - Apache Commons Lang3 3.5
  - Commons BeanUtils Core 1.8.3
  - ANTLR4 Runtime 4.5.3（表达式解析）
  - dom4j 1.6.1（XML 处理）
  - iTextPDF 5.5.13（PDF 生成）
  - Apache POI 3.16（Excel 处理）
  - Google ZXing 3.3.1（二维码生成）
  - Apache Velocity 1.7（模板引擎）
  - Jackson 1.9.11（JSON 处理，已过时）
  - Servlet API 2.5


## 升级目标

### 后端升级目标
1. **Spring Boot 3.2**：提供现代化的 Spring 开发体验和更好的性能。
2. **JDK 21**：使用最新的 LTS 版本，获得语言特性和性能改进。
3. **依赖兼容性升级**：确保所有依赖（如 itextpdf、Apache POI 等）与新版本 Java 和 Spring Boot 兼容。

## 改造方案大纲

### 第一阶段：环境准备与兼容性评估
1. **建立基线测试套件**
   - 选取 5-10 个典型报表模板（包含简单表格、复杂中国式报表、图表、表达式等）。
   - 创建端到端自动化测试用例，覆盖报表设计器加载与保存、预览（HTML）、导出（PDF/Excel）、表达式计算等核心功能。
   - 使用 Maven Surefire Plugin 运行 JUnit 测试，记录执行时间和成功率，作为后续回归测试基准。
2. **依赖兼容性矩阵分析**
   - 使用 `/Users/houlu/workspace/middleware/apache-maven-3.6.3/bin/mvn -s /Users/houlu/workspace/middleware/apache-maven-3.6.3/conf/settings.xml dependency:tree` 分析当前依赖树，导出为依赖清单。
   - 对每个核心依赖检查与 JDK 21、Spring Boot 3.2.12 的兼容性，制定升级或替代方案。
   - 重点关注：iTextPDF、Apache POI、Velocity、Jackson、ANTLR、dom4j 等关键依赖。
   - 创建兼容性矩阵表格，标注每个依赖的目标版本、风险等级和应对措施。

### 第二阶段：依赖与框架升级规划
1. **Java 版本升级路径**
   - 直接升级：Java 21，一步到位。
   - 更新 Maven 编译器插件配置，调整源码和目标版本为21。
2. **Spring 框架迁移**
   - 直接升级：Spring Boot 3.2.12。
   - 将原有的 XML 配置迁移为 Java 注解配置，移除 `web.xml`。
3. **依赖库升级策略**
   - **基础工具包升级**：
     - Apache Commons Lang3 3.5 → 3.14.0
     - Commons BeanUtils Core 1.8.3 → Commons BeanUtils 1.9.4
     - Jackson 1.9.11 → Jackson 2.17.2（注意包名和 API 变更）
   - **核心功能库升级**：
     - iTextPDF 5.5.13 → 保持原版本（本次工程不升级）
     - Apache POI 3.16 → 5.3.0（需详细评估 API 变化，制定升级方案）
     - Google ZXing 3.3.1 → 3.5.3
     - ANTLR4 Runtime 4.5.3 → 4.13.0（需验证语法兼容性）
     - dom4j 1.6.1 → 2.1.4（仅升级版本，不替换）
   - **移除与替换**：
     - Apache Velocity 1.7 → 移除，替换为 Thymeleaf（作为 Spring Boot 默认模板引擎）
     - Servlet API 2.5 → Jakarta Servlet 6.0（Spring Boot 3.2 默认）
   - **日志框架统一**：
     - 统一使用 SLF4J 门面，实现使用 Logback（Spring Boot 默认）。

### 第三阶段：后端升级实施步骤
1. **建立基线测试套件**
   - 选取 5-10 个典型报表模板，创建端到端自动化测试。
   - 测试范围：报表设计器加载与保存、预览（HTML）、导出（PDF/Excel）、表达式计算。
2. **依赖兼容性矩阵分析**
   - 使用 `/Users/houlu/workspace/middleware/apache-maven-3.6.3/bin/mvn -s /Users/houlu/workspace/middleware/apache-maven-3.6.3/conf/settings.xml mvn dependency:tree` 分析当前依赖树。
   - 对每个依赖检查与 JDK 21、Spring Boot 3.2.12 的兼容性，制定升级/替代方案。
3. **分模块升级实施**
   - **ureport2-parent**：更新父 POM，定义 Spring Boot 父依赖和版本管理。
   - **ureport2-core**：升级 Java 版本、更新依赖、迁移 Spring 配置到注解方式。
   - **ureport2-console**：改造为 Spring Boot Starter，将 Velocity 模板替换为 Thymeleaf，移除 `web.xml`。
   - **ureport2-font**：更新依赖，确保与核心模块兼容。
4. **关键技术点实施方案**
   - **Apache POI 升级**：
     1. 编写版本对比测试，验证常用功能（创建 Workbook、设置样式、公式计算）。
     2. 修改不兼容的 API 调用，重点关注 `CellStyle`、`Font` 等方法变更。
     3. 运行现有报表导出测试，确保格式一致。
   - **Velocity 替换为 Thymeleaf**：
     1. 分析现有 `.vm` 模板文件，设计迁移路径。
     2. 引入 `spring-boot-starter-thymeleaf` 依赖。
     3. 将 Velocity 语法转换为 Thymeleaf 语法，保持输出一致。
   - **日志统一**：
     1. 排除其他日志框架依赖，引入 `spring-boot-starter-logging`。
     2. 配置 `logback-spring.xml`，保持与原有日志格式一致。
   - **ANTLR 升级**：
     1. 使用 ANTLR 4.13.0 重新生成解析器代码（`ReportLexer.java`、`ReportParser.java`）。
     2. 验证自定义 `ExpressionVisitor` 与新版生成代码的兼容性。

### 第四阶段：集成与测试
1. **前后端接口适配**
   - REST API 规范化，统一响应格式和错误处理。
   - 文件上传/下载兼容性测试，确保报表导入导出功能正常。
   - WebSocket 通信（如有）升级到最新标准。
2. **功能回归测试**
   - 报表设计功能完整性验证，包括单元格迭代、表达式计算等核心功能。
   - 报表导出（PDF/Excel）质量测试，确保格式正确。
   - 性能基准测试对比，确保升级后性能不低于原有水平。
3. **部署配置更新**
   - Spring Boot 应用配置优化，调整日志、监控等。

### 第五阶段：优化与文档（本次工程不执行）
1. **代码质量提升**
   - 引入静态代码分析（SonarQube 等），持续改进代码质量。
   - 提升单元测试覆盖率，确保核心逻辑可靠。
   - 性能优化专项，针对报表生成和渲染进行优化。
2. **开发体验改进**
   - 开发环境一键启动，提供 Docker Compose 配置。
3. **文档更新**
   - 使用 Springdoc OpenAPI 生成 API 文档。
   - 更新用户手册，反映新界面和功能。
   - 编写部署指南，适配新的部署环境。

## 重点注意事项

### 高风险区域
1. **PDF 生成兼容性**
   - iTextPDF 5.5.13 保持原版本（本次工程不升级），但需验证其在 JDK 21 和 Spring Boot 3.2 下的运行情况。
   - 记录潜在风险，作为后续专项升级任务。
2. **Excel 处理库升级**
   - Apache POI 3.16 升级到 5.3.0，API 有重大变化，需详细测试报表导出功能。
   - 实施步骤：
     - 编写版本对比测试，验证常用功能（创建 Workbook、设置样式、公式计算）。
     - 修改不兼容的 API 调用，重点关注 `CellStyle`、`Font` 等方法变更。
     - 运行现有报表导出测试，确保格式一致。
   - 注意 OOXML 格式支持，确保导出文件兼容主流办公软件。
3. **表达式引擎依赖**
   - ANTLR 4.5.3 升级到 4.13.0，需验证语法兼容性。
   - 实施步骤：
     - 使用 ANTLR 4.13.0 重新生成解析器代码。
     - 验证自定义 `ExpressionVisitor` 与新版生成代码的兼容性。
     - 运行表达式相关测试，确保解析无误。
4. **Spring Boot 迁移风险**
   - 从 Spring 4.3.11 迁移到 Spring Boot 3.2.12，配置方式变化大。
   - 实施步骤：
     - 将 XML 配置转换为 Java 注解配置。
     - 移除 `web.xml`，使用 Spring Boot 嵌入式容器。
     - 包名变更：`javax.*` → `jakarta.*`。

### 技术债务清理
1. **Velocity 模板引擎替换**
   - 移除 Apache Velocity 1.7，替换为 Thymeleaf（Spring Boot 默认模板引擎）。
   - 实施步骤：
     - 分析现有 `.vm` 模板文件，设计迁移路径。
     - 引入 `spring-boot-starter-thymeleaf` 依赖。
     - 将 Velocity 语法转换为 Thymeleaf 语法，保持输出一致。
2. **JSON 处理统一**
   - 淘汰 Jackson 1.9.11，升级到 Jackson 2.17.2。
   - 注意包名和 API 变更：
     - `org.codehaus.jackson` → `com.fasterxml.jackson`
     - 调整代码中的导入和 API 调用。
3. **日志框架统一**
   - 统一使用 SLF4J 门面，实现使用 Logback（Spring Boot 默认）。
   - 实施步骤：
     - 排除其他日志框架依赖，引入 `spring-boot-starter-logging`。
     - 配置 `logback-spring.xml`，保持与原有日志格式一致。
4. **dom4j 版本升级**
   - dom4j 1.6.1 升级到 2.1.4，仅升级版本，不替换为其他 XML 解析库。
   - 验证升级后与现有代码的兼容性。

### 构建与部署
1. **Maven 多模块结构调整**
   - 考虑简化模块依赖关系，优化构建顺序，提升构建速度。

## 下一步建议

1. **立即行动项**：
   - 建立当前版本的完整测试基线，确保后续升级可验证。
   - 创建详细的依赖升级矩阵，明确每个依赖的目标版本和风险。
   - 评估 iTextPDF 和 Apache POI 升级的具体影响，制定应对方案。

2. **短期目标（1-2 周）**：
   - 完成 Java 版本升级到 11 或 17 的可行性验证。
   - 开始 Spring Boot 基础框架搭建，创建原型验证关键技术选型。

3. **中期目标（1-2 月）**：
   - 后端核心功能迁移完成，确保报表引擎核心逻辑正确。

此方案为后端改造专属方案，根据roadmap01.md文档中剔除了前端部分
