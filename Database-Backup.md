# Full Database Backup

A full backup of the main database is performed daily, with only the most recent 10 backups retained.

- **Backup Location:** /home/ubuntu/backupdb/db_backup_YYYY-MM-DD-HH-MM-SS.sql
- **Periodicity:** Daily
- **Servers:** Production
- **Script:** /usr/local/bin/dbbackup-prod.sh
- **CM Tool:** Ansible
- **Code:** [README.md](https://github.com/variamosple/DevOps/blob/main/VariamosAwsServer/CM-Ansible/README.md)

 
