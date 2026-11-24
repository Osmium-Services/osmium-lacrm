---
title: Connect Less Annoying CRM
tags: lacrm, crm, less annoying crm, api key, webhook, forms, pipeline, sales
page: admin/settings/lacrm
---

**Less Annoying CRM** connects your site to your CRM. Other services use it, for example to create trade customers from CRM sales.

## Set it up

1. In Less Annoying CRM, open **Settings > Programmer API** and copy your API key.
2. Open **Less Annoying CRM** settings, tick the box to connect, and enter the **API key**.
3. Optionally enter a **User ID**, which is used by **Test connection**. Leave it blank to test as the API key's own user.
4. Press **Save Settings**, then use **Test connection**.

While it is switched off, the webhook address answers "not found" and other services get nothing back from their lookups.

## Form submissions

Enter a **Form ID** to announce only that CRM form to the site. Leave it blank and every public form is announced.

## Sales announcements

Enter the **Pipeline ID** and the statuses that count as won and lost. Leave all three blank and no sales are announced. Press **List pipelines** to find the IDs.
