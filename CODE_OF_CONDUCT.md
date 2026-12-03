# Protheus RPO Patch Manager

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,100:2C5364&height=220&section=header&text=Protheus%20Rpo%20Patch%20Manager&fontSize=55&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Automate%20Your%20Erp%20Updates%20Without%20The%20Headache&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-2.8.0-2C5364?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-97.3K-0F2027?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-windows%20%7C%20protheus-00E676?style=flat-square&logo=windows&logoColor=white)

</div>

---

## 🏢 The Ultimate ERP Patch Tool

Protheus is one of the most powerful ERPs in Latin America, powering thousands of enterprises. But anyone who has worked with it knows the pain of patch management. Applying updates (P12 patches) is a slow, risky, and manual process. One wrong file can break the entire system, causing downtime and lost revenue.

**Protheus RPO Patch Manager** is the solution. This is a powerful, open-source desktop application designed to automate the entire patch lifecycle. It is not just a simple file copier; it is a complete deployment orchestrator.

This repository provides a sleek, native Windows interface that connects to your Protheus server. It allows you to upload patches, validate the files, create automatic backups, and apply the updates with a single click. It includes a rollback feature, ensuring that if anything goes wrong, you can instantly revert to the previous stable version. It is the ultimate tool for Protheus administrators.

<img width="1672" height="941" alt="2716d5c5-ddc9-4b8c-821e-fd261679c84e" src="https://github.com/user-attachments/assets/d3a57b6c-e144-486b-9279-dceb248ea747" />

---

## 🏗️ The Three Layers Of The Manager

We have structured the tool to handle every aspect of the patch process.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Uploader** | Transfers the patch files to the server | SFTP, SSH |
| **The Validator** | Checks for missing files and conflicts | Python, Hashlib |
| **The Deployer** | Applies the patch and restarts the services | TOTVS AppServer |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **One-Click Patch** | Apply P12 patches without manual file copying |
| **Automatic Backup** | Creates a snapshot of the current RPO before applying |
| **Rollback Support** | Instantly revert to the previous version if needed |
| **File Integrity Check** | Validates MD5 hashes before deployment |
| **Service Management** | Automatically restarts the AppServer after patching |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to automate your patches?

[![Get Manager](https://img.shields.io/badge/🏢_GET_MANAGER-0F2027?style=for-the-badge&logoColor=white)](https://share.google/5atJ9ZqIN38xwNH4E)

</div>

---

## ⚙️ Quick Setup

You will need Windows 10+, Python 3.9+, and SSH access to your Protheus server.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/protheus-rpo-patch-manager.git

# Step 2: Install dependencies
pip install -r requirements.txt

# Step 3: Configure your server credentials
cp .env.example .env
# Add your PROTHEUS_HOST, USER, and PASSWORD

# Step 4: Launch the application
python main.py
```

Once the app launches, you will be greeted by a sleek dashboard. Select your patch file, click "Validate," and then click "Deploy." The app will handle the rest, including the backup and service restart.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-2C5364?style=for-the-badge&logoColor=white)](https://share.google/5atJ9ZqIN38xwNH4E)

</div>

---

## 🧠 Under The Hood: The Patch Validation

How does the manager ensure a patch is safe? It uses **Hash Validation**.

Every file in a Protheus patch has a unique MD5 hash. Our tool calculates the hash of the file on your local machine and compares it to the hash stored in the patch manifest. If they match, the file is valid. If they don't, the file is corrupted or missing, and the tool aborts the deployment.

We also check for **File Conflicts**. If a file in the patch already exists in your RPO and has been manually modified, the tool will warn you before overwriting it. This prevents you from losing customizations.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyQt](https://img.shields.io/badge/PyQt-41CD52?style=flat-square&logo=qt&logoColor=white)
![Paramiko](https://img.shields.io/badge/Paramiko-000000?style=flat-square&logo=ssh&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![TOTVS](https://img.shields.io/badge/Protheus-00E676?style=flat-square&logo=totvs&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that ERP management should be simple and safe. If you have found a bug in the validation logic, improved the rollback feature, or want to add support for a new Protheus version, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-feature`).
3. **Commit** your changes (`git commit -m 'Add new feature'`).
4. **Push** to the branch (`git push origin feature/new-feature`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your deployment strategies, ask for help with Protheus configuration, and discuss the latest trends in ERP management.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@protheus-patch.dev.

---

<div align="center">

### ⭐ If this tool simplifies your ERP updates, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/protheus-rpo-patch-manager)

---

### 🚀 Start automating today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/5atJ9ZqIN38xwNH4E)

<sub>Crafted with precision and ❤️ by the Protheus RPO Patch Manager community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,100:0F2027&height=120&section=footer)

</div>