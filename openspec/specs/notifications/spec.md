# notifications Specification

## Purpose
站内消息（t_message）统一承载系统或医护发出的一次性通知：随访到期、逾期/失访、工单回复、工单超时、问卷推送/未填提醒、系统告警；按登录身份查询与标记已读，不承担在线聊天，不接短信与语音。

## Requirements

### Requirement: 站内消息生成与幂等（NFR-NOTIFY-01）
系统 SHALL 仅在固定 6 类业务场景生成站内消息：1 随访到期（T-1 与当天）、2 随访逾期/失访、3 工单回复、4 工单超时、5 问卷推送/未填提醒、6 系统告警/计划生成失败；每条消息 MUST 指定账号或患者二者之一作为接收方；MUST 以 dedup_key 幂等防重复；MUST NOT 用于在线聊天或短信语音。

#### Scenario: 工单回复通知患者
- **WHEN** 医护回复患者工单
- **THEN** 系统生成 msg_type=3 的站内消息，接收方为该患者，biz_type=TICKET 并携带工单 ID

#### Scenario: 工单超时通知负责人
- **WHEN** 工单超过 24 小时未回复
- **THEN** 系统生成 msg_type=4 的站内消息给科室负责人，同一工单只生成一次超时提醒

#### Scenario: 问卷未填提醒
- **WHEN** 问卷实例下发后第 3 天、第 7 天仍未填写
- **THEN** 系统分别生成 msg_type=5 的提醒消息给患者，两档各 1 条

#### Scenario: 接收方校验
- **WHEN** 写入消息时同时为空或同时填写账号与患者
- **THEN** 系统拒绝写入并返回参数校验失败

### Requirement: 站内消息查询与已读（FR-PLAN-03-M）
系统 SHALL 通过 message_list 按当前登录身份返回本人消息（管理端/医护端按账号、患者端按患者绑定身份），支持 unreadOnly、msgType 与分页并返回 unreadCount；message_read MUST 仅允许接收方本人将消息标记已读并回写 is_read、read_at。

#### Scenario: 患者查询未读消息
- **WHEN** 患者端首页请求 message_list 且 unreadOnly=true
- **THEN** 系统仅返回该患者的未读消息列表与 unreadCount

#### Scenario: 标记已读
- **WHEN** 接收方点击某条消息
- **THEN** 系统校验身份后置 is_read=1 并记录 read_at，返回成功

#### Scenario: 越权标记已读
- **WHEN** 账号 A 尝试标记账号 B 或他人的患者消息为已读
- **THEN** 系统返回 403，不修改消息状态
