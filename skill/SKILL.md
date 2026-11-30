---
name: spring-boot-restful-api
description: 本工程（Spring Boot + MyBatis 分层结构与 RESTful 接口）的统一编码规范：包职责、命名、Lombok 用法、REST 路径与状态码、DTO/VO/Entity 边界、Swagger 分组、异常与统一返回、注释写法。写或改这个项目的后端代码时按此规范执行；其它技术栈或非接口类代码不适用。
metadata:
  short-description: 团队统一的接口与代码规范
---

# 后端编码规范（Spring Boot + MyBatis）

这份规范约束本工程所有新增和修改的后端代码，目的是让团队产出的代码在结构、命名、接口设计和注释上保持一致。

根包为 `com.attraction`，工程换了根包就整体替换下文出现的包路径。

## 一、包职责

| 包 | 职责 | 允许依赖 |
| --- | --- | --- |
| `controller` | 接收参数、触发校验、调用 service、返回结果 | service、dto、vo |
| `dto` | 接口入参对象，带校验注解 | 无 |
| `vo` | 接口出参对象与统一返回体 | 无 |
| `entity` | 数据库表映射对象 | 无 |
| `service` | 业务接口，实现类放 `service/impl` | —— |
| `mapper` | 数据访问接口，SQL 在 `resources/com/attraction/mapper/` 下 | entity |
| `exception` | 业务异常、错误码、全局异常处理 | enums |
| `enums` | 业务状态与类型枚举 | 无 |
| `constants` | 常量 | 无 |
| `config` | 配置类（MyBatis、Swagger、跨域、线程池、Web 配置） | properties |
| `properties` | `@ConfigurationProperties` 绑定类 | 无 |
| `utils` | 无状态工具方法 | 无 |
| `annotation` | 自定义注解定义 | 无 |
| `aop` | 切面实现 | annotation、exception、utils |
| `filter` | Servlet 过滤器 | utils |
| `interceptor` | Spring MVC 拦截器 | utils |

分层边界：

- Controller 不注入 mapper，不写业务分支和 SQL，不做 entity 转换。
- Service 是唯一能同时接触 mapper 与 dto/vo 的层。
- Mapper 接口只声明数据访问方法，不写业务判断。
- `entity` 不直接返回给前端，接口出参一律用 `vo`。

## 二、一个模块一个类

一个业务模块固定由这几个类组成，接口与实现一一对应，不合并、不拆分：

| 角色 | 示例 | 数量 |
| --- | --- | --- |
| Controller | `AttractionController` | 每类接口 1 个 |
| Service 接口 | `AttractionService` | 1 个 |
| Service 实现 | `AttractionServiceImpl`（`@Service`） | 1 个，与接口一一对应 |
| Mapper 接口 | `AttractionMapper` | 1 个 |
| Mapper XML | `AttractionMapper.xml` | 1 个，与方法一一对应 |

- 一个 Controller 只放同一类业务接口，标注同一个 Swagger 分组；不同业务不塞进同一个 Controller。
- Service 必须先写接口再写实现，实现类加 `@Service`，不放逻辑到 Controller。
- 不为一个方法单独建实现类，也不让一个实现类同时实现多个业务接口。

## 三、命名与 Lombok

| 类型 | 规则 | 示例 |
| --- | --- | --- |
| Controller | 资源名 + `Controller` | `AttractionController` |
| Service | 资源名 + `Service`，实现类 `资源名 + ServiceImpl` | `AttractionService`、`AttractionServiceImpl` |
| Mapper | 资源名 + `Mapper` | `AttractionMapper` |
| 入参 | 场景 + `DTO` | `AttractionCreateDTO`、`AttractionUpdateDTO`、`AttractionQueryDTO` |
| 出参 | 场景 + `VO` | `AttractionVO`、`AttractionDetailVO` |
| 实体 | 表名对应的单数名词 | `Attraction` |
| 枚举 | 业务含义 + `Enum` | `AttractionStatusEnum` |
| 常量 | 领域 + 含义 | `AttractionConstants.DEFAULT_PAGE_SIZE` |

Lombok 用法（全工程统一）：

- entity、dto、vo、统一返回体、分页体一律加 `@Data`，不手写 getter、setter、toString、equals、hashCode。
- 需要依赖注入的类（Controller、ServiceImpl）用 `@RequiredArgsConstructor` + `private final`，不手写构造器，不用 `@Autowired` 字段注入。
- 枚举用 `@Getter`，不手写 get 方法；枚举不用 `@Data`。
- 返回值只有固定字段的简单结构可以加 `@Builder`，但对外暴露的对象仍然保留 `@Data`。

方法名用业务动词，不用 `doXxx`、`handleXxx` 这类空泛命名：`create`、`update`、`removeById`、`getDetail`、`pageQuery`、`existsByName`、`countByStatus`。

变量用小驼峰，常量用大写下划线。

## 四、RESTful 接口

- 前缀统一 `api/v1`，资源用复数名词，全小写，多词用连字符：`/api/v1/attractions`、`/api/v1/scenic-spots`。
- 动作用 HTTP 方法表达，路径里不出现 `get`、`add`、`save`、`update`、`delete`、`list`、`query` 这类动词。
- 资源标识用路径变量，筛选条件用 query 参数，请求体只用于新增和更新。

| 操作 | 方法与路径 | 成功状态码 |
| --- | --- | --- |
| 分页/条件查询 | `GET /api/v1/attractions` | 200 |
| 查询详情 | `GET /api/v1/attractions/{id}` | 200 |
| 新增 | `POST /api/v1/attractions` | 201 |
| 全量更新 | `PUT /api/v1/attractions/{id}` | 200 |
| 局部更新 | `PATCH /api/v1/attractions/{id}` | 200 |
| 删除 | `DELETE /api/v1/attractions/{id}` | 204 |
| 子资源查询 | `GET /api/v1/attractions/{id}/comments` | 200 |

- 分页参数固定为 `pageNum`（从 1 开始）和 `pageSize`，返回总条数与当前页数据；排序统一 `sortBy` + `sortOrder`（`asc`/`desc`）。
- 批量删除沿用工程已有写法；没有先例时统一用 `DELETE /api/v1/attractions?ids=1,2,3`，不另造风格。
- 错误状态码：参数非法 400，资源不存在 404，唯一键冲突 409，未登录 401，无权限 403，服务端异常 500。业务错误通过 `BizException` 抛出，由全局处理器转换。
- 新增返回 201 并携带新主键，删除返回 204 且不带响应体，其余接口统一 200 加 `Result<T>` 包装。
- 控制器类上写 `@RestController` 与 `@RequestMapping("api/v1/attractions")`，方法上只写 `@GetMapping`、`@PostMapping` 等，不重复前缀。

## 五、Swagger 分组

每个 Controller 必须在 Swagger 里标明自己属于哪一类接口，分组名用业务名称，不用模块拼音或包名。

- Swagger2（springfox）：类上加 `@Api(tags = "景点管理")`，方法上加 `@ApiOperation("分页查询景点列表")`，需要细分时用 `@ApiOperation(value = "...", notes = "...")`。
- OpenAPI3（springdoc）：类上加 `@Tag(name = "景点管理")`，方法上加 `@Operation(summary = "分页查询景点列表")`。
- 一个 Controller 一个分组，同一模块的所有接口都挂在同一个 tag 下；不要给每个方法单独起 tag。
- 返回体、入参对象上的字段说明用 `@ApiModelProperty("...")`（springfox）或 `@Schema(description = "...")`（springdoc），与 Javadoc 字段注释保持一致。
- Swagger 注解是 Javadoc 之外的补充，原有中文 Javadoc 不能省。

## 六、参数校验与数据边界

- 入参一律是 DTO，校验注解写在 DTO 字段上（`@NotNull`、`@NotBlank`、`@Size`、`@Min`、`@Pattern`、`@Email`），Controller 用 `@Valid`（类级分组校验用 `@Validated`）。
- 查询条件单独建 `XxxQueryDTO`，不把分页字段散落在方法参数里。
- entity 与 dto/vo 的转换在 service 内完成，字段逐个赋值或使用工程已有的转换工具，不用反射式整体拷贝掩盖字段差异。
- 不信任前端传入的主键、创建时间、更新时间、删除标记，这些由后端或数据库填充。
- 出参不暴露数据库内部字段（如 `deleted`、内部状态码），需要时在 VO 里转换成可读值。

## 七、注释

- 注释用中文，说明意图与约束，不复述代码。
- 类注释一句话说明职责：`/** 景点管理接口。 */`。
- Controller 端点、Service 接口方法、Mapper 接口方法必须有完整 Javadoc：`@param` 逐个参数一行并说明含义与约束，`@return` 说明返回值，可能抛业务异常时写 `@throws`。
- 实现类覆写方法用 `/** {@inheritDoc} */`，有额外行为时补一两句。
- 私有方法写短注释说明目的；枚举每个值和常量逐个加注释。

```java
/**
 * 分页查询景点列表。
 *
 * @param query 查询条件，包含关键字、状态与分页参数
 * @return 当前页景点数据及总条数
 * @throws BizException 分页参数非法时抛出
 */
PageResult<AttractionVO> pageQuery(AttractionQueryDTO query);
```

## 八、异常与统一返回

- 除删除接口返回 204 空体外，所有接口返回统一包装 `Result<T>`（放 `vo` 包，已有实现直接复用），包含 `code`、`message`、`data`，用 `@Data` 生成访问方法。
- 失败只抛 `BizException(ErrorCode.XXX)`，不用返回 `null` 表示失败，不在 Controller 写 try-catch。
- 错误码集中在 `enum ErrorCode`，命名如 `ATTRACTION_NOT_FOUND`，每个枚举值带中文说明。
- 全局处理器 `@RestControllerAdvice` 统一处理 `BizException`、参数校验异常（`MethodArgumentNotValidException`、`ConstraintViolationException`）和兜底异常；兜底异常记录日志但不把堆栈返回前端。
- 写操作加 `@Transactional(rollbackFor = Exception.class)`，事务方法内不吞异常。

## 九、数据访问

- Mapper 接口加 `@Mapper`（或在启动类统一 `@MapperScan`，跟随工程现有做法），XML 放 `resources/com/attraction/mapper/`。
- XML 中 `namespace` 为接口全限定名，`resultMap` 显式映射字段，不用 `SELECT *`。
- 多条件查询用 `where` + `if` 动态拼接；批量操作和 `IN` 查询用 `foreach`；参数多于一个时用 `@Param` 对齐 XML。
- 逻辑删除表的所有查询、更新、删除语句都带上 `deleted = 0` 条件。
- 分页用工程已有的分页方式（PageHelper 或 `LIMIT`），不取全表再在 Java 里截断。

## 十、常量与配置

- 业务状态、类型用枚举，不用裸数字和魔法字符串。
- 固定值（分页默认大小、路径前缀、超时时间）放 `constants`；可外部调整的配置放 `properties` + `application-{dev|pro}.properties`，通过 `@ConfigurationProperties` 绑定。
- Swagger 配置类放 `config`，扫描包与接口前缀和实际代码保持一致。
- 环境相关配置不进代码，不提交真实密钥。

## 十一、测试

- 测试类放在 `src/test/java` 下与被测类相同的包，命名 `XxxTests`。
- 需要数据库的测试用测试库或 `@MybatisTest`，不连开发库。
- 重点覆盖 service 的业务规则：唯一性校验、状态流转、分页边界、不存在资源的分支，不为简单 getter/setter 写测试。

## 十二、提交前自检

- 路径、方法、状态码符合第四节，路径里没有动词。
- 分层没有越界：Controller 无 SQL 和业务分支，Service 无 HTTP 对象，Mapper 无业务逻辑。
- 一类接口一个 Controller，一个 Service 接口配一个 `@Service` 实现类。
- Controller 类上有 Swagger 分组注解（`@Api(tags)` 或 `@Tag`），分组名是业务名称。
- POJO 用 `@Data`，没有手写 getter/setter；枚举用 `@Getter`。
- 接口出参是 VO，入参是 DTO 且带校验。
- 每个对外方法有完整中文 Javadoc，`@param` 覆盖全部参数。
- 异常通过 `BizException` 抛出，错误码已登记并有注释。
- Mapper 接口方法与 XML `id` 一一对应，字段与 `resultMap` 一致。
- import 与工程 Spring Boot 版本一致（Boot 3 用 `jakarta.*` 和 `@Tag`，Boot 2 用 `javax.*` 和 `@Api`）。
- 新增的枚举、常量都有注释。
- 业务分支有对应测试覆盖，测试跑得通。

## 参考

- 符合本规范的一次完整实现（entity、mapper、XML、DTO、VO、service、impl、controller、错误码、Swagger 注解）：[references/example-attraction-crud.md](references/example-attraction-crud.md)。写代码需要骨架对照时再读。

