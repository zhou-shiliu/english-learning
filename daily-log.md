# Daily English Log

## 使用说明
每天训练后在此文件末尾追加当日记录。
格式：日期 | 完成内容 | 遇到的问题 | 明日重点

---

## Day 3（2026-04-22）

**视频**: [What happens when you type a URL](https://www.youtube.com/watch?v=AlkDbnbv7dk) — ByteByteGo

**完成情况**:
- [x] 盲听一遍
- [x] 记录 3 个没听懂的地方
- [x] 第二遍开字幕看
- [x] 跟读最喜欢的一句 3 遍

**技术内容摘要（中文）**:
1. DNS 解析：浏览器缓存 → 系统缓存 → 递归 DNS 服务器查询
2. TCP 连接建立
3. HTTP Keep-Alive（长连接，复用已建立的 TCP 连接）
4. HTTPS：SSL/TLS 握手（开销大）→ TLS Session Resumption（会话恢复，跳过部分握手降低开销）
5. 发送请求 → 接收响应 → 渲染 HTML

**术语纠正**:
- "http alive" → **HTTP Keep-Alive**
- "去互联网检测" → 向**递归 DNS 服务器**发送查询
- 遗漏：**ARP 解析**（DNS 拿到 IP 后，需要 ARP 找到目标 MAC 地址）

**明日重点**: Day 4 继续 ByteByteGo，积累技术词汇

