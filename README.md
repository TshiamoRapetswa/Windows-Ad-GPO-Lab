# Windows-Ad-GPO-Lab

An end-to-end Windows Active Directory and Group Policy lab built on an isolated domain (`apexstudio.local`) featuring a domain controller (`APXJHBDCV001`) and a domain-joined workstation (`APXJHBWKS001`). The project covers structuring an Organizational Unit (OU) hierarchy under `_ApexStudio`, provisioning SMB shares for software deployment and shared studio storage, automating software installation and drive mapping through Group Policy Objects (GPOs), and verifying policy enforcement on the client workstation.

---

## Lab Environment & Topology

| Component / Role | Hostname / Identifier | Purpose & Configuration |
| :--- | :--- | :--- |
| **Active Directory Domain** | `apexstudio.local` | Isolated lab domain hosting directory services, GPOs, and file shares |
| **Domain Controller** | `APXJHBDCV001` | Runs Active Directory Domain Services (AD DS), Group Policy Management, and SMB file shares (`Software$` and `StudioShares$`) |
| **Client Workstation** | `APXJHBWKS001` | Domain-joined workstation used to test OU targeting, GPO application, software installation, and drive mapping |
| **Target Department OU** | `_ApexStudio > Departments > Creative_Design` | Scoped container holding creative department users/objects for targeted policy application |

---

## Directory Structure & File Shares

* **OU Hierarchy (`_ApexStudio > Departments > Creative_Design`):** Separates studio organizational units under a root `_ApexStudio` container so GPOs can target specific departments cleanly without affecting unrelated accounts or machines.
* **Software Deployment Share (`Software$`):** Hosted on `APXJHBDCV001` and backed by `C:\SoftwareDeploy` to store installation packages (such as the 7-Zip 26.06 installer) accessible by target domain systems/users.
* **Studio File Share (`StudioShares$`):** Hosted on `APXJHBDCV001` as a centralized shared folder exposed to users via mapped drive `S:`.

---

## Group Policy Objects (GPOs)

1. **`GPO-Software-Deployment`**
   * **Objective:** Automate software provisioning from the central share rather than performing manual workstation installations.
   * **Configuration:** Deploys **7-Zip 26.06** from the shared deployment source (`Software$` / `C:\SoftwareDeploy`).
2. **`GPO-Drive-Mappings`**
   * **Objective:** Provide consistent network drive access for department workflows.
   * **Configuration:** Maps drive letter **`S:`** to **`\\APXJHBDCV001\StudioShares$`** for target users in `Creative_Design`.
3. **`GPO-Creative-Performance-And-Theme`**
   * **Objective:** Standardize workstation responsiveness and visual/theme preferences for the creative department profile.
   * **Configuration:** Applies performance tuning and desktop/theme settings linked to the target OU scope.

---

## Policy Application & Verification

After linking GPOs to the `_ApexStudio` / `Creative_Design` hierarchy and ensuring `APXJHBWKS001` has network reachability to `APXJHBDCV001`:

1. **Refresh & Apply Policies:** Run `gpupdate /force` on `APXJHBWKS001` (and sign out/sign back in when testing user/drive/software policies that apply at logon).
2. **Verify Software Installation:** Confirm **7-Zip 26.06** is installed and accessible on `APXJHBWKS001`.
3. **Verify Drive Mapping:** Confirm drive **`S:`** appears in File Explorer / command line pointing to **`\\APXJHBDCV001\StudioShares$`**.
4. **Review Evidence:** Inspect the captured workstation state in `screenshots/09-wks-7zip-and-drive-s.png` and the full write-up in `Windows Active Directory and GPO Lab Report.pdf`.

![7-Zip and S: Drive Verification](screenshots/09-wks-7zip-and-drive-s.png)

---

## Repository Contents

* `README.md` — Project overview, lab topology, share and GPO documentation, and verification guide.
* `Windows Active Directory and GPO Lab Report.pdf` — Detailed formal report documenting the `apexstudio.local` lab setup, configuration, and verification.
* `screenshots/` — Lab verification screenshots, including `09-wks-7zip-and-drive-s.png` showing 7-Zip 26.06 and the mapped `S:` drive on `APXJHBWKS001`.
