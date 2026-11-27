<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="N0c1or — Offensive Security &amp; Windows Internals" src="./assets/banner-dark.svg" width="100%" />
  </picture>
</div>

<br />

专注于**红队攻防技术**与 **Windows 底层安全研究**，偏好使用 **Rust** 编写轻量、低噪声的载荷加载器与对抗研究工具。

---

### 研究方向

- **Windows Internals** — 进程与线程调度机制、全局原子表、APC 队列及原生 NTAPI 研究
- **EDR Evasion** — Direct Syscalls、动态 API 解析、Early Bird APC 注入与静态/行为规避
- **Offensive Tooling** — 基于 Rust 的无依赖底层安全工具与载荷工程化实现

---

### 代表项目

#### [**Atom_Bombing_Loader**](https://github.com/N0c1or/Atom_Bombing_Loader) &nbsp;`Rust` `WinAPI` `Syscall` `EDR Evasion`

> 结合 **Atom Bombing** 与 **Early Bird APC** 注入技术的 Windows Shellcode 加载器研究。

- **全局原子表分段存储**：利用 Windows Global Atom Table 将载荷分块写入并在运行时重组，减少常规内存分配特征
- **Early Bird APC 注入**：在目标进程初始化阶段投递 APC 队列完成执行，规避常见进程注入监控点
- **Direct Syscall + 动态解析**：绕过用户态 Hook，配合 XOR 混淆降低静态查杀命中率

---

### 技术栈

<p>
  <img src="https://img.shields.io/badge/Rust-161b22?style=flat-square&logo=rust&logoColor=f74c00" alt="Rust" />
  <img src="https://img.shields.io/badge/Windows_Internals-161b22?style=flat-square&logo=windows&logoColor=0078d4" alt="Windows Internals" />
  <img src="https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=3776ab" alt="Python" />
  <img src="https://img.shields.io/badge/Linux-161b22?style=flat-square&logo=linux&logoColor=fcc624" alt="Linux" />
</p>

<!-- 如需公开联系方式，取消下方注释并替换为你的链接即可：
---

### 联系我

- Email: `your-email@example.com`
- Blog: [your-blog.com](https://your-blog.com)
-->

---

<div align="center">
  <sub><i>All research and proof-of-concepts are strictly for authorized security testing, academic study, and defensive analysis.</i></sub>
</div>
