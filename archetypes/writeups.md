---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
draft: true
case_id: "RPT-00X"            # next available RPT number — check the ledger at /writeups/ before assigning
category: ""                  # e.g. dom-xss, auth-bypass, logic, web3
case_status: "research-note"  # controlled values: research-note | self-disclosure | coordinated-disclosure
methodology:
  - "architecture mapping"
description: ""               # one line: what was investigated and the outcome — used in meta/OG
tags: []
---

> **Case:** {{ replace .File.ContentBaseName "-" " " | title }}
> **Status:** DRAFT — do not publish until evidence is sanitized end to end

## Executive summary

<!-- The question investigated and the result, without hype. -->

## Context and scope

<!-- What system or behavior was in scope; anonymize where necessary. -->

## Architecture map

<!-- Relevant components and boundaries. -->

## Hypothesis

<!-- The specific security assumption being tested. -->

## Testing and evidence

<!-- Reproducible steps and sanitized evidence. -->

## Impact

<!-- Demonstrated impact; separate assumptions from proven behavior. -->

## Remediation and lessons

<!-- Where applicable. Leave sections empty if irrelevant — delete them rather than padding. -->
