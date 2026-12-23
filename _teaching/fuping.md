---
title: "电脑副屏相关"
collection: teaching
type: "技术"
excerpt: ''
permalink: /teaching/fuping
date: 2026-12-22 17:30:00
---

# 简介

  最近做的项目基本上和副屏相关， 现在这个方向竞争也很激烈， 哈哈，特别是现在agent coding， 很多人可能不在电脑前， 希望通过副屏操作，也有一部分人开的东西很多， 
  希望副屏能展示重点内容，包括聊天软件，公司办公，邮件等等， 希望聚合这些信息，提炼出重点信息，再通过副屏进行聚焦，进行处理。

  看了市面上一堆竞品，各个领域方向的都有。

  列举主要的：

  资信类的： Linq。

  硬件副屏类的： open deck

  ai coding 类的，一大把：
    1. https://github.com/getpaseo/paseo/tree/main
    2. https://github.com/pingdotgg/t3code?utm_source=chatgpt.com
    3. https://github.com/1molchuan/Trizano/tree/main
    4. https://github.com/cnidrs/symphony?utm_source=chatgpt.com
    5. https://github.com/stablyai/orca?utm_source=chatgpt.com
    6. https://github.com/ersinkoc/phonebox/blob/main/docs/README.zh.md


# 重点说下 ai coding 类的吧

  codex cli， Claude code cli 等 agent， 
  要通过副屏控制， 基本上是启动子进程的方式进行的。

  进程之间的通信方式：
   1. stdin/out 协议 
   2. ACP 协议
   3. ws协议

   以上的方式基本上是基于子进程进行处理的。

  就是在做副屏的时候， 要求实时控制电脑上运行的agent， 但是使用我们的屏的时候， 需要用我们PC端的软件，启动agent， 才能对agent 进行控制哈哈。 这是硬伤。

  硬件都能控制agent了， 那Android 和 ios 等其它终端一样可以控制的。只是现在要处理不限制用户用我们的pc软件启动 agent cli，进行任务提交，确认等问题。 哈哈。 
  动态控制一个别人的进程，除非暴露了接口，或者子进程启动接管std 流，前提进程交互是通过std流通信的。




   

  
