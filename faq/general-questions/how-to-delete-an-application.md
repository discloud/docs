---
description: >-
  Delete one or more applications from the dashboard: select them in the list,
  click Delete and confirm by typing delete.
icon: trash
---

# How to delete an application?

## 🗑️ Overview

In the [Discloud Dashboard](https://discloud.com/dashboard), you delete applications from the **applications list**. Select the application and use **Delete** on the actions bar.

You can delete **one or several** applications at once.

{% hint style="danger" %}
Deletion is **permanent and irreversible**. To confirm, the dashboard asks you to type the word **`delete`**.

In some cases there may still be [Snapshots](../../platform-features/snapshots.md) on the account. They are not a full backup of the files.
{% endhint %}

***

## 🚀 Step by step

{% stepper %}
{% step %}
**Open the applications list**

Open the [Dashboard](https://discloud.com/dashboard). The applications list has search, filters (Status, Type, Language and Project) and the **Upload** button.
{% endstep %}

{% step %}
**Select the application**

Check the **checkbox** on the left of the application. A bar shows up with "1 selected" and the **Start**, **Stop**, **Restart** and **Delete** actions.

<figure><img src="../../.gitbook/assets/delete-app-select-en.png" alt="Applications list with MyBot selected and the actions bar"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Click Delete**

On the actions bar, click **Delete** (trash icon).

<figure><img src="../../.gitbook/assets/delete-app-action-en.png" alt="Actions bar with the Delete button highlighted"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Confirm by typing delete**

The confirmation window shows the name and ID of each application. Type **`delete`** in the field and click **Delete**, or **Cancel** to back out.

<figure><img src="../../.gitbook/assets/delete-app-confirm-en.png" alt="Confirmation window asking you to type delete"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

***

## ✅ What happens next

* The dashboard deletes each selected application.
* Deleted applications disappear from the list.
* If one fails, you get a warning. The others may still have been deleted.

***

## ⚠️ Before deleting

| Situation                  | What to do                                                                   |
| -------------------------- | ---------------------------------------------------------------------------- |
| You need the files         | Make a [backup](../../platform-features/backups.md) or download what matters |
| Domain or subdomain        | They are released afterwards. The subdomain may show up as **Free** again    |
| Application from a Team    | Only members with permission can delete it                                   |
| You want the history later | See [Snapshots](../../platform-features/snapshots.md)                        |

{% hint style="info" %}
You can also delete from the application overview. In that case, the confirmation asks for the application **name**.
{% endhint %}
