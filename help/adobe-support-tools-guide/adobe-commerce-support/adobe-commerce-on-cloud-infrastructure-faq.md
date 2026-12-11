---
title: Adobe Commerce on cloud基础架构常见问题解答
description: 查找有关Adobe Commerce云基础架构的常见问题解答，包括服务升级、维护、备份、扩展和支持。
feature: Support, Roles/Permissions, Tools and External Services, Admin Workspace, Iaas, Marketing Tools
feature-set: Commerce
solution: Commerce
TQID: 'https://experienceleague.adobe.com/VIaRuZRC8RszH4aBY7aa9zuS6JfdP-NwG859kUOcEGM'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: 1e0ea71a-a210-5748-9b0f-c02c2ef6a746
    internal-label: Workflows
  - id: 498495a2-cf39-51d9-b3fa-0013e205931b
    internal-label: Marketing
  - id: 68e23950-998e-54c9-b633-64f802aa0fea
    internal-label: Migration
  - id: c9e8aacc-3520-5f37-83f1-3025bd0e798b
    internal-label: Database
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
  - id: f1299f18-ec4b-4531-b2a2-df3b94ff9a68
    internal-label: User management
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: dd7253dcf6809b75380f20a86c8ef5a279f77944
workflow-type: tm+mt
source-wordcount: '4507'
ht-degree: 0%
---

## Adobe Commerce on cloud基础架构常见问题解答

查找有关云基础架构上Adobe Commerce的服务升级、维护、容量和连接的常见问题解答。 要求和潜在停机时间因项目、环境和请求的更改而异。 在进行更改之前，请通过Adobe Commerce支持确认任何所需的维护窗口和后续步骤。

### &#x200B;1. 请求和计划更改

#### 如何请求服务安装或升级？

对于Pro暂存和生产，请提交Adobe Commerce支持票证，其中包含：

- 您的项目和环境。
- 要更改的服务，例如MariaDB、Redis/Valkey、OpenSearch或RabbitMQ，以及请求的版本。
- 更新的项目配置文件。
- 对于生产，首选维护时段为UTC。

Adobe处理基础设施方面的变更。 您的团队必须根据需要更新`.magento/services.yaml`和`.magento.app.yaml`，然后部署项目配置以使更改生效。

请参阅[配置服务](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/configure/service/services-yaml)。

#### 我可以提前安排一次专业测试服务更改吗？

没有。 根据需要处理专业暂存更改，而不是像生产那样提前计划。

#### Pro Production服务升级需要多少通知？

应至少提前48个工作小时通知Adobe基础架构。

- 请求UTC格式的首选维护时段。
- 等待Adobe支持的最终确认，然后再考虑计划的更改。
- Adobe建议在更改期间使用维护模式。

请参阅[更新服务最佳实践](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/implementation-playbook/best-practices/maintenance/update-services)。

### &#x200B;2. 服务升级和应用程序职责

#### Adobe会升级哪些内容？我的团队会升级哪些内容？

Adobe在Pro暂存和生产中升级基础设施服务，如MariaDB、Valkey/Redis、OpenSearch和RabbitMQ。 对于服务版本升级，请使用目标版本更新`.magento/services.yaml`。 在Pro Staging和Production上，仅更改此文件不会应用服务版本更改。 查看[.magento/services.yaml示例](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml)。 您的团队通过`.magento.app.yaml`和编辑器依赖项通过`composer.json`和`composer.lock`管理PHP版本，包括依赖项更新。 您的团队还负责升级Commerce应用程序和扩展，以及部署所需的应用程序和项目配置更改。

在生产环境中升级服务之前，请在非生产环境（如Pro Staging）中测试升级。

#### 一次可以升级多项服务吗？

是的。 MariaDB、Redis/Valkey、OpenSearch和RabbitMQ等多项服务可以在一个生产维护窗口中升级。

- 顺序取决于版本兼容性。
- 某些数据库升级需要首先升级操作系统。
- 在Pro Staging中测试组合更改，然后通过Adobe支持确认生产计划和维护窗口。

请参阅[升级Commerce版本](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version)。

#### 我可以自行升级专业集成中的服务吗？

是的。 Pro Integration中的服务升级为自助服务。

1. 更新`.magento/services.yaml`中的服务版本。
1. 对`.magento.app.yaml`进行任何必需的更改。
1. 提交更改并将其部署到集成环境。

使用与您的Adobe Commerce版本兼容的服务版本。

#### RabbitMQ升级是否会保留排队消息？

没有。 无法保证待处理消息在RabbitMQ升级后仍然可用，并且可能需要重新创建队列本身。 在升级之前，让用户完成处理，使队列为空，然后启用维护模式并停止cron，从而不会添加新消息。 升级后，重新部署环境以重新创建队列，然后确认您的使用者正在运行并再次处理消息。

#### OpenSearch升级是否会保留搜索数据？

您的产品和目录数据是安全的，因为它存储在Commerce数据库中，而不是OpenSearch中。 但是，搜索索引无法可靠地转移，必须在升级后使用完全重新索引进行重建。 在重新索引完成之前，搜索和类别结果中可能缺少产品，因此请安排在非高峰时间升级和重新索引。 重新索引时间取决于目录大小，从小目录的分钟数到大目录的几小时数不等。

请参阅[设置OpenSearch服务](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/configure/service/opensearch)。

#### 从Redis迁移到Valkey时，是否会保留我的会话和缓存？

没有。 将交换机视为正在创建新的缓存。 现有的缓存和会话数据无法保证保留，并且用户在迁移后将被注销。 针对低流量窗口规划更改。

请参阅[设置Valkey服务](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/configure/service/valkey)。

### &#x200B;3. 停机时间和升级准备

#### 是否保证零停机时间？

没有。 Adobe不保证服务升级的零停机时间。 规划一个维护时段，留出时间进行更改、部署、任何所需的重新索引和验证。

#### 在生产升级期间必须向谁提供该服务？

团队或实施合作伙伴的工程师必须在计划的生产升级窗口中保持在线状态并可供使用，以便与Adobe支持团队协调、启用维护模式并根据需要进行部署，以及验证关键应用程序和业务工作流。 在低流量期间进行计划或启用维护模式不会取代此要求。

查看升级期间的[客户可用性](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version#customer-availability-during-upgrades)。

#### 店面和管理员是否仍然可用？

对于计划的服务更改，与Adobe支持团队协调在工作开始前启用维护模式。 启用维护模式后，客户无法访问店面。 服务重新启动或部署也可能会影响管理员访问权限。 通过Adobe支持确认预期的影响。 更改后，在禁用维护模式之前验证店面、管理员和关键工作流。

#### 服务升级需要多长时间？

升级持续时间不保证。 以下估计值可帮助您进行规划：

- **数据库备份：**&#x200B;大约30分钟到1.5小时，具体取决于数据库大小。
- **一个生产服务升级，例如MariaDB：**，在维护模式下大约1到1.5个小时。
- **在一个维护时段内，涉及MariaDB、Redis/Valkey、OpenSearch和RabbitMQ：**&#x200B;的组合服务更改可能需要几个小时。 您的团队将管理任何PHP版本更改、编辑器依赖项更新、Commerce应用程序和扩展升级，以及所需的项目配置更改，从而协调部署与服务更改。
- **操作系统升级（如果需要）：**&#x200B;每个节点约1小时。 维护模式可能需要提前2到3小时开始。

这些只是估计，而非保证。 使用暂存升级的时间来帮助规划生产。 生产服务升级需要提前通知；请参阅上面的[计划要求](#how-much-notice-is-needed-for-a-pro-production-service-upgrade)。

#### 服务升级后应该做什么？

确保`.magento/services.yaml`反映升级的服务版本，并且`.magento.app.yaml`包含任何必需的关系或应用程序配置更改。 如果您已经为升级请求更新了这些文件，请验证它们是否与完成的更改匹配。

在Adobe完成服务更改后部署环境，即使Commerce应用程序版本未发生更改也是如此。 对于OpenSearch，计划完全重新索引。 对于RabbitMQ，请重新部署以重新初始化消息队列。 然后，让您的团队先测试店面、管理员和关键应用程序工作流，然后再考虑升级完成。

请参阅[升级Commerce版本](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version)。

### &#x200B;4. 操作系统维护

此部分介绍了标准云基础架构操作系统维护流程。 AMS客户遵循不同的流程，自2026年5月起生效。 有些Ultimate项目可能会作为例外遵循AMS流程；这是特定于项目的，不应假定。 通过Adobe Commerce支持，为您的项目确认适用的流程、计划和通知时间线。

#### 如何处理操作系统升级？

在标准流程下，Adobe执行与操作系统相关的例行操作系统包、次要服务以及安全更新。 时间安排和提前通知取决于适用的流程和环境；Adobe支持部门会确认项目的维护时段。

- 暂存升级和生产升级分开计划。
- 升级持续时间取决于适用的流程、项目配置和群集大小；Adobe支持部门将确认项目的估计值。
- 总持续时间取决于集群的大小。

#### 操作系统升级是否会通知我？

Cloud帐户所有者会收到高级电子邮件通知。 适用的通知前置时间取决于产品和环境；确认与Adobe支持部门的预期通知和完成通信。

#### 我可以跳过或重新计划操作系统升级吗？

日常维护是必需的。 如果建议的日期发生冲突，请联系Adobe支持以讨论是否提供其他计划；选项取决于适用的流程，并且不保证提供。

#### 哪些包已更新？

出于安全原因，Adobe不共享特定包详细信息。 所有更新都根据Adobe Commerce系统要求进行验证。

请参阅[系统要求](https://experienceleague.adobe.com/zh-hans/docs/commerce-operations/installation-guide/system-requirements)。

### &#x200B;5. 备份和恢复

#### 服务升级是否可以按需回滚？

降级或回滚是非标准的，被认为是最后的手段。 Adobe在评估风险和恢复计划后会审查它在技术上是否可行和适当；提交支持工单以讨论各种选项。 降级数据库服务最初是空的，因此您的团队必须从客户创建的数据库备份或转储中恢复数据。 在升级之前，请创建和验证数据库和代码备份，并启用与Adobe支持部门协调的维护模式。

请参阅云上的[备份（快照）：常见问题解答](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/faq/backup-snapshot-on-cloud-faq#preparing-for-an-upgrade)。

#### 如何创建手动备份？

对于Starter and Pro集成，请从Cloud Console创建手动备份，或从Cloud CLI创建快照。 您必须具有环境的[管理员角色](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/project/user-access)。 手动备份可以在7天内恢复。

对于Pro Staging和Production ，在需要单独的手动数据库备份时创建一个数据库转储。 您的团队负责创建和还原数据库转储；Adobe/Platform不执行这些客户管理的转储/还原操作。 请参阅[备份数据库](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/storage/database-dump)。

您还可以直接在Pro Staging和Production群集上备份代码。 以下命令从列出的应用程序和项目路径在`var/support`下创建压缩存档，但不包括`pub/media`。 它不会备份数据库；如果需要，请创建单独的数据库转储。 在依赖存档之前，请查看项目中包含的路径和排除项。 在终端中运行命令，针对要包含或排除的文件夹或路径调整该命令：

```bash
mkdir -p var/support
/usr/bin/nice -n 15 /bin/tar -czhf var/support/code-$(date +"%Y%m%d%H%M%p").tar.gz app bin composer.* dev lib pub/*.php pub/errors setup vendor --exclude='pub/media'
```

请参阅[备份管理](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/storage/snapshots)。

#### 如何请求从自动备份中恢复？

如果灾难恢复备份可用于Pro Staging或Production ，请打开Adobe Commerce支持案例以请求恢复。 包括项目ID、环境、请求的备份日期和时间（UTC时区）以及恢复原因。 Adobe支持将审查请求，确认可用的备份详细信息，并协调检索。 这些灾难恢复备份不能替代您自己的经验证的升级前备份。

#### 数据库备份或还原需要多长时间？

数据库转储所需的时间取决于数据库大小和环境。 安排在非高峰时间进行生产转储，并留出足够的完成时间。 在转储期间，应用程序将置于维护模式，队列使用者停止，并且cron作业被禁用。 计划暂停这些函数，直到转储完成。

对于符合条件的手动快照恢复，Experience League提供了从大约1小时（对于60 GB的数据库）到5小时（对于200 GB以上的数据库）的示例。 这些是恢复估计值，而不是保证，而且手动快照恢复不适用于Pro暂存或生产。

请参阅[备份数据库](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/storage/database-dump)。

### &#x200B;6. 容量、存储和自动扩展

#### 我的集成环境很慢。 我可以增加其容量吗？

如果您使用标准规模的专业集成环境，则可以通过Adobe Commerce支持请求升级到增强集成。

增强型集成可提供更多资源，但可能无法解决所有性能问题。 该好处取决于应用程序的资源要求。 有关集成环境性能实践，请参阅[集成环境指南](https://experienceleague.adobe.com/zh-hans/docs/commerce-cloud-service/user-guide/architecture/starter-architecture?lang=en#integration-environment)。

请参阅[集成环境增强请求](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-27242)。

#### 什么是Pro Staging和Production的大型？

此处介绍的放大过程适用于Pro Staging和Production群集容量。 对于Pro Integration，请使用上述增强集成请求。 升级会增加现有群集的vCPU和大小；但不会添加节点。 大型文件需要先获得额外的批准，Adobe才能进行更改，这可能会增加时间，因此请尽早提交请求。

#### 如何请求临时增加vCPU？

提交支持票证，其中包含：

- 环境。
- 目标大小（如果已知）。
- 以UTC表示的开始和结束日期和时间。

Adobe会将增加和返回计划为原始大小，并询问您进行确认。

#### 我如何准备假期或季节性流量高峰？

请在活动开始前很早地请求增加容量。 提交支持票证，其中具有以vCPU为单位请求的目标容量或群集大小、环境以及以UTC为单位的请求开始和结束日期和时间。 包含您的预期流量和事件详细信息，以帮助Adobe评估该请求。 Adobe协调并应用临时增加，然后计划恢复到原始容量。 增加会使用您的许可超量容量。

计划的容量增加作为P2请求处理，而不是P1。 如果需要延长增加时间，请在现有结束日期到达之前请求一个较晚的结束日期。

#### 如何启用自动缩放？

可用性取决于您的体系结构：

- **水平自动缩放**&#x200B;添加或删除Web节点。 它需要可扩展体系结构，适用于Pro 48或更高版本的群集。
- **垂直自动缩放**&#x200B;调整现有节点的大小。 它在标准Pro和扩展体系结构上提供。

若要请求启用，请提交支持票证，联系原因为&#x200B;**基础架构更改请求**。 Adobe在暂存环境中启用自动缩放功能以进行负载测试，然后在商定的日期和时间在生产中启用自动缩放功能。

启用自动缩放后，出站流量将来自服务节点IP。 相应地更新第三方允许列表。 在计划的高流量活动之前继续请求容量。

查看[缩放的体系结构](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/architecture/scaled-architecture)和[自动缩放](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/architecture/autoscaling)。

#### 水平自动缩放启用需要多长时间，以及什么会触发缩放？

水平自动缩放需要可缩放的体系结构，适用于Pro 48或更高版本的群集。 通过Adobe Commerce支持请求启用受众。

启用通常需要1到2个工作日。 Adobe先在暂存环境中启用它以进行负载测试，然后与您协调生产启用。

启用后：

- **添加的节点：**&#x200B;所有活动Web节点的CPU/核心在1分钟内都以75%的容量递增，流量在连续5分钟内增加20%。
- 已删除&#x200B;**个节点：所有活动Web节点上的**&#x200B;个CPU/核心以60%的加载速度加载20分钟。 节点会按照其添加顺序进行删除。

触发缩放事件后，新节点将无法立即使用。 对于计划的流量峰值，请在事件之前请求容量，而不是依赖自动缩放来做出反应。

#### 如何增加磁盘或数据库存储？

请求过程取决于环境：

- **Pro暂存和生产环境：**&#x200B;提交支持票证，其中包含环境、服务（如MySQL）和所需的额外存储。
- **集成和入门：**&#x200B;磁盘分配在您的项目配置中进行管理。

首先检查您的合同存储空间：

- **在合同分配内：**&#x200B;无需进一步批准。
- **超出合同分配：**&#x200B;额外费用适用，您的客户团队必须帮助批准增加。

连续的磁盘增加可能受AWS冷却周期的影响。 在请求再次增加之前，请确认与Adobe支持之间的时间。

请参阅[管理磁盘空间](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/storage/manage-disk-space)。

### &#x200B;7. 域和证书

#### 如何添加域？

提交包含您的域名和环境的支持工单。 对于生产，请商定日期、时间和时区，并指定旧域是否应保持活动状态以进行回滚。

Adobe添加域后，为DNS配置每个主机名所需的记录类型。 对于相同的主机名，您不需要同时使用两种记录类型：

- **子域（如`www.example.com`：**）使用指向`prod.magentocloud.map.fastly.net`的CNAME记录。
- **Apex或根域，如`example.com`：**&#x200B;使用指向`151.101.1.124`、`151.101.65.124`、`151.101.129.124`和`151.101.193.124`的A记录。

如果同时配置Apex域和子域，请为每个配置相应的记录。 如果您的DNS区域具有限制性CAA策略，则必须允许Let&#39;s Encrypt颁发证书。

请参阅[启动项核对清单](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/launch/checklist)。

#### SSL证书配置需要多长时间？

Adobe为Pro Staging、Pro Production和Starter Production环境提供了一个域验证的Let’s Encrypt证书。 设置所需的DNS记录后，可能需要长达12小时的域验证和证书设置时间。 Adobe建议在启动前几天完成DNS更新。

对于尚未上线的生产域，请从Adobe支持请求ACME质询CNAME记录，并提前将其添加到DNS。 这允许Adobe验证域所有权，并在您将实时流量路由到生产域之前准备证书。 与支持部门协调最终DNS更改和启动时间，并在定向生产流量之前确认证书就绪性。

如果证书验证失败，请检查DNS记录是否与Adobe提供的值匹配。 如果您的DNS区域具有严格的CAA策略，请确认它允许Let&#39;s Encrypt。

请参阅[SSL (TLS)证书常见问题解答](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/how-to/ssl-tls-certificates-for-magento-commerce-cloud-faq)。

#### 我可以使用自己的SSL证书吗？

是的。 使用域的CSR从SSL供应商处获取证书。

通过SFTP将证书文件上载到无法访问Web的服务器文件夹（如`var/ssl`），并在支持票证中提供文件路径。

不要将证书文件附加到票证。 附加到票证的文件被视为已泄露。

- **安装：**&#x200B;通常在大约一个工作日内完成，没有计划内停机。
- **续订：**&#x200B;在到期前30天以上续订。 否则，Adobe的自动化会将自定义证书替换为Let&#39;s Encrypt证书。
- **通配符证书：**&#x200B;仅支持作为自定义证书。

请参阅[自定义SSL证书过期信息](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/custom-ssl-certificate-expiration-information)。

### &#x200B;8. 接入和连接

#### 我是否可以获取只读数据库用户？

是，适用于Pro暂存和生产。 提交支持票证以及环境和预期用途。

#### 在哪里可以找到第三方的出站IP地址？

这取决于环境。 对于集成，请使用[区域IP地址](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/project/regional-ip-addresses)上发布的区域IP地址。 对于Pro Staging and Production，出站流量可能使用节点地址或通过核心或服务节点的基于NAT的出口，具体取决于项目架构。 在更新第三方之前，请咨询Adobe支持部门确认适用于您的环境的出站IP地址。 如果启用了自动缩放，请确认是否还需要服务节点IP。 如果您需要帮助，请打开支持案例。

#### 为什么我的管理员中出现403错误？

403禁止响应表示理解请求但访问被拒绝。 状态本身并不标识拒绝请求的层；可能的来源包括应用程序、身份验证或授权控制、CDN/WAF规则或其他平台层。 不要仅将状态视为快速的ACL问题的证据。 如果原因不明，请使用环境、受影响的URL、请求时间和任何请求或相关ID提交支持案例。

#### 如何设置AWS PrivateLink？

使用您的项目ID、AWS帐户ID、端点服务名称和所需的端口（例如，MySQL为3306）提交支持工单。 Adobe和您的团队各自完成连接的一侧，然后您接受待处理连接。 设置通常需要几个工作日。 有关先决条件和设置的详细信息，请参阅[PrivateLink服务](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/privatelink-service)。

#### 如何获取New Relic访问权限？

您项目的New Relic帐户所有者授予访问权限。 添加到云项目不会自动提供New Relic访问权限。

要求帐户所有者在New Relic中的&#x200B;**管理** > **用户管理**&#x200B;下添加您。

- **多个帐户：**&#x200B;使用帐户切换器选择正确的帐户。 查看[登录](https://knowledge.newrelic.com/s/article/Multiple-Accounts-Found-when-logging-in)时发现多个帐户。
- **找不到Nerdlet：**&#x200B;可能未启用该应用，或者您的用户可能只有“基本”访问权限。
- **项目未配置，或帐户所有者无法访问该项目：**&#x200B;请与Adobe客户技术顾问(CTA)联系，或提交支持票证以获得配置帮助。

请参阅[无法访问Adobe Commerce Cloud项目上的New Relic](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-new-relic-for-adobe-commerce-cloud-account)。

#### 我可以获得sudo或root访问权限还是服务器密码？

没有。 云环境是托管的基础架构，其访问受项目用户的权限限制。 如果任务似乎需要提升访问权限，请提交描述该任务的支持票证，Adobe将提供有关受支持方法的建议。

#### 没有项目用户的第三方能否获得SSH访问权限？

没有。 SSH访问要求项目用户在环境中具有角色。 如果供应商只需要传输文件，请使用sFTP。

请参阅[安全连接](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/secure-connections)。

#### 为何无法通过SSH进行连接？

检查是否已将用户添加到项目中，且该用户在该环境中具有角色，以及是否设置了多重身份验证。 如果您刚刚添加了SSH密钥或用户，请重新部署环境。

请参阅添加用户或SSH密钥后拒绝[SSH访问](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-34043)。

### &#x200B;9. 电子邮件(SendGrid)

#### 如何为我的域设置电子邮件发送？

使用发送域和“发件人”地址提交支持工单。 对于Pro暂存和生产环境，Adobe提供了要添加的DNS记录（DKIM和SPF）。 每个环境都需要自己的记录。

#### 电子邮件未送达。 我该检查什么？

对于集成和入门测试，请使用Cloud Console的&#x200B;**启用传出电子邮件**&#x200B;设置：打开您的项目，转到&#x200B;**环境**，选择环境，打开&#x200B;**配置环境**，然后查看切换开关。 此设置不会控制Pro Staging或Production（默认情况下启用传出电子邮件）；Cloud Console可能无法反映其实际状态。 如果您需要Pro状态已确认，请联系Adobe Commerce支持。 请参阅[配置传出电子邮件](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/project/outgoing-emails)。 验证发件人地址是否使用您拥有的域，以及发件人域的DNS记录是否配置正确。 对于Pro Staging和Production，请确认支持团队提供的任何SendGrid身份验证记录都在DNS中发布。

从环境中，向可检查的地址发送一封受控测试邮件，然后查看收件箱和垃圾邮件文件夹：

```bash
php -r 'mail("your-address@example.com", "Test message", "This is a test email.", "From: noreply@your-domain.com");'
```

在Pro环境中，检查`/var/log/mail.log`是否存在投放错误，包括明确指出已超出最大SendGrid点数的消息。 从应用程序成功发送本身不会确认收件箱投放。

如果问题仍然存在，请提交支持工单，其中包含环境、受影响的收件人地址、消息主题以及大致的发送时间。 支持人员可以查看最近30天的SendGrid活动日志。

请参阅[SendGrid电子邮件服务](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/project/sendgrid)和[配置传出电子邮件](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/project/outgoing-emails)。

#### 我是否可以获取过去30天的电子邮件日志？

是的。 提交具有环境和日期范围的支持工单。 Adobe支持将提取邮件日志并与您共享。

#### 是否可以重置或增加我的SendGrid积分？

**集成和暂存**

发布的每月阈值为Integration和Staging分支发送12,000封电子邮件。 积分在每个月的第一天自动续订。 无法增加临时积分。

**生产**

生产没有硬性的月度上限，而发件人的信誉保持在95%或更高。 默认的每日分配是12,000封电子邮件，可能会根据最近的发送量而增加。 如果由于超出积分而拒绝生产电子邮件，请提交包含来自`/var/log/mail.log`的错误的支持票证并请求增加。 批准取决于发件人信誉以及解决信用超额的原因。

**邮件大小：**&#x200B;邮件总计限制为30 MB。 将附件保留在10 MB以下。

查看[超过SendGrid信用额度时未发送的电子邮件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-25701)、[SendGrid文件限制](https://experienceleague.adobe.com/zh-hans/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/sendgrid-file-limitation)和[发送到垃圾邮件的电子邮件](https://experienceleague.adobe.com/zh-hans/docs/experience-cloud-kcs/kbarticles/ka-27596)。

### &#x200B;10. 凭据和部署

#### 如何轮换数据库密码或Fastly API令牌？

**计划的轮换**

至少提前48小时请求更改并提供首选的UTC时间。 在商定的时间，您的团队准备好环境以进行维护，并确认案例已准备就绪。 在Adobe旋转凭据后，完成所需的部署和Fastly管理员配置更新。

**疑似受损**

立即通知Adobe支持并将案例标记为紧急。 Adobe将尽快轮换凭据，无需按计划48小时通知。

#### 我的部署卡住或站点处于维护模式。 我该怎么办？

仍在运行的部署可能会阻止新部署，并且您可能会看到“等待其他活动完成”。 在Cloud Console中检查部署日志和当前活动。 如果无法通过Cloud Console取消活动，请提交支持票证以及活动ID和相关错误详细信息。 如果部署仍然卡住或环境报告计划维护，请联系支持人员以获取指导。 由于有些问题可能会导致部署停止，因此请使用部署日志和活动详细信息来指导诊断，而不是假设某个特定模块或处于维护状态。

#### 如何禁用cron作业？

在维护工作（如重新索引）之前运行以下命令：

```bash
vendor/bin/ece-tools cron:disable
```

完成后，运行：

```bash
vendor/bin/ece-tools cron:enable
```

请参阅[Crons属性](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/configure/app/properties/crons-property)。

### &#x200B;11. 获取支持

#### 如何重新打开已关闭的案例？

在结案后14天内，回复此案。

#### 案件什么时候可以结案？

如果您在通知的截止日期前未做出回应，则支持人员可能会在跟进尝试后关闭案例。 具体时间取决于案例背景以及与您商定的后续步骤。 这与自动案例关闭流程不同；时间线取决于适用的案例流程，因此不要假定通用的三工作日关闭计时器。

#### 如何获取有关计划内维护的通知？

在[status.adobe.com](https://status.adobe.com/zh-cn/help/proactivesubscriptions)订阅主动通知，然后选择Adobe Commerce。
