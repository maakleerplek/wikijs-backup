---
title: Temporary HTL Server
description: Temporary HTL server — a laptop running Ubuntu Server hosting the InvenTree backend and stock management frontend.
published: true
date: 2026-10-10T18:07:02.409Z
tags: 
editor: markdown
dateCreated: 2026-06-01T05:42:59.300Z
---

# Temporary HTL Server

The current HTL server is a **laptop running Ubuntu Server**. It hosts the InvenTree stock database, the stock management frontend, and other HTL services. This is a temporary setup — it will be migrated to proper infrastructure with `*.maakleerplek.be` domains by the ICT team.

## Access

```
ssh htl-tempserver@10.72.3.68
```

Password: see [HTL Passwords](/volunteers/htl-passwords) (guest)

> Only accessible on the HTL local network.
{.is-warning}

## Hosted Services

| Service | Address | Notes |
|---|---|---|
| InvenTree (stock database) | [http://10.72.3.68:80](http://10.72.3.68:80) | Login: HTL / see passwords |
| Stock Management Frontend | [https://10.72.3.68:8086](https://10.72.3.68:8086) | Volunteer & checkout app |

## Maintainers

Maintainers are listed in the relevant **GitHub repositories** under the [maakleerplek](https://github.com/maakleerplek) organisation. For urgent issues, post in the HTL WhatsApp group.

Want to help develop the server or the stock system? Contact the current **stock manager** or **IT**.

## See Also

- [HTL Passwords](/volunteers/htl-passwords)
- [Stock Management System](/volunteers/stock-system)
- [Info Screen — Raspberry Pi Kiosk](/it/kiosk-screen)