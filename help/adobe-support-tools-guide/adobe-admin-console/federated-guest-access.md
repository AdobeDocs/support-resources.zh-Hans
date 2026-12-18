---
title: 联合来宾访问
description: 了解Adobe Admin Console中的联合来宾访问。 将外部合作伙伴作为联合用户载入，与员工使用相同的SSO和安全控制。
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T10:23:02.129Z'
TQID: 'https://experienceleague.adobe.com/IXPVSfoTTk-cBljyMDP0bkMvr9xWejDa7Id-Ixd92Lc'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
subfeature_v2:
  - id: d27b1945-f442-4607-91bd-537a0b16e687
    internal-label: Assets
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: bd060635b1d1a3614baaac3b34f3aac019048872
workflow-type: tm+mt
source-wordcount: '1995'
ht-degree: 1%
---

# 联合来宾访问

联合来宾访问使企业管理员能够在Adobe Admin Console中利用适用于内部员工的相同SSO和安全标准来了解外部代理、供应商和咨询人员。

>[ !Important]
>
>联合来宾访问仅适用于直接从Adobe购买企业计划并至少拥有一个Active Federated目录的组织。 如果组织满足这些条件，但Admin Console中缺少该功能，请联系[Adobe支持](https://adminconsole.adobe.com/support)。

## 概述

创建Federated ID用户以前需要拥有电子邮件域的所有权。 该要求阻止了用户登录外部域，包括无法声明的个人电子邮件域和其他组织声明的域。

通过联合来宾访问，管理员可以将具有任何电子邮件地址的用户添加为组织的联合用户。 然后，以同样的方式对内部员工和外部合作伙伴强制执行SSO。 该功能支持有限的一组产品。 查看[支持的产品](#supported-products)。

## 支持的产品

只能为Federated来宾分配以下产品：

- AEM Assets as a Cloud Service
- AEM Sites
- Adobe Express
- GenStudio
- Workfront

将任何其他产品分配给联合来宾[失败，没有使用许可证](https://helpx.adobe.com/cn/business/enterprise/products-entitlements/manage-products/assign-products.html)。 要向外部合作伙伴提供其他产品，请使用提供适当许可证权利的[替代入门方法](https://helpx.adobe.com/cn/business/enterprise/users/users-and-groups/manage-users-individually.html)。

## 联合来宾访问的好处

联合来宾访问具有以下优势：

- **无缝协作。** 外部合作伙伴可以顺利访问Adobe工具。
- **统一安全性。** 管理员对所有用户实施一致的SSO和身份验证策略。
- **操作效率。** 不再需要针对入门培训供应商的解决方法。
- **受控访问。** 联合来宾帐户与内部帐户保持隔离，因此权利和资产保持独立。

## 业务方案和用例

联合来宾访问适用于依赖外部专业知识的组织，例如与代理合作的营销团队、招聘顾问的IT部门以及跨组织协作的公司。

以vendor.com的承包商为例，他加入一家公司从事短期项目。 以前，公司只能通过承包商雇主控制的现有联邦账户来吸引承包商。 通过联合来宾访问，该公司将承包商添加为其自己的目录中的联合来宾。 承包商通过公司SSO登录以使用Workfront或AEM Assets等应用程序，而无需公司域上的电子邮件地址。

来宾帐户独立于雇主帐户，具有单独的权利和资产。 承包商可以通过帐户切换器在两个帐户之间切换。 每台交换机都需要注销，并使用另一帐户的登录方法重新进行身份验证。 这两个组织都无法看到对方的账户，雇主无需做出任何更改。

## 联合来宾帐户

联合来宾是Federated ID帐户类型的变体，它支持企业不拥有或声明的电子邮件域。 管理员可以将外部合作伙伴载入联合目录，并通过组织身份提供程序(IdP)验证它们。

每个联合来宾帐户的范围限定于创建该帐户的组织，并具有其自己的权限、资源和联合。 它与其他组织中使用相同电子邮件地址的任何其他帐户保持独立。

## 域管理

管理员在[Admin Console](https://adminconsole.adobe.com/)的&#x200B;**[!UICONTROL 来宾域]**&#x200B;选项卡中添加外部域。 来宾域不需要所有权证明，并且可以添加可声明域和不可声明域。 声明的域的所有者可控制其他组织是否可以将他们的域用作访客域。

默认情况下，所有声明的域都允许使用来宾域。 当域所有者阻止使用时，其他组织无法将域添加为来宾域或创建新的联合来宾。 除非所有者再次允许使用，否则该域上的现有联合来宾将无法登录。

### 添加来宾域

将来宾域添加到联合目录中，以便该域上的用户可以作为联合来宾载入。

1. 登录到[Admin Console](https://adminconsole.adobe.com/)，然后转到&#x200B;**[!UICONTROL 设置]**。
1. 从&#x200B;**[!UICONTROL 目录]**&#x200B;列表中，打开要向其中添加来宾域的目录。
1. 打开&#x200B;**[!UICONTROL 来宾域]**&#x200B;选项卡并添加域。

### 查看来宾域使用情况

域所有者可以查看哪些组织将其声明的域用作访客域。 来宾域使用不会影响域所有权或所有者的用户。

要查看哪些组织将您声明的域用作访客域，请执行以下操作：

1. 登录到[Admin Console](https://adminconsole.adobe.com/)，然后转到&#x200B;**[!UICONTROL 设置]** > **[!UICONTROL 身份设置]**。
1. 打开&#x200B;**[!UICONTROL 域]**&#x200B;选项卡。
1. Select **[!UICONTROL 更多选项(...)]**，然后选择&#x200B;**[!UICONTROL 下载联合来宾访问报告]**。

### 阻止或允许来宾域使用

要阻止或允许所有组织使用声明的域作为来宾域，请联系[Adobe支持](https://adminconsole.adobe.com/support)。 Adobe会为每个域应用更改。

在阻止之后，任何组织都不能将该域添加为来宾域。 已添加域的组织将无法访问该域，并且该域上的现有联合来宾将无法登录。

## 安全和保障

IdP仍然是真相的来源。 外部合作伙伴必须先在组织IdP中拥有帐户，然后才能作为联合来宾登录，这反映了如何将员工作为Federated ID用户登录。

在首次登录之前，每个联合来宾完成一次性验证。 Adobe会向来宾电子邮件地址发送验证代码，来宾将进行审阅并同意加入邀请组织。 系统会在首次登录时提示尚未完成此流程的访客完成此流程。

## 管理体验

载入联合来宾镜像载入常规联合用户：

- **设置域：**&#x200B;管理员[在Admin Console中配置来宾域](https://helpx.adobe.com/cn/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html)。
- **添加用户：**&#x200B;联合来宾的添加方式与常规联合用户相同。
- **分配产品：**&#x200B;产品是以相同方式[分配的](https://helpx.adobe.com/cn/business/enterprise/products-entitlements/manage-products/assign-products.html)，但只能分配[支持的产品](#supported-products)。 不受支持的产品（例如Photoshop）会在不消费许可证的情况下失败。
- **发送协作邀请：**&#x200B;邀请电子邮件包含拥有该资产或实例的组织的名称，这减少了用户切换配置文件或帐户时的混淆。

为了简化联合来宾的登录体验，请考虑提供特定于目录的登录链接。 您可以在Admin Console中找到登录链接：

1. 登录到[Admin Console](https://adminconsole.adobe.com/)，然后转到&#x200B;**[!UICONTROL 设置]** > **[!UICONTROL 身份设置]**。
1. 打开&#x200B;**[!UICONTROL 来宾域]**&#x200B;选项卡。
1. 复制登录链接以与联合来宾共享。

目录中的任何用户都可以使用这些登录链接，无论该用户是否为联盟来宾。

## 最终用户体验

首次登录时，联盟来宾将验证其电子邮件地址并同意加入邀请组织。 之后，他们通过邀请公司（如员工）的IdP登录，包括通过IdP启动的登录。

在标准Adobe登录页面上输入电子邮件地址不会打开联合来宾帐户。 请改用[IdP启动的登录](https://helpx.adobe.com/cn/business/enterprise/identity-sso/set-up-identity/idp-initiated-sso-login.html)或管理员的登录链接。

当一个电子邮件地址链接到多个Adobe帐户时，帐户切换器会在登录后列出所有这些帐户。 与配置文件切换不同，切换帐户需要重新身份验证，因为每个帐户都有自己的联合身份验证或身份验证方法。

## Global Admin Console层级

只有启用了联合来宾访问的组织才能添加来宾域。 父组织添加的来宾域对层次结构中的所有子组织均可见。 所属组织可以与层次结构中的其他组织形成信任关系，以像任何其他声明的域一样使用该域。

层次结构中只有一个目录可以添加给定的来宾域。 层级之外的组织无法查看或使用这些来宾域，即使存在信任关系也是如此，并且其用户会被添加为由Adobe或域所有者管理的业务ID。 在多个组织中注册相同的电子邮件地址时，会创建单独的联合来宾帐户，因此用户必须在帐户之间切换。

## 常见问题

**为什么我看不到来宾域选项卡？**

如果未看到&#x200B;**[!UICONTROL 来宾域]**&#x200B;选项卡，则您的组织可能没有资格进行联合来宾访问。 要获得资格，您必须直接从Adobe购买企业计划和至少一个Active Federated目录。 如果您符合这些条件，但仍看不到选项卡，请联系[Adobe支持](https://adminconsole.adobe.com/support)以请求启用。

**我可以看到“来宾域”选项卡，但无法添加所需的域。 出什么事了吗？**

在来宾域添加过程中，您尝试添加的外部域可能会由于以下几个原因而失败：

* 域所有者阻止了访客访问该域。
* 该域已添加为您的组织内目录中的来宾域。
* 该域已被Global Admin Console层次结构中的其他组织添加为访客域。
* 域无效或不完整。

**如果我已经向我的组织添加了外部合作伙伴怎么办？**

如果您已经将外部合作伙伴载入组织，请更新这些帐户，而不是创建新的联合来宾帐户。 这可避免资产或数据丢失。

如果您使用外部合作伙伴的原始电子邮件地址添加外部合作伙伴，则必须更新其身份验证帐户。 请参阅[更改用户的标识类型](https://helpx.adobe.com/cn/business/enterprise/manage-users/switch-user-identity.html)。

如果您将外部合作伙伴作为Federated ID添加到声明域的其他电子邮件地址下，则必须更新其电子邮件地址。 有关详细信息，请参阅[编辑用户详细信息](https://helpx.adobe.com/cn/business/enterprise/manage-users/user-management-strategies/bulk-upload-users.html)。

**为什么联合来宾的产品分配失败？**

只能将[支持的产品](#supported-products)分配给联盟来宾。 任何其他产品分配都会导致联合来宾处于&#x200B;**[!UICONTROL 无权访问]**&#x200B;设置状态。

要检查用户的完整配置状态，请下载许可证状态报告：

1. 登录到[Adobe Admin Console](https://adminconsole.adobe.com/)，然后转到&#x200B;**[!UICONTROL 用户]**。
1. Select **[!UICONTROL 更多选项(...)]**，然后选择&#x200B;**[!UICONTROL 许可证状态报告]**。

**我的来宾域刚刚被域所有者撤消了访问权限。 会发生什么？**

* 当域所有者阻止其声明域的来宾域访问时，您将无法再使用该来宾域进行联合来宾访问。
* 您无法添加任何与该来宾域有关的新联合来宾。
* 您与该来宾域的现有联合来宾处于&#x200B;*已撤销联合来宾*&#x200B;状态。 在此状态下，已吊销的联合来宾将阻止登录到其帐户。 以前分配给他们的任何权利都将置于&#x200B;**[!UICONTROL 无权访问]**&#x200B;设置状态。
* 当域所有者恢复来宾域访问时，先前撤消的联合来宾将被重新激活。 每个联合来宾可以再次登录，权利设置状态更新为&#x200B;**[!UICONTROL 已完成]**，允许继续使用分配的产品。

**我可以使用UMAPI管理联合来宾吗？**

是，所有现有用户管理功能都适用于联合来宾。 要查看用户是否为联盟来宾，请将`federatedGuestInfo=true`添加到您的请求并选择加入以获取此附加详细信息。

**我是联盟访客，但我无法登录到联盟访客帐户。**

在登录联合来宾帐户之前，您必须完成一次性验证流程。

您不能通过直接在标准Adobe登录页面上输入电子邮件来访问联合来宾帐户。 请改用以下方法之一：

* 通过组织的IdP门户或Intranet（如果由您的管理员设置）
* 使用您的管理员提供的登录链接
* 登录到链接到您的电子邮件的其他帐户（企业/个人），然后使用帐户切换器登录到您的联合来宾帐户

**我是域所有者，我不希望其他人将我声明的域用作访客域。**

联系[Adobe支持](https://adminconsole.adobe.com/support)。 Adobe会代表您更新设置，并且更改会按域应用。
