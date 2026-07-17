---
type: summary
month: <% tp.date.now("YYYY-MM") %>
tags: [log/summary]
---

# 📑 <% tp.date.now("YYYY年MM月") %> 知识资产审计

## 📅 时间线导航
> 本月的所有工作日志已通过语义关联。
> 提示：查看右侧“反向链接”面板即可看本月每日细节。

- **第一周** (01-07)：
- **第二周** (08-14)：
- **第三周** (15-21)：
- **第四周** (22-31)：

## 🎯 项目进度复盘
### 01 计算机补全计划
- **本月重点**：
- **完成情况**：

### 02 学校要求
- **课程状态**：
- **待处理遗留**：

## 📦 本月新增资产 (Output)
> 从每日日志中萃取最核心的笔记链接至此。
1. [[新笔记A]]

## 🌙 月度总结
- 

---
<%*
  // 自动化计算上一月和下一月的逻辑
  let current = tp.date.now("YYYY-MM");
  let lastMonth = tp.date.now("YYYY-MM", "P-1M");
  let nextMonth = tp.date.now("YYYY-MM", "P+1M");
%>
[[<% lastMonth %>-Monthly-Summary|⬅️ 上一月]] | [[<% nextMonth %>-Monthly-Summary|下一月 ➡️]]