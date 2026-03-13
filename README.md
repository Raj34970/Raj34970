<!-- ========================= -->
<!--  GitHub Profile README   -->
<!-- ========================= -->

![Banner](./assets/banner.png)

<h1 align="center">👋 Hi, I'm Rajarshi Ganguly</h1>

<p align="center">
  <b>SysOps Engineer | Homelab Enthusiast | Infrastructure as Code Advocate</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Role-SysOps%20Engineer-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Location-France 🇫🇷-success?style=flat-square" />
  <img src="https://img.shields.io/badge/Origin-India 🇮🇳-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Homelab-Lxhome-purple?style=flat-square" />
</p>

---

## 👨‍💻 About Me

Hello there!  
I'm **Rajarshi Ganguly**, originally from **India 🇮🇳**, currently living and working in **France 🇫🇷** as a **full-time SysOps Engineer**.

I’m deeply passionate about:
- 🏗 **Infrastructure as Code (IaC)**
- 🔧 **Automation & Reliability**
- 🖥 **Low-power homelabs**
- ☁️ **Cloud-like architecture at home**

Most of my learning, experiments, and production-grade setups live inside my homelab called **`lxhome`**.

---

## 🏠 Lxhome — My Homelab

<div style="background-color: #EEEEEE; padding: 10px; margin:20px; border-radius: 10px;">
<p align="center">
  <img src="assets/lxhome.gif" alt="Architecture animation" width="700">
</p>
</div>

</span>

<p align="center">
  <img src="https://img.shields.io/badge/Power~30W-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Virtualization-Proxmox-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Focus-Automation%20%26%20Resilience-blue?style=flat-square" />
</p>

### ❓ What is **lxhome**?

**Lxhome** is my personal homelab infrastructure built with **efficiency, resilience, and automation** in mind.

- 🖥 **2× Dell OptiPlex** (second-hand)
- ⚡ **~30 watts total power consumption**
- 🧠 Designed to behave like a **mini private cloud**

Both servers run **:contentReference[oaicite:0]{index=0}** as the virtualization layer.

---

### 🧱 Architecture Overview

Initially, lxhome started with **one server**, but I quickly realized the **main bottleneck was backup retention and redundancy**.

To solve this:
- ➕ I added a **second node**
- ☁️ This node acts as a **cloud-style storage & backup server**
- 💾 Uses **:contentReference[oaicite:1]{index=1}** for reliability and performance

> 💡 *Spoiler alert:*  
> I experimented with other NVMe drives, but the **990 Pro is best-in-class** — extremely robust and production-grade.

---

### 🔧 Config / Control Server Responsibilities

One of the servers is dedicated primarily as a **configuration & control plane**, running:

- 🔀 Reverse **Proxy**
- 🧪 **:contentReference[oaicite:2]{index=2}**
- 🐳 **:contentReference[oaicite:3]{index=3}** Cluster
- ☸️ **:contentReference[oaicite:4]{index=4}** (Control Plane)
- 📂 **SFTP**
- 📈 Monitoring, logging & internal services  
- ➕ *…and much more*

Everything is **automated, reproducible, and version-controlled**.

---

## 🌌 Galaxy Collection for Lxhome

<p align="center">
  <img src="https://img.shields.io/badge/IaC-Ansible-red?style=flat-square" />
  <img src="https://img.shields.io/badge/Automation-First-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Reusable-Collections-green?style=flat-square" />
</p>

### 📦 Ansible Galaxy Collection

I’ve been using **:contentReference[oaicite:5]{index=5}** for a long time, and over time I realized I was **repeating the same service setups again and again**.

So I built a **custom Ansible Galaxy collection** specifically for **lxhome**.

#### Why?

- 🔁 Reusability across environments
- 🧱 Infrastructure as Code (IaC)
- 🚀 Faster provisioning
- 🧠 Clean, opinionated abstractions

> As a SysOps engineer, I prefer calling **pre-compiled collections**,  
> the same way an experienced Java developer relies on **constructors**  
> to properly initialize objects.

---

## 🛠️ Tech Stack & Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,docker,kubernetes,ansible,jenkins,git,bash" />
</p>

---

## 📜 Philosophy

- ⚙️ *Automate everything*
- 📦 *If it’s not reproducible, it’s broken*
- 🔐 *Backups are not optional*
- 🧪 *Homelabs are production environments for learning*

---

## 🔗 Connect With Me

<p align="center">
  <a href="https://www.linkedin.com/in/rajarshi-ganguly-819b76284/">
    <img src="https://img.shields.io/badge/LinkedIn-Rajarshi%20Ganguly-blue?style=flat-square&logo=linkedin" />
  </a>
</p>
