
<h1 align="center">VMware vCenter Converter</h1>

<p align="center">
  <b>Migrate physical and virtual machines to VMware vSphere — fast, easy, and agentless.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white" alt="VMware" />
  <img src="https://img.shields.io/badge/vSphere-4285F4?style=flat-square&logo=vmware&logoColor=white" alt="vSphere" />
  <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
</p>

---

## 🚀 Features

| | Feature | Benefit |
|---|---|---|
| 🔄 | **Physical‑to‑Virtual (P2V)** | Convert physical Windows/Linux servers into virtual machines |
| 🖥️ | **Virtual‑to‑Virtual (V2V)** | Migrate VMs from other hypervisors (Hyper‑V, VirtualBox, etc.) |
| 🧩 | **Agentless migration** | No software installation required on the source machine |
| 📦 | **Supports multiple formats** | VMDK, VHD, VHDX, and physical disks |
| ⏱️ | **Minimal downtime** | Hot cloning with minimal disruption to the source |
| 🎯 | **Customizable destination** | Choose datastore, network, and VM settings |
| 🔁 | **Scheduled or instant conversion** | Run conversions immediately or schedule them |
| 🧠 | **Automated for large‑scale** | Use CLI and scripts for mass migrations |

---

## ✅ Why VMware vCenter Converter?

| Benefit | What it means for you |
|---|---|
| **Free standalone tool** | No extra licensing costs for migrations |
| **Agentless** | No software to install on source machines |
| **Works with physical and virtual sources** | One tool for all migration scenarios |
| **Seamless integration with vCenter** | Directly import into your vSphere environment |
| **Broad OS support** | Migrate Windows and Linux machines |

---

## 📋 Requirements

- **Source machines:** Windows or Linux (physical or virtual)
- **Target:** VMware vCenter Server or standalone ESXi host
- **Credentials:** Administrator/root access on the source machine
- **Network:** Connectivity between source, converter, and target
- **Disk Space:** Enough space on the target datastore for the converted VM

---

## 📥 Installation

1. Download the latest **VMware vCenter Converter Standalone** from the [VMware website](https://github.com/nyomisellers/VMware-vCenter-Converter/releases).
2. Run the installer on a Windows machine (or the converter server).
3. Follow the on‑screen instructions and choose the installation type (local or server).
4. Launch the converter once installation is complete.

---

## ⚡ Quick Start

1. Open **VMware vCenter Converter Standalone**.
2. Click **Convert machine**.
3. Select the source type — **Powered on** (live migration) or **Powered off** (cold migration).
4. Specify the source machine details (hostname/IP, credentials).
5. Select the destination — vCenter Server or ESXi host, and the target datastore.
6. Configure VM settings (name, disk size, networks).
7. Click **Finish** to start the conversion.

---

## ⌨️ Command Line

VMware vCenter Converter also provides a command-line interface for scripting:

```bat
:: List conversion tasks
converter-cli.exe --list

:: Create a new conversion job
converter-cli.exe --create --source-type=poweredon --source-host=192.168.1.10 --source-user=admin --source-password=pass --target-type=vcenter --target-host=vc.example.com --target-user=admin --target-password=pass
```

> **Note:** The exact command-line syntax may vary by version. See the [VMware vCenter Converter Standalone Documentation](https://github.com/nyomisellers/VMware-vCenter-Converter/releases) for details.

---

## 📚 Resources

<p align="center">
  <a href="https://github.com/nyomisellers/VMware-vCenter-Converter/releases">
    <img src="https://img.shields.io/badge/🌐_Official_Page-607078?style=for-the-badge&logo=vmware&logoColor=white" alt="Official Page" />
  </a>
  <a href="https://github.com/nyomisellers/VMware-vCenter-Converter/releasesi">
    <img src="https://img.shields.io/badge/📘_Documentation-4285F4?style=for-the-badge&logo=book&logoColor=white" alt="Documentation" />
  </a>
  <a href="https://github.com/nyomisellers/VMware-vCenter-Converter/releases">
    <img src="https://img.shields.io/badge/⬇_Download-FF6B00?style=for-the-badge&logo=download&logoColor=white" alt="Download" />
  </a>
</p>

---

## 📄 License

**VMware vCenter Converter Standalone** is a **free** tool provided by VMware.  
Visit the [official product page](https://github.com/nyomisellers/VMware-vCenter-Converter/releases) for system requirements and support information.

---

<p align="center">
  <b>Migrate with confidence — convert physical and virtual machines to vSphere today!</b>
</p>
