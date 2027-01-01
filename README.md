<div align="center">

# GlycCat

_✨ 基于 [Satori](https://satori.chat/zh-CN/) 协议的 QQ 官方机器人 API GoLang 实现 ✨_

</div>

## 引用

本项目引用了这些项目，并进行了一些改动

- [`WindowsSov8forUs/botgo-plus`](https://github.com/WindowsSov8forUs/botgo-plus)
- [`satori-protocol-go/satori-go`](https://github.com/satori-protocol-go/satori-go)

## 说明

本项目是一个基于 [Satori](https://satori.chat/zh-CN/) 协议的 QQ 官方机器人 API GoLang 实现，目的是可以使用户能够快速地建立起一个 Satori 服务端，并能够通过 Satori 协议规定的规范化 API 接口实现 QQ 官方机器人。

### 接口

- [x] [HTTP API](https://satori.chat/zh-CN/protocol/api.html)
- [x] [WebSocket](https://satori.chat/zh-CN/protocol/events.html#websocket)
- [x] [WebHook](https://satori.chat/zh-CN/protocol/events.html#webhook)

### 实现

<details>
<summary>已实现消息元素</summary>

#### 符合 Satori 协议标准的消息元素

| 元素标签   | 功能      | QQ 频道 | QQ 单聊/群聊 |
|-----------|-----------|:-------:|:-----------:|
| -         | [纯文本]   | 🟩     | 🟩          |
| `<at>`    | [提及用户] | 🟩     | 🟥          |
| `<sharp>` | [提及频道] | 🟩     | 🟥          |
| `<img>`   | [图片]     | 🟩     | 🟩          |
| `<audio>` | [语音]     | 🟥     | 🟩          |
| `<video>` | [视频]     | 🟥     | 🟩          |
| `<quote>` | [引用]     | 🟩     | 🟥          |

[纯文本]: https://satori.chat/zh-CN/protocol/message.html#%E5%AD%97%E7%AC%A6
[提及用户]: https://satori.chat/zh-CN/protocol/elements.html#at
[提及频道]: https://satori.chat/zh-CN/protocol/elements.html#sharp
[图片]: https://satori.chat/zh-CN/protocol/elements.html#img
[语音]: https://satori.chat/zh-CN/protocol/elements.html#audio
[视频]: https://satori.chat/zh-CN/protocol/elements.html#video
[引用]: https://satori.chat/zh-CN/protocol/elements.html#quote

#### 拓展消息元素

| 拓展元素标签 | 功能       | QQ 频道 | QQ 单聊/群聊 |
|-------------|-----------|:-------:|:-----------:|
| `<passive>` | [被动消息] | 🟩     | 🟩          |

</details>

<details>
<summary>已实现 API</summary>

#### 符合 Satori 协议标准的 API

| API                  | 功能              | QQ 频道 | QQ 单聊/群聊 |
|----------------------|-------------------|:------:|:------------:|
| /channel.get         | [获取群组频道]     | 🟩     | 🟩          |
| /channel.list        | [获取群组频道列表] | 🟩     | 🟩          |
| /channel.create      | [创建群组频道]     | 🟩     | 🟥          |
| /channel.update      | [修改群组频道]     | 🟩     | 🟥          |
| /channel.delete      | [删除群组频道]     | 🟩     | 🟥          |
| /user.channel.create | [创建私聊频道]     | 🟩     | 🟩          |
| /guild.get           | [获取群组]         | 🟩     | 🟩          |
| /guild.list          | [获取群组列表]     | 🟩     | 🟩          |
| /guild.member.get    | [获取群组成员]     | 🟩     | 🟩          |
| /guild.member.list   | [获取群组成员列表] | 🟩     | 🟩          |
| /guild.member.kick   | [踢出群组成员]     | 🟩     | 🟩          |
| /guild.member.mute   | [禁言群组成员]     | 🟩     | 🟩          |
| /guild.member.approve | [通过群组成员申请] | 🟥     | 🟩          |
| /guild.role.list     | [获取群组角色列表] | 🟩     | 🟥          |
| /guild.role.create   | [创建群组角色]     | 🟩     | 🟥          |
| /guild.role.update   | [修改群组角色]     | 🟩     | 🟥          |
| /guild.role.delete   | [删除群组角色]     | 🟩     | 🟥          |
| /login.get           | [获取登录信息]     | 🟩     | 🟩          |
| /message.create      | [发送消息]         | 🟩     | 🟩          |
| /message.get         | [获取消息]         | 🟩     | 🟩          |
| /message.delete      | [撤回消息]         | 🟩     | 🟩          |
| /message.update      | [编辑消息]         | 🟩     | 🟥          |
| /message.list        | [获取消息列表]     | 🟩     | 🟩          |
| /reaction.create     | [添加表态]         | 🟩     | 🟥          |
| /reaction.delete     | [删除表态]         | 🟩     | 🟥          |
| /reaction.list       | [获取表态列表]     | 🟩     | 🟥          |

[获取群组频道]: https://satori.chat/zh-CN/resources/channel.html#api-channel-get
[获取群组频道列表]: https://satori.chat/zh-CN/resources/channel.html#api-channel-list
[创建群组频道]: https://satori.chat/zh-CN/resources/channel.html#api-channel-create
[修改群组频道]: https://satori.chat/zh-CN/resources/channel.html#api-channel-update
[删除群组频道]: https://satori.chat/zh-CN/resources/channel.html#api-channel-delete
[创建私聊频道]: https://satori.chat/zh-CN/resources/channel.html#api-user-channel-create
[获取群组]: https://satori.chat/zh-CN/resources/guild.html#api-guild-get
[获取群组列表]: https://satori.chat/zh-CN/resources/guild.html#api-guild-list
[获取群组成员]: https://satori.chat/zh-CN/resources/member.html#api-guild-member-get
[获取群组成员列表]: https://satori.chat/zh-CN/resources/member.html#api-guild-member-list
[踢出群组成员]: https://satori.chat/zh-CN/resources/member.html#api-guild-member-kick
[禁言群组成员]: https://satori.chat/zh-CN/resources/member.html#api-guild-member-mute
[通过群组成员申请]: https://satori.chat/zh-CN/resources/member.html#api-guild-member-approve
[获取群组角色列表]: https://satori.chat/zh-CN/resources/role.html#api-guild-role-list
[创建群组角色]: https://satori.chat/zh-CN/resources/role.html#api-guild-role-create
[修改群组角色]: https://satori.chat/zh-CN/resources/role.html#api-guild-role-update
[删除群组角色]: https://satori.chat/zh-CN/resources/role.html#api-guild-role-delete
[获取登录信息]: https://satori.chat/zh-CN/resources/login.html#api-login-get
[发送消息]: https://satori.chat/zh-CN/resources/message.html#api-message-create
[获取消息]: https://satori.chat/zh-CN/resources/message.html#api-message-get
[撤回消息]: https://satori.chat/zh-CN/resources/message.html#api-message-delete
[编辑消息]: https://satori.chat/zh-CN/resources/message.html#api-message-update
[获取消息列表]: https://satori.chat/zh-CN/resources/message.html#api-message-list
[添加表态]: https://satori.chat/zh-CN/resources/reaction.html#api-reaction-create
[删除表态]: https://satori.chat/zh-CN/resources/reaction.html#api-reaction-delete
[获取表态列表]: https://satori.chat/zh-CN/resources/reaction.html#api-reaction-list

#### 符合 Satori 协议标准的扩展 API

| 扩展 API              | 功能               |
|-----------------------|--------------------|
| /meta                 | [获取登录信息列表] |
| /meta/webhook.create  | [创建 WebHook]     |
| /meta/webhook.delete  | [移除 WebHook]     |

[获取登录信息列表]: https://satori.chat/zh-CN/advanced/meta.html#%E8%8E%B7%E5%8F%96%E5%85%83%E4%BF%A1%E6%81%AF
[创建 WebHook]: https://satori.chat/zh-CN/advanced/meta.html#%E5%88%9B%E5%BB%BA-webhook
[移除 WebHook]: https://satori.chat/zh-CN/advanced/meta.html#%E7%A7%BB%E9%99%A4-webhook

</details>

<details>
<summary>已实现的事件</summary>

#### 符合 Satori 协议标准的事件

| 事件类型              | 事件                    | QQ 频道 | QQ 单聊/群聊 |
|----------------------|-------------------------|:-------:|:-----------:|
| guild-added          | [加入群组时触发]         | 🟩      | 🟩         |
| guild-updated        | [群组被修改时触发]       | 🟩      | 🟥         |
| guild-removed        | [退出群组时触发]         | 🟩      | 🟩         |
| guild-member-added   | [群组成员增加时触发]     | 🟩      | 🟩         |
| guild-member-updated | [群组成员信息更新时触发] | 🟩      | 🟥         |
| guild-member-removed | [群组成员移除时触发]     | 🟩      | 🟩         |
| guild-member-request | [接收到新的加群请求时触发] | 🟥      | 🟩         |
| login-added          | [登录被创建时触发]       | 🟩      | 🟩         |
| login-removed        | [登录被删除时触发]       | 🟩      | 🟩         |
| login-updated        | [登录信息更新时触发]     | 🟩      | 🟩         |
| message-created      | [当消息被创建时触发]     | 🟩      | 🟩         |
| message-deleted      | [当消息被删除时触发]     | 🟩      | 🟥         |
| reaction-added       | [当表态被添加时触发]     | 🟩      | 🟥         |
| reaction-removed     | [当表态被移除时触发]     | 🟩      | 🟥         |

[加入群组时触发]: https://satori.chat/zh-CN/resources/guild.html#guild-added
[群组被修改时触发]: https://satori.chat/zh-CN/resources/guild.html#guild-updated
[退出群组时触发]: https://satori.chat/zh-CN/resources/guild.html#guild-removed
[群组成员增加时触发]: https://satori.chat/zh-CN/resources/member.html#guild-member-added
[群组成员信息更新时触发]: https://satori.chat/zh-CN/resources/member.html#guild-member-updated
[群组成员移除时触发]: https://satori.chat/zh-CN/resources/member.html#guild-member-removed
[接收到新的加群请求时触发]: https://satori.chat/zh-CN/resources/member.html#guild-member-request
[登录被创建时触发]: https://satori.chat/zh-CN/resources/login.html#login-added
[登录被删除时触发]: https://satori.chat/zh-CN/resources/login.html#login-removed
[登录信息更新时触发]: https://satori.chat/zh-CN/resources/login.html#login-updated
[当消息被创建时触发]: https://satori.chat/zh-CN/resources/message.html#message-created
[当消息被删除时触发]: https://satori.chat/zh-CN/resources/message.html#message-deleted
[当表态被添加时触发]: https://satori.chat/zh-CN/resources/reaction.html#reaction-added
[当表态被移除时触发]: https://satori.chat/zh-CN/resources/reaction.html#reaction-removed

#### 不符合 Satori 协议标准的事件

Satori 协议为无法直接通过 Satori 服务端获取的事件提供了 `internal` 事件，这意味着当用户收到 `internal` 事件后，可以直接通过事件结构的 `_type` 字段获取原生事件类型，并通过 `_data` 字段获取原生事件数据。

| 事件类型  | 事件          | QQ 频道 | QQ 单聊/群聊 |
|----------|---------------|:-------:|:-----------:|
| internal | [平台原生事件] | 🟩     | 🟩          |

[平台原生事件]: https://satori.chat/zh-CN/advanced/internal.html#%E5%B9%B3%E5%8F%B0%E5%8E%9F%E7%94%9F%E4%BA%8B%E4%BB%B6

与此同时，部分 Satori 协议标准事件也会存在 `_type` 字段和 `_data` 字段，用户可以通过该字段直接访问 QQ 原生事件数据。
