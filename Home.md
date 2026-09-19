# 周报手册

StarryOS / tgoskits 这条线的周报。周报原先发在 rcore-os/tgoskits#1507 的评论里，2026-09 起改到这个 wiki，往期一并整理进来。

## 归档

- [周报归档 2026-07](周报归档-2026-07)
- [周报归档 2026-08](周报归档-2026-08)
- [周报归档 2026-09](周报归档-2026-09)
- [专题报告](专题报告)

## 这半年的主线

七月是补软件栈和内核 gap：LLVM、监控栈、网关、TUN/TAP、StarryWRT 发行版，外加把已提交的一批 PR 逐个修到完备。

八月上半月转向计算与渲染的全后端测试矩阵（纯 CPU 软件路径，lavapipe/llvmpipe/pocl），同时对照 Linux 源码补 syscall 子系统，一波一波扫。

八月下半月图形栈打通到浏览器出画面（NetSurf、Qt6、Firefox 经 Weston 到 virtio-gpu），并确认 NetSurf 的能力天花板撑不起现代站点，因此立项移植 Servo。

八月底开始把写死在内核里的系统调用改造成可替换的人格包（Linux / Windows / Darwin），设计见 [#2202](https://github.com/rcore-os/tgoskits/issues/2202)。当前目标是让三套人格各自跑通对应二进制的 py3.14 测试套件。

九月上旬回到浏览器线，在 x86_64 上让 Firefox 经 HTTPS 打开真实站点，C/G 两侧与 Linux 对比；随后集中清理积压的审查意见，每条修复都配一个先在旧实现上失败、再在修复后通过的确定性回归测试。
