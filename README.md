# 在线电影院订票系统 · 同一张座位图，两场电影

[99源码网项目介绍与界面](https://ym.maptoface.com/archives/56735) · Spring Boot 2.1.4 / Spring Data JPA / FreeMarker / MySQL 5.7

在星河影院一号厅，下午场的三排三座和四座都不能点，晚场却可以一起选中。跟着下面的步骤，可以从一张 8 × 6 的座位图追到订单明细，再验证四张票的上限和不同场次的票价。所有影院、影片和订单均为本地示例。

![下午场初始座位图](docs/hall.png)

## 两个版本如何对照

99源码网另有[购票系统版本的界面与项目介绍](https://ym.maptoface.com/archives/59427)。两个版本使用相同的 21 张表和选座脚本，主要区别在页面文案、配色和启动后是否自动打开浏览器。这里统一维护一份脱敏代码与模拟数据，截图取自上方的在线电影院订票版本。无需重复导入数据库。

核对选座逻辑时，先选同一影厅的下午场和晚场，再比较同一个座位的状态。只比较座位号会把两场的订单混在一起。下文的两场数据可以直接用来检查这一点。

## 从空库启动

在本机安装 Maven、JDK 和 MySQL。演示环境使用 JDK 21、MySQL 5.7 和 Edge。老版本依赖仅适合隔离学习环境，请保持服务只监听本机。先在仓库根目录启动 MySQL 客户端（mysql --default-character-set=utf8 -u 用户名 -p），用有建库权限的账户执行以下命令。

~~~sql
CREATE DATABASE db_dp_movie CHARACTER SET utf8;
USE db_dp_movie;
SOURCE schema.sql
SOURCE demo.sql
SELECT id, start_time, new_price FROM bysj_cinema_hall_session;
~~~

确认得到两行，票价分别为 35 和 40。脚本显式指定主键，只需导入一次。已有同名数据库时请改用新的空库，并同步修改数据源 URL。为应用单独创建只访问该演示库的本地用户，配置文件在 src/main/resources/application.properties。

在 PowerShell 中从仓库根目录运行以下命令，按提示输入本机数据库凭据。

~~~powershell
$env:DB_USER = Read-Host 'MySQL 用户名'
$env:DB_PASSWORD = [Net.NetworkCredential]::new('', (Read-Host 'MySQL 密码' -AsSecureString)).Password
mvn -DskipTests package
java -jar target/movie-0.0.1-SNAPSHOT.jar
~~~

默认数据库地址为 127.0.0.1:3306，应用端口为 8081。看到 Started App 后直接打开下方链接，无需登录。演示海报由 run/photos/demo.png 提供，启动时工作目录要包含 run 文件夹。

## 用六张运行截图验证结果

1. 打开[下午场](http://127.0.0.1:8081/home/movie/select_seat?id=1)，对照顶部截图。第三排第 3、4 座不可选。按从左到右、从上到下的顺序，座位编号为 19、20。第 5 座也有订单记录，但订单已取消，可以重新选择。

2. 点击三排五座，核对侧栏的排号、座号与 35 元总价。

![已取消订单对应的座位重新可选](docs/single.png)

3. 加选三排六座，两张票共 70 元。

![相邻两座](docs/pair.png)

4. 加选七座和八座，再尝试四排一座。页面弹出最多四座的提示。关闭提示后共 140 元，第五张没有加入。

![四张票与合计金额](docs/limit.png)

5. 再点一次三排八座，侧栏应只留下三张票，合计 105 元。

![取消一个选择后的金额](docs/remove.png)

6. 打开[晚场](http://127.0.0.1:8081/home/movie/select_seat?id=2)，选三排三座和四座。晚场每张 40 元，两张共 80 元。刷新后本次勾选消失，因为尚未提交订单。

![同厅晚场选中下午场不可选的两座](docs/evening.png)

## 从页面追到数据库

在 src/main/java/com/bysj/movie 下找到 controller/home/HomeMovieController.java。选座入口根据场次 id 取影厅，按影厅查出完整座位表，再按场次查询未取消订单。订单明细给出具体座位编号。可以用下列查询单独核对数据。

~~~sql
SELECT o.cinema_hall_session_id AS session_id, o.status,
       i.cinema_hall_seat_id AS seat_id, s.y AS row_no, s.x AS col_no
FROM bysj_order o
JOIN bysj_order_item i ON i.order_id = o.id
JOIN bysj_cinema_hall_seat s ON s.id = i.cinema_hall_seat_id
WHERE o.cinema_hall_session_id = 1 AND o.status <> -1
ORDER BY seat_id;
~~~

预期返回 19 和 20。去掉状态条件后会多出 21。把场次改为 2 则查不到占座记录。模板 src/main/resources/templates/home/movie/select_seat.ftl 用 orderSeats 更新座位状态，seatClick 处理勾选，票价乘以选中数量得到合计。页面图例把待支付和已支付座位都显示为已售，不能据此统计营业额。

## 排查与使用范围

- 页面空白时先确认导入 demo.sql，再检查访问参数是场次 ID。测试数据按导入日期生成，跨日时仍可用上述直达链接复查。
- 数据库连不上时，确认环境变量与启动 Java 的终端一致。端口冲突可加启动参数 --server.port=8082，并同步修改浏览器地址。
- 本次仅验证选座页和本地计价。未附真实用户、管理员账号、完整后台权限数据、原站影片素材或短信及支付凭据。其他菜单可能缺少初始化数据或资源。请勿使用真实信息下单。
- 浏览器的四张限制无法证明并发安全。部署前需升级依赖，审查鉴权、上传和凭据处理，并在服务端验证价格、订单状态与同场次座位唯一性。

## 许可

99源码网自有代码按 [MIT](LICENSE) 授权。保留原作者署名，第三方库、字体和素材遵循各自声明与许可。
