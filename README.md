# 🚀 Linux System Administration Practical Lab

**Course Info:** Operating Systems & Linux Administration  
**Total Value:** 20 Points (4 marks per section)  
**Core Themes:** Linux File Permissions, Storage Management, I/O Redirection, System Troubleshooting

---

## 📖 About This Project

This repository serves as the complete submission for the Linux System Administration lab. It demonstrates hands-on experience navigating and managing a Linux environment using terminal commands. Instead of relying on a GUI, all tasks were completed via the command line to showcase an understanding of core OS concepts.

Inside, you will find five distinct modules. Each module contains the raw commands used, the terminal outputs, and an analytical report detailing what the results mean for system administration. 

---

## 🎯 What Was Achieved

Throughout this lab, I successfully:
1. **Audited System Users & Networks:** Checked current user privileges, groups, and basic network connectivity to ensure the system was online and configured properly.
2. **Built a Secure Workspace:** Created a structured directory for development projects and applied strict file permissions, ownership rules, and ACLs to keep data secure.
3. **Analyzed File Systems:** Explored the differences between inodes, hard links, and symlinks, tracking how the OS handles file pointers.
4. **Managed Processes & I/O Streams:** Investigated resource limits (like maximum open files), redirected terminal outputs and errors, and managed file descriptors.
5. **Assessed Storage Health:** Evaluated disk utilization, checked mount points, and verified that the server had enough healthy block space and inodes for future deployments.

---

## 📂 Directory Layout

```
Linux_Assignment/
│
├── README.md                                   ← You are reading this
├── .gitignore                                  ← Excludes temporary logs and OS files
│
├── Q1_Linux_Environment_Verification/          ← User identity, shell, and network checks
├── Q2_Secure_Project_Workspace_Setup/          ← Directory creation and permission locking (umask/chmod)
├── Q3_File_System_and_Link_Analysis/           ← Hard vs soft links and inode tracking
├── Q4_File_Access_and_IO_Investigation/        ← Process limits and standard I/O redirection
└── Q5_Storage_Health_Assessment/               ← Disk space, mounted drives, and inode availability
```
*(Note: Each folder above contains an execution log, an output log, a detailed text report, and visual screenshots of the terminal).*

---

## 🛠️ Key Commands Utilized

Here is a quick reference to the tools I used to complete these modules:

- **Identity & Networking:** `whoami`, `id`, `ping -c 4`, `ip addr`
- **File System Operations:** `mkdir -p`, `ls -la`, `ls -li`, `pwd`
- **Security & Permissions:** `chmod`, `chown`, `umask`
- **Link Management:** `ln` (hard link), `ln -s` (symbolic link)
- **Monitoring & I/O:** `ulimit -n`, `lsof`, `df -h`, `df -i`, `lsblk`
- **Editing:** `vi` / `vim` 

---

## 📝 Additional Notes

- **OS Environment:** All tasks were performed on a standard Ubuntu Linux distribution.
- **Terminal Only:** To meet the strict requirements of this assignment, no graphical text editors were used. Every single report file was written and saved directly inside the terminal using the **vi** editor.
- **Visual Evidence:** Screenshots are provided in each directory to prove the commands were run manually.

---

*Submitted for the Linux System Administration graded assignment.*
