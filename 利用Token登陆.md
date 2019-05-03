# 利用Token登陆

以下两种情况你必须使用 access token 进行登录：

* 当你开启了两步认证时(two-factor authentication)
* 当你需要访问那些使用了单点登录(SSO)的组织(organization)如 Apache 的内容时

## 获取Token
[如何创建token](https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line#creating-a-token)

1. 进入[Token菜单](https://github.com/settings/tokens)：`Settings->Developer Settings->Personal Access Tokens`
2. 生成新Token：`Generate new token`
3. 填写Token信息及权限：
  * Token Description: `mini-github`
  * 勾选以下内容☑️：（可能有一些依然是不必要的）
    * `repo`: 全部
    * `admin:org`: `read:org`
    * `admin:public key`: `read:public_key`
    * `notifications`
    * `user`: 全部
    * `write:discussion`
4. 复制生成的token码到mini-github中登陆即可