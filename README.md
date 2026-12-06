# universal-changelog

根据当前任务的实际 Git 变更，同步维护英文 `CHANGELOG.md` 和中文 `CHANGELOG.zh-CN.md`，并根据累计未发布变更给出 SemVer 升级建议。

**用法示例**：加载 [SKILL.md](SKILL.md)，然后要求：「根据本次开发改动更新双语日志，保留已有记录，并说明建议的版本升级级别。」

版本号仅作建议；默认不提交、不推送、不打 tag、不发 Release。
