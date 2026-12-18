---
title: 受限身份验证的域实施
description: 了解Adobe Admin Console中的域实施。 将组织电子邮件域限制为您的身份提供程序，并阻止创建个人Adobe ID。
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T09:42:51.241Z'
TQID: 'https://experienceleague.adobe.com/KJXHYkAi-FAPea2M5Qdq-ketR53WBAnzT5--tbvzupE'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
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
source-git-commit: 7a975ad758a9385977470ea96d2ff3079e94cc16
workflow-type: tm+mt
source-wordcount: '380'
ht-degree: 0%
---

# 受限身份验证的域实施

域实施将组织电子邮件地址限制为组织在Adobe Admin Console中管理的身份系统。 通过域强制实施，管理员可以阻止用户使用工作电子邮件创建个人Adobe ID帐户，这可以让组织获得更多控制和可见性，并降低安全风险。

## 限制域的好处

域实施具有以下几个优势：

- **阻止创建新的Adobe ID帐户：**&#x200B;限制使用公司电子邮件的个人帐户。
- **创建一致的登录工作流：**&#x200B;通过组织的标识提供程序发送所有登录。
- **限制用户帐户和配置文件：**&#x200B;删除影子帐户和重复帐户。
- **改进最终用户之间的协作：**&#x200B;在托管环境中保持资源共享。
- **阻止购买个人使用的软件：**&#x200B;停止使用公司电子邮件进行未经授权的购买。

## 管理域实施

对于新创建的Enterprise和Federated目录，默认情况下会启用域强制功能。 管理员可以使用域实施来：

- 限制在组织拥有的域上创建Adobe ID帐户。
- 将现有Adobe ID用户移动到Enterprise ID或Federated ID帐户，这些帐户需要安全登录才能获得许可证和存储访问权限。
- 生成在强制域上拥有Adobe ID帐户的用户报表。
- 要求现有的Adobe ID帐户更改为个人电子邮件地址。

## 域实施最佳实践

配置域和目录以符合组织的身份验证和安全要求。

**将域链接到目录：**&#x200B;要阻止域上的用户创建帐户或使用组织电子邮件进行个人目的，[将域链接到启用了域实施的目录](https://helpx.adobe.com/cn/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html)。

**将域传输到其他目录：**&#x200B;若要允许个人在一个或多个域上使用组织电子邮件，请[将这些域传输到目标目录](https://helpx.adobe.com/cn/business/enterprise/directories-domains-access/directories-and-domains/move-domains-across-directories.html)，然后关闭对该目录的域强制实施。

**允许自动创建帐户：**&#x200B;要允许用户创建仅包含电子邮件地址的Federated ID，请同时启用域实施和[自动创建帐户](https://helpx.adobe.com/cn/business/enterprise/directories-domains-access/directories-and-domains/enable-automatic-account-creation.html)。
