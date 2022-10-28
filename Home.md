# Nacos 1.4.4 适配虚谷数据库手册
适配源码: https://github.com/Roger0917/nacos
详细适配源码可拉取项目查看git提交日志文件变更

## 1. clone Nacos源码，切换tag至1.4.4 新建虚谷分支

## 2. 修改主pom.xml 添加虚谷驱动版本号以及依赖

```xml
<xugu-jdbc.version>12.0.0</xugu-jdbc.version>

 <dependency>
    <groupId>com.xugu</groupId>
    <artifactId>cloudjdbc</artifactId>
    <version>${xugu-jdbc.version}</version>
 </dependency>
```


## 3. nacos-sys模块

主要修改了

1. EnvUtil类添加虚谷数据库类型以及方法isExternalDB，如下所示

```java 
public static final String DATABASE_XUGU = "xugu";
```
<img src="https://angela-di.oss-cn-shenzhen.aliyuncs.com/xugu-wiki/nacos-1.4.4-xugu/1.png" />

## 4. nacos-config模块

1. ExternalDataSourceProperties类添加属性jdbcDriverName以及set方法，build方法修改如下所示

<img src="https://angela-di.oss-cn-shenzhen.aliyuncs.com/xugu-wiki/nacos-1.4.4-xugu/2.png" >
   

2. PropertyUtil类
相关位置替换为以下代码
```java
setUseExternalDB(EnvUtil.isExternalDB(getString("spring.datasource.platform", "")))
```

3. DumpService dumpOperate方法修改为如下
```java
 Runnable clearConfigHistory = () -> {
                LOGGER.warn("clearConfigHistory start");
                if (canExecute()) {
                    try {
                        Timestamp startTime = getBeforeStamp(TimeUtils.getCurrentTime(), 24 * getRetentionDays());
                        LOGGER.warn("clearConfigHistory, getBeforeStamp:{}, pageSize:{}", startTime);
                        persistService.removeConfigHistory(startTime);
                    } catch (Throwable e) {
                        LOGGER.error("clearConfigHistory error : {}", e.toString());
                    }
                }
            };
           
```

4. PersistService.java removeConfigHistory方法删除limitSize参数(虚谷暂不支持delete limit)
   
5. ExternalStoragePersistServiceImpl removeConfigHistory方法修改为如下

```java
public void removeConfigHistory(final Timestamp startTime) {
        String sql = "delete from his_config_info where gmt_modified < '"+startTime+"' ";
        ExternalXuguStoragePaginationHelperImpl<ConfigInfo> paginationHelper = (ExternalXuguStoragePaginationHelperImpl<ConfigInfo>) createPaginationHelper();
        try {
            paginationHelper.updateLimitWithResponse(sql);
        } catch (CannotGetJdbcConnectionException e) {
            LogUtil.FATAL_LOG.error("[db-error] " + e.toString(), e);
            throw e;
        }
    }
```
6. 添加ExternalXuguStoragePaginationHelperImpl类，添加方法updateLimitWithResponse
```java
public int updateLimitWithResponse(final String sql) {
        String sqlUpdate = sql;

        if (isDerby()) {
            sqlUpdate = sqlUpdate.replaceAll("LIMIT \\?", "OFFSET 0 ROWS FETCH NEXT ? ROWS ONLY");
        }
        try {
            return jdbcTemplate.update(sqlUpdate);
        } finally {
            EmbeddedStorageContextUtils.cleanAllContext();
        }
    }
```
7. 有// Unique constraint conflict注释的方法catch块添加UncategorizedSQLException异常捕获，因为MySQL的唯一值约束抛出的为DataIntegrityViolationException类型异常，而虚谷的唯一值约束SQLException被Spring包装成了UncategorizedSQLException，例如insertOrUpdate方法修改代码如下
```java
public void insertOrUpdate(String srcIp, String srcUser, ConfigInfo configInfo, Timestamp time,
            Map<String, Object> configAdvanceInfo, boolean notify) {
        try {
            addConfigInfo(srcIp, srcUser, configInfo, time, configAdvanceInfo, notify);
        } catch (DataIntegrityViolationException | UncategorizedSQLException ive) { // Unique constraint conflict
            updateConfigInfo(configInfo, srcIp, srcUser, time, configAdvanceInfo, notify);
        }
    }
```
8. pom.xml 添加依赖以及仓库地址
   
```xml
 <dependency>
    <groupId>com.xugu</groupId>
    <artifactId>cloudjdbc</artifactId>
 </dependency>
```   

```xml
<repositories>
    <repository>
        <id>maven-public</id>
        <url>http://192.168.2.144/repository/maven-public</url>
    </repository>
</repositories>
```

## 4. nacos-console模块

1. application.properties将mysql相关jdbc配置信息替换为虚谷，如下图所示

<img src="https://angela-di.oss-cn-shenzhen.aliyuncs.com/xugu-wiki/nacos-1.4.4-xugu/3.png" />

2. NacosRoleServiceImpl.java以及NacosUserDetailsServiceImpl.java修改Integer.MAX_VALUE为1000000(虚谷不支持limit Integer最大值)

## 5. nacos-core模块

StartingApplicationListener.java类 judgeStorageMode方法修改以下代码
```java
boolean useExternalStorage = (EnvUtil.isExternalDB(env.getProperty("spring.datasource.platform", "")));

```


## 6. nacos-distribution模块
1. 添加nacos-xugu.sql
2. 删除nacos-mysql.sql
3. 修改application.properties和application.properties.example，同理nacos-console模块

## 7. 打包启动Nacos
执行以下命令，distribution/target目录下会生成发布程序包，先启动一个虚谷数据库实例，参照application.properties.example修改application.properties JDBC相关参数，./start.sh -m standalone 启动Nacos，集群模式启动参考Nacos官方文档
```shell
mvn -Prelease-nacos -Dpmd.skip=true -Dcheckstyle.skip=true -Drat.skip=true -Dmaven.test.skip=true clean install -U
```