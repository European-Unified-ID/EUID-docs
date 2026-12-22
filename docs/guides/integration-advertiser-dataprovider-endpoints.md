---
title: Advertiser/data provider integration to HTTP endpoints
sidebar_label: HTTP endpoints
description: Integration for organizations that collect user data and push it to other participants, coding to HTTP endpoints rather than an SDK or Snowflake.
hide_table_of_contents: false
displayed_sidebar: sidebarAdvertisers
---

import Link from '@docusaurus/Link';
import SnptPreparingEmailsAndPhoneNumbers from '../snippets/_snpt-preparing-emails-and-phone-numbers.mdx';

# Advertiser/data provider integration to HTTP endpoints

This guide covers integration steps for advertisers and data providers to integrate with EUID by writing code to call EUID HTTP endpoints, rather than using another implementation option such as an SDK or Snowflake.

:::tip
For a summary of all integration options and steps for advertisers and data providers, see [Advertiser/data provider integration overview](integration-advertiser-dataprovider-overview.md).
:::

## Preparing personal data for processing

<SnptPreparingEmailsAndPhoneNumbers />

## High-level steps

At a high level, the steps for advertisers and data providers integrating with EUID are as follows:

1. [Generate raw EUIDs from personal data](#1-generate-raw-euids-from-personal-data)

2. [Store raw EUIDs and refresh timestamps](#2-store-raw-euids-and-refresh-timestamps)

3. [Manipulate or combine raw EUIDs](#3-manipulate-or-combine-raw-euids)

4. [Send stored raw EUIDs to DSPs to create audiences or conversions](#4-send-stored-raw-euids-to-dsps-to-create-audiences-or-conversions)

5. [Monitor for raw EUID refresh](#5-monitor-for-raw-euid-refresh)

6. [Monitor for opt-out status](#6-monitor-for-opt-out-status)

## Integration diagram

The following diagram outlines the steps that data collectors must complete to map personal data to raw EUIDs for audience building and targeting.

Personal data refers to a user's normalized email address or phone number, or the normalized and SHA-256-hashed email address or phone number.

![Advertiser flow](images/advertiser-flow-endpoints-mermaid-v3.png)

<!-- diagram source: resource/advertiser-flow-endpoints-mermaid-v3.md.bak -->

### 1: Generate raw EUIDs from personal data

| Step | Endpoint | Description |
| --- | --- | --- |
| 1-a | [POST&nbsp;/identity/map](../endpoints/post-identity-map.md) request | Send a request containing personal data to the identity mapping endpoint. |
| 1-b | [POST&nbsp;/identity/map](../endpoints/post-identity-map.md) response | The raw EUID (`u` field) returned in the response can be used to target audiences on relevant DSPs.<br/>The response returns a user's raw EUID (`u`), refresh timestamp (`r`), and optionally the previous raw EUID (`p`) if the current EUID was rotated within the last 90 days. Use the refresh timestamp to determine when to refresh the EUID. For details, see [5: Monitor for raw EUID refresh](#5-monitor-for-raw-euid-refresh). |

### 2: Store raw EUIDs and refresh timestamps

The response from Step 1, [Generate raw EUIDs from personal data](#1-generate-raw-euids-from-personal-data), contains mapping information. We recommend that you store the following information returned in Step 1:

- Cache the mapping between personal data and raw EUID (`u` field).
- Store the refresh timestamp (`r` field) to know when the raw EUID could refresh.
- Optionally store the previous raw EUID (`p` field) if provided for users whose EUID was refreshed within the last 90 days.

### 3: Manipulate or combine raw EUIDs

Use the EUIDs you received in Step 1. For example, you might do one or more of the following:

- Do some manipulation: for example, combine raw EUIDs you generated from personal data and raw EUIDs received from another participant such as an advertiser or data provider.
- Add new raw EUIDs into an existing audience.

### 4: Send stored raw EUIDs to DSPs to create audiences or conversions

Use the raw EUIDs for some purpose such as:

   - Sending stored raw EUIDs to DSPs to create audiences and conversions.
   - Using the raw EUIDs for measurement.

For example, you could send the (<Link href="../ref-info/glossary-uid#gl-raw-euid">raw EUID</Link>) (`u` field) returned in Step 1-b to a DSP while building your audiences. Each DSP has a unique integration process for building audiences; follow the integration guidance provided by the DSP for sending raw EUIDs to build an audience.

You could also send conversion information via API or pixels for measurement (attribution) or for retargeting.

### 5: Monitor for raw EUID refresh

A raw EUID is an identifier for a user at a specific moment in time. The raw EUID for a specific user changes roughly once per year as part of the EUID refresh process.

The v3 `POST /identity/map` API provides a refresh timestamp (`r` field) in the response that indicates when each raw EUID might refresh. Use this timestamp to determine when to regenerate raw EUIDs for your stored data.

The raw EUID does not change before the refresh timestamp. After the refresh timestamp, remapping the personal data returns a new refresh timestamp, but the raw EUID might or might not change. It is possible for the raw EUID to remain unchanged for multiple refresh intervals.

We recommend checking for refresh opportunities daily. The following table shows the steps for monitoring raw EUID refresh.

| Step | Action | Description |
| :--- | :--- | :--- |
| 5-a | Local timestamp check | Compare the current time with the refresh timestamp (`r` field) you stored from the [POST&nbsp;/identity/map](../endpoints/post-identity-map.md) response previously. |
| 5-b | [POST&nbsp;/identity/map](../endpoints/post-identity-map.md) | If the current time is greater than or equal to the refresh timestamp, regenerate the raw EUID by calling the identity map endpoint again with the same personal data. |
| 5-c | Local storage update | Store the new raw EUID (`u` field), refresh timestamp (`r` field) and optionally previous EUID (`p` field) returned from the response. |

#### Determine whether to refresh a raw EUID

To determine whether to refresh a raw EUID, follow these steps:

1. Compare the current time with the refresh timestamp (`r` field) you stored from the [POST&nbsp;/identity/map](../endpoints/post-identity-map.md) response.

2. If the current time is greater than or equal to the refresh timestamp, regenerate the raw EUID by calling [POST&nbsp;/identity/map](../endpoints/post-identity-map.md) again with the same personal data.

This approach ensures your raw EUIDs remain current and valid for audience targeting and measurement.

### 6: Monitor for opt-out status

It's important to honor user opt-out status. Periodically, monitor for opt-out status, to be sure that you don't continue using raw EUIDs for users that have recently opted out.

There are two ways that you can check with the EUID <Link href="../ref-info/glossary-uid#gl-operator-service">Operator Service</Link> to make sure you have the latest opt-out information:

- Call the [POST&nbsp;/identity/map](../endpoints/post-identity-map.md) endpoint to check for opt-outs. If the personal data has been opted out, no raw EUID is generated.

- Check the opt-out status of raw EUIDs using the [POST&nbsp;/optout/status](../endpoints/post-optout-status.md) endpoint.

For details about the EUID opt-out workflow and how users can opt out, see [User opt-out](../getting-started/gs-opt-out.md).