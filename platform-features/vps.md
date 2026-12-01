---
description: >-
  Linux servers with root over SSH. First buy RAM and SSD quota, then create the
  machine with New VPS.
icon: server
tags:
  - new
---

# VPS

## 🖥️ What is a VPS on Discloud?

A VPS is a cloud computer that is yours alone, with **root** access over SSH. You install and run whatever you need on it.

It does **not** use the RAM or disk of the bots and sites plan. Its quota is a separate [add-on](addons.md).

{% hint style="success" %}
There are **two separate steps**. Buying quota does **not** create a machine. Creating a machine **only works** if you already have free quota.
{% endhint %}

| Order   | What to do                              | Dashboard button  |
| ------- | --------------------------------------- | ----------------- |
| **1st** | Buy (or increase) RAM + SSD quota       | **Buy resources** |
| **2nd** | Create the machine that uses that quota | **New VPS**       |

***

## 📍 Where to find it

In the [Discloud Dashboard](https://discloud.com/dashboard), open **VPS** in the sidebar.

At the top of the page you see:

* **Buy resources**, which opens the quota purchase (RAM + SSD).
* **New VPS**, which opens the machine form. Use it only after you have paid, free quota.

The same quota also shows up under **Subscription → Add-ons**.

***

## 💾 Step 1: buy quota (RAM + SSD)

Without quota, the VPS list is empty and the dashboard asks you to **buy resources** before creating a machine.

{% stepper %}
{% step %}
**Open VPS**

Dashboard → **VPS**.
{% endstep %}

{% step %}
**Click Buy resources**

The button is at the top of the page. When the list is empty, it also shows up in the middle of the screen.
{% endstep %}

{% step %}
**Pick the GB of RAM and SSD**

Both are bought **together** in the same payment. You see the monthly total before paying.

| Resource | Minimum   | Step            |
| -------- | --------- | --------------- |
| RAM      | **4 GB**  | 4 GB at a time  |
| NVMe SSD | **50 GB** | 50 GB at a time |
{% endstep %}

{% step %}
**Pay and go back to VPS**

After payment, the quota is on the account. The dashboard shows how much is **in use**, **free** and the **total**. With free quota, you can create the machine.
{% endstep %}
{% endstepper %}

### 💡 What quota is (and is not)

Quota is an **account reserve**, not "a ready-made machine". Example: 16 GB of RAM and 200 GB of SSD can become one 16/200 machine or two 8/100 machines, as long as the total fits in what you bought.

<figure><img src="../.gitbook/assets/vps-quota-pool.png" alt="Diagram of the RAM and SSD quota split between two VPS"><figcaption></figcaption></figure>

* You can **increase** the quota later, again through **Buy resources**.
* You can **decrease** it only down to what your machines already use.
* IPv4, IPv6 and unlimited traffic come **with the machine**, not with the quota purchase.

{% hint style="danger" %}
**Canceling the VPS quota subscription destroys every machine on the account.** Deleting a machine does not cancel the quota billing.
{% endhint %}

***

## 🚀 Step 2: create the machine

Only continue here if the account already has enough **free quota**. The minimum for one machine is 4 GB of RAM and 50 GB of SSD free.

{% stepper %}
{% step %}
**Click New VPS**

On **VPS**, in the top right corner, click **New VPS**, next to **Buy resources**. This is the button that opens machine creation, not the quota purchase.

<figure><img src="../.gitbook/assets/vps-1-nova-btn-en.png" alt="VPS list with the New VPS button highlighted"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Fill in the New VPS form**

The **New VPS** side panel opens. At the top you see the **Account quota**, with how much is free and how much this machine will reserve. Then fill in:

| Field                | What it is                                                                                      |
| -------------------- | ----------------------------------------------------------------------------------------------- |
| Name and description | Your own labels. They don't change the price.                                                   |
| RAM (GB)             | How much **free** quota this machine reserves. Minimum **4 GB**, maximum **32 GB** per machine. |
| Disk (GB)            | Reserved SSD. Minimum **50 GB**, maximum **500 GB** per machine.                                |
| vCPU                 | Calculated from the RAM. You **don't** choose it, but the screen shows a preview.               |
| Region               | Currently: **North America**. Creation needs a free IP in that region.                          |
| Operating system     | Ubuntu and others available at the moment.                                                      |

<figure><img src="../.gitbook/assets/vps-2-create-sheet-en.png" alt="New VPS form with quota, name, RAM, disk, region and OS"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
**Confirm with Create VPS**

At the bottom of the form, click **Create VPS**. This does **not** open a new plan: it only reserves GB you already bought. The initial status is **Provisioning** (about 45 seconds). Then it changes to **Online**, with an IP.
{% endstep %}

{% step %}
**Copy the SSH access**

The machine overview shows the IPv4/IPv6, the `root` user, the password and the SSH command. Save the password. It is also sent to the account's email.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
If **New VPS** asks you to buy resources or creation fails for lack of quota, go back to **Step 1** and increase the quota. Without free GB, the machine won't start.
{% endhint %}

### 🧮 vCPU (by machine RAM)

| Machine RAM     | vCPU        |
| --------------- | ----------- |
| Less than 4 GB  | Not created |
| 4 GB to < 8 GB  | 2 vCPU      |
| 8 GB to < 16 GB | 4 vCPU      |
| 16 GB or more   | 8 vCPU      |

### 🚦 Status

| Status           | Meaning                            |
| ---------------- | ---------------------------------- |
| Awaiting payment | Quota not paid yet                 |
| Provisioning     | Creating the server                |
| Online           | Up and running                     |
| Suspended        | Offline (billing or account block) |
| Error            | Creation or an operation failed    |

***

## 🔑 SSH access

On the machine overview: **IPv4**, **IPv6**, user **root**, **password** and **SSH** command.

{% hint style="warning" %}
The password is **not stored in billing**. Copy it as soon as it shows up. Discloud also sends the IP, user and password by email. If you lose the password, recreate the machine (this wipes the disk) or change the password from inside SSH.
{% endhint %}

***

## 🛠️ After it's created

| Action                 | Data                                        | Quota and IP                                                           |
| ---------------------- | ------------------------------------------- | ---------------------------------------------------------------------- |
| Start / stop / restart | The disk is kept                            | Kept                                                                   |
| Increase RAM or disk   | The disk is kept. Only up to the free quota | The machine takes more of the quota                                    |
| Recreate               | **Wipes the disk** and reinstalls the OS    | Quota and IP are kept                                                  |
| Delete the machine     | The machine no longer exists                | The quota **stays on the account** and becomes free. Billing continues |
| Cancel VPS quota       | **Every VPS is destroyed**                  | The RAM/SSD subscription ends                                          |

{% hint style="warning" %}
You can't shrink the RAM or disk of an existing machine. For a smaller one, delete this one (or free up quota from others) and create it again.
{% endhint %}

***

## 🔀 VPS and applications

|         | Applications plan   | VPS                  |
| ------- | ------------------- | -------------------- |
| Product | Managed bot or site | Linux with root      |
| Billing | Discloud plan       | RAM + SSD add-on     |
| Limit   | Plan RAM            | The quota you bought |
| Access  | Dashboard           | SSH                  |

A VPS does **not** show up in the applications list. A Discloud site does **not** turn into a VPS.

***

## 🧭 Next steps

{% content-ref url="addons.md" %}
[addons.md](addons.md)
{% endcontent-ref %}

{% content-ref url="../faq/troubleshooting-solutions/where-to-find-things-in-the-dashboard.md" %}
[where-to-find-things-in-the-dashboard.md](../faq/troubleshooting-solutions/where-to-find-things-in-the-dashboard.md)
{% endcontent-ref %}
