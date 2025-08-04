# 🎯 SQL Server Scheduled Backup to F: Drive on Windows Server 2022

This guide walks you through setting up **automated SQL Server database backups** to the `F:\` drive using **SQL Server Agent** in **SQL Server Management Studio (SSMS)**.

---

## ✅ Prerequisites

- SQL Server is installed and running.
- SQL Server Agent is running.
- You have `sysadmin` privileges.
- `F:\` drive exists with sufficient space and write permissions.

---

## 🔧 Step 1: Create Backup Folder

1. Log into Windows Server 2022.
2. Open **File Explorer**.
3. Navigate to `F:\`.
4. Create a folder named `SQLBackups`.
5. Set folder permissions:
   - Right-click the folder > **Properties** > **Security**.
   - Add `NT SERVICE\MSSQLSERVER` (or your specific SQL service account).
   - Grant **Modify** permission.

---

## 📁 Step 2: Create Backup Script in SSMS

1. Open **SQL Server Management Studio**.
2. Connect to your SQL Server instance.
3. Click **New Query** and paste the following:

   ```sql
   BACKUP DATABASE [YourDatabaseName]
   TO DISK = 'F:\SQLBackups\YourDatabaseName_Backup.bak'
   WITH FORMAT,
        INIT,
        NAME = 'Full Backup of YourDatabaseName',
        SKIP,
        NOREWIND,
        NOUNLOAD,
        STATS = 10;


🔁 Replace `YourDatabaseName` with your actual database name.

4. Click **Execute** to test the backup.

---

## 🕑 Step 3: Enable SQL Server Agent

1. In SSMS, open **Object Explorer**.
2. Scroll to **SQL Server Agent**.
3. If it shows a red icon, right-click and choose **Start**.

---

## 🗓️ Step 4: Create a Scheduled Backup Job

### 4.1: Create Job

1. Expand **SQL Server Agent** > Right-click **Jobs** > **New Job**.
2. Under **General** tab:

   * **Name:** `DailyDatabaseBackup`
   * Add a description (optional).

### 4.2: Add Job Step

1. Go to **Steps** tab > Click **New**.
2. Set:

   * **Step Name:** `BackupStep`
   * **Type:** `Transact-SQL script (T-SQL)`
   * **Database:** Select your database
   * Paste the backup script.
3. Click **OK**.

### 4.3: Add Schedule

1. Go to **Schedules** tab > Click **New**.
2. Set:

   * **Name:** `DailyAtMidnight`
   * **Schedule Type:** `Recurring`
   * **Frequency:** `Daily`
   * **Time:** `00:00` (or your preferred time)
3. Click **OK**.

### 4.4: Optional - Set Notifications

* Use the **Notifications** tab to:

  * Send emails
  * Write to Windows Event Log

4. Click **OK** to save the job.

---

## 🔁 Step 5: Test the Job

* Go to **SQL Server Agent** > **Jobs**.
* Right-click your job > **Start Job at Step...**
* Verify `.bak` file appears in `F:\SQLBackups`.

---

## 📌 Step 6: Verify Permissions & Monitor Space

* Ensure SQL Server has **write access** to `F:\SQLBackups`.
* Periodically check available space to avoid backup failures.

---

## 🧹 Optional: Auto-Delete Old Backups

You can add a second step to **delete backups older than 7 days**:

```sql
EXECUTE master.dbo.xp_cmdshell 'forfiles /p "F:\SQLBackups" /s /m *.bak /d -7 /c "cmd /c del @file"';
```

> ⚠️ Note:
>
> * Make sure `xp_cmdshell` is enabled.
> * Use with caution in production environments.

---

## 🔒 Security Notes

* Restrict access to the backup folder.
* Regularly test backups for integrity.
* Consider encryption and offsite storage for critical data.

---

## 📚 Resources

* [Microsoft Docs – BACKUP DATABASE](https://docs.microsoft.com/sql/t-sql/statements/backup-transact-sql)
* [SQL Server Agent Jobs – Overview](https://learn.microsoft.com/sql/ssms/agent/sql-server-agent)

---
