---
title: "Mobile data on the LG L3: the stock RIL speaks a different dialect"
date: 2026-12-17
description: "With CM7 on the E400, signal and calls worked but mobile data stayed in CONNECTING. A dump of the RIL parcel showed why."
tags: [android, ril, e400]
draft: false
slug: mobile-data-e400-ril
---

On the **LG Optimus L3 (E400)** running {{< g "cm" "CyanogenMod" >}} 7, the SIM, calls and SMS worked, but mobile data stayed in `CONNECTING` forever. The radio did bring up the `rmnet0` interface; the failure was on the Java side.

## The symptom

`DataConnection.onSetupConnectionCompleted` threw a `NumberFormatException`. The {{< g "gingerbread" "Gingerbread" >}} framework expected the `SETUP_DATA_CALL` reply to be three strings: `{cid, ifname, ip}`. The stock V10c `libril` answers in the RIL version 6 format, so the framework read shifted fields.

## The wrong hypothesis

My first parser assumed a `suspendRetryTime` field, as in later RIL versions. It does not exist. I saw it by dumping the raw reply parcel to the log. The real order is:

```
version, num, and for each call:
status, cid, active, type, ifname, addresses, dnses, gateways
```

Without that dump I would have kept tuning the parser blind.

## The fix

It lives in `LGEQualcommUiccRIL`, which was already in the device tree for the card status:

- `processSolicited` looks at the reply's serial number. If the request is `SETUP_DATA_CALL` and there is no error, it parses it with its own parser. Otherwise it rewinds the parcel and lets the base class handle it.
- `responseSetupDataCall` returns `{cid, ifname, first address}`, or null if `status` is not 0, in which case the request finishes with `GENERIC_FAILURE`.
- `responseDataCallList` reads the same format for `DATA_CALL_LIST_CHANGED`.

The classes are in the same package as `RIL.java`, so they reach `mRequestsList` and `RILRequest` without touching the framework.

## The APN

The APN was missing too. CM's list did not have Movistar Peru with its credentials, so I took it from the stock firmware (`movistar.pe`, user and password, PAP authentication) and put it in an `apns-conf.xml` in the device tree. That file has to be copied **before** `gsm.mk` in the product `.mk`, because the build system keeps the first copy rule for a destination.

## What I checked

With the final zip: mobile data connected with `rmnet0` up, incoming and outgoing calls, SMS and speakerphone. I did not test MMS.

## The lesson

A stock blob is not just any RIL version: it speaks the one it ships with. Before writing a parser, dump the real reply.
