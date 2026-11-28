---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
description:
date: {{ .Date }}
image:
math:
license:
comments: true
draft: true
build:
    list: always    # 改成 "never" 可以不在列表中显示
---
