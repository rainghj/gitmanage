#### 远程状态交互

空远程仓库（`ls-remote` 空）时，「绑定远程分支」弹窗引导「先 fetch」是**死路** ——
fetch 多少次 refs 还是空、弹窗反复出现。这类场景应识别「远程为空」并**引导 push**
（`git_remote_op` 的 push 在 branch 为 null 时会自动补 `--set-upstream`，推成功即恢复正常）。

#### 待核实

顶栏远程徽标显示 `rainghj`，但远程实际名是 `origin` —— `rainghj` 只是 URL 里的 user 段，
显示逻辑未查前端代码，未验证（别当成已知 bug 直接改）。

#### 前端样式与交互约定

主题变量是 `--text-dim`，不是 `--muted` —— 写错不报错、样式就是不生效，容易反复。

#### 中栏 tab 右键菜单

**复用现有模板**：`.ctx-overlay` + `.ctx-menu` + `.recent-menu-item`
（与 commitCtx / branchCtx 同一套），不要另写一套菜单组件。批量关闭（其他 / 左侧 / 右侧 / 全部）
必须跳过 `kind === "history"` 的首页签，与现有 `closeTab` 的保护一致；「关闭当前」在首页签上 `disabled`。
禁用态判定基于当前算出的 `isHistory` / `hasOther` / `hasLeft` / `hasRight` / `hasAny`，
没有可关目标就 disabled，不要靠人记。
