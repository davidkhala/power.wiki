[Power Platform admin center](https://admin.powerplatform.microsoft.com/home)


[Microsoft Power Platform and Copilot Studio Architecture Center](https://learn.microsoft.com/en-us/power-platform/architecture/?wt.mc_id=ppcsac_blog_blog_ppmktg)

# Solution (in Power Platform)
a logical container that bundle Agent, process, spreedsheet or app

`Default Solution`
- Provisioned by system
- It includes all resources in the environment
- cannot be deployed or version controlled

`Common Data Services Default Solution`
- aka. Dataverse Default Solution. 专为Dataverse设计
- **default**: it is `Prefered Solution`, storing outcoming new provisioned resource

# Managed Environments
**License**: All users in Managed Environments must have a Power Apps, Power Automate, or Dynamics 365 license with premium usage rights.
- > Managed Environments for Power Platform requires Dataverse.
- Power Platform Admin Center 目前并不支持通过界面直接Disable Managed Environment
  - 文档错误：> Admins enable, disable, and edit Managed Environments in the Power Platform admin center.

